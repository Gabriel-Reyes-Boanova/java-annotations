<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Refatora%C3%A7%C3%A3o%3A%20separando%20uma%20God%20Class&fontColor=ffffff&fontSize=34" />

# Refatoração: separando uma God Class

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que é refatorar](#o-que-é-refatorar)
- [O que é uma God Class](#o-que-é-uma-god-class)
- [Antes](#antes)
- [Passo a passo](#passo-a-passo)
- [Depois](#depois)
- [Teste que protege a mudança](#teste-que-protege-a-mudança)
- [O ciclo](#o-ciclo)
- [Técnicas principais](#técnicas-principais)
- [Extraindo um método](#extraindo-um-método)
- [Erros comuns](#erros-comuns)

---

## O que é refatorar

Refatorar é **melhorar a estrutura do código sem mudar o que ele faz**. A entrada e a saída continuam iguais; muda a organização.

| É refatoração | Não é refatoração |
|---|---|
| Renomear um método | Criar uma funcionalidade |
| Extrair uma classe | Corrigir uma regra errada |
| Remover duplicação | Trocar o resultado exibido |

**Para que serve:** deixar o código fácil de entender, testar e mudar.

**No dia a dia:** acontece em pequenas doses, antes de adicionar uma função em um trecho confuso ou durante a revisão de um *pull request*.

## O que é uma God Class

É a classe que **sabe e faz tudo**: valida, calcula, grava, imprime e envia.

| Sinal | Exemplo |
|---|---|
| Nome genérico | `Sistema`, `Manager`, `Util` |
| Muitas linhas e muitos atributos | Precisa procurar para achar algo |
| Muda por qualquer motivo | Regra, tela e banco no mesmo arquivo |
| Difícil de testar | Exige preparar o sistema inteiro |

## Antes

```java
class Sistema {
    void cadastrar(String nome, double nota) {
        if (nome.isBlank() || nota < 0 || nota > 10) throw new IllegalArgumentException("Dados");  // valida
        String situacao = nota >= 6 ? "APROVADO" : "REPROVADO";                                    // decide
        System.out.println(nome + ": " + situacao);                                                // exibe
    }
}
```

São três responsabilidades em um método. Mudar a forma de exibir obriga a mexer onde está a regra de aprovação.

## Passo a passo

1. **Garanta o comportamento atual** com [testes](../spring/testes/testes.md).
2. **Faça um commit**, para poder voltar.
3. **Extraia métodos** com nomes claros.
4. **Extraia classes**, uma por responsabilidade.
5. **Rode os testes** a cada passo.

### Passo 1: teste antes de mexer

Como o código antigo só imprime, o teste captura a saída:

```java
@Test
void notaSeisAprova() {
    var saida = new ByteArrayOutputStream();
    PrintStream original = System.out;
    System.setOut(new PrintStream(saida));
    try {
        new Sistema().cadastrar("Ana", 6);
    } finally {
        System.setOut(original);                 // sempre devolve o console
    }
    assertEquals("Ana: APROVADO", saida.toString().trim());
}
```

### Passo 3: extrair métodos

```java
class Sistema {
    void cadastrar(String nome, double nota) {
        validar(nome, nota);
        exibir(nome, situacao(nota));
    }

    private void validar(String nome, double nota) {
        if (nome.isBlank() || nota < 0 || nota > 10) throw new IllegalArgumentException("Dados");
    }
    private String situacao(double nota) { return nota >= 6 ? "APROVADO" : "REPROVADO"; }
    private void exibir(String nome, String situacao) { System.out.println(nome + ": " + situacao); }
}
```

O teste continua passando. Agora os grupos ficaram visíveis e podem virar classes.

## Depois

Salve como `Refatorado.java` e rode com `java Refatorado.java`.

```java
public class Refatorado {
    record Aluno(String nome, double nota) {
        Aluno {                                   // a validação fica junto dos dados
            if (nome.isBlank() || nota < 0 || nota > 10) throw new IllegalArgumentException("Dados");
        }
    }

    static class Avaliador {                      // regra de aprovação
        String situacao(Aluno a) { return a.nota() >= 6 ? "APROVADO" : "REPROVADO"; }
    }

    static class Relatorio {                      // exibição
        void imprimir(Aluno a, String situacao) { System.out.println(a.nome() + ": " + situacao); }
    }

    public static void main(String[] args) {
        var aluno = new Aluno("Ana", 8);
        new Relatorio().imprimir(aluno, new Avaliador().situacao(aluno));
    }
}
```

```text
Ana: APROVADO
```

| Classe | Muda quando |
|---|---|
| `Aluno` | Os dados ou a validação mudam |
| `Avaliador` | A regra de aprovação muda |
| `Relatorio` | A forma de exibir muda |

## Teste que protege a mudança

Depois de separar, o teste fica direto, sem capturar o console:

```java
@ParameterizedTest
@CsvSource({"5.9,REPROVADO", "6.0,APROVADO", "10,APROVADO"})
void avaliaOsLimites(double nota, String esperado) {
    assertEquals(esperado, new Avaliador().situacao(new Aluno("Ana", nota)));
}
```

Teste os **limites** (5,9 e 6,0), onde os erros costumam aparecer.

## O ciclo

```mermaid
flowchart LR
    T[Testes passando] --> M[Mudança pequena] --> R[Rodar testes] --> C[Commit] --> M
```

Se um teste quebrar, desfaça o último passo. Como ele é pequeno, achar o erro é rápido.

## Técnicas principais

| Técnica | Quando | Atalho no IntelliJ (Windows) |
|---|---|---|
| Renomear | Nome confuso | `Shift + F6` |
| Extrair método | Trecho com um objetivo | `Ctrl + Alt + M` |
| Extrair variável | Expressão difícil | `Ctrl + Alt + V` |
| Extrair constante | Número mágico | `Ctrl + Alt + C` |
| Mover | Método na classe errada | `F6` |

Use os atalhos da IDE: eles atualizam todos os usos, o que evita erros de digitação.

## Extraindo um método

**❌ Antes**

```java
if (aluno.nota() >= 6 && aluno.frequencia() >= 75) { aprovar(aluno); }
```

**✅ Depois**

```java
if (atendeCriterios(aluno)) { aprovar(aluno); }

private boolean atendeCriterios(Aluno a) {
    return a.nota() >= 6 && a.frequencia() >= 75;
}
```

O nome explica a intenção, e a regra passa a ter um único lugar.

## Erros comuns

| Erro | Solução |
|---|---|
| Refatorar sem teste | Escreva o teste antes |
| Misturar correção de bug com refatoração | Um commit para cada |
| Mudar tudo de uma vez | Passos pequenos |
| Criar classes demais | Separe por motivo de mudança |

Relacionado: [SOLID](solid.md) e [Clean Code](clean-code.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />