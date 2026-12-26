<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=SOLID&fontColor=ffffff&fontSize=34" />

# SOLID

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que é SOLID](#o-que-é-solid)
- [Como reconhecer a violação](#como-reconhecer-a-violação)
- [S: Responsabilidade única](#s-responsabilidade-única)
- [O: Aberto e fechado](#o-aberto-e-fechado)
- [L: Substituição de Liskov](#l-substituição-de-liskov)
- [I: Segregação de interfaces](#i-segregação-de-interfaces)
- [D: Inversão de dependência](#d-inversão-de-dependência)
- [SOLID no Spring Boot](#solid-no-spring-boot)
- [Exemplo completo](#exemplo-completo)
- [Quando não exagerar](#quando-não-exagerar)
- [Revisão antes do commit](#revisão-antes-do-commit)

---

## O que é SOLID

São **cinco princípios de projeto** para classes orientadas a objetos. Não são uma biblioteca nem uma regra do compilador: o código que os viola roda normalmente. O custo aparece depois, quando é preciso mudar.

| Letra | Nome | Em uma frase |
|---|---|---|
| **S** | *Single Responsibility* | Uma classe, um motivo para mudar |
| **O** | *Open/Closed* | Adicionar comportamento sem reescrever o que funciona |
| **L** | *Liskov Substitution* | A filha funciona onde a mãe é esperada |
| **I** | *Interface Segregation* | Ninguém depende do que não usa |
| **D** | *Dependency Inversion* | A regra depende de contratos, não de ferramentas |

**Para que serve:** facilitar mudanças, testes e trabalho em equipe.

**No dia a dia:** você usa esses critérios ao criar uma classe, ao revisar um *pull request* e quando uma mudança pequena obriga a mexer em muitos arquivos.

```mermaid
mindmap
  root((SOLID))
    S: um motivo para mudar
    O: estender sem editar
    L: subclasse substitui
    I: interfaces pequenas
    D: depender de abstrações
```

---

## Como reconhecer a violação

| Princípio | Sinal no código |
|---|---|
| SRP | Classe que valida, calcula, salva e notifica |
| OCP | `if` ou `switch` por tipo que cresce a cada novidade |
| LSP | Método sobrescrito que lança "não suportado" |
| ISP | Implementação com métodos vazios |
| DIP | Service com `new` de uma classe de infraestrutura |

---

## S: Responsabilidade única

**O que é:** cada classe deve ter **um motivo para mudar**. Não significa ter um só método, e sim tratar de um só assunto.

**Para que serve:** mudar uma coisa sem arriscar outra.

**Como identificar:** a descrição da classe precisa de "e"; há imports de banco, e-mail e PDF juntos; várias pessoas editam o mesmo arquivo por motivos diferentes.

**❌ Errado**

```java
class MatriculaService {
    void matricular(Aluno a) {
        if (a.nome().isBlank()) throw new IllegalArgumentException("Nome");
        // monta SQL e grava no banco
        // monta o HTML do e-mail
        // conecta no servidor SMTP e envia
    }
}
```

Mudar o texto do e-mail obriga a editar o arquivo que grava a matrícula. Para testar a validação, é preciso ter banco e servidor de e-mail.

**✅ Certo**

```java
class MatriculaService {                       // regra da matrícula
    private final AlunoRepository repository;  // banco
    private final EmailBoasVindas email;       // texto e envio

    MatriculaService(AlunoRepository repository, EmailBoasVindas email) {
        this.repository = repository;
        this.email = email;
    }

    void matricular(Aluno a) {
        if (a.nome().isBlank()) throw new IllegalArgumentException("Nome");
        repository.salvar(a);
        email.enviar(a);
    }
}
```

**Como aplicar:** liste o que a classe faz, agrupe por assunto e mova cada grupo para uma classe com nome claro.

**Cuidado:** separar demais também atrapalha. Uma classe para cada linha de código espalha a regra.

---

## O: Aberto e fechado

**O que é:** aberto para extensão (ganhar comportamento), fechado para alteração (não reescrever o que já funciona).

**Para que serve:** uma novidade não quebra o que estava pronto e testado.

**Como identificar:** toda funcionalidade nova acrescenta um `if` no mesmo método.

**❌ Errado**

```java
BigDecimal desconto(String tipo, BigDecimal valor) {
    if (tipo.equals("ALUNO")) return valor.multiply(new BigDecimal("0.90"));
    if (tipo.equals("IDOSO")) return valor.multiply(new BigDecimal("0.85"));
    return valor;
}
```

**✅ Certo**

```java
interface Desconto { BigDecimal aplicar(BigDecimal valor); }

class DescontoAluno implements Desconto {
    public BigDecimal aplicar(BigDecimal v) { return v.multiply(new BigDecimal("0.90")); }
}

class DescontoIdoso implements Desconto {
    public BigDecimal aplicar(BigDecimal v) { return v.multiply(new BigDecimal("0.85")); }
}

class Caixa {
    BigDecimal total(BigDecimal valor, Desconto desconto) {
        return desconto.aplicar(valor);        // não muda quando surge outro desconto
    }
}
```

**Como aplicar:** descubra o que varia, crie uma interface para essa variação e faça uma classe por caso.

**Cuidado:** não tente prever todas as variações. Quando há dois casos estáveis, um `if` é mais fácil de ler.

---

## L: Substituição de Liskov

**O que é:** onde o código espera a classe mãe (ou a interface), qualquer filha deve funcionar sem surpresa.

**Para que serve:** confiar no tipo sem testar cada caso com `instanceof`.

**Como identificar:** a filha lança exceção, ignora a chamada, exige mais que a mãe ou devolve algo que a mãe nunca devolveria.

**❌ Errado**

```java
class Conta { void sacar(double v) { /* ... */ } }

class ContaInvestimento extends Conta {
    @Override void sacar(double v) { throw new UnsupportedOperationException(); }
}

for (Conta c : contas) c.sacar(tarifa);   // estoura no meio: só parte foi cobrada
```

**✅ Certo**

```java
abstract class Conta { }
interface Sacavel { void sacar(double valor); }

class ContaCorrente extends Conta implements Sacavel {
    public void sacar(double valor) { /* ... */ }
}

class ContaInvestimento extends Conta { }   // não promete saque

for (Sacavel c : contasSacaveis) c.sacar(tarifa);
```

O erro que aparecia durante a execução agora é impedido pelo compilador.

**Como aplicar:** antes de herdar, pergunte se a filha cumpre **todas** as promessas da mãe.

---

## I: Segregação de interfaces

**O que é:** várias interfaces pequenas, cada uma para uma necessidade, são melhores que uma grande.

**Para que serve:** evitar métodos vazios e impedir operações indevidas.

**Como identificar:** ao implementar, você escreve métodos que não fazem nada ou lançam exceção.

**❌ Errado**

```java
interface Maquina { void imprimir(); void digitalizar(); }

class ImpressoraSimples implements Maquina {
    public void imprimir() { /* ... */ }
    public void digitalizar() { throw new UnsupportedOperationException(); }
}
```

**✅ Certo**

```java
interface Impressora { void imprimir(); }
interface Scanner    { void digitalizar(); }

class ImpressoraSimples implements Impressora {
    public void imprimir() { /* ... */ }
}

class Multifuncional implements Impressora, Scanner {
    public void imprimir()    { /* ... */ }
    public void digitalizar() { /* ... */ }
}
```

**Como aplicar:** pense em quem **usa** a interface. Um relatório que só lê pode depender de um contrato só de leitura.

---

## D: Inversão de dependência

**O que é:** a regra de negócio depende de uma **abstração**, e a ferramenta concreta implementa essa abstração.

**Para que serve:** trocar a tecnologia sem mexer na regra e testar sem rede ou banco.

| Termo | Significado |
|---|---|
| **Inversão de dependência** | O princípio: depender do contrato |
| **Injeção de dependência** | A técnica: receber o objeto pronto, em geral pelo construtor |
| **Container do Spring** | Quem cria e entrega os objetos |

**❌ Errado**

```java
class PedidoService {
    private final GmailSender gmail = new GmailSender();

    void fechar() { gmail.enviar("Pedido fechado"); }   // testar envia e-mail de verdade
}
```

**✅ Certo**

```java
interface Notificador { void enviar(String mensagem); }

class GmailNotificador implements Notificador {
    public void enviar(String mensagem) { /* envia pelo Gmail */ }
}

class PedidoService {
    private final Notificador notificador;
    PedidoService(Notificador notificador) { this.notificador = notificador; }

    void fechar() { notificador.enviar("Pedido fechado"); }
}
```

No teste, entregue uma versão falsa:

```java
var enviados = new ArrayList<String>();
new PedidoService(enviados::add).fechar();
assertEquals(List.of("Pedido fechado"), enviados);
```

---

## SOLID no Spring Boot

| Onde | Princípio | Como aparece |
|---|---|---|
| Controller, service e repository | SRP | Cada camada trata de um assunto |
| `List<Desconto>` injetada | OCP | Uma classe nova entra na lista |
| Implementações de um repositório ou porta | LSP | Todas devem cumprir o mesmo contrato |
| Interfaces por caso de uso | ISP | Quem lê não precisa apagar |
| Injeção pelo construtor | DIP | O container entrega a implementação |

```java
@Component
class DescontoAluno implements Desconto {
    public BigDecimal aplicar(BigDecimal v) { return v.multiply(new BigDecimal("0.90")); }
    public String tipo() { return "ALUNO"; }
}

@Service
class CalculadoraDesconto {
    private final Map<String, Desconto> porTipo;

    CalculadoraDesconto(List<Desconto> descontos) {   // o Spring injeta todos
        porTipo = descontos.stream()
                .collect(Collectors.toMap(Desconto::tipo, Function.identity()));
    }

    BigDecimal aplicar(String tipo, BigDecimal valor) {
        Desconto desconto = porTipo.get(tipo);
        if (desconto == null) throw new IllegalArgumentException("Tipo desconhecido: " + tipo);
        return desconto.aplicar(valor);
    }
}
```

Para este exemplo, a interface é `interface Desconto { BigDecimal aplicar(BigDecimal valor); String tipo(); }`.

Veja [injeção de dependência](../spring/fundamentos/fundamentos-spring.md).

---

## Exemplo completo

Salve como `Loja.java` e rode com `java Loja.java`.

```java
import java.util.ArrayList;
import java.util.List;

public class Loja {
    record Pedido(String cliente, double total) { }

    interface Desconto { double aplicar(double total); }          // OCP
    interface Repositorio { void salvar(Pedido pedido); }         // ISP
    interface Notificador { void avisar(String mensagem); }

    static class Memoria implements Repositorio {
        final List<Pedido> pedidos = new ArrayList<>();
        public void salvar(Pedido p) { pedidos.add(p); }
    }

    static class Console implements Notificador {
        public void avisar(String m) { System.out.println(m); }
    }

    static class Checkout {                                       // SRP e DIP
        private final Repositorio repo;
        private final Notificador notificador;

        Checkout(Repositorio repo, Notificador notificador) {
            this.repo = repo;
            this.notificador = notificador;
        }

        void fechar(Pedido p, Desconto d) {
            var finalizado = new Pedido(p.cliente(), d.aplicar(p.total()));
            repo.salvar(finalizado);
            notificador.avisar(finalizado.cliente() + " pagou " + finalizado.total());
        }
    }

    public static void main(String[] args) {
        var checkout = new Checkout(new Memoria(), new Console());
        checkout.fechar(new Pedido("Ana", 100), total -> total - 10);
    }
}
```

```text
Ana pagou 90.0
```

Para trocar o console por e-mail, crie outro `Notificador`. O `Checkout` não muda. Para dinheiro em sistemas reais, use `BigDecimal`.

---

## Quando não exagerar

| Exagero | Melhor |
|---|---|
| Interface para toda classe | Criar quando houver troca ou teste que precise |
| Uma classe para cada método | Agrupar o que muda junto |
| Padrões para casos que não existem | Refatorar quando o segundo caso aparecer |

Comece simples. Os princípios são uma orientação para decidir, não uma meta a cumprir.

---

## Revisão antes do commit

- [ ] Consigo descrever cada classe sem usar "e"?
- [ ] Um tipo novo exige editar vários `if`?
- [ ] Alguma filha lança "não suportado"?
- [ ] Há método vazio só para cumprir uma interface?
- [ ] Consigo testar a regra sem banco e sem internet?

Relacionado: [Acoplamento e coesão](acoplamento-coesao.md) e [Refatoração](refatoracao.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />