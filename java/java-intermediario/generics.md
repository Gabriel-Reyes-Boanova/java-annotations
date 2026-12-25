# Generics em Java

![Java](https://img.shields.io/badge/Java-5%2B-orange?logo=openjdk&logoColor=white)
![Conceito](https://img.shields.io/badge/tipos-parametrizados-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica **Generics** (tipos genéricos): para que servem, como criar classes e métodos genéricos, o que são *wildcards* (`?`), por que existe o *type erasure* e como tudo isso aparece no Spring e nas APIs de `Stream` e lambdas. Os exemplos usam [lambdas](lambdas.md) e [streams](streams.md) em alguns pontos.

## Sumário

- [O que são generics](#o-que-são-generics)
- [Por que eles existem](#por-que-eles-existem)
- [Classes genéricas](#classes-genéricas)
- [Métodos genéricos](#métodos-genéricos)
- [Interfaces genéricas](#interfaces-genéricas)
- [Tipos limitados (bounded types)](#tipos-limitados-bounded-types)
- [Invariância](#invariância)
- [Wildcards](#wildcards)
- [Type erasure](#type-erasure)
- [Generics e herança](#generics-e-herança)
- [Generics em lambdas e streams](#generics-em-lambdas-e-streams)
- [Records genéricos](#records-genéricos)
- [Generics no Spring](#generics-no-spring)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Mensagens de erro do compilador](#mensagens-de-erro-do-compilador)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que são generics

**Generics** permitem escrever classes, interfaces e métodos que funcionam com **vários tipos**, mantendo a **verificação de tipos em tempo de compilação**. O tipo vira um **parâmetro**, indicado entre `< >`:

```java
List<String> nomes = new ArrayList<>();      // uma lista que só aceita String
nomes.add("Ana");
String primeiro = nomes.get(0);              // sem cast: o compilador sabe que é String

nomes.add(42);                               // ERRO DE COMPILAÇÃO
```

Pense em uma **receita com um espaço em branco**: `List<E>` é "uma lista de *E*", e você preenche o `E` ao usar (`List<String>`, `List<Pedido>`, `List<Integer>`). O mesmo código, escrito uma vez, serve para todos.

| Termo | Significado |
|---|---|
| **Parâmetro de tipo** | A letra na declaração: o `T` em `class Caixa<T>` |
| **Argumento de tipo** | O tipo real usado: o `String` em `Caixa<String>` |
| **Tipo parametrizado** | O resultado: `Caixa<String>`, `List<Integer>` |
| **Tipo bruto** (*raw type*) | Usar a classe **sem** parâmetro (`List`): evite |
| **Operador diamante** | `<>`: o compilador infere os argumentos (`new ArrayList<>()`) |

Os generics existem desde o **Java 5** e estão em tudo: coleções, `Optional`, `Stream`, `Comparable`, `Function`, `CompletableFuture`, repositórios do Spring.

---

## Por que eles existem

### Antes dos generics: tudo era `Object`

```java
List cru = new ArrayList();           // lista "crua", aceita qualquer coisa
cru.add("texto");
cru.add(42);                          // o compilador deixa passar

for (Object o : cru) {
    String s = (String) o;            // cast manual
}
// ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String
```

O erro só aparece **em tempo de execução**, possivelmente em produção, longe de onde o valor errado entrou.

### Com generics: o erro vira erro de compilação

```java
List<String> lista = new ArrayList<>();
lista.add(42);
// erro: incompatible types: int cannot be converted to java.lang.String
```

| Sem generics | Com generics |
|---|---|
| Coleções de `Object` | Coleções tipadas |
| **Casts manuais** em toda leitura | Nenhum cast |
| `ClassCastException` em **execução** | Erro em **compilação** |
| Código reaproveitável só com `Object` (inseguro) | Código reaproveitável **e** seguro |

### Os três benefícios

| Benefício | Explicação |
|---|---|
| **Segurança de tipos** | Erros de tipo são pegos pelo compilador |
| **Sem casts** | O código fica mais limpo |
| **Reutilização** | Um algoritmo (`ordenar`, `maior`, `copiar`) vale para qualquer tipo |

> [!WARNING]
> Usar o **tipo bruto** (`List` sem `<...>`) desliga a verificação e gera o aviso `unchecked call to add(E) as a member of the raw type java.util.List`. Sempre informe o argumento de tipo.

---

## Classes genéricas

```java
class Caixa<T> {
    private T conteudo;

    Caixa(T conteudo) { this.conteudo = conteudo; }
    T get() { return conteudo; }
    void set(T conteudo) { this.conteudo = conteudo; }
}

Caixa<String> texto = new Caixa<>("java");
Caixa<Integer> numero = new Caixa<>(42);

String s = texto.get();               // sem cast
int i = numero.get() + 1;             // 43

var decimal = new Caixa<>(3.5);       // inferência: Caixa<Double>
```

### Vários parâmetros de tipo

```java
record Par<A, B>(A primeiro, B segundo) {
    Par<B, A> inverter() { return new Par<>(segundo, primeiro); }
    <C> Par<A, C> comSegundo(C novo) { return new Par<>(primeiro, novo); }
}

Par<String, Integer> p = new Par<>("idade", 30);
p;                          // Par[primeiro=idade, segundo=30]
p.inverter();               // Par[primeiro=30, segundo=idade]
p.comSegundo(true);         // Par[primeiro=idade, segundo=true]
```

### Convenção de nomes

| Letra | Significado | Exemplo |
|---|---|---|
| `T` | **T**ype (tipo genérico) | `Caixa<T>` |
| `E` | **E**lement (elemento de coleção) | `List<E>` |
| `K` | **K**ey (chave) | `Map<K, V>` |
| `V` | **V**alue (valor) | `Map<K, V>` |
| `N` | **N**umber | `<N extends Number>` |
| `R` | **R**esult (retorno) | `Function<T, R>` |
| `ID` | Tipo do identificador (comum em repositórios) | `Repositorio<T, ID>` |

São só convenções: o compilador aceita qualquer nome.

### Regras

| Regra | Detalhe |
|---|---|
| O argumento de tipo precisa ser **objeto** | `List<int>` é erro; use `List<Integer>` (*autoboxing*) |
| `static` **não** pode usar o `T` da classe | `static T campo;` é erro: o `T` pertence a cada instância |
| O diamante `<>` evita repetir | `Map<String, List<Pedido>> m = new HashMap<>();` |

---

## Métodos genéricos

Um método pode ter **seus próprios** parâmetros de tipo, declarados **antes do tipo de retorno**, mesmo dentro de uma classe que não é genérica.

```java
static <T> T primeiro(List<T> lista) {
    return lista.get(0);
}

primeiro(List.of("a", "b"));      // "a"   (T inferido como String)
primeiro(List.of(1, 2));          // 1     (T inferido como Integer)
```

```text
static  <T>   T   primeiro( List<T> lista )
        │     │
        │     └── tipo de retorno
        └──────── declaração do parâmetro de tipo
```

### Mais exemplos

```java
static <T> void trocar(T[] array, int i, int j) {
    T temp = array[i];
    array[i] = array[j];
    array[j] = temp;
}

Integer[] numeros = {1, 2, 3};
trocar(numeros, 0, 2);                  // [3, 2, 1]

@SafeVarargs
static <T> List<T> listaDe(T... itens) {
    return new ArrayList<>(Arrays.asList(itens));
}
listaDe("x", "y", "z");                 // [x, y, z]
```

### Informando o tipo explicitamente

Quase sempre o compilador **infere**. Em raras ocasiões é preciso dizer o tipo (*type witness*):

```java
Collections.<String>emptyList();        // força List<String>
Validador.<String>sempreOk();           // método estático genérico de uma interface
```

### Métodos genéricos x classes genéricas

| Quero... | Use |
|---|---|
| Um tipo que vale para **toda a classe** (um campo, vários métodos) | Parâmetro na **classe**: `Caixa<T>` |
| Um tipo que vale só para **uma operação** | Parâmetro no **método**: `<T> T primeiro(List<T>)` |
| Métodos utilitários `static` | Sempre no método (o `static` não enxerga o `T` da classe) |

---

## Interfaces genéricas

Interfaces também recebem parâmetros de tipo. É o que `Comparable<T>`, `Function<T, R>` e `Repositorio<T, ID>` fazem.

```java
interface Repositorio<T, ID> {
    T salvar(T entidade);
    Optional<T> buscarPorId(ID id);
    List<T> buscarTodos();
}
```

Ao implementar, há duas opções:

```java
// 1) Fixar os tipos
class UsuarioRepositorio implements Repositorio<Usuario, Long> {
    public Usuario salvar(Usuario u) { ... }
    public Optional<Usuario> buscarPorId(Long id) { ... }
    public List<Usuario> buscarTodos() { ... }
}

// 2) Continuar genérico
class RepositorioMemoria<T, ID> implements Repositorio<T, ID> { ... }
```

Um exemplo do próprio JDK:

```java
class Pessoa implements Comparable<Pessoa> {
    String nome;
    public int compareTo(Pessoa outra) {           // recebe Pessoa, e não Object
        return nome.compareTo(outra.nome);
    }
}
```

---

## Tipos limitados (bounded types)

Às vezes o método precisa que o tipo **tenha certas capacidades** (ser número, ser comparável). O limite é declarado com `extends` (que vale tanto para classes quanto para interfaces):

```java
static double soma(List<? extends Number> numeros) { ... }    // veja wildcards adiante

static <T extends Comparable<T>> T maior(T a, T b) {
    return a.compareTo(b) >= 0 ? a : b;       // só é possível chamar compareTo por causa do limite
}

maior(3, 9);                 // 9
maior("abc", "abd");         // "abd"
maior(2.5, 1.5);             // 2.5
```

Sem o limite, `T` seria só um `Object`, e `a.compareTo(b)` **não existiria**.

### Tipos que não atendem ao limite

```java
maior(new Object(), new Object());
// erro de compilação: Object não satisfaz o limite Comparable<T> ("method maior ... cannot be applied to given types")
```

### Vários limites

Use `&` (a classe, se houver, vem **primeiro**; depois as interfaces):

```java
static <T extends Number & Comparable<T>> T maiorNumero(List<T> lista) {
    return Collections.max(lista);            // precisa de Comparable...
}                                             // ...e T também oferece os métodos de Number

maiorNumero(List.of(3, 8, 5));                // 8
```

### Limites em classes

```java
class Estatistica<N extends Number> {
    private final List<N> valores;
    Estatistica(List<N> valores) { this.valores = valores; }

    double media() {
        return valores.stream().mapToDouble(Number::doubleValue).average().orElse(0);
    }
}

new Estatistica<>(List.of(1, 2, 3, 4)).media();         // 2.5
new Estatistica<String>(List.of("a"));                  // ERRO: String não é Number
```

| Sintaxe | Significa |
|---|---|
| `<T>` | Qualquer tipo (limite implícito: `Object`) |
| `<T extends Number>` | `Number` ou subclasse (`Integer`, `Double`...) |
| `<T extends Comparable<T>>` | Um tipo que sabe comparar com ele mesmo |
| `<T extends A & B>` | Ao mesmo tempo `A` e `B` |

---

## Invariância

Esta é a regra que mais confunde: **`List<String>` não é uma `List<Object>`**, mesmo que `String` seja um `Object`.

```java
List<String> textos = new ArrayList<>();
List<Object> objetos = textos;
// erro: incompatible types: java.util.List<java.lang.String> cannot be converted to java.util.List<java.lang.Object>
```

O motivo é a segurança: se o Java permitisse, você poderia fazer `objetos.add(42)` e colocar um `Integer` em uma lista que o resto do código acha que só tem `String`.

| Relação | `String` é um `Object`? | `List<String>` é uma `List<Object>`? |
|---|---|---|
| Classes comuns | Sim | **Não** (generics são **invariantes**) |

### Arrays são diferentes (e por isso perigosos)

Arrays são **covariantes**: `String[]` **é** um `Object[]`. Isso compila, e a falha aparece **só em execução**:

```java
Object[] objs = new String[1];
objs[0] = 42;                     // compila!
// ArrayStoreException: java.lang.Integer
```

Generics trocaram esse risco de execução por uma **regra de compilação** mais rígida. Para aceitar "uma lista de qualquer subtipo", use [wildcards](#wildcards).

---

## Wildcards

O **curinga** `?` significa "um tipo desconhecido". Ele resolve o problema da invariância sem abrir mão da segurança.

| Forma | Leitura | Pode **ler** como | Pode **escrever**? |
|---|---|---|---|
| `List<?>` | Lista de **algo** (qualquer coisa) | `Object` | Não (só `null`) |
| `List<? extends Number>` | Lista de `Number` **ou subtipo** | `Number` | **Não** |
| `List<? super Integer>` | Lista de `Integer` **ou supertipo** | `Object` | **Sim** (`Integer` e subtipos) |

### `?`: desconhecido (só leitura genérica)

```java
static void imprimir(List<?> lista) {
    for (Object o : lista) {
        System.out.print("[" + o + "]");
    }
}

imprimir(List.of(1, "a", 2.5));          // [1][a][2.5]
```

```java
List<?> l = new ArrayList<String>();
l.add("x");
// erro: incompatible types: java.lang.String cannot be converted to capture#1 of ?
```

### `? extends T`: o **produtor** (você só lê)

```java
static double soma(List<? extends Number> numeros) {
    double total = 0;
    for (Number n : numeros) {              // ler como Number: permitido
        total += n.doubleValue();
    }
    return total;
}

soma(List.of(1, 2.5, 3L));                   // 6.5   (aceita List<Integer>, List<Double>, List<Long>...)
```

```java
List<? extends Number> lista = new ArrayList<Integer>();
lista.add(1);
// erro: incompatible types: int cannot be converted to capture#1 of ? extends java.lang.Number
```

Por que não pode escrever? A lista pode ser uma `List<Double>`, e o compilador não tem como saber se o `1` serve.

### `? super T`: o **consumidor** (você só escreve)

```java
static void preencher(List<? super Integer> lista) {
    for (int i = 1; i <= 3; i++) {
        lista.add(i);                        // escrever Integer: permitido
    }
}

List<Number> numeros = new ArrayList<>();
List<Object> objetos = new ArrayList<>();
preencher(numeros);                          // [1, 2, 3]
preencher(objetos);                          // [1, 2, 3]   (aceita List<Integer>, List<Number>, List<Object>)
```

Na leitura, só se garante `Object`: `Object lido = lista.get(0);`.

### PECS: a regra de ouro

> **P**roducer **E**xtends, **C**onsumer **S**uper

| Se o parâmetro... | Use | Exemplo |
|---|---|---|
| **Produz** dados (você **lê** dele) | `? extends T` | A origem de uma cópia |
| **Consome** dados (você **escreve** nele) | `? super T` | O destino de uma cópia |
| Os dois (lê e escreve) | Sem wildcard (`T`) | |

```java
static <T> void copiar(List<? super T> destino, List<? extends T> origem) {
    for (T item : origem) {                  // lê da origem (produtor)
        destino.add(item);                   // escreve no destino (consumidor)
    }
}

List<Number> destino = new ArrayList<>();
copiar(destino, List.of(1, 2));              // [1, 2]
copiar(destino, List.of(2.5));               // [1, 2, 2.5]
```

### Onde isso aparece no JDK

| Assinatura | Por quê |
|---|---|
| `Collection.addAll(Collection<? extends E> c)` | A coleção **produz** elementos que serão lidos |
| `List.sort(Comparator<? super E> c)` | O comparador **consome** elementos |
| `Collections.max(Collection<? extends T>, Comparator<? super T>)` | Produtor e consumidor juntos |
| `Stream.map(Function<? super T, ? extends R>)` | A função **consome** `T` e **produz** `R` |

```java
Comparator<Number> porValor = Comparator.comparingDouble(Number::doubleValue);
List<Integer> inteiros = new ArrayList<>(List.of(3, 1, 2));
inteiros.sort(porValor);                     // [1, 2, 3]: um Comparator<Number> ordena uma List<Integer>
```

Isso funciona porque `sort` aceita `Comparator<? super Integer>`, e `Number` é um supertipo de `Integer`.

---

## Type erasure

O compilador usa os generics para **conferir tipos** e depois **os apaga** (*type erasure*): no bytecode, não existe `List<String>`, só `List`. Isso mantém a compatibilidade com o código anterior ao Java 5.

```java
new ArrayList<String>().getClass() == new ArrayList<Integer>().getClass();    // true
```

O que o compilador faz:

| Antes (código-fonte) | Depois (bytecode) |
|---|---|
| `T` sem limite | `Object` |
| `T extends Number` | `Number` |
| `String s = lista.get(0);` | `String s = (String) lista.get(0);` (cast inserido) |

### As consequências

O `T` **não existe em tempo de execução**, e por isso vários usos são **proibidos**. Mensagens reais do compilador:

| Tentativa | Erro do compilador | Alternativa |
|---|---|---|
| `new T()` | `unexpected type` | Receber `Supplier<T>` ou `Class<T>` |
| `new T[10]` | `generic array creation` | `List<T>` ou `(T[]) new Object[10]` com `@SuppressWarnings` |
| `obj instanceof List<String>` | `java.lang.Object cannot be safely cast to java.util.List<java.lang.String>` | `obj instanceof List<?>` |
| `T.class` | `cannot select from a type variable` | Receber `Class<T>` |
| `List<int>` | `unexpected type` | `List<Integer>` |
| `static T campo;` | `non-static type variable T cannot be referenced from a static context` | Não usar `T` em `static` |
| `void m(List<String>)` e `void m(List<Integer>)` | `name clash: ... have the same erasure` | Nomes de método diferentes |
| `class E<T> extends Exception` | `a generic class may not extend java.lang.Throwable` | Exceções não podem ser genéricas |
| `new List<String>[3]` | `generic array creation` | `List<List<String>>` |

### Contornando com `Class<T>` (token de tipo)

```java
static <T> T criar(Class<T> tipo) throws Exception {
    return tipo.getDeclaredConstructor().newInstance();
}

criar(StringBuilder.class).append("criado");      // "criado"
```

### Contornando com tipos aninhados (*super type token*)

`Class<List<String>>` não existe (só `List.class`). Mas uma **subclasse anônima** de uma classe genérica **guarda** o argumento de tipo, e a reflexão consegue lê-lo:

```java
abstract class TipoRef<T> {
    final Type tipo = ((ParameterizedType) getClass().getGenericSuperclass()).getActualTypeArguments()[0];
}

TipoRef<List<String>> ref = new TipoRef<>() { };       // as chaves {} criam a subclasse anônima
ref.tipo;                                              // java.util.List<java.lang.String>
```

Esse truque é a base do `TypeReference` do Jackson e do `ParameterizedTypeReference` do Spring (veja [Generics no Spring](#generics-no-spring)).

### Métodos ponte (*bridge methods*)

Quando uma classe implementa `Comparable<Pessoa>`, o compilador gera **dois** métodos: o seu `compareTo(Pessoa)` e um **ponte** `compareTo(Object)` que faz o cast e delega. É o que mantém o polimorfismo funcionando depois do *erasure*:

```java
// métodos de Pessoa implements Comparable<Pessoa>: [compareTo(Object) [bridge], compareTo(Pessoa)]
```

### *Heap pollution*: quando o tipo "mente"

Com um *cast* forçado, é possível enganar o compilador:

```java
List<Integer> inteiros = new ArrayList<>(List.of(1, 2));

@SuppressWarnings("unchecked")
List<String> poluida = (List<String>) (List<?>) inteiros;      // o compilador deixa passar (com aviso)

String x = poluida.get(0);
// ClassCastException: class java.lang.Integer cannot be cast to class java.lang.String
```

O erro só aparece **na leitura**, lá no cast que o compilador inseriu, e não onde você forçou o tipo errado. Por isso o aviso `unchecked` deve ser levado a sério: sempre que aparecer um `@SuppressWarnings("unchecked")`, o código assume a responsabilidade pela segurança de tipos.

---

## Generics e herança

```java
class Animal { }
class Cachorro extends Animal { }

List<Cachorro> cachorros = new ArrayList<>();
List<? extends Animal> animais = cachorros;     // OK: List<Cachorro> cabe em List<? extends Animal>

List<Animal> a = new ArrayList<>();
List<Cachorro> c = a;
// erro: incompatible types: java.util.List<Animal> cannot be converted to java.util.List<Cachorro>
```

Resumo das relações:

| Atribuição | Compila? |
|---|---|
| `List<Cachorro>` para `List<Animal>` | **Não** (invariância) |
| `List<Cachorro>` para `List<? extends Animal>` | **Sim** (somente leitura) |
| `List<Animal>` para `List<? super Cachorro>` | **Sim** (escrita de `Cachorro`) |
| `ArrayList<String>` para `List<String>` | **Sim** (herança da própria classe, mesmo argumento) |

---

## Generics em lambdas e streams

As interfaces funcionais são genéricas, e ler as assinaturas fica fácil conhecendo os wildcards:

```java
Function<Integer, Integer> dobro = x -> x * 2;
Function<Integer, String> texto = x -> "v" + x;
dobro.andThen(texto).apply(4);                    // "v8"   (Function<A,B> + Function<B,C> = Function<A,C>)
```

| Assinatura | Como ler |
|---|---|
| `<R> Stream<R> map(Function<? super T, ? extends R> f)` | A função aceita `T` (ou supertipo) e devolve `R` (ou subtipo) |
| `Stream<T> filter(Predicate<? super T> p)` | O predicado pode ser mais geral do que `T` |
| `<R, A> R collect(Collector<? super T, A, R> c)` | O coletor consome `T` |
| `Optional<U> map(Function<? super T, ? extends U> f)` | Idem |
| `static <T> Comparator<T> comparing(Function<? super T, ? extends U> k)` | Chave extraída de `T`, ordenável |

Na prática, isso significa que **um `Function<Object, String>` funciona onde se espera `Function<Integer, String>`**:

```java
Function<Object, String> comoTexto = Object::toString;
Stream.of(1, 2).map(comoTexto).toList();          // [1, 2] como textos
```

### Inferência de tipos com `Collectors`

```java
Stream.of("a", "bb").collect(Collectors.toMap(Function.identity(), String::length));
// {a=1, bb=2}  → o compilador infere Map<String, Integer>
```

---

## Records genéricos

Os `record` também podem ser genéricos, e são ótimos para tipos pequenos e reutilizáveis, como um **resultado** que pode ter sucesso ou erro:

```java
record Resultado<T>(T valor, String erro) {

    static <T> Resultado<T> ok(T valor)        { return new Resultado<>(valor, null); }
    static <T> Resultado<T> falha(String erro) { return new Resultado<>(null, erro); }

    boolean sucesso() { return erro == null; }

    <R> Resultado<R> map(Function<? super T, ? extends R> f) {
        return sucesso() ? ok(f.apply(valor)) : falha(erro);
    }

    T orElse(T padrao) { return sucesso() ? valor : padrao; }
}

Resultado.ok(5).map(x -> "n=" + x);                             // Resultado[valor=n=5, erro=null]
Resultado.<Integer>falha("deu ruim").map(x -> x * 2);           // Resultado[valor=null, erro=deu ruim]
Resultado.<Integer>falha("e").orElse(-1);                       // -1
```

---

## Generics no Spring

Os generics estão por toda parte do Spring.

### Repositórios

```java
public interface UsuarioRepository extends JpaRepository<Usuario, Long> { }
//                                                       ▲        ▲
//                                              entidade (T)   tipo da chave (ID)
```

Por causa dos parâmetros, `findById(Long)` devolve `Optional<Usuario>`, e `findAll()` devolve `List<Usuario>`, sem nenhum cast.

### Respostas HTTP e páginas

```java
@GetMapping("/{id}")
public ResponseEntity<ProdutoResponse> buscar(@PathVariable Long id) { ... }

@GetMapping
public Page<ProdutoResponse> listar(Pageable pageable) {
    return repository.findAll(pageable).map(ProdutoResponse::from);       // Page<Produto> -> Page<ProdutoResponse>
}
```

O `Page<T>.map(Function<? super T, ? extends U>)` é o mesmo conceito de `Resultado.map` acima.

### Um envelope genérico de resposta (`ApiResponse<T>`)

```java
public record RespostaApi<T>(boolean sucesso, T dados, String mensagem) {

    public static <T> RespostaApi<T> ok(T dados) {
        return new RespostaApi<>(true, dados, null);
    }

    public static <T> RespostaApi<T> erro(String mensagem) {
        return new RespostaApi<>(false, null, mensagem);
    }
}

@GetMapping("/{id}")
public RespostaApi<UsuarioResponse> buscar(@PathVariable Long id) { ... }

@GetMapping
public RespostaApi<List<UsuarioResponse>> listar() { ... }
```

Um só tipo cobre todas as respostas da API, e cada endpoint informa **o que** vai em `dados`.

### Lendo uma lista de JSON ou de uma API: o *erasure* em ação

`List<Pedido>.class` **não existe**. Se você pedir `List.class` ao Jackson, ele não sabe qual é o tipo dos elementos e cria `Map`s. A solução é o *super type token* visto na seção de erasure:

```java
// Jackson
List<Pedido> pedidos = objectMapper.readValue(json, new TypeReference<List<Pedido>>() { });

// Spring: RestClient
List<Pedido> lista = restClient.get().uri("/pedidos").retrieve()
        .body(new ParameterizedTypeReference<List<Pedido>>() { });
```

As chaves `{ }` no final criam a subclasse anônima que **preserva** o `List<Pedido>`.

### Uma base genérica para serviços

```java
public abstract class CrudService<T, ID> {

    protected abstract JpaRepository<T, ID> repository();

    public T buscar(ID id) {
        return repository().findById(id).orElseThrow(() -> new NaoEncontradoException(id));
    }

    public List<T> listar()   { return repository().findAll(); }
    public T salvar(T entidade) { return repository().save(entidade); }
    public void remover(ID id)  { repository().deleteById(id); }
}

@Service
public class UsuarioService extends CrudService<Usuario, Long> {

    private final UsuarioRepository repository;
    public UsuarioService(UsuarioRepository repository) { this.repository = repository; }

    @Override
    protected JpaRepository<Usuario, Long> repository() { return repository; }
}
```

| Onde | Tipos genéricos |
|---|---|
| `JpaRepository<T, ID>`, `CrudRepository<T, ID>` | Entidade e chave |
| `ResponseEntity<T>` | Corpo da resposta |
| `Page<T>`, `Slice<T>` | Itens da página |
| `Optional<T>` | Presença ou ausência |
| `ParameterizedTypeReference<T>` | Tipo completo para desserialização |
| `Converter<S, T>`, `Specification<T>` | Conversão e filtros tipados |
| `ApplicationEvent` com `PayloadApplicationEvent<T>` | Eventos tipados |

---

## Exemplo completo explicado

Um **repositório em memória genérico**, que funciona com **qualquer entidade** (com qualquer tipo de chave), mais um serviço, um envelope de resposta e uma página genérica.

```java
import java.util.*;
import java.util.function.*;

public class ExemploGenerics {

    // Contrato: toda entidade expõe seu identificador, de um tipo ID qualquer
    interface Entidade<ID> { ID getId(); }

    record Usuario(Long id, String nome, String email) implements Entidade<Long> {
        public Long getId() { return id; }
    }

    record Produto(String sku, String nome, double preco) implements Entidade<String> {
        public String getId() { return sku; }
    }

    interface Repositorio<T extends Entidade<ID>, ID> {
        T salvar(T entidade);
        Optional<T> buscarPorId(ID id);
        List<T> buscarTodos();
        List<T> buscar(Predicate<? super T> filtro);
        boolean remover(ID id);
        default long contar() { return buscarTodos().size(); }
    }

    static class RepositorioMemoria<T extends Entidade<ID>, ID> implements Repositorio<T, ID> {
        private final Map<ID, T> dados = new LinkedHashMap<>();

        @Override public T salvar(T entidade) { dados.put(entidade.getId(), entidade); return entidade; }
        @Override public Optional<T> buscarPorId(ID id) { return Optional.ofNullable(dados.get(id)); }
        @Override public List<T> buscarTodos() { return List.copyOf(dados.values()); }
        @Override public List<T> buscar(Predicate<? super T> filtro) { return dados.values().stream().filter(filtro).toList(); }
        @Override public boolean remover(ID id) { return dados.remove(id) != null; }

        public <R extends Comparable<? super R>> List<T> ordenarPor(Function<? super T, ? extends R> chave) {
            return dados.values().stream().sorted(Comparator.comparing(chave)).toList();
        }
    }

    record Resultado<T>(T valor, String erro) {
        static <T> Resultado<T> ok(T valor) { return new Resultado<>(valor, null); }
        static <T> Resultado<T> falha(String erro) { return new Resultado<>(null, erro); }
        boolean sucesso() { return erro == null; }
        <R> Resultado<R> map(Function<? super T, ? extends R> f) { return sucesso() ? ok(f.apply(valor)) : falha(erro); }
    }

    static class Servico<T extends Entidade<ID>, ID> {
        private final Repositorio<T, ID> repo;
        private final String nomeEntidade;

        Servico(Repositorio<T, ID> repo, String nomeEntidade) { this.repo = repo; this.nomeEntidade = nomeEntidade; }

        Resultado<T> buscar(ID id) {
            return repo.buscarPorId(id).map(Resultado::ok)
                    .orElseGet(() -> Resultado.falha(nomeEntidade + " " + id + " nao encontrado(a)"));
        }
    }

    record RespostaApi<T>(boolean sucesso, T dados, String mensagem) {
        static <T> RespostaApi<T> de(Resultado<T> r) { return new RespostaApi<>(r.sucesso(), r.valor(), r.erro()); }
    }

    record Pagina<T>(List<T> itens, int numero, int tamanho, long total) {
        <R> Pagina<R> map(Function<? super T, ? extends R> f) {
            return new Pagina<>(itens.stream().<R>map(f).toList(), numero, tamanho, total);
        }
    }

    record UsuarioResponse(String nome) {
        static UsuarioResponse de(Usuario u) { return new UsuarioResponse(u.nome().toUpperCase()); }
    }

    public static void main(String[] args) {
        RepositorioMemoria<Usuario, Long> usuarios = new RepositorioMemoria<>();
        usuarios.salvar(new Usuario(1L, "Carla", "carla@exemplo.com"));
        usuarios.salvar(new Usuario(2L, "Ana", "ana@exemplo.com"));
        usuarios.salvar(new Usuario(3L, "Bruno", "bruno@mail.com"));

        RepositorioMemoria<Produto, String> produtos = new RepositorioMemoria<>();
        produtos.salvar(new Produto("TEC-01", "Teclado", 149.90));
        produtos.salvar(new Produto("MOU-01", "Mouse", 79.50));

        System.out.println("Usuarios: " + usuarios.contar() + " | Produtos: " + produtos.contar());
        System.out.println("Por id: " + usuarios.buscarPorId(2L).map(Usuario::nome).orElse("?"));
        System.out.println("Filtro (email @exemplo.com): "
                + usuarios.buscar(u -> u.email().endsWith("@exemplo.com")).stream().map(Usuario::nome).toList());
        System.out.println("Filtro com Predicate<Entidade<?>>: "
                + usuarios.buscar((Predicate<Entidade<?>>) e -> e.getId() != null).size() + " itens");
        System.out.println("Ordenado por nome: " + usuarios.ordenarPor(Usuario::nome).stream().map(Usuario::nome).toList());
        System.out.println("Produtos por preco: " + produtos.ordenarPor(Produto::preco).stream().map(Produto::nome).toList());

        Servico<Usuario, Long> servico = new Servico<>(usuarios, "Usuario");
        Resultado<Usuario> achou = servico.buscar(1L), nao = servico.buscar(99L);
        System.out.println("Resultado ok: " + achou.map(Usuario::nome));
        System.out.println("Resultado falha: " + nao.map(Usuario::nome));
        System.out.println("RespostaApi: " + RespostaApi.de(achou.map(UsuarioResponse::de)));
        System.out.println("RespostaApi (erro): " + RespostaApi.de(nao));

        Pagina<Usuario> pagina = new Pagina<>(usuarios.buscarTodos(), 0, 10, usuarios.contar());
        System.out.println("Pagina.map: " + pagina.map(UsuarioResponse::de));
        System.out.println("remover: " + usuarios.remover(3L) + " / " + usuarios.remover(3L) + " | restam " + usuarios.contar());
    }
}
```

Saída:

```text
Usuarios: 3 | Produtos: 2
Por id: Ana
Filtro (email @exemplo.com): [Carla, Ana]
Filtro com Predicate<Entidade<?>>: 3 itens
Ordenado por nome: [Ana, Bruno, Carla]
Produtos por preco: [Mouse, Teclado]
Resultado ok: Resultado[valor=Carla, erro=null]
Resultado falha: Resultado[valor=null, erro=Usuario 99 nao encontrado(a)]
RespostaApi: RespostaApi[sucesso=true, dados=UsuarioResponse[nome=CARLA], mensagem=null]
RespostaApi (erro): RespostaApi[sucesso=false, dados=null, mensagem=Usuario 99 nao encontrado(a)]
Pagina.map: Pagina[itens=[UsuarioResponse[nome=CARLA], UsuarioResponse[nome=ANA], UsuarioResponse[nome=BRUNO]], numero=0, tamanho=10, total=3]
remover: true / false | restam 2
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `interface Entidade<ID> { ID getId(); }` | Contrato genérico: cada entidade diz **qual é o tipo** da sua chave (`Long` ou `String`) |
| `Repositorio<T extends Entidade<ID>, ID>` | **Dois** parâmetros: a entidade (`T`) e a chave (`ID`). O limite `T extends Entidade<ID>` **liga os dois**: `T` precisa ter uma chave do tipo `ID` |
| `entidade.getId()` dentro do repositório | Só é possível por causa do limite `extends Entidade<ID>` (sem ele, `T` seria `Object`) |
| `RepositorioMemoria<Usuario, Long>` e `<Produto, String>` | **Uma implementação** serve a entidades e chaves diferentes, sem cast |
| `Predicate<? super T> filtro` | *Consumidor* de `T`: aceita um predicado de `Usuario` **ou** de qualquer supertipo (`Entidade<?>`), como mostra o filtro `Predicate<Entidade<?>>` |
| `<R extends Comparable<? super R>> ordenarPor(Function<? super T, ? extends R> chave)` | Método genérico: `R` é o tipo da chave de ordenação (nome, preço), e precisa ser comparável |
| `Optional<T>`, `Resultado<T>`, `RespostaApi<T>`, `Pagina<T>` | Tipos genéricos reaproveitados em toda a aplicação |
| `Resultado.map(Function<? super T, ? extends R>)` | Transforma o valor **se houver sucesso**, mantendo o erro se não houver |
| `Servico<T extends Entidade<ID>, ID>` | Um serviço único para qualquer repositório |
| `Resultado::ok` em `map(Resultado::ok)` | Referência a método estático genérico |

O compilador também **barra** usos incorretos:

| Código | Erro |
|---|---|
| `repo.buscarPorId("abc")` em `Repositorio<Usuario, Long>` | `incompatible types: java.lang.String cannot be converted to java.lang.Long` |
| `Repositorio<String, Long>` | `type argument java.lang.String is not within bounds of type-variable T` |
| `List<String> a; a.addAll(List<Integer>)` | `java.util.List<java.lang.Integer> cannot be converted to java.util.Collection<? extends java.lang.String>` |

---

## Mensagens de erro do compilador

Referência rápida das mensagens que mais aparecem com generics (em inglês, no JDK padrão):

| Mensagem | Significado | O que fazer |
|---|---|---|
| `incompatible types: int cannot be converted to java.lang.String` | Tipo errado em uma coleção tipada | Corrigir o valor |
| `incompatible types: java.util.List<A> cannot be converted to java.util.List<B>` | **Invariância** | Wildcard (`? extends`) ou repensar o tipo |
| `incompatible types: ... capture#1 of ? extends X` | Escrita em lista `? extends` | Usar `? super`, ou não escrever |
| `incompatible types: java.lang.String cannot be converted to capture#1 of ?` | Escrita em `List<?>` | Usar um tipo concreto ou um método genérico |
| `inference variable ... has incompatible bounds` | O argumento não atende ao limite do tipo (por exemplo, `List<String>` em um `List<? extends Number>`) | Passar um tipo que satisfaça `extends` |
| `type argument X is not within bounds of type-variable T` | Argumento fora do limite declarado | Usar um tipo que implemente a interface exigida |
| `generic array creation` | `new T[n]` ou `new List<String>[n]` | `List<T>`, ou array de `Object` com cast |
| `unexpected type` (`new T()`, `List<int>`) | Tipo inválido como argumento | Receber `Supplier<T>`; usar o wrapper (`Integer`) |
| `name clash: ... have the same erasure` | Duas sobrecargas iguais após o *erasure* | Renomear um dos métodos |
| `non-static type variable T cannot be referenced from a static context` | `T` usado em membro `static` | Tornar o método genérico por conta própria (`static <T> ...`) |
| `a generic class may not extend java.lang.Throwable` | Exceção genérica | Não é permitido |
| `unchecked call to add(E) as a member of the raw type java.util.List` (aviso) | Tipo bruto | Informar o argumento de tipo |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| `List<Object> = List<String>` não compila | Generics são **invariantes** | `List<? extends Object>` ou `List<?>` |
| Não consigo `add` em `List<? extends Number>` | O tipo exato é desconhecido | Para escrever, `List<? super Integer>` |
| `ClassCastException` "do nada" | *Heap pollution*: um cast `unchecked` forçado ou tipo bruto | Eliminar os avisos `unchecked`; não usar tipo bruto |
| `new T()` ou `T.class` não compilam | *Erasure* | Receber `Class<T>` ou `Supplier<T>` |
| Não posso criar `T[]` | `generic array creation` | Usar `List<T>` |
| `instanceof List<String>` não compila | Em execução só existe `List` | `instanceof List<?>` |
| Duas sobrecargas com `List<String>` e `List<Integer>` | Mesmo *erasure* | Nomes diferentes |
| Jackson devolve `LinkedHashMap` em vez do meu objeto | Pediu `List.class` e perdeu o tipo | `TypeReference<List<Pedido>>` |
| `List<int>` não compila | Primitivos não são argumentos de tipo | `List<Integer>` (ou `IntStream`, para desempenho) |
| Aviso `unchecked` ignorado | Tipo bruto ou cast inseguro | Corrigir; se for inevitável, `@SuppressWarnings("unchecked")` no **menor** escopo e com comentário |
| `maior(a, b)` não compila para minha classe | Não implementa `Comparable` | Implementar `Comparable<MinhaClasse>` ou receber um `Comparator` |
| Wildcards demais, assinatura ilegível | `Map<? extends K, ? extends List<? extends V>>` | Introduzir um parâmetro de tipo no método |
| `static T` na classe | `T` pertence à instância | Método estático com o próprio `<T>` |
| Varargs genéricos geram aviso | Array criado de um tipo genérico | `@SafeVarargs` em métodos `static`/`final`/`private` que não escrevem no array |

---

## Boas práticas

- [x] **Nunca** usar tipos brutos (`List` sem `<...>`)
- [x] Usar o **diamante** `<>` e `var` onde a inferência deixar o código mais limpo
- [x] Aplicar o **PECS**: `? extends` para ler (produtor), `? super` para escrever (consumidor)
- [x] Preferir **métodos genéricos** a wildcards quando o mesmo tipo aparece em mais de um lugar da assinatura
- [x] Usar **limites** (`extends`) para dar ao `T` as capacidades de que o código precisa
- [x] Usar `Comparable<? super T>` e `Comparator<? super T>` para aceitar o maior número de tipos
- [x] Dar nomes claros: `T`, `E`, `K`, `V` para casos simples e `ID` ou `Entidade` quando ajuda a leitura
- [x] Tratar todo aviso `unchecked` como um possível bug; suprimir só em escopos mínimos
- [x] Em retorno, **não** usar wildcard (`List<? extends X>` obriga quem chama a lidar com ele); devolva `List<X>`
- [x] Em parâmetros de entrada, usar o tipo mais geral possível (`Collection<? extends T>` em vez de `ArrayList<T>`)
- [x] Receber `Class<T>` ou `Supplier<T>` quando precisar **criar** instâncias de `T`
- [x] Usar `TypeReference`/`ParameterizedTypeReference` para desserializar coleções
- [x] Preferir listas a arrays em APIs genéricas
- [x] Não complicar: se uma classe só serve a um tipo, **não** a torne genérica

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
List lista = new ArrayList();                       // tipo bruto: sem checagem
lista.add("a"); lista.add(1);

public static List<? extends Number> numeros() {     // wildcard no RETORNO: obriga o chamador a lidar com ele
    return List.of(1, 2);
}

static <T> T criar() { return new T(); }             // não compila: erasure

@SuppressWarnings("unchecked")                        // supressão no método inteiro, sem justificativa
static <T> T[] novoArray(int n) { return (T[]) new Object[n]; }

List<String> textos = (List<String>) (List<?>) numerosInteiros;     // heap pollution deliberada

public <A, B, C, D, E> Map<A, Map<B, List<Map<C, Set<D>>>>> processar(...) { ... }    // genéricos demais
```

</details>

## Referências

- [Dev.java: Generics](https://dev.java/learn/generics/)
- [Tutorial Oracle: Generics](https://docs.oracle.com/javase/tutorial/java/generics/)
- [Tutorial Oracle: Type Erasure](https://docs.oracle.com/javase/tutorial/java/generics/erasure.html)
- [Tutorial Oracle: Wildcards](https://docs.oracle.com/javase/tutorial/java/generics/wildcards.html)
- [Java Language Specification: Generics](https://docs.oracle.com/javase/specs/jls/se21/html/jls-4.html#jls-4.5)
- [Javadoc: `java.util.function`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/function/package-summary.html)
- [Spring Framework: `ParameterizedTypeReference`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/core/ParameterizedTypeReference.html)
- [Spring Data JPA: repositórios](https://docs.spring.io/spring-data/jpa/reference/repositories/core-concepts.html)
- [Guia deste repositório: Expressões Lambda em Java](lambdas.md)
- [Guia deste repositório: Streams em Java](streams.md)
