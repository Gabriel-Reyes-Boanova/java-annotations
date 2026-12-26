<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Acoplamento%20e%20coes%C3%A3o&fontColor=ffffff&fontSize=34" />

# Acoplamento e coesão

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que são](#o-que-são)
- [Por que verificar](#por-que-verificar)
- [Coesão](#coesão)
- [Baixa coesão](#baixa-coesão)
- [Regra longe dos dados](#regra-longe-dos-dados)
- [Acoplamento](#acoplamento)
- [Alto acoplamento](#alto-acoplamento)
- [Dependência fixa](#dependência-fixa)
- [Como reduzir](#como-reduzir)
- [Visualizando](#visualizando)
- [Exemplo completo](#exemplo-completo)
- [Quando não exagerar](#quando-não-exagerar)
- [Perguntas para se fazer](#perguntas-para-se-fazer)

---

## O que são

São duas medidas da qualidade de como o código está dividido.

| Conceito | Pergunta | Queremos |
|---|---|---|
| **Coesão** | As partes da classe tratam do mesmo assunto? | **Alta** |
| **Acoplamento** | Quanto uma classe depende dos detalhes da outra? | **Baixo** |

A coesão olha para **dentro** de uma classe. O acoplamento olha para a **ligação entre** classes. As duas andam juntas: quando cada classe cuida bem do próprio assunto, ela precisa saber menos sobre as outras.

Pense em uma cozinha: cada gaveta guarda um tipo de coisa (coesão), e o liquidificador se liga a qualquer tomada sem depender da fiação (baixo acoplamento).

---

## Por que verificar

| Problema | O que acontece no dia a dia |
|---|---|
| Baixa coesão | Classes enormes, conflitos no Git e dificuldade de achar o código |
| Alto acoplamento | Uma mudança pequena quebra lugares distantes |
| Os dois | Testes difíceis, medo de alterar e regras duplicadas |

Vale verificar ao criar uma classe, ao revisar um *pull request* e quando uma tarefa simples exige editar muitos arquivos.

---

## Coesão

**O que é:** o quanto os atributos e métodos de uma classe pertencem ao mesmo assunto.

| Sinal de coesão alta | Sinal de coesão baixa |
|---|---|
| Nome específico (`FolhaPagamento`) | Nome genérico (`Utils`, `Manager`) |
| Métodos usam os mesmos atributos | Grupos de métodos que não se relacionam |
| Descrição em uma frase | Descrição cheia de "e" |
| Muda por um tipo de pedido | Muda por qualquer pedido |

---

## Baixa coesão

**❌ Errado**

```java
class Utilidades {
    void calcularSalario(Funcionario f) { }
    void enviarEmail(String destino) { }
    void gerarPdf(Relatorio r) { }
}
```

A classe muda se a lei trabalhista mudar, se o provedor de e-mail mudar ou se o layout do PDF mudar.

**✅ Certo**

```java
class FolhaPagamento { void calcularSalario(Funcionario f) { } }
class EmailService   { void enviar(String destino) { } }
class GeradorPdf     { void gerar(Relatorio r) { } }
```

**Como corrigir:** agrupe os métodos por assunto, crie uma classe para cada grupo e leve junto os atributos que só aquele grupo usa.

---

## Regra longe dos dados

**O que é:** o cálculo fica fora da classe que tem os dados, e acaba copiado.

**❌ Errado**

```java
boolean noBoletim   = (a.nota1() + a.nota2()) / 2 >= 6;
boolean noHistorico = (a.nota1() + a.nota2()) / 2 > 6;    // quem tem 6 reprova aqui
```

**✅ Certo**

```java
record Aluno(double nota1, double nota2) {
    boolean aprovado() { return (nota1 + nota2) / 2 >= 6; }
}
```

Se a média mínima mudar para 7, há um único lugar para alterar. **Como identificar:** vários getters do mesmo objeto seguidos de uma conta ou de um `if`.

---

## Acoplamento

**O que é:** o quanto uma classe precisa saber sobre outra. Algum acoplamento sempre existe, porque as classes precisam conversar. O problema é depender dos **detalhes**.

| Do mais forte ao mais fraco | Exemplo |
|---|---|
| Mexe nos dados do outro | `pedido.itens.clear()` |
| Conhece a estrutura interna | `pedido.getCliente().getEndereco()...` |
| Cria a implementação concreta | `new GmailSender()` |
| Recebe a classe concreta | `PedidoService(GmailSender g)` |
| Recebe um contrato | `PedidoService(Notificador n)` |

---

## Alto acoplamento

**❌ Errado**

```java
double frete = pedido.getCliente().getEndereco().getCidade().getFrete();
```

Quem chama conhece quatro classes. Se o pedido ganhar um endereço de entrega próprio, todas as telas com essa linha precisam mudar.

**✅ Certo**

```java
double frete = pedido.frete();
```

```java
class Pedido {
    private final Cliente cliente;
    Pedido(Cliente cliente) { this.cliente = cliente; }
    double frete() { return cliente.frete(); }
}

class Cliente {
    private final Endereco endereco;
    Cliente(Endereco endereco) { this.endereco = endereco; }
    double frete() { return endereco.frete(); }
}

record Cidade(double frete) { }
record Endereco(Cidade cidade) {
    double frete() { return cidade.frete(); }
}
```

Cada classe conversa só com a vizinha. Essa ideia é chamada de **Lei de Demeter**. Cadeias de `Stream` e *builders* não são o mesmo problema, porque fazem parte do uso esperado dessas ferramentas.

---

## Dependência fixa

**O que é:** a classe cria um recurso externo com `new` e passa a controlar os detalhes dele.

**❌ Errado**

```java
class Cadastro {
    void criar(String email) {
        var smtp = new SmtpClient("smtp.exemplo.com", 587);
        smtp.abrir();
        smtp.enviar(email, "Bem-vindo");
        smtp.fechar();
    }
}
```

O cadastro precisa saber servidor, porta e ordem das chamadas, e não pode ser testado sem rede.

**✅ Certo**

```java
interface Notificador { void avisar(String destino, String mensagem); }

class Cadastro {
    private final Notificador notificador;
    Cadastro(Notificador notificador) { this.notificador = notificador; }

    void criar(String email) { notificador.avisar(email, "Bem-vindo"); }
}
```

O código SMTP vai para uma classe que implementa `Notificador`.

---

## Como reduzir

| Técnica | Como aplicar |
|---|---|
| Receber dependências pelo construtor | Atributo `private final` e parâmetro |
| Depender de interfaces | Quando houver troca ou teste |
| Esconder detalhes | `private` e métodos com intenção |
| Deixar a regra perto dos dados | Método na própria classe |
| Separar camadas | Controller, service e repository |
| Usar eventos | Quando várias reações seguem um fato, como "pedido pago" |

---

## Visualizando

```mermaid
flowchart LR
    subgraph Alto acoplamento
    S1[PedidoService] --> E1[GmailSender]
    S1 --> B1[MySqlDao]
    end
    subgraph Baixo acoplamento
    S2[PedidoService] --> I1((Notificador))
    S2 --> I2((Repositorio))
    E2[GmailSender] -.implementa.-> I1
    B2[MySqlDao] -.implementa.-> I2
    end
```

---

## Exemplo completo

Salve como `Cadastros.java` e rode com `java Cadastros.java`.

```java
import java.util.ArrayList;
import java.util.List;

public class Cadastros {
    interface Notificador { void avisar(String destino, String mensagem); }

    static class Console implements Notificador {
        public void avisar(String destino, String mensagem) {
            System.out.println(destino + ": " + mensagem);
        }
    }

    static class Cadastro {
        private final Notificador notificador;
        private final List<String> emails = new ArrayList<>();

        Cadastro(Notificador notificador) { this.notificador = notificador; }

        void criar(String email) {
            if (emails.contains(email)) throw new IllegalStateException("Já cadastrado");
            emails.add(email);
            notificador.avisar(email, "Bem-vindo");
        }
    }

    public static void main(String[] args) {
        new Cadastro(new Console()).criar("ana@email.com");
    }
}
```

```text
ana@email.com: Bem-vindo
```

`Cadastro` cuida só do cadastro (coesão) e não sabe como o aviso é enviado (baixo acoplamento).

---

## Quando não exagerar

- Uma interface sem troca nem teste só acrescenta um arquivo.
- Muitas classes minúsculas espalham uma regra que deveria estar junta.
- Criar objetos simples (`new ArrayList<>()`, um `record`) dentro da classe é normal.

---

## Perguntas para se fazer

| Pergunta | Se a resposta for "sim" |
|---|---|
| Preciso de "e" para descrever a classe? | Coesão baixa |
| Copiei um `if` ou um cálculo? | Leve para a classe dona dos dados |
| Mudar uma classe quebra várias? | Acoplamento alto |
| É difícil testar sem banco ou rede? | Dependência fixa demais |

Relacionado: [SOLID](solid.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />