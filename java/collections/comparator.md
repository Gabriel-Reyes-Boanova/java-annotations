<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&fontColor=ffffff&fontSize=34&text=Comparator" />

# Comparator

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que é Comparator](#o-que-é-comparator)
- [Comparable x Comparator](#comparable-x-comparator)
- [Criando um Comparator](#criando-um-comparator)
- [Métodos](#métodos)
- [Exemplo completo](#exemplo-completo)
- [Erros comuns](#erros-comuns)

## O que é Comparator

É uma **interface funcional** que define **como ordenar** dois objetos, por fora da classe deles. Tem um método principal, `compare(a, b)`:

| Retorno | Significado |
|---|---|
| Negativo | `a` vem antes de `b` |
| Zero | Empate na ordenação |
| Positivo | `a` vem depois de `b` |

## Comparable x Comparator

| | `Comparable<T>` | `Comparator<T>` |
|---|---|---|
| Onde fica | Dentro da classe | Fora da classe |
| Método | `compareTo(outro)` | `compare(a, b)` |
| Quantas ordens | Uma (natural) | Várias |

```java
record Versao(int numero) implements Comparable<Versao> {
    public int compareTo(Versao outra) { return Integer.compare(numero, outra.numero); }
}
```

## Criando um Comparator

```java
record Aluno(String nome, int idade, double nota) { }

Comparator<Aluno> manual = (a, b) -> Double.compare(a.nota(), b.nota());
Comparator<Aluno> pronto = Comparator.comparingDouble(Aluno::nota);    // preferível
```

## Métodos

| Método | O que faz |
|---|---|
| `comparing(chave)` | Ordena por um atributo |
| `comparingInt`, `comparingLong`, `comparingDouble` | O mesmo para primitivos |
| `thenComparing(...)` | Critério de desempate |
| `reversed()` | Inverte o comparador |
| `naturalOrder()` | Ordem natural |
| `reverseOrder()` | Ordem natural invertida |
| `nullsFirst(c)` e `nullsLast(c)` | Define onde ficam os `null` |

### comparing e thenComparing

```java
alunos.sort(Comparator.comparing(Aluno::nome));
alunos.sort(Comparator.comparingInt(Aluno::idade).thenComparing(Aluno::nome));
```

### reversed

```java
// nota maior primeiro; empate por nome em ordem normal
alunos.sort(Comparator.comparingDouble(Aluno::nota).reversed()
        .thenComparing(Aluno::nome));
```

`reversed()` inverte **tudo o que veio antes** dele. A posição na cadeia importa.

### naturalOrder, reverseOrder e nulls

```java
List<String> l = new ArrayList<>(Arrays.asList("b", null, "a"));
l.sort(Comparator.nullsLast(Comparator.naturalOrder()));    // [a, b, null]
l.sort(Comparator.nullsFirst(Comparator.reverseOrder()));   // [null, b, a]
```

### Com Stream e TreeSet

```java
var melhor = alunos.stream().max(Comparator.comparingDouble(Aluno::nota));  // Optional<Aluno>
var porNome = new TreeSet<Aluno>(Comparator.comparing(Aluno::nome));
```

No `TreeSet`, retorno zero significa **repetido**: dois alunos com o mesmo nome viram um só.

## Exemplo completo

Salve como `Ranking.java` e rode com `java Ranking.java`.

```java
import java.util.*;

public class Ranking {
    record Aluno(String nome, double nota) { }

    public static void main(String[] args) {
        var alunos = new ArrayList<>(List.of(
                new Aluno("Caio", 8), new Aluno("Ana", 9), new Aluno("Bia", 8)));

        alunos.sort(Comparator.comparingDouble(Aluno::nota).reversed()
                .thenComparing(Aluno::nome));

        alunos.forEach(a -> System.out.println(a.nome() + " " + a.nota()));
    }
}
```

Saída:

```text
Ana 9.0
Bia 8.0
Caio 8.0
```

## Erros comuns

| Erro | Solução |
|---|---|
| `return a.idade() - b.idade()` (pode estourar) | `Integer.compare` |
| `(int) (a.nota() - b.nota())` (perde decimais) | `Double.compare` |
| `NullPointerException` ao ordenar | `nullsFirst` ou `nullsLast` |

Voltar: [Collections](collections.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />