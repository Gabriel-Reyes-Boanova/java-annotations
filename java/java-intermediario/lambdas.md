# Expressões Lambda em Java

![Java](https://img.shields.io/badge/Java-8%2B-orange?logo=openjdk&logoColor=white)
![Pacote](https://img.shields.io/badge/java.util.function-Function%20%7C%20Predicate%20%7C%20Supplier-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica **o que é uma lambda**, como escrevê-la, onde usá-la e quais são as interfaces funcionais prontas do Java, com muitos exemplos. É a base para os guias [Streams em Java](streams.md) e [Generics em Java](generics.md).

## Sumário

- [O que é uma expressão lambda](#o-que-é-uma-expressão-lambda)
- [Do código antigo para a lambda](#do-código-antigo-para-a-lambda)
- [Sintaxe](#sintaxe)
- [Interfaces funcionais](#interfaces-funcionais)
- [Interfaces funcionais prontas](#interfaces-funcionais-prontas)
- [Criando suas interfaces funcionais](#criando-suas-interfaces-funcionais)
- [Referências a métodos](#referências-a-métodos)
- [Captura de variáveis e o this](#captura-de-variáveis-e-o-this)
- [Composição de funções](#composição-de-funções)
- [Funções que devolvem funções](#funções-que-devolvem-funções)
- [Lambdas e exceções](#lambdas-e-exceções)
- [Onde as lambdas aparecem](#onde-as-lambdas-aparecem)
- [Lambdas no Spring](#lambdas-no-spring)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Erros de compilação comuns](#erros-de-compilação-comuns)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é uma expressão lambda

Uma **expressão lambda** é uma forma curta de escrever **um trecho de código que pode ser passado como valor**: guardado em uma variável, enviado a um método, devolvido por outro. Em vez de dizer "execute esta ação", você entrega **a própria ação**.

```java
Runnable tarefa = () -> System.out.println("Olá");          // uma ação guardada em uma variável
Function<Integer, Integer> dobro = x -> x * 2;              // uma função guardada em uma variável

tarefa.run();                                               // Olá
dobro.apply(5);                                             // 10
```

Pense em uma lambda como um **método sem nome**, escrito no próprio local de uso:

```text
(parâmetros) -> corpo
```

### O que ela traz

| Benefício | Explicação |
|---|---|
| **Menos código** | Some o "ritual" de criar uma classe só para uma linha de lógica |
| **Comportamento como parâmetro** | `lista.removeIf(n -> n > 8)`: você passa **a regra**, não uma estrutura de controle |
| **Base da programação funcional em Java** | Streams, `Optional`, `CompletableFuture` e o DSL do Spring Security dependem de lambdas |
| **Leitura mais direta** | A intenção fica no ponto onde é usada |

As lambdas chegaram no **Java 8** (2014) e hoje estão em praticamente todo código Java moderno.

---

## Do código antigo para a lambda

Antes do Java 8, passar um comportamento exigia uma **classe anônima**:

```java
// Java 7: classe anônima
Comparator<String> porTamanho = new Comparator<String>() {
    @Override
    public int compare(String a, String b) {
        return Integer.compare(a.length(), b.length());
    }
};

// Java 8+: lambda
Comparator<String> porTamanho = (a, b) -> Integer.compare(a.length(), b.length());

// Java 8+: referência a método (ainda mais curto)
Comparator<String> porTamanho = Comparator.comparingInt(String::length);
```

Os três fazem **exatamente a mesma coisa**. A lambda elimina a parte repetitiva: o nome da interface, o nome do método e os tipos, que o compilador **já sabe**.

### Como o compilador sabe o que a lambda é

Uma lambda **não tem tipo próprio**: ela assume o tipo da **interface funcional esperada** no local onde aparece (o *tipo alvo*).

```java
Runnable r = () -> System.out.println("oi");          // aqui é um Runnable
Callable<String> c = () -> "oi";                      // a mesma forma de escrita seria um Callable
Supplier<String> s = () -> "oi";                      // ou um Supplier
```

Por isso, uma lambda sem contexto não compila:

```java
Object o = () -> {};         // erro: "incompatible types: java.lang.Object is not a functional interface"
var x = () -> 1;             // erro: "cannot infer type for local variable x"
Object ok = (Runnable) () -> {};     // com um cast, o tipo alvo fica definido: compila
```

---

## Sintaxe

```text
(tipo1 param1, tipo2 param2) -> { instruções; return valor; }
```

| Elemento | Regra |
|---|---|
| **Parâmetros** | Entre parênteses, separados por vírgula. Os tipos costumam ser omitidos (o compilador infere) |
| **Seta** `->` | Separa os parâmetros do corpo |
| **Corpo** | Uma **expressão** (o valor é devolvido automaticamente) ou um **bloco** `{ ... }` (use `return`, se houver valor) |

### Todas as variações

```java
// 1) Sem parâmetros: parênteses vazios
Runnable r = () -> System.out.println("sem parâmetros");

// 2) Um parâmetro: parênteses opcionais
Function<Integer, Integer> dobro = x -> x * 2;
Function<Integer, Integer> dobro2 = (x) -> x * 2;           // equivalente

// 3) Dois ou mais parâmetros: parênteses obrigatórios
BiFunction<Integer, Integer, Integer> soma = (a, b) -> a + b;

// 4) Tipos explícitos (raramente necessário)
BiFunction<Integer, Integer, Integer> mult = (Integer a, Integer b) -> a * b;

// 5) Com var (Java 11+): útil para anotar parâmetros
BiFunction<Integer, Integer, Integer> sub = (var a, var b) -> a - b;

// 6) Corpo em bloco: várias instruções e return explícito
BiFunction<Integer, Integer, Integer> quadradoDaSoma = (a, b) -> {
    int s = a + b;
    return s * s;
};

// 7) Corpo de expressão que não devolve nada (void)
Consumer<String> imprimir = s -> System.out.println("consumiu " + s);
```

Resultados: `dobro.apply(5)` dá `10`; `soma.apply(2, 3)` dá `5`; `mult.apply(4, 5)` dá `20`; `sub.apply(9, 4)` dá `5`; `quadradoDaSoma.apply(1, 2)` dá `9`.

| Forma | Quando usar |
|---|---|
| `x -> x * 2` | Uma expressão simples (o caso mais comum) |
| `(a, b) -> a + b` | Dois ou mais parâmetros |
| `() -> valor` | Sem parâmetros |
| `x -> { ...; return y; }` | Mais de uma instrução |
| `(var x, var y) -> ...` | Quando precisa de anotação no parâmetro (`@NonNull var x`) |

> [!TIP]
> Mantenha as lambdas **curtas** (uma a três linhas). Se o corpo cresce, extraia para um método e use uma [referência a método](#referências-a-métodos).

---

## Interfaces funcionais

Uma lambda só pode ser usada onde o Java espera uma **interface funcional**: uma interface com **exatamente um método abstrato** (o *SAM*, *single abstract method*). A lambda é a **implementação** desse método.

```java
@FunctionalInterface
interface Calculadora {
    int calcular(int a, int b);            // o único método abstrato
}

Calculadora multiplicar = (a, b) -> a * b;
multiplicar.calcular(6, 7);                // 42
```

| Regra | Detalhe |
|---|---|
| **Um** método abstrato | É o que a lambda implementa |
| Pode ter métodos `default` e `static` | Não contam como abstratos |
| Pode repetir métodos de `Object` (`equals`, `toString`) | Também não contam |
| `@FunctionalInterface` é **opcional** | Mas o compilador passa a **conferir**, e protege contra alguém adicionar um segundo método |

```java
@FunctionalInterface
interface Dois { void a(); void b(); }
// erro: "Unexpected @FunctionalInterface annotation" (a interface tem dois métodos abstratos)
```

Interfaces funcionais que você já conhecia, sem saber:

| Interface | Método | Onde aparece |
|---|---|---|
| `Runnable` | `void run()` | Threads, executores |
| `Callable<V>` | `V call()` | Executores (tarefa com resultado) |
| `Comparator<T>` | `int compare(T, T)` | Ordenação |
| `Iterable<T>` | `Iterator<T> iterator()` | Laço `for-each` |
| `AutoCloseable` | `void close()` | `try-with-resources` |

---

## Interfaces funcionais prontas

O pacote `java.util.function` traz as interfaces mais comuns, para você quase nunca precisar criar uma. Todas aparecem em Streams, Collections e `Optional`.

### As seis principais

| Interface | Método | Recebe | Devolve | Exemplo |
|---|---|---|---|---|
| `Function<T, R>` | `apply(t)` | `T` | `R` | `String::length` |
| `Predicate<T>` | `test(t)` | `T` | `boolean` | `s -> s.isEmpty()` |
| `Consumer<T>` | `accept(t)` | `T` | nada | `s -> System.out.println(s)` |
| `Supplier<T>` | `get()` | nada | `T` | `() -> new ArrayList<>()` |
| `UnaryOperator<T>` | `apply(t)` | `T` | `T` | `String::toUpperCase` |
| `BinaryOperator<T>` | `apply(a, b)` | `T`, `T` | `T` | `Integer::sum` |

```java
Function<String, Integer> tam = String::length;                tam.apply("java");              // 4
Predicate<String> vazio = String::isEmpty;                     vazio.test("");                 // true
Consumer<String> imprimir = s -> System.out.println(s);        imprimir.accept("olá");
Supplier<List<String>> novaLista = ArrayList::new;             novaLista.get();                // []
UnaryOperator<String> maiusc = String::toUpperCase;            maiusc.apply("java");           // "JAVA"
BinaryOperator<Integer> maior = BinaryOperator.maxBy(Comparator.naturalOrder());
maior.apply(3, 9);                                                                              // 9
```

### Com dois argumentos

| Interface | Método | Exemplo |
|---|---|---|
| `BiFunction<T, U, R>` | `apply(t, u)` | `String::repeat` com `("ab", 3)` dá `"ababab"` |
| `BiPredicate<T, U>` | `test(t, u)` | `(s, n) -> s.length() == n` |
| `BiConsumer<T, U>` | `accept(t, u)` | `(chave, valor) -> ...` (usado em `Map.forEach`) |

### Versões para tipos primitivos (evitam o boxing)

| Família | Exemplos |
|---|---|
| `Int...`, `Long...`, `Double...` | `IntPredicate`, `IntFunction<R>`, `IntUnaryOperator`, `IntBinaryOperator`, `IntSupplier`, `IntConsumer` |
| `To...Function` | `ToIntFunction<T>`, `ToLongFunction<T>`, `ToDoubleFunction<T>`, `ToDoubleBiFunction<T, U>` |
| `BooleanSupplier` | `getAsBoolean()` |

```java
IntBinaryOperator soma = (a, b) -> a + b;           soma.applyAsInt(2, 3);              // 5
IntPredicate par = n -> n % 2 == 0;                 par.test(4);                        // true
ToIntFunction<String> tamanho = String::length;     tamanho.applyAsInt("lambda");       // 6
IntFunction<String> binario = Integer::toBinaryString;   binario.apply(10);             // "1010"
DoubleUnaryOperator metade = d -> d / 2;            metade.applyAsDouble(5);            // 2.5
ToDoubleBiFunction<Integer, Integer> media = (a, b) -> (a + b) / 2.0;   media.applyAsDouble(3, 4);   // 3.5
```

> [!NOTE]
> Os nomes dos métodos mudam (`applyAsInt`, `getAsBoolean`, `applyAsDouble`...), mas o raciocínio é o mesmo. Use as versões primitivas em código que processa **muitos** números: elas evitam transformar cada `int` em um objeto `Integer`.

### Como escolher

| Preciso de... | Use |
|---|---|
| Transformar um valor em outro | `Function<T, R>` |
| Responder sim ou não sobre um valor | `Predicate<T>` |
| Fazer algo com um valor, sem devolver nada | `Consumer<T>` |
| Produzir um valor, sem receber nada | `Supplier<T>` |
| Transformar um valor em outro **do mesmo tipo** | `UnaryOperator<T>` |
| Combinar dois valores do mesmo tipo em um | `BinaryOperator<T>` |

---

## Criando suas interfaces funcionais

Crie a sua quando as prontas não expressam bem a ideia (por exemplo, três parâmetros) ou quando um **nome do domínio** deixa o código mais claro.

```java
@FunctionalInterface
interface Validador<T> {
    boolean validar(T valor);                                   // o método abstrato

    default Validador<T> e(Validador<T> outro) {                // método default: combinar validadores
        return v -> validar(v) && outro.validar(v);
    }

    static <T> Validador<T> sempreOk() {                        // método estático de apoio
        return v -> true;
    }
}

Validador<String> naoVazio = s -> !s.isBlank();
Validador<String> ate10 = s -> s.length() <= 10;
Validador<String> nome = naoVazio.e(ate10);

nome.validar("java");                 // true
nome.validar("");                     // false
nome.validar("texto muito longo");    // false
Validador.<String>sempreOk().validar("qualquer");     // true
```

Três parâmetros, algo que as interfaces prontas não têm:

```java
@FunctionalInterface
interface Tri<A, B, C, R> {
    R aplicar(A a, B b, C c);
}

Tri<Integer, Integer, Integer, Integer> volume = (a, b, c) -> a * b * c;
volume.aplicar(2, 3, 4);              // 24
```

---

## Referências a métodos

Quando a lambda **só chama um método existente**, a **referência a método** (`::`) é uma forma ainda mais curta. É só uma abreviação: faz o mesmo.

```java
nomes.forEach(s -> System.out.println(s));       // lambda
nomes.forEach(System.out::println);              // referência a método
```

### Os quatro tipos

| Tipo | Sintaxe | Lambda equivalente | Exemplo |
|---|---|---|---|
| **Método estático** | `Classe::metodoEstatico` | `x -> Classe.metodoEstatico(x)` | `Integer::parseInt` |
| **Método de um objeto específico** (*bound*) | `objeto::metodo` | `x -> objeto.metodo(x)` | `System.out::println`, `prefixo::concat` |
| **Método de instância, de um tipo** (*unbound*) | `Classe::metodoDeInstancia` | `x -> x.metodo()` | `String::length`, `String::toUpperCase` |
| **Construtor** | `Classe::new` | `() -> new Classe()` | `ArrayList::new`, `Pessoa::new` |

```java
// 1) Estático
static int duplicar(int x) { return x * 2; }
Function<Integer, Integer> f1 = Exemplo::duplicar;                  f1.apply(4);                  // 8

// 2) Objeto específico (bound): o objeto já está "preso" na referência
String prefixo = "Olá, ";
Function<String, String> f2 = prefixo::concat;                      f2.apply("Ana");              // "Olá, Ana"

// 3) Tipo (unbound): o PRIMEIRO argumento vira o objeto que recebe a chamada
Function<String, Integer> f3 = String::length;                      f3.apply("abcd");             // 4
BiFunction<String, String, Boolean> f4 = String::equalsIgnoreCase;  f4.apply("A", "a");            // true
//   é como (a, b) -> a.equalsIgnoreCase(b)

// 4) Construtores
Function<String, StringBuilder> f5 = StringBuilder::new;            f5.apply("sb");               // "sb"
Supplier<ArrayList<String>> f6 = ArrayList::new;                    f6.get();                     // []
Function<Integer, int[]> f7 = int[]::new;                           f7.apply(3).length;           // 3
BiFunction<String, Integer, Pessoa> f8 = Pessoa::new;                                              // com um construtor Pessoa(String, int)
```

> [!NOTE]
> A referência `Integer::toString` **não compila** para `Function<Integer, String>`: existem dois métodos candidatos (o estático `toString(int)` e o de instância `toString()`), e o compilador acusa `invalid method reference`. Quando isso ocorrer, use uma lambda: `i -> i.toString()`.

| Use a referência | Use a lambda |
|---|---|
| A lambda só repassa os argumentos a um método | Há **lógica extra** (`x -> x * 2 + 1`) |
| O nome do método explica a intenção | A referência fica ambígua ou confusa |

---

## Captura de variáveis e o this

Uma lambda pode usar variáveis do método que a cerca. Isso se chama **captura** (a lambda é um *closure*).

```java
int base = 10;
Function<Integer, Integer> somaBase = x -> x + base;      // captura "base"
somaBase.apply(5);                                         // 15
```

### A regra: a variável precisa ser *effectively final*

A variável capturada **não pode mudar** depois de inicializada (mesmo sem a palavra `final`). A lambda guarda uma **cópia** do valor, então permitir mudanças criaria inconsistências, especialmente com threads.

```java
int c = 0;
Runnable r = () -> c++;                    // ERRO
// "local variables referenced from a lambda expression must be final or effectively final"

int c2 = 0;
c2 = 1;                                    // a variável foi alterada...
Runnable r2 = () -> System.out.println(c2);    // ...então este uso também é ERRO (mesma mensagem)
```

Se você **realmente** precisa de um estado mutável, guarde-o em um **objeto** (a referência continua a mesma):

```java
int[] contador = {0};                          // array como "caixa" mutável
Runnable inc = () -> contador[0]++;
inc.run(); inc.run();                          // contador[0] == 2

AtomicInteger at = new AtomicInteger();        // melhor: seguro entre threads
Runnable inc2 = at::incrementAndGet;
inc2.run(); inc2.run(); inc2.run();            // at.get() == 3
```

| O que a lambda pode usar | Observação |
|---|---|
| Variáveis locais e parâmetros do método | Só se *effectively final* |
| **Campos** da classe (`this.campo`, estáticos) | Podem ser **lidos e alterados** (cuidado com concorrência) |
| Parâmetros da própria lambda | Livre |

Outra regra: um parâmetro da lambda **não pode ter o nome de uma variável local** já existente (*shadowing*):

```java
int x = 1;
Function<Integer, Integer> f = x -> x;         // ERRO: "variable x is already defined in method m()"
```

### `this` dentro da lambda

Aqui a lambda **difere** de uma classe anônima. Dentro da lambda, `this` é **o objeto que a cerca**, e não "a própria lambda":

```java
class Exemplo {
    String nome = "campo";

    Runnable porLambda() {
        return () -> System.out.println(this.getClass().getSimpleName() + " / " + this.nome);
    }

    Runnable porAnonima() {
        return new Runnable() {
            String nome = "interno";
            public void run() {
                System.out.println("[" + this.getClass().getSimpleName() + "] / " + this.nome + " / " + Exemplo.this.nome);
            }
        };
    }
}

new Exemplo().porLambda().run();      // Exemplo / campo        (this = a instância de Exemplo)
new Exemplo().porAnonima().run();     // [] / interno / campo   (this = a classe anônima, sem nome)
```

Em um método `static`, `this` não existe, e usá-lo na lambda dá erro (`non-static variable this cannot be referenced from a static context`).

### Lambda x classe anônima

| | Lambda | Classe anônima |
|---|---|---|
| Sintaxe | Curta | Longa |
| `this` | O **objeto que cerca** a lambda | A **própria** instância anônima |
| Interface | Só **funcional** (um método abstrato) | Qualquer interface ou classe |
| Pode ter campos e vários métodos | **Não** | Sim |
| Gera um arquivo `.class` próprio | Não (usa `invokedynamic`) | Sim (`Classe$1.class`) |
| Mesmo nome de variável local | Proibido (*shadowing*) | Permitido |

---

## Composição de funções

As interfaces funcionais trazem métodos `default` e `static` para **combinar** funções pequenas em funções maiores.

### `Function`: `andThen`, `compose`, `identity`

```java
Function<Integer, Integer> maisUm = x -> x + 1;
Function<Integer, Integer> vezesDois = x -> x * 2;

maisUm.andThen(vezesDois).apply(5);      // 12   (primeiro maisUm, depois vezesDois: (5+1)*2)
maisUm.compose(vezesDois).apply(5);      // 11   (primeiro vezesDois, depois maisUm: 5*2+1)
Function.<Integer>identity().apply(7);   // 7    (devolve o próprio argumento)
```

### `Predicate`: `and`, `or`, `negate`, `not`, `isEqual`

```java
Predicate<Integer> positivo = n -> n > 0;
Predicate<Integer> par = n -> n % 2 == 0;

par.and(positivo).test(4);        // true
par.and(positivo).test(-4);       // false
par.or(positivo).test(3);         // true
par.negate().test(3);             // true

Stream.of("a", "", "b").filter(Predicate.not(String::isEmpty)).toList();    // [a, b]
Predicate.isEqual("x").test("x");                                           // true
```

### `Consumer`: `andThen`

```java
Consumer<String> c1 = s -> System.out.print("c1:" + s);
Consumer<String> c2 = s -> System.out.println(" c2:" + s);
c1.andThen(c2).accept("v");        // c1:v c2:v
```

### `Comparator`: ordenação em camadas

```java
record Pessoa(String nome, int idade, String cidade) { }

lista.sort(Comparator.comparing(Pessoa::nome).thenComparing(Pessoa::idade));
// por nome e, no empate, por idade:  [Ana20, Ana25, Bia30, Caio30]

lista.sort(Comparator.comparingInt(Pessoa::idade).reversed().thenComparing(Pessoa::nome));
// idade decrescente e, no empate, nome: [Bia30, Caio30, Ana25, Ana20]

List<String> comNulos = Arrays.asList("b", null, "a");
comNulos.sort(Comparator.nullsFirst(Comparator.naturalOrder()));       // [null, a, b]
```

| Método | O que faz |
|---|---|
| `Comparator.comparing(extrator)` | Ordena pelo valor extraído (`Pessoa::nome`) |
| `comparingInt`, `comparingDouble`, `comparingLong` | Versões para primitivos (mais eficientes) |
| `.thenComparing(...)` | Critério de desempate |
| `.reversed()` | Inverte a ordem |
| `nullsFirst(...)`, `nullsLast(...)` | Tratam `null` |
| `Comparator.naturalOrder()`, `reverseOrder()` | Ordem natural e inversa |

> [!WARNING]
> `.reversed()` inverte **tudo o que veio antes**. Em `comparing(A).thenComparing(B).reversed()`, os dois critérios ficam invertidos. Para inverter só o primeiro, use `comparing(A).reversed().thenComparing(B)`.

---

## Funções que devolvem funções

Como lambdas são valores, é possível **devolvê-las** de métodos ou de outras lambdas, o que permite criar funções **sob medida**.

```java
// Uma "fábrica" de multiplicadores
Function<Integer, Function<Integer, Integer>> multiplicadorPor = f -> x -> x * f;

Function<Integer, Integer> triplo = multiplicadorPor.apply(3);
triplo.apply(5);                                // 15

// Currying: transformar f(a, b) em f(a)(b)
Function<Integer, Function<Integer, Integer>> soma = a -> b -> a + b;
soma.apply(3).apply(4);                         // 7
```

### Recursão com lambda

Uma lambda não pode se chamar pelo nome (a variável ainda não existe dentro da própria declaração). A solução comum é guardá-la em um **campo**:

```java
static Function<Integer, Integer> fatorial;

fatorial = n -> n <= 1 ? 1 : n * fatorial.apply(n - 1);
fatorial.apply(5);                              // 120
```

### Tabela de operações (Strategy sem classes)

```java
Map<String, BinaryOperator<Double>> operacoes = new LinkedHashMap<>();
operacoes.put("+", (a, b) -> a + b);
operacoes.put("-", (a, b) -> a - b);
operacoes.put("*", (a, b) -> a * b);
operacoes.put("/", (a, b) -> a / b);

operacoes.get("*").apply(8.0, 2.0);             // 16.0
// 8+2=10.0, 8-2=6.0, 8*2=16.0, 8/2=4.0
```

Isso substitui um `switch` e uma hierarquia de classes (o padrão **Strategy**) por um mapa de lambdas.

---

## Lambdas e exceções

As interfaces funcionais do JDK **não declaram exceções verificadas** (*checked*). Dentro de uma lambda, um `throw` ou uma chamada que lance `IOException` ou `InterruptedException` **não compila** sem tratamento:

```java
Function<String, String> f = s -> { Thread.sleep(1); return s; };
// erro: "unreported exception java.lang.InterruptedException; must be caught or declared to be thrown"
```

### Solução 1: `try/catch` dentro da lambda

```java
Function<String, Integer> f = s -> {
    try {
        return Integer.parseInt(s);
    } catch (NumberFormatException e) {
        return -1;
    }
};
```

### Solução 2: uma interface própria que aceita exceção, com um adaptador

```java
@FunctionalInterface
interface ComExcecao<T, R> {
    R aplicar(T t) throws Exception;
}

static <T, R> Function<T, R> sem(ComExcecao<T, R> f) {
    return t -> {
        try {
            return f.aplicar(t);
        } catch (Exception e) {
            throw new RuntimeException(e);          // converte em exceção não verificada
        }
    };
}

Function<String, Integer> parse = sem(s -> Integer.parseInt(s.strip()));
parse.apply(" 42 ");                                // 42

sem((String s) -> { throw new IOException("falha de E/S"); }).apply("x");
// RuntimeException, causa: java.io.IOException: falha de E/S
```

> [!TIP]
> Em streams, deixe a lambda **curta**: uma chamada a um método que já trata a exceção (`.map(this::lerSeguro)`) é mais legível do que um bloco `try/catch` dentro de `map`.

---

## Onde as lambdas aparecem

### Coleções

```java
List<Integer> nums = new ArrayList<>(List.of(5, 2, 8, 1, 9));

nums.removeIf(n -> n > 8);                  // [5, 2, 8, 1]
nums.replaceAll(n -> n * 10);               // [50, 20, 80, 10]
nums.sort((a, b) -> b - a);                 // [80, 50, 20, 10]
nums.forEach(n -> System.out.print(n + " "));
```

### Mapas

```java
Map<String, List<String>> grupos = new TreeMap<>();
for (String n : List.of("ana", "alex", "bia")) {
    grupos.computeIfAbsent(n.substring(0, 1), k -> new ArrayList<>()).add(n);
}
// {a=[ana, alex], b=[bia]}

Map<String, Integer> cont = new TreeMap<>();
for (String w : "a b a c b a".split(" ")) {
    cont.merge(w, 1, Integer::sum);
}
// {a=3, b=2, c=1}

cont.forEach((k, v) -> System.out.print(k + "->" + v + " "));    // a->3 b->2 c->1
cont.replaceAll((k, v) -> v * 100);                              // {a=300, b=200, c=100}
cont.computeIfPresent("a", (k, v) -> v + 1);                     // a passa a 301
cont.compute("z", (k, v) -> v == null ? 1 : v + 1);              // z = 1
```

| Método de `Map` | Lambda recebida | Uso |
|---|---|---|
| `computeIfAbsent(k, f)` | `k -> novoValor` | Criar a entrada só se não existir (grupos) |
| `merge(k, v, f)` | `(velho, novo) -> combinado` | Contadores e acumuladores |
| `computeIfPresent(k, f)` | `(k, v) -> novo` | Atualizar só se existir |
| `compute(k, f)` | `(k, v) -> novo` | Criar ou atualizar |
| `replaceAll(f)` | `(k, v) -> novo` | Transformar todos os valores |
| `forEach(f)` | `(k, v) -> ...` | Percorrer |

### `Optional`

```java
Optional.of("x").map(String::toUpperCase).orElseGet(() -> "vazio");              // "X"
Optional.<String>empty().map(String::toUpperCase).orElseGet(() -> "vazio");      // "vazio"
```

`orElseGet(supplier)` só executa a lambda **se necessário**. `orElse(valor)`, ao contrário, **sempre calcula** o argumento:

```java
Optional.of("ja tem").orElseGet(() -> custo());     // custo() NÃO é chamado
Optional.of("ja tem").orElse(custo());              // custo() é chamado MESMO assim (desperdício)
```

### Threads e concorrência

```java
new Thread(() -> System.out.println("rodando em " + Thread.currentThread().getName()), "t-lambda").start();

executor.submit(() -> calcular());                  // Runnable ou Callable, conforme o corpo
CompletableFuture.supplyAsync(() -> buscar()).thenApply(r -> r.toUpperCase());
```

### Streams

O uso mais comum e mais poderoso das lambdas. Veja o guia [Streams em Java](streams.md).

```java
produtos.stream().filter(p -> p.preco() > 100).map(Produto::nome).toList();
```

---

## Lambdas no Spring

As lambdas estão por todo o Spring moderno:

```java
// Spring Security (DSL em lambdas, a forma atual)
@Bean
SecurityFilterChain filtros(HttpSecurity http) throws Exception {
    http.csrf(csrf -> csrf.disable())
        .authorizeHttpRequests(auth -> auth
                .requestMatchers("/publico/**").permitAll()
                .anyRequest().authenticated())
        .sessionManagement(sm -> sm.sessionCreationPolicy(SessionCreationPolicy.STATELESS));
    return http.build();
}

// JdbcTemplate: o RowMapper é uma interface funcional
List<Usuario> usuarios = jdbc.query("SELECT id, nome FROM usuarios",
        (rs, linha) -> new Usuario(rs.getLong("id"), rs.getString("nome")));

// Repositórios: exceção sob demanda
Pedido pedido = repository.findById(id)
        .orElseThrow(() -> new PedidoNaoEncontradoException(id));

// CommandLineRunner é uma interface funcional
@Bean
CommandLineRunner iniciar(UsuarioRepository repo) {
    return args -> repo.save(new Usuario("admin"));
}

// TransactionTemplate
transactionTemplate.execute(status -> {
    repo.save(entidade);
    return null;
});
```

| Onde | Interface funcional |
|---|---|
| `http.csrf(...)`, `authorizeHttpRequests(...)` | `Customizer<T>` |
| `JdbcTemplate.query(..., rowMapper)` | `RowMapper<T>` |
| `Optional.orElseThrow(...)` | `Supplier<? extends X>` |
| `CommandLineRunner`, `ApplicationRunner` | Um método `run(...)` |
| `TransactionTemplate.execute(...)` | `TransactionCallback<T>` |

---

## Exemplo completo explicado

Um **motor de regras de desconto**: cada regra é um par **condição + cálculo**, escritos como lambdas. Para adicionar uma regra nova, basta acrescentar outro item à lista, sem alterar o motor.

```java
import java.util.*;
import java.util.function.*;

public class MotorDeDescontos {

    record Pedido(String cliente, double valor, int itens, boolean primeiraCompra, String cupom) { }

    record Regra(String nome, Predicate<Pedido> condicao, ToDoubleFunction<Pedido> desconto) { }

    static final List<Regra> REGRAS = List.of(
            new Regra("Primeira compra: 10%", Pedido::primeiraCompra, p -> p.valor() * 0.10),
            new Regra("Acima de R$ 500: 5%", p -> p.valor() > 500, p -> p.valor() * 0.05),
            new Regra("10 itens ou mais: R$ 30", p -> p.itens() >= 10, p -> 30.0),
            new Regra("Cupom VERAO: 8%", p -> "VERAO".equalsIgnoreCase(p.cupom()), p -> p.valor() * 0.08));

    static double calcularDesconto(Pedido pedido) {
        double bruto = REGRAS.stream()
                .filter(r -> r.condicao().test(pedido))
                .mapToDouble(r -> r.desconto().applyAsDouble(pedido))
                .sum();
        return Math.min(bruto, pedido.valor() * 0.20);            // teto: 20% do pedido
    }

    static void relatorio(Pedido pedido) {
        System.out.println(pedido.cliente() + " | pedido de R$ " + String.format(Locale.US, "%.2f", pedido.valor()));
        REGRAS.stream().filter(r -> r.condicao().test(pedido))
                .forEach(r -> System.out.println("   aplicou: " + r.nome() + " = R$ "
                        + String.format(Locale.US, "%.2f", r.desconto().applyAsDouble(pedido))));
        double desconto = calcularDesconto(pedido);
        System.out.println("   desconto final: R$ " + String.format(Locale.US, "%.2f", desconto)
                + " -> total R$ " + String.format(Locale.US, "%.2f", pedido.valor() - desconto));
    }

    public static void main(String[] args) {
        List<Pedido> pedidos = List.of(
                new Pedido("Ana", 200.00, 3, true, null),
                new Pedido("Bia", 800.00, 12, false, "verao"),
                new Pedido("Caio", 120.00, 1, false, null),
                new Pedido("Dani", 1000.00, 15, true, "VERAO"));

        pedidos.forEach(MotorDeDescontos::relatorio);
    }
}
```

Saída:

```text
Ana | pedido de R$ 200.00
   aplicou: Primeira compra: 10% = R$ 20.00
   desconto final: R$ 20.00 -> total R$ 180.00
Bia | pedido de R$ 800.00
   aplicou: Acima de R$ 500: 5% = R$ 40.00
   aplicou: 10 itens ou mais: R$ 30 = R$ 30.00
   aplicou: Cupom VERAO: 8% = R$ 64.00
   desconto final: R$ 134.00 -> total R$ 666.00
Caio | pedido de R$ 120.00
   desconto final: R$ 0.00 -> total R$ 120.00
Dani | pedido de R$ 1000.00
   aplicou: Primeira compra: 10% = R$ 100.00
   aplicou: Acima de R$ 500: 5% = R$ 50.00
   aplicou: 10 itens ou mais: R$ 30 = R$ 30.00
   aplicou: Cupom VERAO: 8% = R$ 80.00
   desconto final: R$ 200.00 -> total R$ 800.00
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `record Regra(String nome, Predicate<Pedido> condicao, ToDoubleFunction<Pedido> desconto)` | Uma regra **carrega comportamento** como dados: uma condição e uma fórmula, ambas lambdas |
| `Pedido::primeiraCompra` | Referência a método usada como `Predicate<Pedido>` (o método já devolve `boolean`) |
| `p -> p.valor() * 0.10` | Lambda que calcula o desconto a partir do pedido |
| `p -> "VERAO".equalsIgnoreCase(p.cupom())` | Literal na frente: seguro mesmo se `cupom` for `null` (o pedido da Ana não tem cupom) |
| `.filter(r -> r.condicao().test(pedido))` | Mantém só as regras **aplicáveis** a este pedido |
| `.mapToDouble(r -> r.desconto().applyAsDouble(pedido)).sum()` | Calcula o desconto de cada regra e soma |
| `Math.min(bruto, pedido.valor() * 0.20)` | Aplica o teto de 20%: o pedido da Dani somaria R$ 260 e ficou em R$ 200 |
| `pedidos.forEach(MotorDeDescontos::relatorio)` | Referência a método estático como `Consumer<Pedido>` |
| Adicionar regra nova | É só incluir outro `new Regra(...)` na lista; o motor não muda |

---

## Erros de compilação comuns

Mensagens reais do compilador (em inglês, no JDK padrão):

| Código | Mensagem | Causa e solução |
|---|---|---|
| `Object o = () -> {};` | `java.lang.Object is not a functional interface` | Sem tipo alvo: use uma interface funcional ou um *cast* |
| `var x = () -> 1;` | `cannot infer type for local variable x` | `var` não infere o tipo de uma lambda: declare a interface |
| `int c = 0; Runnable r = () -> c++;` | `local variables referenced from a lambda expression must be final or effectively final` | Variável capturada alterada: use `AtomicInteger` ou um array |
| `int x = 1; Function<Integer,Integer> f = x -> x;` | `variable x is already defined in method m()` | Nome do parâmetro repete uma variável local: renomeie |
| `s -> { Thread.sleep(1); return s; }` em `Function` | `unreported exception java.lang.InterruptedException; must be caught or declared to be thrown` | Exceção verificada: `try/catch` ou uma interface própria |
| `Supplier<String> s = () -> 42;` | `incompatible types: bad return type in lambda expression` | O valor devolvido não bate com o tipo do `Supplier` |
| `Function<Integer,Integer> f = (a, b) -> a;` | `incompatible parameter types in lambda expression` | Número de parâmetros diferente do método da interface |
| `@FunctionalInterface interface Dois { void a(); void b(); }` | `Unexpected @FunctionalInterface annotation` | A interface tem mais de um método abstrato |
| `Function<Integer,String> f = Integer::toString;` | `invalid method reference` | Referência ambígua: use `i -> i.toString()` |
| `static void m() { Runnable r = () -> System.out.println(this); }` | `non-static variable this cannot be referenced from a static context` | Não há `this` em contexto estático |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| "effectively final" | Alterou a variável capturada | `AtomicInteger`, array ou reestruturar com `reduce` |
| `orElse(custo())` executa o custo sempre | O argumento é calculado antes da chamada | `orElseGet(() -> custo())` |
| `reversed()` inverteu todos os critérios | Aplicado ao final da cadeia | Aplicar `reversed()` logo após o critério desejado |
| Lambda enorme e ilegível | Lógica demais dentro dela | Extrair para um método e usar `Classe::metodo` |
| `this` dentro da lambda "não é a lambda" | `this` é a instância da classe que cerca | Esperado; para outro objeto, use uma variável |
| Exceção verificada não compila | Interfaces do JDK não declaram `throws` | `try/catch` ou interface própria com `throws Exception` |
| Estado compartilhado em lambda paralela | Várias threads alterando a mesma variável | Evitar; usar coletores, `reduce` ou tipos atômicos |
| Referência `X::metodo` ambígua | Sobrecarga entre estático e de instância | Lambda explícita |
| NPE dentro da lambda | O valor recebido ou capturado é `null` | Validar antes; literal na frente: `"x".equals(valor)` |
| Lambda recursiva não compila | Variável local ainda não existe na própria declaração | Guardar a lambda em um campo |
| Muita lambda aninhada | `a -> b -> c -> d` | Nomear as etapas com variáveis intermediárias |

---

## Boas práticas

- [x] Manter lambdas **curtas** (até 3 linhas); extrair o resto para um método
- [x] Preferir **referências a métodos** quando a lambda só repassa argumentos
- [x] Dar nomes claros às variáveis dos parâmetros (`pedido -> ...`, e não `p -> ...` em lógica complexa)
- [x] Usar as interfaces de `java.util.function` antes de criar uma nova
- [x] Usar versões primitivas (`IntPredicate`, `ToIntFunction`) em laços numéricos pesados
- [x] Preferir `orElseGet(...)` a `orElse(...)` quando o valor padrão é caro
- [x] Usar `@FunctionalInterface` nas interfaces funcionais próprias
- [x] Não alterar estado externo dentro de lambdas usadas em streams (evitar efeitos colaterais)
- [x] Capturar apenas valores *effectively final*; para contadores, `AtomicInteger`
- [x] Tratar exceções verificadas com um adaptador, e não com blocos `try/catch` gigantes na lambda
- [x] Usar `Comparator.comparing(...)` em vez de `(a, b) -> a.x - b.x` (a subtração pode estourar o `int`)
- [x] Lembrar que `this` na lambda é o objeto externo

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
int total = 0;
lista.forEach(n -> total += n);                          // erro: total não é effectively final

lista.sort((a, b) -> a.getIdade() - b.getIdade());       // subtração pode estourar o int; use Comparator.comparingInt

Optional<String> nome = buscar();
String n = nome.orElse(consultarBancoDeDados());         // consulta o banco SEMPRE, mesmo com valor presente

executor.submit(() -> {
    // 40 linhas de lógica de negócio dentro da lambda...
});

List<String> resultado = new ArrayList<>();
lista.parallelStream().forEach(x -> resultado.add(x));   // lista não thread-safe alterada por várias threads
```

</details>

## Referências

- [Dev.java: Lambda Expressions](https://dev.java/learn/lambdas/)
- [Tutorial Oracle: Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [Javadoc: pacote `java.util.function`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html)
- [Javadoc: `Comparator`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Comparator.html)
- [Javadoc: `Optional`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html)
- [Spring Security: configuração com lambdas](https://docs.spring.io/spring-security/reference/servlet/configuration/java.html)
- [Guia deste repositório: Streams em Java](streams.md)
- [Guia deste repositório: Generics em Java](generics.md)
- [Guia deste repositório: Threads em Java](threads.md)
