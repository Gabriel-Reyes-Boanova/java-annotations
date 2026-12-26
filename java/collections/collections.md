<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&fontColor=ffffff&fontSize=34&text=Collections" />

# Collections

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que é o Collections Framework](#o-que-é-o-collections-framework)
- [Collection x Collections](#collection-x-collections)
- [List](#list)
- [Set](#set)
- [Map](#map)
- [Filas e pilhas](#filas-e-pilhas)
- [equals e hashCode](#equals-e-hashcode)
- [Métodos da classe Collections](#métodos-da-classe-collections)
- [Exemplo completo](#exemplo-completo)
- [Erros comuns](#erros-comuns)

## O que é o Collections Framework

É o conjunto de **interfaces e classes** do Java para guardar e manipular **grupos de objetos**. Um array tem tamanho fixo e poucos recursos. Uma coleção cresce sozinha e já traz métodos para buscar, remover e ordenar.

```mermaid
flowchart TD
    I[Iterable] --> C[Collection]
    C --> L[List]
    C --> S[Set]
    C --> Q[Queue]
    Q --> D[Deque]
    M[Map: não estende Collection]
    L --> AL[ArrayList]
    S --> HS[HashSet]
    D --> AD[ArrayDeque]
    M --> HM[HashMap]
```

| Preciso de | Use |
|---|---|
| Ordem e repetidos | `List` |
| Elementos únicos | `Set` |
| Chave e valor | `Map` |
| Fila ou pilha | `Deque` |

## Collection x Collections

| | O que é |
|---|---|
| `Collection` | **Interface** base de listas, conjuntos e filas |
| `Collections` | **Classe utilitária** com métodos `static` (`sort`, `max`, `shuffle`...) |

## List

Mantém a ordem, aceita repetidos e tem índice, começando em 0.

```java
List<String> nomes = new ArrayList<>();
nomes.add("Ana");
nomes.add("Bia");
nomes.add(1, "Caio");        // [Ana, Caio, Bia]
nomes.get(0);                // "Ana"
nomes.set(0, "Alice");       // troca
nomes.remove("Caio");        // remove pelo valor
nomes.contains("Bia");       // true
nomes.size();                // 2
```

`ArrayList` é a escolha padrão. `LinkedList` raramente compensa.

> [!WARNING]
> Em `List<Integer>`, `remove(1)` remove a **posição** 1. Para remover o número 1, use `remove(Integer.valueOf(1))`.

## Set

Não aceita repetidos.

```java
Set<String> tags = new LinkedHashSet<>();
tags.add("java");            // true
tags.add("java");            // false, já existe

Set<Integer> a = new HashSet<>(List.of(1, 2, 3));
Set<Integer> b = Set.of(2, 3, 4);
a.retainAll(b);              // interseção: [2, 3]
```

| Implementação | Ordem |
|---|---|
| `HashSet` | Sem garantia |
| `LinkedHashSet` | De inserção |
| `TreeSet` | Ordenada |

## Map

Associa cada **chave única** a um valor.

```java
Map<String, Integer> estoque = new HashMap<>();
estoque.put("mouse", 3);
estoque.putIfAbsent("mouse", 10);            // continua 3
estoque.merge("mouse", 2, Integer::sum);     // 5
estoque.getOrDefault("teclado", 0);          // 0

for (var entrada : estoque.entrySet()) {
    System.out.println(entrada.getKey() + " = " + entrada.getValue());
}
```

## Filas e pilhas

```java
Deque<String> fila = new ArrayDeque<>();
fila.offer("primeiro");      // entra no fim
fila.poll();                 // sai do começo

Deque<String> pilha = new ArrayDeque<>();
pilha.push("a");             // entra no topo
pilha.pop();                 // sai do topo
```

## equals e hashCode

`HashSet` e `HashMap` usam o `hashCode` para localizar e o `equals` para confirmar. Objetos iguais precisam ter o mesmo hash.

```java
@Override
public boolean equals(Object o) {
    return this == o || (o instanceof Produto p && sku.equals(p.sku));
}

@Override
public int hashCode() { return sku.hashCode(); }
```

Um `record` já gera os dois.

## Métodos da classe Collections

| Método | O que faz | Altera a lista? |
|---|---|---|
| `sort(lista)` | Ordena na ordem natural | Sim |
| `reverse(lista)` | Inverte a ordem **atual** | Sim |
| `shuffle(lista)` | Embaralha | Sim |
| `max(colecao)` | Devolve o maior | Não |
| `min(colecao)` | Devolve o menor | Não |
| `frequency(colecao, x)` | Conta quantas vezes `x` aparece | Não |
| `swap(lista, i, j)` | Troca duas posições | Sim |
| `binarySearch(lista, x)` | Busca em lista **já ordenada** | Não |
| `unmodifiableList(lista)` | Visão somente leitura | Não |

### sort

```java
List<Integer> n = new ArrayList<>(List.of(3, 1, 2));
Collections.sort(n);                              // [1, 2, 3]
Collections.sort(n, Comparator.reverseOrder());   // [3, 2, 1]
n.sort(null);                                     // ordem natural, direto na lista
```

### reverse

```java
List<String> l = new ArrayList<>(List.of("a", "c", "b"));
Collections.reverse(l);          // [b, c, a]
```

`reverse` **não ordena** do maior para o menor, só inverte o que já está lá.

### shuffle

```java
Collections.shuffle(l);                    // resultado muda a cada execução
Collections.shuffle(l, new Random(42));    // semente fixa: repetível, útil em testes
```

### max e min

```java
Collections.max(List.of(3, 9, 1));                                        // 9
Collections.min(List.of(3, 9, 1));                                        // 1
Collections.max(List.of("aa", "b"), Comparator.comparing(String::length)); // aa
```

Com coleção vazia, os dois lançam `NoSuchElementException`.

### frequency

```java
Collections.frequency(List.of("a", "b", "a"), "a");    // 2
```

Usa o `equals` para comparar.

## Exemplo completo

Salve como `Notas.java` e rode com `java Notas.java`.

```java
import java.util.*;

public class Notas {
    public static void main(String[] args) {
        List<Integer> notas = new ArrayList<>(List.of(7, 10, 5, 7, 9));

        System.out.println("Maior: " + Collections.max(notas));
        System.out.println("Menor: " + Collections.min(notas));
        System.out.println("Setes: " + Collections.frequency(notas, 7));

        Collections.sort(notas);
        System.out.println("Ordenadas: " + notas);

        Collections.reverse(notas);
        System.out.println("Invertidas: " + notas);

        Collections.shuffle(notas);
        System.out.println("Total após embaralhar: " + notas.size());
    }
}
```

Saída:

```text
Maior: 10
Menor: 5
Setes: 2
Ordenadas: [5, 7, 7, 9, 10]
Invertidas: [10, 9, 7, 7, 5]
Total após embaralhar: 5
```

## Erros comuns

| Erro | Causa | Solução |
|---|---|---|
| `UnsupportedOperationException` | Alterar `List.of` | `new ArrayList<>(List.of(...))` |
| `ConcurrentModificationException` | Remover dentro do `for-each` | `removeIf` |
| `ClassCastException` no `sort` | Classe sem `Comparable` | Passar um [Comparator](comparator.md) |

Veja também: [Comparator](comparator.md) e [Optional](../optional/optional.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />