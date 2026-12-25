# StringBuilder em Java: o que é e quando usar

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Classe](https://img.shields.io/badge/java.lang-StringBuilder-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica **o que é** o `StringBuilder`, **como funciona** e **quando usá-lo**. Para a lista de métodos (`append`, `insert`, `replace`, `delete`, `reverse`...), veja o guia [Métodos do StringBuilder](metodos-stringbuilder.md). Para entender a `String`, veja [String em Java](string.md).

## Sumário

- [O que é o StringBuilder](#o-que-é-o-stringbuilder)
- [Por que ele existe](#por-que-ele-existe)
- [Como funciona por dentro](#como-funciona-por-dentro)
- [Criando um StringBuilder](#criando-um-stringbuilder)
- [Encadeamento de chamadas](#encadeamento-de-chamadas)
- [Quando usar (e quando não usar)](#quando-usar-e-quando-não-usar)
- [Comparação de desempenho](#comparação-de-desempenho)
- [StringBuilder x StringBuffer x String](#stringbuilder-x-stringbuffer-x-string)
- [StringBuilder e threads](#stringbuilder-e-threads)
- [Comparando e convertendo](#comparando-e-convertendo)
- [Casos de uso comuns](#casos-de-uso-comuns)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é o StringBuilder

`StringBuilder` (`java.lang.StringBuilder`) é uma classe que representa um **texto mutável**: uma sequência de caracteres que pode ser **montada e alterada no próprio objeto**, sem criar um objeto novo a cada mudança.

```java
StringBuilder sb = new StringBuilder();
sb.append("Olá");
sb.append(", ");
sb.append("mundo");
sb.append('!');

String texto = sb.toString();      // "Olá, mundo!"
```

| Característica | O que significa |
|---|---|
| **Mutável** | `append`, `insert`, `delete`, `reverse` e `setCharAt` alteram o **próprio objeto** |
| **Não é thread-safe** | Não é seguro compartilhar uma instância entre threads (veja [threads](#stringbuilder-e-threads)) |
| **Rápido** | Foi feito para montar texto em partes com o menor custo possível |
| **Classe `final`** | Não pode ser estendida |
| **Disponível desde o Java 5** | Criado para substituir o `StringBuffer` quando não há concorrência |

Interfaces que implementa: `CharSequence` (por isso aceita e é aceito por métodos que recebem texto genérico), `Appendable`, `Comparable<StringBuilder>` (a partir do Java 11) e `Serializable`.

> [!IMPORTANT]
> `StringBuilder` **não é** uma `String`. Para obter a `String` final, é preciso chamar `toString()`.

---

## Por que ele existe

A `String` é **imutável**: toda "alteração" cria uma String nova e descarta a anterior. Isso é ótimo para segurança e simplicidade, mas custa caro quando o texto é montado em muitos passos.

```java
String relatorio = "";
for (int i = 0; i < 5; i++) {
    relatorio += i + ",";          // a cada volta: cria uma String nova, copiando todo o conteúdo anterior
}
```

```mermaid
flowchart LR
    A["''"] --> B["'0,'"]
    B --> C["'0,1,'"]
    C --> D["'0,1,2,'"]
    D --> E["'0,1,2,3,'"]
    E --> F["'0,1,2,3,4,'"]
```

Cada seta é uma **cópia completa** do texto acumulado e um objeto novo descartado depois. Com 5 voltas ninguém percebe, mas o custo cresce de forma **quadrática**: dobrar a quantidade de voltas pode **quadruplicar** o tempo.

O `StringBuilder` resolve isso mantendo **um único espaço de memória** que cresce conforme necessário:

```java
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 5; i++) {
    sb.append(i).append(',');      // altera o mesmo objeto, sem copiar o texto acumulado
}
String relatorio = sb.toString();  // "0,1,2,3,4,"
```

---

## Como funciona por dentro

O `StringBuilder` guarda os caracteres em um **buffer interno** (um array) com uma **capacidade**. Enquanto o texto cabe, o `append` só escreve no próximo espaço livre. Quando acaba o espaço, o buffer é **ampliado** e o conteúdo é copiado uma vez para o novo.

| Conceito | O que é | Método |
|---|---|---|
| **Tamanho** (`length`) | Quantos caracteres o texto tem agora | `length()` |
| **Capacidade** (`capacity`) | Quantos caracteres cabem **sem ampliar** o buffer | `capacity()` |

```java
new StringBuilder().capacity();           // 16   (capacidade inicial padrão)
new StringBuilder("abc").capacity();      // 19   (16 + o tamanho do texto inicial)
new StringBuilder(100).capacity();        // 100  (capacidade escolhida)
```

Ao encher, a capacidade cresce aproximadamente ao dobro (`capacidade * 2 + 2`). Anexando um caractere por vez a partir do `StringBuilder` vazio, o que acontece é:

| Quando o texto chega a... | A capacidade passa de... | Para... |
|---|---|---|
| 17 caracteres | 16 | 34 |
| 35 caracteres | 34 | 70 |
| 71 caracteres | 70 | 142 |
| 143 caracteres | 142 | 286 |

```mermaid
flowchart LR
    A["Buffer de 16<br/>texto com 16"] -->|"append: não cabe"| B["Novo buffer de 34<br/>copia o conteúdo uma vez"]
    B --> C["Continua escrevendo<br/>sem copiar"]
```

Como as ampliações dobram o tamanho, elas acontecem **poucas vezes**, e o custo médio de cada `append` é pequeno e constante.

> [!TIP]
> Quando você **sabe aproximadamente** o tamanho do resultado, informe a capacidade no construtor: `new StringBuilder(10_000)`. Assim o buffer nunca precisa ser ampliado. É uma otimização opcional, que só vale em textos grandes.

> [!NOTE]
> Desde o Java 9 as Strings e os `StringBuilder` guardam o texto de forma compacta: 1 byte por caractere quando todos cabem em Latin-1 (como em português sem emojis) e 2 bytes quando não cabem. É um detalhe da implementação, e o código não muda.

---

## Criando um StringBuilder

| Construtor | Resultado | Capacidade |
|---|---|---|
| `new StringBuilder()` | Vazio | 16 |
| `new StringBuilder(int capacidade)` | Vazio, com espaço reservado | A informada |
| `new StringBuilder(String texto)` | Começa com o texto | 16 + tamanho do texto |
| `new StringBuilder(CharSequence texto)` | Começa com o conteúdo (por exemplo, de outro `StringBuilder`) | 16 + tamanho do texto |

```java
StringBuilder a = new StringBuilder();                    // vazio
StringBuilder b = new StringBuilder(1_000);               // vazio, capacidade 1000
StringBuilder c = new StringBuilder("Java");              // começa com "Java"
```

> [!WARNING]
> **Cuidado com `new StringBuilder('A')`**. O argumento `char` é convertido para `int` e vira a **capacidade** (65 para `'A'`), e **não** o texto inicial. O resultado é um StringBuilder **vazio**:
>
> ```java
> new StringBuilder('A').length();                  // 0   (vazio!)
> new StringBuilder('A').capacity();                // 65
> new StringBuilder(String.valueOf('A'));           // "A" (correto)
> new StringBuilder().append('A');                  // "A" (correto)
> ```

Também falha com `null`:

```java
new StringBuilder((String) null);    // NullPointerException
```

---

## Encadeamento de chamadas

Os métodos de modificação (`append`, `insert`, `delete`, `replace`, `reverse`...) **devolvem o próprio `StringBuilder`**. Isso permite encadear as chamadas:

```java
StringBuilder sb = new StringBuilder();
sb.append("Pedido #").append(15).append(" - ").append("confirmado").append('\n');

StringBuilder x = new StringBuilder("a");
x.append("b") == x;       // true: é o mesmo objeto, não uma cópia
```

Isso é muito diferente da `String`, em que cada método devolve **outro** objeto. Por isso, no `StringBuilder`, **não é necessário guardar o retorno**:

```java
StringBuilder sb = new StringBuilder("abc");
sb.append("def");                      // sb passa a valer "abcdef"; não precisa de sb = sb.append(...)

String s = "abc";
s.concat("def");                       // s continua "abc"; o resultado foi perdido
```

---

## Quando usar (e quando não usar)

### Use `StringBuilder` quando

| Situação | Por quê |
|---|---|
| Montar texto **dentro de um laço** | Evita criar uma String nova a cada volta |
| Montar um texto grande em **muitos passos** | Um único buffer em vez de várias cópias |
| **Alterar o meio** do texto (inserir, apagar, trocar um trecho) | Métodos `insert`, `delete`, `replace` e `setCharAt` |
| **Inverter** um texto | `reverse()` |
| Remover o último separador (vírgula sobrando) | `setLength` ou `deleteCharAt` |
| Construir relatórios, CSV e tabelas em texto | Montagem em partes, linha por linha |

### Não precisa de `StringBuilder` quando

| Situação | Alternativa melhor |
|---|---|
| Juntar **poucos pedaços** em uma só expressão | O operador `+` (`"Olá, " + nome`); o compilador já otimiza |
| Juntar uma lista com separador | `String.join(", ", lista)` ou `Collectors.joining(", ")` |
| Texto com valores inseridos | `"Olá, %s".formatted(nome)` ou `String.format` |
| Texto fixo de várias linhas | Text block (`"""..."""`) |
| Mensagens de log | Placeholders: `log.info("Pedido {} criado", id)` |
| Montar JSON | Biblioteca (Jackson) em vez de texto manual |
| Montar SQL com dados do usuário | `PreparedStatement` ou JPA com parâmetros (nunca concatenar) |
| `toString()` simples de uma classe | Concatenação com `+` (e os `record` já geram o `toString`) |

> [!NOTE]
> O compilador transforma uma expressão como `"a" + b + "c"` em código eficiente. O que ele **não** consegue é reaproveitar o resultado entre as **voltas de um laço**, e é aí que o `StringBuilder` faz diferença.

```mermaid
flowchart TD
    A["Preciso montar um texto"] --> B{"Está dentro de um laço<br/>ou tem muitos passos?"}
    B -->|"Não"| C["Use + , formatted ou String.join"]
    B -->|"Sim"| D{"É só juntar itens<br/>de uma coleção?"}
    D -->|"Sim"| E["String.join ou Collectors.joining"]
    D -->|"Não"| F["Use StringBuilder"]
```

---

## Comparação de desempenho

Um teste simples: montar um texto com 50 mil números separados por vírgula.

```java
int n = 50_000;

long t0 = System.nanoTime();
String s = "";
for (int i = 0; i < n; i++) {
    s += i + ",";
}
long t1 = System.nanoTime();

StringBuilder sb = new StringBuilder();
for (int i = 0; i < n; i++) {
    sb.append(i).append(',');
}
String r = sb.toString();
long t2 = System.nanoTime();

System.out.println("+=            : " + (t1 - t0) / 1_000_000 + " ms");
System.out.println("StringBuilder : " + (t2 - t1) / 1_000_000 + " ms");
```

Em uma execução de teste (Java 21), o `+=` levou algo entre **700 e 850 ms** e o `StringBuilder` entre **3 e 5 ms**, ou seja, uma diferença de duas ordens de grandeza, com resultado idêntico nos dois casos.

| Quantidade de voltas | Custo do `+=` | Custo do `StringBuilder` |
|---|---|---|
| 1.000 | Imperceptível | Imperceptível |
| 50.000 | Centenas de milissegundos | Poucos milissegundos |
| Cada vez que dobra | Aproximadamente **4x** | Aproximadamente **2x** |

> [!NOTE]
> Os tempos variam com o computador e a versão do Java, e esse teste é **simples demais** para ser uma medição rigorosa (para isso existe o JMH). O que importa é a **ordem de grandeza** e a forma como o custo cresce.

---

## StringBuilder x StringBuffer x String

| | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| Mutável | Não | **Sim** | **Sim** |
| Seguro entre threads | Sim (imutável) | **Não** | Sim (métodos `synchronized`) |
| Velocidade ao montar texto | Lenta | **Mais rápida** | Mais lenta (paga pela sincronização) |
| Disponível desde | Java 1.0 | Java 5 | Java 1.0 |
| Uso típico | Valores de texto em geral | Montagem de texto em uma só thread | Código antigo, ou raros casos de compartilhamento entre threads |

> [!TIP]
> Na prática: **`String` para guardar e passar texto, `StringBuilder` para montar texto.** O `StringBuffer` é de uma época anterior, e mesmo quando há várias threads o ideal é cada uma ter o seu `StringBuilder` (veja a seção seguinte).

---

## StringBuilder e threads

O `StringBuilder` **não é sincronizado**. Se duas threads usarem a **mesma instância** ao mesmo tempo, o resultado é imprevisível: caracteres perdidos, texto misturado e até exceções.

O problema só existe quando a instância é **compartilhada**. Uma variável **local** de um método é sempre segura, porque cada thread tem a sua cópia:

```java
public String montar(List<String> itens) {
    StringBuilder sb = new StringBuilder();     // local ao método: cada chamada tem o seu
    for (String item : itens) {
        sb.append(item).append(';');
    }
    return sb.toString();
}
```

### Atenção em aplicações Spring

Os beans do Spring (`@Service`, `@Component`, `@Controller`) são **singletons**: existe uma instância só, usada por **todas as requisições ao mesmo tempo**. Nunca guarde um `StringBuilder` em um **campo** deles:

```java
@Service
public class RelatorioService {

    private final StringBuilder sb = new StringBuilder();     // PERIGO: compartilhado entre requisições

    public String gerar(List<String> itens) {
        sb.setLength(0);
        itens.forEach(i -> sb.append(i).append('\n'));
        return sb.toString();                                  // pode misturar textos de requisições diferentes
    }
}
```

```java
@Service
public class RelatorioService {

    public String gerar(List<String> itens) {
        StringBuilder sb = new StringBuilder();                // local ao método: seguro
        itens.forEach(i -> sb.append(i).append('\n'));
        return sb.toString();
    }
}
```

| Onde declarar o `StringBuilder` | Seguro? |
|---|---|
| Variável **local** de um método | Sim |
| Campo de uma classe de **instância única** (bean singleton, `static`) | **Não** |
| Compartilhado entre threads com `synchronized` por fora | Sim, mas raramente vale a pena |

---

## Comparando e convertendo

### O `equals` do StringBuilder não compara o texto

```java
new StringBuilder("a").equals(new StringBuilder("a"));                   // false (!)
new StringBuilder("a").hashCode() == new StringBuilder("a").hashCode();  // false
```

O `StringBuilder` **não** sobrescreve `equals` nem `hashCode`: eles comparam **identidade** (o mesmo objeto), como em qualquer classe comum. Para comparar o **conteúdo**, existem as formas abaixo:

| Quero... | Código | Resultado |
|---|---|---|
| Comparar com outro `StringBuilder` | `a.compareTo(b) == 0` (Java 11+) | `true` se o conteúdo for igual |
| Comparar convertendo | `a.toString().equals(b.toString())` | `true` |
| Comparar com uma `String` | `"a".contentEquals(sb)` | `true` |
| Saber a ordem alfabética | `a.compareTo(b)` | Negativo, zero ou positivo |

```java
new StringBuilder("a").compareTo(new StringBuilder("a"));       // 0
"a".contentEquals(new StringBuilder("a"));                      // true
```

> [!WARNING]
> Por esse motivo, **não use `StringBuilder` como chave de `HashMap` ou elemento de `HashSet`**: `map.get(new StringBuilder("a"))` devolve `null` mesmo que uma chave com o mesmo conteúdo exista. Converta para `String` antes.

### `toString()` cria uma cópia

```java
StringBuilder t = new StringBuilder("abc");
String foto = t.toString();       // "abc": uma String nova, copiada do buffer
t.append("def");

System.out.println(foto);         // abc      (a String não muda)
System.out.println(t);            // abcdef
```

Chamar `toString()` **a cada volta** de um laço copia o texto todo de novo. Faça uma única vez, no fim.

### Ele é passado por referência

Como o `StringBuilder` é um objeto mutável, um método que o recebe **altera o original**. Com uma `String` isso nunca acontece:

```java
static void alterarSb(StringBuilder sb) { sb.append(" (alterado)"); }
static void alterarString(String s)     { s = s + " (alterado)"; }

StringBuilder sb = new StringBuilder("Pedido");
alterarSb(sb);
System.out.println(sb);        // Pedido (alterado)

String s = "Pedido";
alterarString(s);
System.out.println(s);         // Pedido
```

Também vale para variáveis que apontam para o mesmo objeto:

```java
StringBuilder x = new StringBuilder("ab");
StringBuilder y = x;           // y e x são o MESMO objeto
y.append("c");
System.out.println(x);         // abc
```

---

## Casos de uso comuns

### Montar CSV ou lista com separador

```java
StringBuilder sb = new StringBuilder();
for (String nome : List.of("Ana", "Bia", "Caio")) {
    if (sb.length() > 0) {
        sb.append(", ");        // só coloca o separador a partir do segundo item
    }
    sb.append(nome);
}
// "Ana, Bia, Caio"
```

Alternativa que remove o separador sobrando no fim:

```java
StringBuilder sb = new StringBuilder();
for (String nome : List.of("Ana", "Bia", "Caio")) {
    sb.append(nome).append(", ");
}
sb.setLength(sb.length() - 2);      // corta o ", " final
// "Ana, Bia, Caio"
```

> [!TIP]
> Para este caso específico, `String.join(", ", lista)` é ainda mais simples. O `StringBuilder` compensa quando cada item exige lógica própria.

### Inverter texto e detectar palíndromo

```java
new StringBuilder("Java").reverse().toString();       // "avaJ"

static boolean ehPalindromo(String t) {
    return new StringBuilder(t).reverse().toString().equals(t);
}
ehPalindromo("arara");     // true
ehPalindromo("Java");      // false
```

### Ler um arquivo linha por linha

```java
StringBuilder conteudo = new StringBuilder();
try (BufferedReader leitor = Files.newBufferedReader(caminho)) {
    String linha;
    while ((linha = leitor.readLine()) != null) {
        if (!linha.isBlank()) {
            conteudo.append(linha.strip()).append('\n');
        }
    }
}
```

Quando não há tratamento linha a linha, `Files.readString(caminho)` resolve em uma chamada.

### Converter um número para outra base

```java
static String binario(int n) {
    if (n == 0) return "0";
    StringBuilder sb = new StringBuilder();
    while (n > 0) {
        sb.append(n % 2);           // os dígitos saem do último para o primeiro
        n /= 2;
    }
    return sb.reverse().toString();
}
binario(10);      // "1010"
binario(255);     // "11111111"
```

### Montar uma tabela ou desenho em texto

```java
StringBuilder sb = new StringBuilder();
sb.append('+').append("-".repeat(9)).append("+\n");
sb.append("| Teclado |\n");
sb.append('+').append("-".repeat(9)).append('+');
```

---

## Exemplo completo explicado

Um relatório de pedido em texto, com colunas alinhadas e total.

```java
import java.util.List;
import java.util.Locale;

public class RelatorioPedido {

    record Item(String nome, int quantidade, double preco) { }

    static String gerar(List<Item> itens) {
        Locale br = Locale.forLanguageTag("pt-BR");
        StringBuilder sb = new StringBuilder();

        sb.append("RELATÓRIO DE PEDIDO").append('\n');
        sb.append("=".repeat(40)).append('\n');
        sb.append(String.format("%-12s %5s %10s %10s%n", "Produto", "Qtd", "Preço", "Subtotal"));
        sb.append("-".repeat(40)).append('\n');

        double total = 0;
        for (Item item : itens) {
            double subtotal = item.quantidade() * item.preco();
            total += subtotal;
            sb.append(String.format(br, "%-12s %5d %10.2f %10.2f%n",
                    item.nome(), item.quantidade(), item.preco(), subtotal));
        }

        sb.append("-".repeat(40)).append('\n');
        sb.append(String.format(br, "%-12s %27.2f%n", "TOTAL", total));

        return sb.toString();
    }

    public static void main(String[] args) {
        List<Item> itens = List.of(
                new Item("Teclado", 2, 149.90),
                new Item("Mouse", 1, 79.50),
                new Item("Monitor", 1, 899.00));

        System.out.print(gerar(itens));
    }
}
```

Saída:

```text
RELATÓRIO DE PEDIDO
========================================
Produto        Qtd      Preço   Subtotal
----------------------------------------
Teclado          2     149,90     299,80
Mouse            1      79,50      79,50
Monitor          1     899,00     899,00
----------------------------------------
TOTAL                            1278,30
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `StringBuilder sb = new StringBuilder()` | Variável **local**: segura mesmo se `gerar` for chamado por várias threads |
| `sb.append(...).append('\n')` | Encadeamento: cada `append` devolve o próprio `sb` |
| `"=".repeat(40)` | Linha separadora de 40 caracteres, sem laço |
| `String.format("%-12s %5s ...")` | Formata cada linha; `%-12s` alinha à esquerda em 12 posições e `%5d` à direita em 5 |
| `String.format(br, ...)` | Passa o `Locale` pt-BR para que o decimal seja a vírgula (`149,90`) em qualquer máquina |
| `%n` | Quebra de linha do sistema operacional |
| Laço `for` com `append` | Cada linha de item é anexada ao mesmo buffer, sem criar Strings acumuladas |
| `sb.toString()` | Chamado **uma vez**, no final, para gerar a `String` do relatório |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| `new StringBuilder('A')` resulta em texto vazio | O `char` vira a **capacidade** (65), não o conteúdo | `new StringBuilder("A")` ou `new StringBuilder().append('A')` |
| `sb.append('a' + 1)` acrescenta `98` | `'a' + 1` é um `int` | `sb.append((char) ('a' + 1))` acrescenta `b` |
| `sb.append('a' + 'b')` acrescenta `195` | Dois `char` somados viram `int` | `sb.append('a').append('b')` |
| `sb1.equals(sb2)` dá `false` com o mesmo texto | `equals` compara identidade | `sb1.compareTo(sb2) == 0` ou `toString().equals(...)` |
| `"texto".equals(sb)` dá `false` | `String.equals` só aceita outra `String` | `"texto".contentEquals(sb)` |
| `map.get(new StringBuilder("a"))` devolve `null` | `hashCode` é de identidade | Usar `String` como chave |
| `sb.append("a" + b + "c")` | Concatenação dentro do `append` cria uma String desnecessária | `sb.append("a").append(b).append("c")` |
| `s += x` em laço | Cria uma String nova por volta | `StringBuilder` e `append` |
| `sb.insert(0, ...)` em laço grande | Cada inserção no começo desloca todo o texto (custo quadrático) | Montar com `append` e, no fim, `reverse()` (se a ordem permitir), ou usar `Deque` |
| `sb.toString()` dentro do laço | Copia o texto todo a cada chamada | Chamar uma vez, depois do laço |
| `StringBuilder` em campo de bean Spring | Singleton compartilhado entre requisições | Variável local no método |
| `sb.append(null)` aparece `null` no texto | `append` de `String` nula acrescenta o texto `"null"` | Tratar com `Objects.toString(valor, "")` |
| `new StringBuilder(null)` | `NullPointerException` | Verificar `null` antes |
| `StringIndexOutOfBoundsException` | Índice fora do tamanho em `charAt`, `insert`, `delete`... | Conferir `length()` antes |
| Reaproveitar o builder e o texto antigo continua lá | Faltou limpar | `sb.setLength(0)` |
| Confundir `length()` com `capacity()` | Um é o texto, o outro é o espaço reservado | `length()` é o que interessa para o conteúdo |

---

## Boas práticas

- [x] Usar `StringBuilder` para montar texto dentro de laços e em muitos passos
- [x] Usar `+`, `formatted`, `String.join` ou `Collectors.joining` quando bastarem (código mais simples)
- [x] Declarar o `StringBuilder` como **variável local**, nunca como campo de bean ou `static`
- [x] Encadear as chamadas: `sb.append(a).append(b)`
- [x] Chamar `toString()` **uma única vez**, no fim
- [x] Informar a capacidade inicial quando o tamanho final for conhecido e grande
- [x] Não concatenar com `+` dentro de um `append`
- [x] Comparar conteúdo com `compareTo`, `contentEquals` ou `toString().equals(...)`, nunca com `equals`
- [x] Não usar `StringBuilder` como chave de `Map` ou elemento de `Set`
- [x] Preferir `StringBuilder` a `StringBuffer`
- [x] Usar `setLength(0)` para reaproveitar o mesmo builder
- [x] Não montar SQL nem JSON "na mão" com dados externos: usar `PreparedStatement` e bibliotecas

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
@Service
public class ExportacaoService {

    private final StringBuilder sb = new StringBuilder();             // campo compartilhado entre requisições

    public String exportar(List<Cliente> clientes) {
        String saida = "";
        for (Cliente c : clientes) {
            saida += c.getNome() + ";";                                // String nova a cada volta
            sb.append(c.getNome() + ";" + c.getEmail() + "\n");        // concatenação dentro do append
            log.info(sb.toString());                                   // copia o texto todo a cada volta
        }
        if (sb.equals(new StringBuilder("vazio"))) { ... }             // equals não compara o texto
        return sb.toString();
    }
}
```

</details>

## Referências

- [Javadoc: `java.lang.StringBuilder`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html)
- [Javadoc: `java.lang.StringBuffer`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuffer.html)
- [Javadoc: `java.lang.CharSequence`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/CharSequence.html)
- [Dev.java: tutorial de Strings e StringBuilder](https://dev.java/learn/numbers-strings/strings/)
- [JMH: Java Microbenchmark Harness (medições de desempenho confiáveis)](https://github.com/openjdk/jmh)
- [Guia deste repositório: String em Java](string.md)
- [Guia deste repositório: Métodos do StringBuilder](metodos-stringbuilder.md)
