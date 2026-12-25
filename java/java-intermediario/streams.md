# Streams em Java (Stream API)

![Java](https://img.shields.io/badge/Java-8%2B-orange?logo=openjdk&logoColor=white)
![Pacote](https://img.shields.io/badge/java.util.stream-Stream%20%7C%20Collectors-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica a **Stream API**: o que é um stream, como montar *pipelines* para filtrar, transformar e agrupar dados, e como evitar os erros mais comuns, com muitos exemplos. Ele usa lambdas e referências a métodos o tempo todo; se ainda não domina o assunto, comece por [Expressões Lambda em Java](lambdas.md).

## Sumário

- [O que é um Stream](#o-que-é-um-stream)
- [Stream x laço for x Collection](#stream-x-laço-for-x-collection)
- [Anatomia de um pipeline](#anatomia-de-um-pipeline)
- [Dados usados nos exemplos](#dados-usados-nos-exemplos)
- [Criando streams](#criando-streams)
- [Operações intermediárias](#operações-intermediárias)
- [Operações terminais](#operações-terminais)
- [Collectors](#collectors)
- [Streams de primitivos](#streams-de-primitivos)
- [Optional e streams](#optional-e-streams)
- [Execução preguiçosa e curto-circuito](#execução-preguiçosa-e-curto-circuito)
- [Um stream só pode ser usado uma vez](#um-stream-só-pode-ser-usado-uma-vez)
- [Streams paralelos](#streams-paralelos)
- [Exemplos do dia a dia](#exemplos-do-dia-a-dia)
- [Streams no Spring](#streams-no-spring)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é um Stream

Um **Stream** é uma **sequência de elementos** sobre a qual você descreve uma série de operações (filtrar, transformar, agrupar, somar...) em estilo **declarativo**: você diz **o quê** quer, e não **como** percorrer os dados.

```java
List<String> nomes = produtos.stream()              // 1) fonte
        .filter(p -> p.preco() > 1000)              // 2) operação intermediária
        .map(Produto::nome)                         // 2) operação intermediária
        .toList();                                  // 3) operação terminal
// [Notebook, Tablet, TV]
```

O que um Stream **é** e **não é**:

| É | Não é |
|---|---|
| Uma **visão** de dados que passa por um *pipeline* de operações | Uma **estrutura de dados**: não armazena elementos |
| **Preguiçoso** (*lazy*): só executa quando há uma operação terminal | Executado "na hora" a cada chamada |
| **Descartável**: pode ser consumido **uma única vez** | Reutilizável |
| **Não destrutivo**: nunca altera a coleção de origem | Uma forma de modificar a lista original |
| Parte do pacote `java.util.stream` (Java 8) | Relacionado a `InputStream` e `OutputStream` (arquivos): são coisas diferentes |

---

## Stream x laço for x Collection

O mesmo problema, "nomes dos produtos caros, em ordem alfabética, em maiúsculas":

```java
// Com laço for
List<String> resultado = new ArrayList<>();
for (Produto p : produtos) {
    if (p.preco() > 1000) {
        resultado.add(p.nome().toUpperCase());
    }
}
Collections.sort(resultado);

// Com Stream
List<String> resultado = produtos.stream()
        .filter(p -> p.preco() > 1000)
        .map(p -> p.nome().toUpperCase())
        .sorted()
        .toList();
```

| | Laço `for` | Stream |
|---|---|---|
| Estilo | **Imperativo** ("como fazer", passo a passo) | **Declarativo** ("o que fazer") |
| Variáveis auxiliares | Listas e contadores temporários | Nenhuma: os dados fluem pelo pipeline |
| Legibilidade | Boa para lógica simples e com muitos desvios | Ótima para filtrar, transformar e agrupar |
| Paralelismo | Manual (threads) | `.parallel()` (com ressalvas) |
| Depuração | Mais direta (ponto de parada no laço) | Mais difícil em pipelines longos |
| Desempenho | Ligeiramente melhor em laços muito simples | Equivalente na prática; pequeno custo extra |

> [!TIP]
> Streams não substituem **todos** os laços. Use-os quando a lógica é "filtrar, transformar, agrupar, somar". Para lógica com `break`, `continue`, índices ou múltiplas variáveis de estado, o laço `for` costuma ser mais claro.

### Collection x Stream

| `Collection` (lista, conjunto) | `Stream` |
|---|---|
| **Guarda** os dados | **Processa** dados que vêm de uma fonte |
| Pode ser percorrida várias vezes | Uma vez só |
| Cálculo **imediato** (ansioso) | Cálculo **sob demanda** (preguiçoso) |
| Tamanho finito | Pode ser **infinito** (`Stream.iterate`, `generate`) |

---

## Anatomia de um pipeline

Todo uso de stream tem **três partes**:

```mermaid
flowchart LR
    A["Fonte<br/>list.stream()"] --> B["Operações<br/>intermediárias<br/>filter, map, sorted..."]
    B --> C["Operação<br/>terminal<br/>toList, count, sum..."]
    C --> D["Resultado"]
```

| Parte | O que faz | Devolve | Exemplos |
|---|---|---|---|
| **Fonte** | Origem dos dados | Um `Stream` | `list.stream()`, `Stream.of(...)`, `IntStream.range(...)` |
| **Intermediárias** | Transformam o stream em **outro stream** (podem ser encadeadas, **não executam** sozinhas) | `Stream` | `filter`, `map`, `sorted`, `distinct`, `limit` |
| **Terminal** | **Dispara** a execução e produz o resultado final | Um valor, uma coleção ou `void` | `toList`, `collect`, `count`, `sum`, `forEach`, `findFirst` |

> [!IMPORTANT]
> Sem a operação terminal, **nada acontece**. As intermediárias apenas "montam a receita"; a terminal é o que a executa.

---

## Dados usados nos exemplos

Os exemplos usam estes registros (a menos que indicado):

```java
record Produto(String nome, String categoria, double preco, int estoque) { }

List<Produto> produtos = List.of(
        new Produto("Teclado",  "Perifericos",  149.90, 10),
        new Produto("Mouse",    "Perifericos",   79.50, 25),
        new Produto("Monitor",  "Telas",        899.00,  5),
        new Produto("Notebook", "Computadores", 4500.00, 3),
        new Produto("Webcam",   "Perifericos",  199.00,  0),
        new Produto("Tablet",   "Computadores", 1800.00, 8),
        new Produto("TV",       "Telas",        2500.00, 2));
```

> [!NOTE]
> Em `groupingBy` o `Map` padrão é um `HashMap`, e a **ordem das chaves não é garantida**. Os resultados abaixo aparecem ordenados por clareza (alguns exemplos usam `TreeMap::new` para isso).

---

## Criando streams

| Fonte | Código | Resultado |
|---|---|---|
| Coleção | `List.of(1, 2, 3).stream()` | `[1, 2, 3]` |
| Array | `Arrays.stream(new String[]{"a", "b"})` | `[a, b]` |
| Trecho de array | `Arrays.stream(new int[]{1,2,3,4,5}, 1, 4)` | `[2, 3, 4]` |
| Valores soltos | `Stream.of("x", "y")` | `[x, y]` |
| Vazio | `Stream.empty()` | 0 elementos |
| Zero ou um | `Stream.ofNullable(valor)` | 0 elementos se `null`, 1 senão |
| Faixa de inteiros | `IntStream.range(0, 5)` / `rangeClosed(1, 5)` | `[0..4]` / `[1..5]` |
| Caracteres | `"abc".chars()` | códigos `97, 98, 99` |
| Linhas de texto | `"um\ndois\r\ntres".lines()` | `[um, dois, tres]` |
| Concatenar | `Stream.concat(Stream.of(1,2), Stream.of(3))` | `[1, 2, 3]` |
| Construtor | `Stream.<String>builder().add("a").add("b").build()` | `[a, b]` |
| Mapa | `mapa.entrySet().stream()` | pares chave-valor |
| Regex | `Pattern.compile(",").splitAsStream("a,b,c")` | `[a, b, c]` |
| `Optional` | `Optional.of(5).stream()` | `[5]` |

### Streams infinitos

```java
Stream.iterate(1, x -> x * 2).limit(6).toList();            // [1, 2, 4, 8, 16, 32]
Stream.iterate(1, x -> x < 100, x -> x * 3).toList();       // [1, 3, 9, 27, 81]   (com condição de parada, Java 9+)

int[] contador = {0};
Stream.generate(() -> "ab" + contador[0]++).limit(3).toList();    // [ab0, ab1, ab2]
```

> [!WARNING]
> `iterate` e `generate` sem condição de parada produzem **infinitos** elementos. Sem um `limit(...)` (ou `takeWhile`, ou uma operação de curto-circuito), o programa **nunca termina**.

### Pegadinha: `Stream.of` com array de primitivos

```java
Stream.of(new int[]{1, 2, 3}).count();        // 1   (um stream com UM elemento: o array inteiro!)
Arrays.stream(new int[]{1, 2, 3}).count();    // 3   (IntStream com os 3 números)
```

---

## Operações intermediárias

Cada uma devolve um **novo stream** e pode ser encadeada.

### `filter`: manter só o que satisfaz

```java
produtos.stream().filter(p -> p.preco() > 1000).map(Produto::nome).toList();
// [Notebook, Tablet, TV]
```

### `map`: transformar cada elemento

```java
produtos.stream().map(Produto::nome).toList();                // os nomes
produtos.stream().mapToInt(Produto::estoque).sum();           // 53  (map para int)
```

| Variante | Resultado |
|---|---|
| `map(f)` | `Stream<R>` |
| `mapToInt(f)` / `mapToLong(f)` / `mapToDouble(f)` | `IntStream` / `LongStream` / `DoubleStream` |

### `flatMap`: "achatar" streams aninhados

Quando cada elemento vira **vários** (um stream, uma lista), `flatMap` junta tudo em **um único stream**:

```java
Stream.of(List.of(1, 2), List.of(3), List.<Integer>of()).flatMap(List::stream).toList();
// [1, 2, 3]

Stream.of("java stream", "lambda java")
        .flatMap(frase -> Arrays.stream(frase.split(" ")))
        .distinct()
        .toList();
// [java, stream, lambda]
```

A diferença para `map`:

```java
Stream.of("ab", "cd").map(s -> s.split("")).map(a -> a.length).toList();           // [2, 2]  (um array por elemento)
Stream.of("ab", "cd").flatMap(s -> Arrays.stream(s.split(""))).toList();           // [a, b, c, d]  (tudo achatado)
```

### `distinct`, `sorted`, `limit`, `skip`

```java
Stream.of(3, 1, 3, 2, 1).distinct().toList();                              // [3, 1, 2]   (usa equals/hashCode)
Stream.of(3, 1, 2).sorted().toList();                                      // [1, 2, 3]
Stream.of(3, 1, 2).sorted(Comparator.reverseOrder()).toList();             // [3, 2, 1]

produtos.stream().sorted(Comparator.comparingDouble(Produto::preco).reversed())
        .limit(3).map(Produto::nome).toList();                             // [Notebook, TV, Tablet]

IntStream.rangeClosed(1, 10).skip(3).limit(4).boxed().toList();            // [4, 5, 6, 7]   (paginação)
```

`skip(n).limit(m)` é a **paginação** em memória: pule `n`, pegue `m`.

### `takeWhile` e `dropWhile` (Java 9+)

Atuam sobre uma **sequência ordenada**, parando na primeira falha, ao contrário de `filter`:

```java
Stream.of(1, 2, 3, 10, 4, 5).takeWhile(x -> x < 5).toList();     // [1, 2, 3]       (para no 10)
Stream.of(1, 2, 3, 10, 4, 5).dropWhile(x -> x < 5).toList();     // [10, 4, 5]      (descarta até o 10)
Stream.of(1, 2, 3, 10, 4, 5).filter(x -> x < 5).toList();        // [1, 2, 3, 4]    (filter olha todos)
```

### `peek`: espiar (para depuração)

```java
Stream.of(1, 2, 3).peek(x -> System.out.println("viu " + x)).map(x -> x * 2).toList();
```

> [!WARNING]
> Use `peek` **só para depurar**. Ele existe para observar; colocar lógica de negócio nele é frágil, porque o JDK pode **pular** a execução dele (veja [execução preguiçosa](#execução-preguiçosa-e-curto-circuito)).

### `mapMulti` (Java 16+)

Alternativa a `flatMap` quando cada elemento gera **poucos** resultados (evita criar streams intermediários):

```java
Stream.of(1, 2, 3).<Integer>mapMulti((x, saida) -> {
    if (x != 2) {
        saida.accept(x);
        saida.accept(x * 10);
    }
}).toList();
// [1, 10, 3, 30]
```

### Resumo das intermediárias

| Operação | O que faz | Mantém a quantidade? |
|---|---|---|
| `filter(pred)` | Mantém os que satisfazem | Não (reduz) |
| `map(f)` | Transforma cada um | Sim |
| `flatMap(f)` | Transforma cada um em vários e achata | Não |
| `distinct()` | Remove duplicados | Não |
| `sorted()` / `sorted(cmp)` | Ordena | Sim |
| `limit(n)` / `skip(n)` | Pega os primeiros `n` / pula `n` | Não |
| `takeWhile` / `dropWhile` | Pega / descarta enquanto a condição valer | Não |
| `peek(c)` | Espia cada um | Sim |
| `boxed()` / `mapToObj(f)` | Primitivo para objeto | Sim |

---

## Operações terminais

Disparam o pipeline e produzem o resultado final.

### Coletar e converter

```java
produtos.stream().map(Produto::nome).toList();                    // lista IMUTÁVEL (Java 16+)
produtos.stream().map(Produto::nome).collect(Collectors.toList()); // lista mutável (ArrayList)
Stream.of("a", "b").toArray(String[]::new);                       // array: [a, b]
```

> [!NOTE]
> `Stream.toList()` devolve uma lista **imutável**: `add` lança `UnsupportedOperationException`. `Collectors.toList()` devolve uma lista **mutável**. Se precisa alterar o resultado depois, use `collect(toList())` ou `new ArrayList<>(...toList())`.

### `forEach` e `forEachOrdered`

```java
produtos.stream().map(Produto::nome).forEach(System.out::println);
```

`forEach` não garante ordem em streams **paralelos**; `forEachOrdered` garante.

### `reduce`: combinar tudo em um valor

```java
Stream.of(1, 2, 3, 4).reduce(0, Integer::sum);                 // 10   (identidade 0 + acumulador)
Stream.of(1, 2, 3, 4).reduce(Integer::max);                    // Optional[4]   (sem identidade: Optional)
Stream.<Integer>empty().reduce(Integer::sum);                  // Optional.empty

// versão com 3 argumentos: tipo do resultado diferente do tipo dos elementos
Stream.of("a", "bb", "ccc").reduce(0, (acc, s) -> acc + s.length(), Integer::sum);   // 6
```

| Forma | Quando |
|---|---|
| `reduce(identidade, acumulador)` | Resultado do mesmo tipo dos elementos, e existe um valor "neutro" (0 para soma, 1 para produto) |
| `reduce(acumulador)` | Sem valor neutro; devolve `Optional` (vazio se o stream for vazio) |
| `reduce(identidade, acumulador, combinador)` | Resultado de **outro tipo** (e streams paralelos) |

### `count`, `min`, `max`

```java
produtos.stream().filter(p -> p.estoque() == 0).count();                                             // 1
produtos.stream().min(Comparator.comparingDouble(Produto::preco)).map(Produto::nome).get();          // Mouse
produtos.stream().max(Comparator.comparingDouble(Produto::preco)).map(Produto::nome).get();          // Notebook
```

### `anyMatch`, `allMatch`, `noneMatch`

```java
produtos.stream().anyMatch(p -> p.estoque() == 0);      // true   (algum sem estoque)
produtos.stream().allMatch(p -> p.preco() > 50);        // true   (todos acima de 50)
produtos.stream().noneMatch(p -> p.preco() < 0);        // true   (nenhum negativo)
```

Em stream **vazio**: `anyMatch` dá `false`, e `allMatch` e `noneMatch` dão `true`.

> [!WARNING]
> `allMatch` em um stream vazio é `true` ("todos os zero elementos satisfazem"). Quem valida "só dígitos" com `texto.chars().allMatch(Character::isDigit)` aceita a String **vazia**. Confira também `!texto.isEmpty()`.

### `findFirst` e `findAny`

```java
produtos.stream().filter(p -> p.preco() > 10_000).findFirst().map(Produto::nome).orElse("nenhum");     // "nenhum"
```

Devolvem `Optional` (veja [Optional e streams](#optional-e-streams)). `findAny` é mais livre em streams paralelos.

### Resumo das terminais

| Operação | Devolve | Curto-circuito? |
|---|---|---|
| `toList()`, `collect(...)`, `toArray()` | Coleção ou array | Não |
| `forEach`, `forEachOrdered` | `void` | Não |
| `reduce(...)` | Valor ou `Optional` | Não |
| `count()` | `long` | Não |
| `min(cmp)`, `max(cmp)` | `Optional<T>` | Não |
| `sum()`, `average()` (primitivos) | número / `OptionalDouble` | Não |
| `anyMatch`, `allMatch`, `noneMatch` | `boolean` | **Sim** |
| `findFirst`, `findAny` | `Optional<T>` | **Sim** |

---

## Collectors

`collect(...)` recebe um **`Collector`**, que descreve **como acumular** os elementos. A classe `Collectors` traz dezenas prontos. (Os exemplos usam `import static java.util.stream.Collectors.*;`.)

### Coleções e mapas

```java
produtos.stream().map(Produto::categoria).collect(toSet());          // {Computadores, Perifericos, Telas}
Stream.of(3, 1, 2).collect(toCollection(TreeSet::new));              // [1, 2, 3]   (coleção à escolha)

// toMap(chave, valor)
produtos.stream().limit(3).collect(toMap(Produto::nome, Produto::preco, (a, b) -> a, LinkedHashMap::new));
// {Teclado=149.9, Mouse=79.5, Monitor=899.0}
```

**Chave duplicada em `toMap`** lança exceção; resolva com uma **função de combinação**:

```java
produtos.stream().collect(toMap(Produto::categoria, Produto::nome));
// IllegalStateException: Duplicate key Perifericos (attempted merging values Teclado and Mouse)

produtos.stream().collect(toMap(Produto::categoria, Produto::nome, (a, b) -> a + "+" + b));
// {Computadores=Notebook+Tablet, Perifericos=Teclado+Mouse+Webcam, Telas=Monitor+TV}
```

> [!WARNING]
> `toMap` também lança `NullPointerException` se algum **valor** for `null`.

### `joining`: juntar textos

```java
produtos.stream().map(Produto::nome).limit(3).collect(joining(", ", "[", "]"));     // [Teclado, Mouse, Monitor]
```

### `groupingBy`: agrupar

O coletor mais útil. Agrupa em um `Map<Chave, Grupo>`, e o **coletor "downstream"** (segundo argumento) define o que fazer com cada grupo.

```java
// só agrupar: Map<String, List<Produto>>
produtos.stream().collect(groupingBy(Produto::categoria));

// contar por grupo
produtos.stream().collect(groupingBy(Produto::categoria, counting()));
// {Computadores=2, Perifericos=3, Telas=2}

// somar por grupo
produtos.stream().collect(groupingBy(Produto::categoria, summingInt(Produto::estoque)));
// {Computadores=11, Perifericos=35, Telas=7}

// média por grupo
produtos.stream().collect(groupingBy(Produto::categoria, averagingDouble(Produto::preco)));
// Computadores=3150.00, Perifericos=142.80, Telas=1699.50

// transformar os elementos de cada grupo
produtos.stream().collect(groupingBy(Produto::categoria, mapping(Produto::nome, toList())));
// {Computadores=[Notebook, Tablet], Perifericos=[Teclado, Mouse, Webcam], Telas=[Monitor, TV]}

// o mais caro de cada categoria (map ordenado + resultado extraído do Optional)
produtos.stream().collect(groupingBy(Produto::categoria, TreeMap::new,
        collectingAndThen(maxBy(Comparator.comparingDouble(Produto::preco)), o -> o.get().nome())));
// {Computadores=Notebook, Perifericos=Webcam, Telas=TV}

// agrupamento em dois níveis
produtos.stream().collect(groupingBy(Produto::categoria, TreeMap::new,
        groupingBy(p -> p.estoque() > 0 ? "em estoque" : "sem estoque", TreeMap::new, counting())));
// {Computadores={em estoque=2}, Perifericos={em estoque=2, sem estoque=1}, Telas={em estoque=2}}
```

A forma geral:

```text
groupingBy( função_de_chave , [fábrica_do_mapa] , [coletor_downstream] )
```

### `partitioningBy`: dividir em dois grupos

Como o `groupingBy`, mas com um `Predicate`: o mapa tem sempre as chaves `true` e `false`.

```java
produtos.stream().collect(partitioningBy(p -> p.estoque() > 0, mapping(Produto::nome, toList())));
// {false=[Webcam], true=[Teclado, Mouse, Monitor, Notebook, Tablet, TV]}

produtos.stream().collect(partitioningBy(p -> p.preco() >= 1000, counting()));
// {false=4, true=3}
```

### Estatísticas e combinações

```java
DoubleSummaryStatistics st = produtos.stream().collect(summarizingDouble(Produto::preco));
st.getMin();       // 79.50
st.getMax();       // 4500.00
st.getAverage();   // 1446.77
st.getSum();       // 10127.40
st.getCount();     // 7

// teeing (Java 12+): dois coletores ao mesmo tempo, combinados no final
produtos.stream().collect(teeing(summingDouble(Produto::preco), counting(), (soma, n) -> soma / n));   // 1446.77

// collectingAndThen: pós-processar o resultado
Stream.of(1, 2).collect(collectingAndThen(toList(), Collections::unmodifiableList));

// filtering e reducing
Stream.of(1, 2, 3, 4).collect(filtering(x -> x % 2 == 0, toList()));       // [2, 4]
Stream.of(1, 2, 3).collect(reducing(0, x -> x * x, Integer::sum));         // 14
```

### Resumo dos Collectors

| Collector | Resultado |
|---|---|
| `toList()`, `toSet()`, `toCollection(...)` | Coleção |
| `toUnmodifiableList()` / `toUnmodifiableSet()` | Coleção imutável |
| `toMap(chave, valor[, merge[, fábrica]])` | `Map` |
| `joining(sep[, prefixo, sufixo])` | `String` |
| `counting()` | `Long` |
| `summingInt/Long/Double`, `averagingInt/Long/Double` | Soma / média |
| `minBy`, `maxBy` | `Optional<T>` |
| `summarizingInt/Long/Double` | Estatísticas completas |
| `groupingBy(...)` | `Map<K, ...>` (um grupo por chave) |
| `partitioningBy(...)` | `Map<Boolean, ...>` |
| `mapping`, `filtering`, `flatMapping`, `reducing` | Usados como **downstream** |
| `collectingAndThen(c, f)` | Aplica `f` ao resultado de `c` |
| `teeing(c1, c2, f)` | Combina dois coletores |

---

## Streams de primitivos

Para números, existem `IntStream`, `LongStream` e `DoubleStream`, que **evitam o boxing** (transformar `int` em `Integer`) e trazem operações numéricas prontas.

```java
IntStream.of(4, 8, 6).sum();            // 18
IntStream.of(4, 8, 6).average();        // OptionalDouble[6.0]
IntStream.of(4, 8, 6).min();            // OptionalInt[4]
IntStream.of(4, 8, 6).max();            // OptionalInt[8]

IntStream.empty().sum();                // 0
IntStream.empty().average();            // OptionalDouble.empty
IntStream.empty().average().orElse(0);  // 0.0
```

| Operação | Disponível em `Stream<T>`? | Disponível em `IntStream`? |
|---|---|---|
| `sum()`, `average()` | **Não** | **Sim** |
| `min()`, `max()` | Sim, **com** `Comparator` | Sim, **sem** argumento |
| `summaryStatistics()` | Não | Sim |
| `boxed()` | n/a | Converte em `Stream<Integer>` |

### Convertendo entre os tipos

```java
produtos.stream().mapToInt(Produto::estoque).sum();           // Stream<T> -> IntStream
IntStream.of(1, 2).mapToObj(i -> "n" + i).toList();            // IntStream -> Stream<String>   [n1, n2]
IntStream.of(1, 2).boxed().toList();                           // IntStream -> Stream<Integer>
IntStream.of(1, 2).asDoubleStream().sum();                     // IntStream -> DoubleStream     3.0
```

### `IntStream` no lugar de um laço com índice

```java
List<String> letras = List.of("a", "b", "c", "d", "e");

IntStream.range(0, letras.size())
        .filter(i -> i % 2 == 0)
        .mapToObj(letras::get)
        .toList();                                // [a, c, e]   (posições pares)

IntStream.rangeClosed(1, 10).filter(n -> n % 2 == 0).map(n -> n * n).sum();     // 220   (soma dos quadrados dos pares)
```

---

## Optional e streams

Operações que podem **não ter resultado** (`findFirst`, `min`, `max`, `reduce` sem identidade) devolvem **`Optional`**: um recipiente que pode ou não conter um valor.

```java
Optional<Produto> caro = produtos.stream().filter(p -> p.preco() > 10_000).findFirst();

caro.isPresent();                                   // false
caro.map(Produto::nome).orElse("nenhum");           // "nenhum"
caro.ifPresent(p -> System.out.println(p.nome()));  // não imprime nada

produtos.stream().filter(p -> p.preco() > 10_000).findFirst()
        .orElseThrow(() -> new NoSuchElementException("sem produto caro"));       // lança a exceção
```

| Método | Faz |
|---|---|
| `orElse(valor)` | O valor, ou o padrão (o padrão é **sempre calculado**) |
| `orElseGet(() -> ...)` | O valor, ou o resultado da lambda (**só calculada se vazio**) |
| `orElseThrow(() -> ex)` | O valor, ou lança a exceção |
| `map(f)` / `flatMap(f)` | Transforma o valor, se existir |
| `ifPresent(c)` / `ifPresentOrElse(c, r)` | Executa se houver valor |
| `isPresent()` / `isEmpty()` | Verifica |
| `get()` | Lança `NoSuchElementException` se vazio (evite) |

---

## Execução preguiçosa e curto-circuito

As operações intermediárias **não rodam sozinhas**, e, quando rodam, processam **um elemento de cada vez por todo o pipeline** (e não "uma etapa inteira, depois a próxima").

```java
List<String> log = new ArrayList<>();

List<Integer> r = Stream.of(1, 2, 3, 4, 5, 6)
        .peek(x -> log.add("origem " + x))
        .filter(x -> { log.add("filter " + x); return x % 2 == 0; })
        .peek(x -> log.add("passou " + x))
        .map(x -> { log.add("map " + x); return x * 10; })
        .limit(2)
        .toList();
// r = [20, 40]
```

O log mostra a ordem real:

```text
origem 1
filter 1
origem 2
filter 2
passou 2
map 2
origem 3
filter 3
origem 4
filter 4
passou 4
map 4
```

Observe duas coisas:

1. **Cada elemento passa por todas as etapas** antes do próximo (`1`, depois `2`...).
2. Depois que `limit(2)` recebeu os dois resultados (`20` e `40`), o stream **parou**: os elementos `5` e `6` **nunca foram processados**. É o **curto-circuito**.

### Sem operação terminal, nada executa

```java
Stream<Integer> s = Stream.of(1, 2, 3).peek(x -> log.add("peek " + x)).filter(x -> x > 1);
// log continua vazio: nenhum elemento foi processado
s.count();      // agora sim: [peek 1, peek 2, peek 3]
```

### `findFirst` para no primeiro

```java
Stream.of(5, 6, 7).peek(x -> System.out.print("viu " + x + " ")).filter(x -> x > 5).findFirst().get();
// imprime: viu 5 viu 6   (o 7 nem foi olhado); resultado: 6
```

### O `count()` pode pular o pipeline

Quando o tamanho do stream já é **conhecido** e nenhuma etapa o altera, `count()` **não executa** as etapas intermediárias:

```java
Stream.of(1, 2, 3).peek(x -> System.out.println("peek")).count();                    // 3, sem imprimir nada
Stream.of(1, 2, 3).peek(x -> System.out.println("peek")).filter(x -> x > 1).count(); // imprime 3 "peek" (o filter muda o tamanho)
```

Por isso **efeitos colaterais** (log, alteração de variáveis) dentro de `map` ou `peek` são **pouco confiáveis**.

---

## Um stream só pode ser usado uma vez

```java
Stream<Integer> usado = Stream.of(1, 2);
usado.count();
usado.count();
// IllegalStateException: stream has already been operated upon or closed
```

Para percorrer os dados de novo, **crie outro stream** a partir da fonte. Se precisar reaproveitar o "modelo" do pipeline, guarde um `Supplier<Stream<T>>`:

```java
Supplier<Stream<Produto>> fonte = () -> produtos.stream().filter(p -> p.estoque() > 0);

long quantos = fonte.get().count();
double media = fonte.get().mapToDouble(Produto::preco).average().orElse(0);
```

---

## Streams paralelos

`parallelStream()` (ou `.parallel()`) divide os dados em partes e as processa em **várias threads** do `ForkJoinPool` comum:

```java
IntStream.rangeClosed(1, 1_000_000).parallel().asLongStream().sum();     // 500000500000
```

Parece mágica, mas **nem sempre ajuda**, e pode causar **resultados errados**.

### Quando considerar

| Favorece | Desfavorece |
|---|---|
| **Muitos** elementos (dezenas de milhares ou mais) | Poucos elementos (o custo de dividir supera o ganho) |
| Operação por elemento **cara** (CPU) | Operação barata |
| Fonte fácil de dividir (`ArrayList`, arrays, `IntStream.range`) | Fonte difícil de dividir (`LinkedList`, `Stream.iterate`) |
| Operações **independentes** e sem estado | Operações que dependem de ordem ou de estado |
| Vários núcleos disponíveis | Uma máquina de 1 núcleo ou um servidor já ocupado |

### Regras para não errar

**1. A função de `reduce` precisa ser associativa.** Subtração não é: o resultado muda conforme o paralelismo.

```java
IntStream.rangeClosed(1, 10).boxed().reduce(0, (a, b) -> a - b);             // -55  (sequencial)
IntStream.rangeClosed(1, 10).boxed().parallel().reduce(0, (a, b) -> a - b);  // -5   (paralelo, com 4 threads no teste)
```

**2. Não altere estruturas compartilhadas** de dentro do stream:

```java
List<Integer> resultado = new ArrayList<>();
IntStream.range(0, 100_000).parallel().forEach(resultado::add);    // ERRADO: ArrayList não é thread-safe
// comportamento indefinido: pode perder elementos ou lançar ArrayIndexOutOfBoundsException

List<Integer> certo = IntStream.range(0, 100_000).parallel().boxed().collect(toList());   // CERTO: o collector cuida disso
```

**3. Use `forEachOrdered` se a ordem importa:**

```java
StringBuilder ordem = new StringBuilder();
IntStream.rangeClosed(1, 8).parallel().forEachOrdered(ordem::append);     // "12345678"
```

> [!NOTE]
> No ambiente de teste deste guia (1 núcleo), a `ArrayList` compartilhada **não falhou** nas quatro tentativas, e a soma paralela ficou correta. Isso **não significa que seja seguro**: o comportamento é indefinido, e o erro aparece em máquinas com vários núcleos.

### Em aplicações web

> [!WARNING]
> Evite `parallelStream()` em **servidores** (Spring, por exemplo). Todas as requisições compartilham o mesmo `ForkJoinPool` comum e **disputam as mesmas threads**. Uma operação bloqueante (banco, rede) em um stream paralelo pode travar o processamento de **outras** requisições. Para paralelismo controlado, use um `ExecutorService` próprio (veja [Threads em Java](threads.md)).

---

## Exemplos do dia a dia

### Frequência de palavras (as 3 mais comuns)

```java
String texto = "o gato viu o rato e o rato viu o gato e o gato fugiu";

Arrays.stream(texto.split("\\s+"))
        .collect(groupingBy(Function.identity(), counting()))
        .entrySet().stream()
        .sorted(Map.Entry.<String, Long>comparingByValue().reversed().thenComparing(Map.Entry.comparingByKey()))
        .limit(3)
        .map(e -> e.getKey() + "=" + e.getValue())
        .toList();
// [o=5, gato=3, e=2]
```

### Sequência de Fibonacci

```java
Stream.iterate(new long[]{0, 1}, f -> new long[]{f[1], f[0] + f[1]})
        .limit(10)
        .map(f -> f[0])
        .toList();
// [0, 1, 1, 2, 3, 5, 8, 13, 21, 34]
```

### Números primos até 30

```java
IntStream.rangeClosed(2, 30)
        .filter(n -> IntStream.rangeClosed(2, (int) Math.sqrt(n)).noneMatch(d -> n % d == 0))
        .boxed()
        .toList();
// [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

### Operações com texto

```java
"Programacao".toLowerCase().chars().filter(c -> "aeiou".indexOf(c) >= 0).count();       // 5  (vogais)

"arara".chars().boxed().toList().equals(
        new StringBuilder("arara").reverse().chars().boxed().toList());                  // true  (palíndromo)

Stream.of("java", "stream", "lambda").max(Comparator.comparingInt(String::length)).get();    // "stream"

Stream.of(List.of(3, 1), List.of(2, 5), List.of(4)).flatMap(Collection::stream).sorted().toList();   // [1, 2, 3, 4, 5]
```

### Pegar o estado de um objeto, em lote (DTO)

```java
record ProdutoResponse(String nome, String preco) { }

List<ProdutoResponse> dtos = produtos.stream()
        .map(p -> new ProdutoResponse(p.nome(), String.format(Locale.forLanguageTag("pt-BR"), "R$ %,.2f", p.preco())))
        .toList();
```

---

## Streams no Spring

### Entidade para DTO (o uso mais comum)

```java
@Service
public class ProdutoService {

    private final ProdutoRepository repository;

    public List<ProdutoResponse> listarEmEstoque() {
        return repository.findAll().stream()
                .filter(p -> p.getEstoque() > 0)
                .map(ProdutoResponse::from)
                .toList();
    }
}
```

> [!WARNING]
> **Filtre no banco, não em memória.** `repository.findAll().stream().filter(...)` carrega **todas as linhas da tabela** para a JVM antes de filtrar. Use um método de consulta (`findByEstoqueGreaterThan(0)`) ou `@Query`, e use o stream só para **transformar** o resultado (`map` para DTO).

### Agregações

```java
// Total e contagem por categoria, a partir de uma lista já carregada
Map<String, Double> totalPorCategoria = pedidos.stream()
        .collect(groupingBy(Pedido::getCategoria, summingDouble(Pedido::getTotal)));
```

Para volumes grandes, **agregue no banco** (`GROUP BY` com JPQL ou projeções). O `groupingBy` em memória serve para conjuntos pequenos ou já filtrados.

### Spring Data devolvendo `Stream`

```java
public interface PedidoRepository extends JpaRepository<Pedido, Long> {
    Stream<Pedido> findByStatus(String status);          // leitura "em fluxo", sem carregar tudo de uma vez
}

@Transactional(readOnly = true)
public double totalDosPendentes() {
    try (Stream<Pedido> pedidos = repository.findByStatus("PENDENTE")) {      // try-with-resources: fecha a conexão
        return pedidos.mapToDouble(Pedido::getTotal).sum();
    }
}
```

| Regra | Motivo |
|---|---|
| Fechar o stream (`try-with-resources`) | Ele mantém um **cursor aberto** no banco |
| Estar dentro de uma **transação** (`@Transactional`) | Sem ela, o stream não consegue ler as linhas |
| Não devolver o stream do método de serviço | A transação termina e o stream deixa de funcionar |

### Paginação

Para telas e APIs, use `Pageable` e `Page<T>` do Spring Data (a paginação é feita **no banco**). O `skip/limit` do stream só serve para listas pequenas já em memória.

---

## Exemplo completo explicado

Um **relatório de vendas**: faturamento total, por categoria, por mês, ranking de produtos, melhor cliente e vendas altas.

```java
import java.time.*;
import java.util.*;
import java.util.function.*;
import java.util.stream.*;
import static java.util.stream.Collectors.*;

public class RelatorioDeVendas {

    record Venda(int id, String cliente, String produto, String categoria,
                 int quantidade, double precoUnitario, LocalDate data) {
        double total() { return quantidade * precoUnitario; }
    }

    static String brl(double v) {
        return String.format(Locale.forLanguageTag("pt-BR"), "R$ %,.2f", v).replace('\u00a0', ' ');
    }

    public static void main(String[] args) {
        List<Venda> vendas = List.of(
            new Venda(1, "Ana", "Notebook", "Computadores", 1, 4500.00, LocalDate.of(2026, 10, 5)),
            new Venda(2, "Bia", "Mouse", "Perifericos", 3, 79.50, LocalDate.of(2026, 10, 12)),
            new Venda(3, "Ana", "Teclado", "Perifericos", 2, 149.90, LocalDate.of(2026, 10, 20)),
            new Venda(4, "Caio", "Monitor", "Telas", 2, 899.00, LocalDate.of(2026, 11, 3)),
            new Venda(5, "Bia", "Tablet", "Computadores", 1, 1800.00, LocalDate.of(2026, 11, 9)),
            new Venda(6, "Ana", "Mouse", "Perifericos", 4, 79.50, LocalDate.of(2026, 11, 15)),
            new Venda(7, "Dani", "TV", "Telas", 1, 2500.00, LocalDate.of(2026, 11, 28)),
            new Venda(8, "Caio", "Teclado", "Perifericos", 1, 149.90, LocalDate.of(2026, 12, 2)),
            new Venda(9, "Dani", "Notebook", "Computadores", 2, 4500.00, LocalDate.of(2026, 12, 7)),
            new Venda(10, "Bia", "Monitor", "Telas", 1, 899.00, LocalDate.of(2026, 12, 14)),
            new Venda(11, "Ana", "Tablet", "Computadores", 1, 1800.00, LocalDate.of(2026, 12, 15)),
            new Venda(12, "Caio", "Mouse", "Perifericos", 2, 79.50, LocalDate.of(2026, 12, 18)));

        double faturamento = vendas.stream().mapToDouble(Venda::total).sum();
        System.out.println("Faturamento total: " + brl(faturamento));
        System.out.println("Ticket medio: " + brl(vendas.stream().mapToDouble(Venda::total).average().orElse(0)));
        System.out.println("Unidades vendidas: " + vendas.stream().mapToInt(Venda::quantidade).sum());

        System.out.println("\nFaturamento por categoria (maior primeiro):");
        vendas.stream().collect(groupingBy(Venda::categoria, summingDouble(Venda::total))).entrySet().stream()
            .sorted(Map.Entry.<String, Double>comparingByValue().reversed())
            .forEach(e -> System.out.printf("  %-14s %s%n", e.getKey(), brl(e.getValue())));

        System.out.println("\nTop 3 produtos por receita:");
        vendas.stream().collect(groupingBy(Venda::produto, summingDouble(Venda::total))).entrySet().stream()
            .sorted(Map.Entry.<String, Double>comparingByValue().reversed()).limit(3)
            .forEach(e -> System.out.printf("  %-10s %s%n", e.getKey(), brl(e.getValue())));

        System.out.println("\nFaturamento por mes:");
        vendas.stream().collect(groupingBy(v -> YearMonth.from(v.data()), TreeMap::new, summingDouble(Venda::total)))
            .forEach((mes, total) -> System.out.printf("  %s  %s%n", mes, brl(total)));

        Map.Entry<String, Double> melhorCliente = vendas.stream()
            .collect(groupingBy(Venda::cliente, summingDouble(Venda::total)))
            .entrySet().stream().max(Map.Entry.comparingByValue()).orElseThrow();
        System.out.println("\nMelhor cliente: " + melhorCliente.getKey() + " (" + brl(melhorCliente.getValue()) + ")");

        Map<Boolean, Long> altas = vendas.stream().collect(partitioningBy(v -> v.total() >= 1000, counting()));
        System.out.println("Vendas >= R$ 1.000: " + altas.get(true) + " | menores: " + altas.get(false));
    }
}
```

Saída:

```text
Faturamento total: R$ 23.462,20
Ticket medio: R$ 1.955,18
Unidades vendidas: 21

Faturamento por categoria (maior primeiro):
  Computadores   R$ 17.100,00
  Telas          R$ 5.197,00
  Perifericos    R$ 1.165,20

Top 3 produtos por receita:
  Notebook   R$ 13.500,00
  Tablet     R$ 3.600,00
  Monitor    R$ 2.697,00

Faturamento por mes:
  2026-10  R$ 5.038,30
  2026-11  R$ 6.416,00
  2026-12  R$ 12.007,90

Melhor cliente: Dani (R$ 11.500,00)
Vendas >= R$ 1.000: 6 | menores: 6
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `double total() { ... }` no `record` | O total de cada venda vira um método, e os streams usam `Venda::total` |
| `mapToDouble(Venda::total).sum()` | Stream de `double`: soma sem *boxing* |
| `.average().orElse(0)` | `average()` devolve `OptionalDouble` (vazio se não houver vendas) |
| `groupingBy(Venda::categoria, summingDouble(Venda::total))` | **Agrupa** as vendas por categoria e **soma** o total de cada grupo |
| `.entrySet().stream().sorted(...comparingByValue().reversed())` | Um `Map` não tem ordem: transforma as entradas em stream e ordena pelo valor, do maior para o menor |
| `Map.Entry.<String, Double>comparingByValue()` | Os tipos entre `<>` ajudam o compilador a inferir o `Comparator` antes de chamar `.reversed()` |
| `.limit(3)` | Fica só com o ranking do pódio |
| `groupingBy(v -> YearMonth.from(v.data()), TreeMap::new, ...)` | Chave calculada por lambda (ano e mês) e **mapa ordenado** (`TreeMap`), para os meses saírem em ordem |
| `.max(Map.Entry.comparingByValue()).orElseThrow()` | A entrada com o maior valor: o melhor cliente |
| `partitioningBy(v -> v.total() >= 1000, counting())` | Divide em duas contagens, `true` e `false` |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| Nada acontece | Faltou a **operação terminal** | Terminar com `toList()`, `collect`, `count`, `forEach`... |
| `IllegalStateException: stream has already been operated upon or closed` | Reutilizou um stream | Criar outro stream, ou guardar um `Supplier<Stream<T>>` |
| `UnsupportedOperationException` ao adicionar no resultado | `Stream.toList()` é **imutável** | `collect(toList())` ou `new ArrayList<>(...)` |
| `IllegalStateException: Duplicate key ...` | `toMap` com chaves repetidas | Função de combinação: `toMap(k, v, (a, b) -> a)` |
| `NullPointerException` em `toMap` | Valor `null` | Filtrar os nulos ou usar `groupingBy` |
| `NullPointerException` em `findFirst` | O primeiro elemento é `null` | Filtrar `Objects::nonNull` antes |
| `ConcurrentModificationException` | Alterou a **fonte** (`list.add`) dentro do stream | Montar o resultado em outra coleção (com `collect`) |
| `ClassCastException` em `sorted()` | Elementos que não são `Comparable` | Passar um `Comparator` |
| Programa nunca termina | `iterate` ou `generate` sem `limit` | `limit`, `takeWhile` ou `iterate` com condição |
| `Stream.of(int[])` com 1 elemento | O array virou **um** elemento | `Arrays.stream(array)` ou `IntStream.of(...)` |
| `sum()` ou `average()` não existem | Esses métodos só existem nos streams de **primitivos** | `mapToInt(...)`, `mapToDouble(...)` |
| `distinct()` não remove "iguais" | A classe não implementa `equals` e `hashCode` | Implementar (ou usar `record`) |
| `peek` ou `map` com efeito colateral "não roda" | `count()` pode pular o pipeline; curto-circuito | Não colocar lógica de negócio em `peek`/`map` |
| `allMatch` verdadeiro com lista vazia | Lógica matemática de "todos os zero" | Checar `isEmpty()` |
| Resultado errado em `.parallel()` | Função não associativa ou lista compartilhada | Funções associativas; `collect` em vez de `add` |
| Aplicação lenta com `parallelStream` | Pouco dado, ou `ForkJoinPool` comum disputado | Remover o `.parallel()`; usar `ExecutorService` próprio |
| Stream longo e ilegível | Muitas etapas aninhadas | Extrair métodos e nomear etapas intermediárias |
| Filtrar `findAll()` em memória | Carrega a tabela inteira | Filtrar na consulta (`findBy...`, `@Query`) |
| Stream do Spring Data não fecha a conexão | Esqueceu o `try-with-resources` | Sempre fechar, dentro de `@Transactional` |
| `groupingBy` com ordem estranha | O mapa padrão é `HashMap` | `TreeMap::new` ou `LinkedHashMap::new` |

---

## Boas práticas

- [x] Usar streams para **filtrar, transformar, agrupar e agregar**; manter o `for` para lógica com `break`, `continue` e vários estados
- [x] Terminar o pipeline com uma operação terminal e **guardar** o resultado
- [x] Preferir `Stream.toList()` (imutável) quando não precisa alterar o resultado
- [x] Preferir **referências a métodos** (`Produto::nome`) quando fizer sentido
- [x] Usar streams de primitivos (`mapToInt`, `mapToDouble`) para somas e médias
- [x] Evitar **efeitos colaterais** nas operações (não alterar variáveis externas dentro de `map`/`filter`)
- [x] Nunca alterar a coleção de origem enquanto o stream a percorre
- [x] Usar `collect` (e não `forEach` com `add`) para montar resultados
- [x] Dar uma função de combinação ao `toMap`
- [x] Quebrar pipelines longos em **uma operação por linha** e extrair métodos com nomes claros
- [x] Colocar os filtros que **mais descartam** primeiro, e o `sorted()` depois do `filter`
- [x] Usar `orElseGet` e `orElseThrow` em vez de `get()` com `Optional`
- [x] Filtrar e agregar **no banco** ao usar JPA; usar streams para transformar
- [x] Fechar (`try-with-resources`) streams que vêm de fontes de E/S (arquivos, Spring Data)
- [x] Não usar `parallelStream` por padrão; **medir** antes e evitar em aplicações web

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
List<String> nomes = new ArrayList<>();
produtos.stream().forEach(p -> nomes.add(p.nome()));        // forEach com efeito colateral: use map + toList

produtos.stream().filter(p -> p.preco() > 100);             // sem operação terminal: nada executa

Stream<Produto> s = produtos.stream();
long a = s.count();
long b = s.filter(p -> p.estoque() > 0).count();            // IllegalStateException: stream reutilizado

produtos.stream().forEach(p -> produtos.add(p));            // ConcurrentModificationException

int[] total = {0};
produtos.stream().forEach(p -> total[0] += p.estoque());    // estado mutável: use mapToInt(...).sum()

produtos.parallelStream().forEach(p -> repository.save(p)); // E/S bloqueante no ForkJoinPool comum

repository.findAll().stream().filter(p -> p.getEstoque() > 0).toList();   // carrega a tabela toda para filtrar
```

</details>

## Referências

- [Dev.java: Streams](https://dev.java/learn/api/streams/)
- [Javadoc: pacote `java.util.stream`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html)
- [Javadoc: `Stream`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Stream.html)
- [Javadoc: `Collectors`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/Collectors.html)
- [Javadoc: `Optional`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html)
- [Tutorial Oracle: Aggregate Operations](https://docs.oracle.com/javase/tutorial/collections/streams/)
- [Spring Data JPA: consultas que devolvem `Stream`](https://docs.spring.io/spring-data/jpa/reference/repositories/query-methods-details.html)
- [Guia deste repositório: Expressões Lambda em Java](lambdas.md)
- [Guia deste repositório: Generics em Java](generics.md)
- [Guia deste repositório: Threads em Java](threads.md)
