# Métodos da classe String

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Classe](https://img.shields.io/badge/java.lang-String-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia reúne os métodos mais usados para **trabalhar com texto** em Java. Para entender o que é uma String, por que ela é imutável e como funciona o String Pool, veja o guia [String em Java](string.md).

## Sumário

- [Visão geral](#visão-geral)
- [Tamanho e acesso: length, charAt, isEmpty e isBlank](#tamanho-e-acesso-length-charat-isempty-e-isblank)
- [Busca: indexOf, contains, startsWith e endsWith](#busca-indexof-contains-startswith-e-endswith)
- [Comparação](#comparação)
- [Extração: substring e split](#extração-substring-e-split)
- [Transformação](#transformação)
- [Conversão: valueOf e array](#conversão-valueof-e-array)
- [Ordenação (sort)](#ordenação-sort)
- [Formatação: String.format, printf e formatted](#formatação-stringformat-printf-e-formatted)
- [Expressões regulares: matches, replaceAll e split](#expressões-regulares-matches-replaceall-e-split)
- [Outros métodos úteis](#outros-métodos-úteis)
- [Tabela-resumo](#tabela-resumo)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## Visão geral

Lembrete essencial: **Strings são imutáveis**. Nenhum método abaixo altera a String original: todos **devolvem um novo valor**, e você precisa guardá-lo.

```java
String s = "  Java  ";
s.trim();              // resultado descartado: s continua "  Java  "
s = s.trim();          // correto: s agora é "Java"
```

| Categoria | Métodos |
|---|---|
| **Tamanho e acesso** | `length`, `charAt`, `isEmpty`, `isBlank` |
| **Busca** | `indexOf`, `lastIndexOf`, `contains`, `startsWith`, `endsWith` |
| **Comparação** | `equals`, `equalsIgnoreCase`, `compareTo`, `compareToIgnoreCase`, `contentEquals`, `regionMatches` |
| **Extração** | `substring`, `split`, `subSequence`, `lines` |
| **Transformação** | `replace`, `replaceAll`, `replaceFirst`, `trim`, `strip`, `toLowerCase`, `toUpperCase`, `repeat`, `concat`, `join` |
| **Conversão** | `valueOf`, `toCharArray`, `getBytes`, `copyValueOf`, `chars` |
| **Ordenação** | `compareTo` com `Arrays.sort`, `Collections.sort`, `Comparator`, `Collator` |
| **Formatação** | `String.format`, `formatted`, `printf` |
| **Expressões regulares** | `matches`, `replaceAll`, `replaceFirst`, `split`, `Pattern` e `Matcher` |
| **Outros** | `intern`, `hashCode`, `transform`, `indent`, `stripIndent`, `codePoints` |

---

## Tamanho e acesso: length, charAt, isEmpty e isBlank

### `length()`

Quantidade de caracteres (unidades `char`).

```java
"Java".length();     // 4
"".length();         // 0
```

Não confunda os três "tamanhos" do Java:

| Estrutura | Como obter o tamanho |
|---|---|
| `String` | `texto.length()` (com parênteses) |
| Array | `array.length` (**sem** parênteses) |
| `List`, `Set`, `Map` | `colecao.size()` |

### `charAt(int indice)`

Devolve o caractere em uma posição. A contagem começa em **0**.

```java
String s = "Java";
s.charAt(0);                    // 'J'
s.charAt(3);                    // 'a'
s.charAt(s.length() - 1);       // 'a'  (último caractere)
s.charAt(4);                    // StringIndexOutOfBoundsException: Index 4 out of bounds for length 4
```

```text
 J   a   v   a
[0] [1] [2] [3]      índice válido: de 0 até length() - 1
```

Percorrer uma String caractere por caractere:

```java
String texto = "banana";
for (int i = 0; i < texto.length(); i++) {
    char c = texto.charAt(i);
    // ...
}

for (char c : texto.toCharArray()) {      // forma mais curta
    // ...
}
```

### `isEmpty()` e `isBlank()`

| Texto | `isEmpty()` | `isBlank()` |
|---|---|---|
| `""` | `true` | `true` |
| `"   "` | `false` | `true` |
| `"Ana"` | `false` | `false` |

```java
"".isEmpty();        // true
"   ".isEmpty();     // false  (tem 3 espaços)
"   ".isBlank();     // true   (só espaços em branco; Java 11+)
```

Ambos lançam `NullPointerException` se a String for `null`. A checagem segura é:

```java
if (texto == null || texto.isBlank()) {
    // sem conteúdo útil
}
```

---

## Busca: indexOf, contains, startsWith e endsWith

### `indexOf` e `lastIndexOf`

Devolvem a **posição** da primeira (ou da última) ocorrência, ou **`-1`** se não existir.

```java
String s = "banana";
s.indexOf('a');          // 1   primeira ocorrência
s.indexOf("an");         // 1   também aceita texto
s.indexOf('a', 2);       // 3   procurando a partir da posição 2
s.lastIndexOf('a');      // 5   última ocorrência
s.indexOf("z");          // -1  não encontrou
s.indexOf("");           // 0
```

| Método | O que faz |
|---|---|
| `indexOf(x)` | Primeira ocorrência |
| `indexOf(x, desde)` | Primeira ocorrência a partir de `desde` |
| `lastIndexOf(x)` | Última ocorrência |

O `x` pode ser `char` (`'a'`) ou `String` (`"an"`). Uso clássico: pegar a extensão de um arquivo.

```java
String arquivo = "relatorio.final.pdf";
String extensao = arquivo.substring(arquivo.lastIndexOf('.') + 1);    // "pdf"
```

### `contains`

Responde **sim ou não**: o texto aparece dentro da String? Diferencia maiúsculas e minúsculas.

```java
"Spring Boot".contains("Boot");     // true
"Spring Boot".contains("boot");     // false
"abc".contains("");                 // true
```

Para ignorar a caixa, converta os dois lados: `a.toLowerCase().contains(b.toLowerCase())`.

### `startsWith` e `endsWith`

```java
String arquivo = "relatorio.pdf";
arquivo.startsWith("rel");              // true
arquivo.endsWith(".pdf");               // true
"relatorio".startsWith("lat", 2);       // true  (a partir da posição 2)
```

| Quero saber se... | Use |
|---|---|
| O texto existe em qualquer lugar | `contains` |
| Em que posição existe | `indexOf` |
| Começa com... | `startsWith` |
| Termina com... | `endsWith` |

---

## Comparação

### `equals` e `equalsIgnoreCase`

```java
"java".equals("Java");               // false  (diferencia maiúsculas)
"java".equalsIgnoreCase("JAVA");     // true
"java".equals(null);                 // false  (não lança exceção)
"java".equalsIgnoreCase(null);       // false
```

> [!WARNING]
> Nunca compare conteúdo de Strings com `==`: ele compara **referências**. Use sempre `equals`. Escreva o literal na frente (`"admin".equals(usuario)`) para se proteger de `null`.

### `compareTo` e `compareToIgnoreCase`

Comparam a **ordem alfabética** (na verdade, a ordem dos códigos Unicode) e devolvem um número:

| Resultado | Significa |
|---|---|
| Negativo | A String vem **antes** |
| `0` | São iguais |
| Positivo | A String vem **depois** |

```java
"a".compareTo("b");               // -1
"apple".compareTo("banana");      // -1
"b".compareTo("a");               //  1
"x".compareTo("x");               //  0
"abc".compareTo("abcd");          // -1   (mais curta vem antes)
"casa".compareTo("carro");        //  1   ('s' vem depois de 'r')
"Z".compareTo("a");               // -7   (maiúsculas vêm antes das minúsculas)
"Z".compareToIgnoreCase("a");     // 25   ('z' vem depois de 'a')
```

> [!NOTE]
> O valor exato (`-7`, `25`) não deve ser usado. Confie só no **sinal**: negativo, zero ou positivo.

### Outras comparações

```java
// compara com qualquer CharSequence (por exemplo, um StringBuilder)
"abc".contentEquals(new StringBuilder("abc"));          // true

// compara só um trecho (o 1º argumento true ignora a caixa)
"Hello World".regionMatches(true, 6, "WORLD", 0, 5);    // true
```

| Método | Quando usar |
|---|---|
| `equals` | Comparação normal de conteúdo |
| `equalsIgnoreCase` | Ignorando maiúsculas e minúsculas |
| `compareTo` | Ordenar ou saber quem vem antes |
| `contentEquals` | Comparar `String` com `StringBuilder` |
| `regionMatches` | Comparar só um pedaço do texto |

---

## Extração: substring e split

### `substring`

Devolve um **pedaço** da String. O início é **inclusivo** e o fim é **exclusivo**.

```java
String s = "Spring Boot";
s.substring(7);          // "Boot"      (da posição 7 até o fim)
s.substring(0, 6);       // "Spring"    (posições 0 a 5)
"Spring".substring(3, 3);   // ""       (início = fim dá texto vazio)
"Java".substring(4);        // ""       (início = length() também é válido)
```

```text
 S  p  r  i  n  g     B  o  o  t
[0][1][2][3][4][5][6][7][8][9][10]
 └────── (0, 6) ─────┘  └─ (7) ──┘
```

Erros comuns (`StringIndexOutOfBoundsException`):

```java
"Java".substring(5);          // Range [5, 4) out of bounds for length 4
"Spring".substring(4, 2);     // Range [4, 2) out of bounds for length 6   (início maior que o fim)
```

> [!NOTE]
> O texto da mensagem de erro varia entre versões do Java. O que importa é que o início não pode ser maior que o fim, nem o fim maior que `length()`.

Receitas:

```java
s.substring(s.length() - 3);                              // últimos 3 caracteres: "oot"
texto.substring(0, 1).toUpperCase() + texto.substring(1); // primeira letra maiúscula: "java" -> "Java"
```

### `split`

**Quebra** a String em partes e devolve um **array** `String[]`. O argumento é uma **expressão regular**.

```java
"a,b,c".split(",");              // [a, b, c]
"Ana;30;SP".split(";");          // [Ana, 30, SP]
"a  b   c".split("\\s+");        // [a, b, c]   (um ou mais espaços)
"2026-12-17".split("-")[1];      // "12"
```

#### O que `split` faz com campos vazios

| Chamada | Resultado | Observação |
|---|---|---|
| `"a,b,,c,,".split(",")` | `[a, b, , c]` (4 itens) | Vazios **no final** são descartados |
| `"a,b,,c,,".split(",", -1)` | `[a, b, , c, , ]` (6 itens) | Com limite negativo, mantém todos |
| `"a,b,,c,,".split(",", 2)` | `[a, b,,c,,]` | Limite 2 gera no máximo 2 partes |
| `" a b".split(" ")` | `[, a, b]` | Vazio **no início** é mantido |
| `"".split(",")` | `[""]` (1 item) | Texto vazio devolve um array com um item vazio |
| `"abc".split(",")` | `[abc]` | Sem o separador, devolve o texto inteiro |
| `"abc".split("")` | `[a, b, c]` | Separador vazio quebra em caracteres |
| `"chave=valor=com=igual".split("=", 2)` | `[chave, valor=com=igual]` | Limite 2 é ótimo para separar "chave=valor" |

#### Cuidado: o separador é regex

Alguns caracteres têm **significado especial** em regex e precisam de escape:

```java
"1.2.3".split(".").length;           // 0   ('.' casa com QUALQUER caractere!)
"1.2.3".split("\\.");                // [1, 2, 3]

"a|b".split("|");                    // [a, |, b]   ('|' significa "ou")
"a|b".split("\\|");                  // [a, b]

"a.b".split(Pattern.quote("."));     // [a, b]   (quote() trata o texto como literal)
"Ana, Bia;Caio  Dani".split("[,;\\s]+").length;   // 4   (vários separadores)
```

| Caractere especial | Escape no `split` |
|---|---|
| `.` | `"\\."` |
| `\|` | `"\\\|"` |
| `$`, `^`, `*`, `+`, `?` | `"\\$"`, `"\\^"`, `"\\*"`, `"\\+"`, `"\\?"` |
| `(`, `)`, `[`, `]`, `{`, `}` | com `\\` na frente |
| Qualquer texto fixo | `Pattern.quote(texto)` |

### Outros

```java
"Java".subSequence(0, 2);                   // "Ja"   (igual ao substring, devolve CharSequence)
"a\nb\r\nc".lines().toList();               // [a, b, c]   (Java 11+; aceita \n e \r\n)
```

---

## Transformação

### `replace`, `replaceAll` e `replaceFirst`

| Método | O que troca | O argumento é regex? |
|---|---|---|
| `replace(a, b)` | **Todas** as ocorrências | **Não** (texto literal) |
| `replaceAll(regex, b)` | **Todas** as ocorrências | **Sim** |
| `replaceFirst(regex, b)` | Só a **primeira** | **Sim** |

```java
"banana".replace('a', 'o');                   // "bonono"
"banana".replace("an", "AN");                 // "bANANa"
"a-b-c".replace("-", "");                     // "abc"   (remover = trocar por vazio)

"banana".replaceAll("[aeiou]", "*");          // "b*n*n*"
"a   b    c".replaceAll("\\s+", " ");         // "a b c"  (colapsa espaços)
"(51) 99999-1234".replaceAll("\\D", "");      // "51999991234"  (só dígitos)
"banana".replaceFirst("a", "A");              // "bAnana"
```

> [!WARNING]
> `replace(".", "-")` troca **pontos**: `"a.b"` vira `"a-b"`. Já `replaceAll(".", "-")` trata o ponto como regex ("qualquer caractere") e transforma `"a.b"` em `"---"`. Para trocar texto literal, use **`replace`**.

#### Grupos de captura: reorganizar o texto

Em `replaceAll`, `$1`, `$2`... referenciam os trechos entre parênteses do regex:

```java
"12345678901".replaceAll("(\\d{3})(\\d{3})(\\d{3})(\\d{2})", "$1.$2.$3-$4");   // "123.456.789-01"
```

#### O `$` na substituição

```java
"x".replaceAll("x", "$");   // IllegalArgumentException: Illegal group reference: group index is missing
```

Quando o texto de substituição pode conter `$` ou `\`, proteja-o:

```java
"preço".replaceAll("ç", Matcher.quoteReplacement("$"));    // "pre$o"
```

### `trim` e `strip`

Removem espaços das **pontas** (nunca do meio).

```java
"  oi  ".trim();            // "oi"
"  oi  ".strip();           // "oi"
"  oi  ".stripLeading();    // "oi  "   (só o começo)
"  oi  ".stripTrailing();   // "  oi"   (só o fim)
```

| | `trim()` | `strip()` (Java 11+) |
|---|---|---|
| Remove | Caracteres de código até `U+0020` (espaço, tab, quebra de linha) | Todo espaço em branco do Unicode (`Character.isWhitespace`) |
| Espaço largo (`\u2003`) | **Não** remove | Remove |
| Espaço não separável (`\u00a0`) | Não remove | **Não remove** |

```java
"\u2003oi\u2003".trim().length();    // 4  (o espaço largo ficou)
"\u2003oi\u2003".strip().length();   // 2
"\u00a0oi\u00a0".strip().length();   // 4  (nenhum dos dois remove o espaço não separável)
```

> [!TIP]
> Em projetos novos prefira **`strip()`**. Textos copiados de páginas web e documentos podem trazer o espaço não separável (`\u00a0`): troque-o antes com `texto.replace('\u00a0', ' ').strip()`.

### `toLowerCase` e `toUpperCase`

```java
"Java".toUpperCase();         // "JAVA"
"JAVA".toLowerCase();         // "java"
"straße".toUpperCase();       // "STRASSE"   (o tamanho pode mudar!)
```

Os dois dependem do **idioma** (`Locale`). O caso clássico é o turco, em que o "I" maiúsculo vira um "ı" sem ponto:

```java
"TITLE".toLowerCase(Locale.forLanguageTag("tr"));    // "tıtle"   (!)
"TITLE".toLowerCase(Locale.ROOT);                    // "title"
```

> [!IMPORTANT]
> Para comparações e identificadores técnicos (e-mail, chaves, extensões), use **`toLowerCase(Locale.ROOT)`**. Sem o argumento, o resultado depende do idioma da máquina onde o programa roda.

### `repeat`, `concat` e `join`

```java
"ab".repeat(3);                          // "ababab"
"-".repeat(20);                          // "--------------------"
"ab".repeat(0);                          // ""

"a".concat("b");                         // "ab"   (o mesmo que "a" + "b", mas não aceita null)

String.join("-", "a", "b", "c");         // "a-b-c"
String.join(", ", List.of("x", "y"));    // "x, y"
String.join(",", "a", null, "c");        // "a,null,c"   (null vira o texto "null")
```

---

## Conversão: valueOf e array

### `String.valueOf`

Converte **qualquer tipo** para texto. É um método estático.

| Chamada | Resultado |
|---|---|
| `String.valueOf(10)` | `"10"` |
| `String.valueOf(3.5)` | `"3.5"` |
| `String.valueOf(true)` | `"true"` |
| `String.valueOf('c')` | `"c"` |
| `String.valueOf(new char[]{'a','b'})` | `"ab"` |
| `String.valueOf(new char[]{'a','b','c','d'}, 1, 2)` | `"bc"` (a partir da posição 1, 2 caracteres) |
| `String.valueOf((Object) null)` | `"null"` |
| `String.valueOf(1.0f / 3)` | `"0.33333334"` |
| `String.valueOf(0.1 + 0.2)` | `"0.30000000000000004"` |

> [!WARNING]
> `String.valueOf((char[]) null)` lança `NullPointerException`, enquanto `String.valueOf((Object) null)` devolve `"null"`. Se a variável for do tipo `String`, prefira `Objects.toString(texto, "")`.

`valueOf` x alternativas:

| Forma | Observação |
|---|---|
| `String.valueOf(x)` | Clara; funciona com `null` em objetos |
| `Integer.toString(x)` | Específica para `int` |
| `"" + x` | Funciona, mas esconde a intenção |
| `objeto.toString()` | Lança exceção se for `null` |

O caminho inverso (texto para número) usa `Integer.parseInt`, `Double.parseDouble` e similares. Veja a seção de conversões no guia [String em Java](string.md#convertendo-de-e-para-string).

### Array: de String para array e de array para String

**Texto para array de caracteres: `toCharArray`**

```java
char[] letras = "java".toCharArray();
Arrays.toString(letras);        // [j, a, v, a]
letras.length;                  // 4 (sem parênteses)

new String(letras);             // "java"   (de volta para String)
String.valueOf(letras);         // "java"
```

**Texto para array de partes: `split`**

```java
String[] partes = "a-b-c".split("-");     // ["a", "b", "c"]
```

**Texto para bytes: `getBytes`**

```java
Arrays.toString("Hi".getBytes(StandardCharsets.UTF_8));    // [72, 105]
```

**Array de String para texto: `String.join`**

```java
String.join("+", partes);                 // "a+b+c"
```

### Arrays de String: o básico

```java
String[] frutas = {"maçã", "uva", "pera"};     // declarar e preencher
String[] vazio = new String[3];                // [null, null, null]  (elementos começam como null!)

frutas.length;                                 // 3
frutas[0];                                     // "maçã"
frutas[frutas.length - 1];                     // "pera"

for (String f : frutas) {                      // percorrer
    System.out.print(f.length() + " ");        // 4 3 4
}
```

| Operação | Código | Resultado |
|---|---|---|
| Mostrar o conteúdo | `Arrays.toString(frutas)` | `[maçã, uva, pera]` |
| Preencher | `Arrays.fill(vazio, "")` | `[, ]` |
| Copiar e ampliar | `Arrays.copyOf(frutas, 5)` | `[maçã, uva, pera, null, null]` |
| Array para lista editável | `new ArrayList<>(Arrays.asList(frutas))` | lista que aceita `add` |
| Array para lista imutável | `List.of(frutas)` | `add` lança `UnsupportedOperationException` |
| Lista para array | `lista.toArray(new String[0])` | `String[]` |
| Aplicar uma função | `Arrays.stream(frutas).map(String::toUpperCase).toList()` | `[MAÇÃ, UVA, PERA]` |
| Comparar conteúdo | `Arrays.equals(a, b)` | `true` se iguais |
| Matriz | `Arrays.deepToString(matriz)` | `[[a, b], [c]]` |

> [!WARNING]
> `array1.equals(array2)` compara **referências**, e dá `false` para arrays com o mesmo conteúdo. Use `Arrays.equals(array1, array2)`. Também não imprima um array direto: `System.out.println(frutas)` mostra algo como `[Ljava.lang.String;@1b6d3586`.

---

## Ordenação (sort)

A ordem **natural** das Strings é alfabética pelo código Unicode (`compareTo`). Isso tem consequências importantes: **maiúsculas vêm antes das minúsculas**, e **letras acentuadas vêm depois do `z`**.

### Ordenar um array: `Arrays.sort`

```java
String[] frutas = {"banana", "Abacaxi", "cereja", "abacate"};

Arrays.sort(frutas);
// [Abacaxi, abacate, banana, cereja]   (o "A" maiúsculo vem antes de "abacate")
```

### Ordenar de outras formas: `Comparator`

```java
Arrays.sort(frutas, String.CASE_INSENSITIVE_ORDER);
// [abacate, Abacaxi, banana, cereja]    (ignora maiúsculas e minúsculas)

Arrays.sort(frutas, Comparator.comparing(String::length));
// [banana, cereja, Abacaxi, abacate]    (pelo tamanho; empates mantêm a ordem anterior)

Arrays.sort(frutas, Comparator.comparing(String::length).thenComparing(Comparator.naturalOrder()));
// [banana, cereja, Abacaxi, abacate]    (tamanho e, no empate, ordem alfabética)

Arrays.sort(frutas, Comparator.reverseOrder());
// [cereja, banana, abacate, Abacaxi]    (ordem inversa)
```

| Comparador | Efeito |
|---|---|
| (nenhum) | Ordem natural: maiúsculas antes de minúsculas |
| `String.CASE_INSENSITIVE_ORDER` | Ignora a caixa |
| `Comparator.comparing(String::length)` | Pelo tamanho |
| `.thenComparing(...)` | Critério de desempate |
| `Comparator.reverseOrder()` | Decrescente |

### Ordenar uma lista

```java
List<String> nomes = new ArrayList<>(List.of("zebra", "árvore", "abelha", "Ônibus"));

Collections.sort(nomes);                    // ordena a própria lista
nomes.sort(Comparator.naturalOrder());      // equivalente (também aceita um Comparator)

List<String> ordenada = Stream.of("c", "a", "b").sorted().toList();    // [a, b, c], sem alterar a origem
```

### Acentos: use `Collator`

Na ordem natural, `"árvore"` e `"Ônibus"` vão parar depois de `"zebra"`. Para ordenar como as pessoas esperam, use o `Collator` do idioma:

```java
List<String> nomes = new ArrayList<>(List.of("zebra", "árvore", "abelha", "Ônibus"));

Collections.sort(nomes);
// [abelha, zebra, Ônibus, árvore]     (ordem natural: acentuadas no fim)

nomes.sort(Collator.getInstance(Locale.forLanguageTag("pt-BR")));
// [abelha, árvore, Ônibus, zebra]     (ordem alfabética real)
```

### Ordenar os caracteres de uma String

Não existe `sort` na String, mas é possível passar por um array de `char`:

```java
char[] c = "banana".toCharArray();
Arrays.sort(c);
String ordenado = new String(c);       // "aaabnn"
```

Isso resolve o clássico problema do **anagrama**: duas palavras são anagramas se, ordenadas, ficam iguais.

```java
static String ordenar(String s) {
    char[] c = s.toCharArray();
    Arrays.sort(c);
    return new String(c);
}

ordenar("amor").equals(ordenar("roma"));    // true
```

| Quero ordenar... | Use |
|---|---|
| Array de Strings | `Arrays.sort(array)` |
| Lista de Strings | `lista.sort(...)` ou `Collections.sort(lista)` |
| Em um stream | `.sorted()` |
| Ignorando maiúsculas | `String.CASE_INSENSITIVE_ORDER` |
| Com acentos em português | `Collator.getInstance(Locale.forLanguageTag("pt-BR"))` |
| Os caracteres de uma String | `toCharArray()`, `Arrays.sort` e `new String(...)` |

---

## Formatação: String.format, printf e formatted

`String.format` monta um texto a partir de um **modelo** com marcadores (`%s`, `%d`...) e **valores**. Existem três formas equivalentes:

```java
String a = String.format("%s tem %d anos", "Ana", 30);   // "Ana tem 30 anos"
String b = "%s tem %d anos".formatted("Ana", 30);        // idem (Java 15+)
System.out.printf("%s tem %d anos%n", "Ana", 30);        // imprime direto, sem criar variável
```

### Os marcadores mais usados

| Marcador | Tipo | Exemplo | Resultado |
|---|---|---|---|
| `%s` | Texto (qualquer objeto) | `"%s"` com `"Ana"` | `Ana` |
| `%d` | Inteiro | `"%d"` com `42` | `42` |
| `%f` | Decimal | `"%.2f"` com `3.14159` | `3.14` |
| `%b` | Booleano | `"%b"` com `true` | `true` |
| `%c` | Caractere | `"%c"` com `'A'` | `A` |
| `%x` / `%X` | Hexadecimal | `"%x"` com `255` | `ff` / `FF` |
| `%o` | Octal | `"%o"` com `8` | `10` |
| `%e` | Notação científica | `"%e"` com `12345.678` | `1.234568e+04` |
| `%n` | Quebra de linha da plataforma | | |
| `%%` | O símbolo `%` | `"%d%%"` com `50` | `50%` |

### Largura, alinhamento e preenchimento

| Formato | Resultado | Significado |
|---|---|---|
| `%05d` com `42` | `00042` | Preenche com zeros até 5 posições |
| `%10s` com `"Ana"` | `[       Ana]` | Largura 10, alinhado à **direita** |
| `%-10s` com `"Ana"` | `[Ana       ]` | Alinhado à **esquerda** |
| `%10.2f` com `3.14159` | `[      3.14]` | Largura 10, 2 casas decimais |
| `%08.3f` com `3.14159` | `0003.142` | Zeros à esquerda, 3 casas |
| `%+d` com `5` | `+5` | Mostra o sinal |
| `%.3s` com `"abcdef"` | `abc` | Corta o texto em 3 caracteres |
| `%,d` com `1234567` | `1,234,567` | Separador de milhar |
| `%2$s %1$s` com `"mundo", "olá"` | `olá mundo` | Escolhe o argumento pela posição |

Uma tabela alinhada no console:

```java
System.out.println(String.format("|%8.3f|%-8d|%08d|", 3.14159, 42, 42));
// |   3.142|42      |00000042|
```

### O idioma (`Locale`) muda o resultado

O separador decimal e o de milhar dependem do `Locale`. Sem informar, vale o **idioma padrão da máquina**: o mesmo código pode imprimir `3.14` em um computador e `3,14` em outro.

```java
Locale br = Locale.forLanguageTag("pt-BR");
Locale us = Locale.US;

String.format(us, "%.2f", 3.14159);          // "3.14"
String.format(br, "%.2f", 3.14159);          // "3,14"
String.format(br, "%,.2f", 1234567.891);     // "1.234.567,89"
String.format(us, "%,d", 1234567);           // "1,234,567"
```

Para valores em reais, use também o `NumberFormat`:

```java
NumberFormat moeda = NumberFormat.getCurrencyInstance(Locale.forLanguageTag("pt-BR"));
moeda.format(1234.5);      // "R$ 1.234,50"   (o espaço entre R$ e o número é um espaço não separável)
```

### Erros mais comuns

| Código | Exceção |
|---|---|
| `String.format("%d", "texto")` | `IllegalFormatConversionException: d != java.lang.String` |
| `String.format("%s %s", "um")` | `MissingFormatArgumentException: Format specifier '%s'` |

> [!TIP]
> O `%s` aceita **qualquer tipo** (chama `toString()`) e mostra `null` quando o valor é nulo. Quando em dúvida, é o marcador mais seguro.

---

## Expressões regulares: matches, replaceAll e split

**Expressão regular** (*regex*) é uma linguagem para descrever **padrões de texto**. Os métodos `matches`, `replaceAll`, `replaceFirst` e `split` da String aceitam regex.

### `matches`

Verifica se a **String inteira** obedece ao padrão (não procura um pedaço):

```java
"12345".matches("\\d+");              // true   (só dígitos)
"abc123".matches("\\d+");             // false  (a String inteira precisa casar)
"abc123".matches(".*\\d+.*");         // true   (".*" nas pontas permite "contém dígitos")
"JAVA".matches("(?i)java");           // true   ((?i) ignora a caixa)
```

### Peças do regex

| Símbolo | Significado | Exemplo |
|---|---|---|
| `\d` / `\D` | Dígito / não dígito | `\d+` casa com `2026` |
| `\w` / `\W` | Letra, dígito ou `_` / o oposto | `\w+` casa com `ana_1` |
| `\s` / `\S` | Espaço em branco / o oposto | `\s+` casa com `"   "` |
| `.` | Qualquer caractere | `a.c` casa com `abc` |
| `[abc]` | Um dos caracteres | `[aeiou]` casa com uma vogal |
| `[^abc]` | Qualquer um **menos** esses | `[^0-9]` casa com não dígitos |
| `[a-z]` | Intervalo | `[A-Za-z]` |
| `*` | Zero ou mais | `ab*` |
| `+` | Um ou mais | `\d+` |
| `?` | Zero ou um | `colou?r` |
| `{n}` / `{n,m}` | Exatamente n / de n a m | `\d{3}` |
| `\|` | Ou | `sim\|não` |
| `( )` | Grupo | `(\d{2})/(\d{2})` |
| `^` / `$` | Início / fim do texto | |
| `\b` | Limite de palavra | `\bJava\b` |
| `(?i)` | Ignorar maiúsculas e minúsculas | `(?i)java` |

> [!NOTE]
> Na String Java a barra invertida precisa ser **dobrada**: o regex `\d` é escrito `"\\d"`. E, para casar um caractere especial literal (como `.`), são necessárias duas barras: `"\\."`.

### Padrões prontos

| Objetivo | Regex | Exemplo que casa |
|---|---|---|
| Só dígitos | `\d+` | `12345` |
| CEP | `\d{5}-\d{3}` | `95800-000` |
| CPF formatado | `\d{3}\.\d{3}\.\d{3}-\d{2}` | `123.456.789-01` |
| Só letras (com acento) e espaço | `[A-Za-zÀ-ÿ ]+` | `Ana` |
| E-mail simples | `[\w.+-]+@[\w-]+\.[\w.-]+` | `ana@exemplo.com` |

```java
"ana@exemplo.com".matches("[\\w.+-]+@[\\w-]+\\.[\\w.-]+");    // true
"ana@".matches("[\\w.+-]+@[\\w-]+\\.[\\w.-]+");                // false
```

> [!WARNING]
> O regex de e-mail acima é uma verificação **simples**, boa para pegar erros de digitação. Não cobre todas as regras do padrão real de e-mail. Em projetos Spring, prefira `@Email` do Bean Validation.

### `Pattern` e `Matcher`: quando `matches` não basta

Para **procurar** trechos dentro do texto, extrair grupos ou contar ocorrências, use `Pattern` e `Matcher`. Compile o padrão **uma vez** e reutilize.

```java
Matcher m = Pattern.compile("(\\d{2})/(\\d{2})/(\\d{4})").matcher("Hoje é 17/12/2026.");

if (m.find()) {                       // procura a primeira ocorrência
    m.group();                        // "17/12/2026"  (o trecho todo)
    m.group(1);                       // "17"   (primeiro grupo)
    m.group(2);                       // "12"
    m.group(3);                       // "2026"
    m.start();                        // 7      (posição onde começa)
}
```

Grupos nomeados, todas as ocorrências e substituição com função:

```java
Matcher n = Pattern.compile("(?<dia>\\d{2})/(?<mes>\\d{2})").matcher("17/12");
if (n.matches()) {
    n.group("dia") + "-" + n.group("mes");        // "17-12"
}

Pattern.compile("\\d+").matcher("a1b22c333").results().map(MatchResult::group).toList();
// [1, 22, 333]

Pattern.compile("\\d+").matcher("a1b22c333").replaceAll(r -> "<" + r.group() + ">");
// "a<1>b<22>c<333>"

Pattern.compile("java", Pattern.CASE_INSENSITIVE).matcher("Aprendo JAVA").find();   // true
"Aprendo JAVA".matches("java");                                                       // false (matches exige o texto inteiro)
```

| Método | Pergunta que responde |
|---|---|
| `String.matches(regex)` | A String **inteira** segue o padrão? |
| `Matcher.matches()` | O mesmo, com acesso aos grupos |
| `Matcher.find()` | Existe o padrão **em algum ponto**? (pode chamar de novo para a próxima ocorrência) |
| `Matcher.group(n)` | Qual texto o grupo `n` capturou? |
| `Matcher.results()` | Todas as ocorrências, como stream |

---

## Outros métodos úteis

| Método | O que faz | Exemplo | Resultado |
|---|---|---|---|
| `lines()` | Divide em linhas (stream) | `"a\nb\r\nc".lines().toList()` | `[a, b, c]` |
| `chars()` | Stream de códigos dos caracteres | `"banana".chars().filter(c -> c == 'a').count()` | `3` |
| `chars().distinct()` | Caracteres diferentes | `"banana".chars().distinct().count()` | `3` |
| `codePoints()` | Stream de caracteres Unicode reais | `"Olá 𝄞".codePoints().count()` | `5` |
| `transform(f)` | Aplica uma função à String | `"abc".transform(String::toUpperCase)` | `"ABC"` |
| `indent(n)` | Adiciona ou remove indentação | `"a\nb".indent(2)` | `"  a\n  b\n"` |
| `stripIndent()` | Remove a indentação comum | `"   a\n   b".stripIndent()` | `"a\nb"` |
| `hashCode()` | Código de hash | `"abc".hashCode()` | `96354` |
| `intern()` | Devolve a versão do String Pool | `new String("x").intern() == "x"` | `true` |
| `copyValueOf(char[])` | Como `valueOf(char[])` | `String.copyValueOf(new char[]{'x','y'})` | `"xy"` |
| `isEmpty()`, `isBlank()` | Vazia ou em branco | | |

Contar ocorrências de um caractere ou de um trecho:

```java
"banana".chars().filter(c -> c == 'a').count();                          // 3

String texto = "banana";
(texto.length() - texto.replace("an", "").length()) / "an".length();     // 2   (quantas vezes "an" aparece)
```

### A classe `Character` ajuda a testar cada caractere

| Método | Exemplo | Resultado |
|---|---|---|
| `Character.isDigit(c)` | `Character.isDigit('7')` | `true` |
| `Character.isLetter(c)` | `Character.isLetter('ç')` | `true` |
| `Character.isLetterOrDigit(c)` | `Character.isLetterOrDigit('_')` | `false` |
| `Character.isUpperCase(c)` | `Character.isUpperCase('A')` | `true` |
| `Character.toUpperCase(c)` | `Character.toUpperCase('a')` | `'A'` |
| `Character.getNumericValue(c)` | `Character.getNumericValue('7')` | `7` |
| Dígito para número | `'7' - '0'` | `7` |

```java
"123".chars().allMatch(Character::isDigit);     // true: só dígitos
"".chars().allMatch(Character::isDigit);        // true (!): em texto vazio, allMatch é sempre verdadeiro
```

---

## Tabela-resumo

| Método | Devolve | Exemplo | Resultado |
|---|---|---|---|
| `length()` | `int` | `"Java".length()` | `4` |
| `charAt(i)` | `char` | `"Java".charAt(1)` | `'a'` |
| `isEmpty()` | `boolean` | `"".isEmpty()` | `true` |
| `isBlank()` | `boolean` | `"  ".isBlank()` | `true` |
| `equals(s)` | `boolean` | `"a".equals("A")` | `false` |
| `equalsIgnoreCase(s)` | `boolean` | `"a".equalsIgnoreCase("A")` | `true` |
| `compareTo(s)` | `int` | `"a".compareTo("b")` | `-1` |
| `contains(s)` | `boolean` | `"Spring".contains("ring")` | `true` |
| `startsWith(s)` | `boolean` | `"Spring".startsWith("Sp")` | `true` |
| `endsWith(s)` | `boolean` | `"a.pdf".endsWith(".pdf")` | `true` |
| `indexOf(s)` | `int` | `"banana".indexOf("na")` | `2` |
| `lastIndexOf(s)` | `int` | `"banana".lastIndexOf('a')` | `5` |
| `substring(i, f)` | `String` | `"Spring".substring(0, 3)` | `"Spr"` |
| `split(regex)` | `String[]` | `"a,b".split(",")` | `[a, b]` |
| `replace(a, b)` | `String` | `"a-b".replace("-", "+")` | `"a+b"` |
| `replaceAll(re, b)` | `String` | `"a1b2".replaceAll("\\d", "")` | `"ab"` |
| `trim()` / `strip()` | `String` | `"  x ".strip()` | `"x"` |
| `toLowerCase()` | `String` | `"ABC".toLowerCase(Locale.ROOT)` | `"abc"` |
| `toUpperCase()` | `String` | `"abc".toUpperCase(Locale.ROOT)` | `"ABC"` |
| `repeat(n)` | `String` | `"ab".repeat(2)` | `"abab"` |
| `matches(regex)` | `boolean` | `"123".matches("\\d+")` | `true` |
| `toCharArray()` | `char[]` | `"ab".toCharArray()` | `[a, b]` |
| `String.valueOf(x)` | `String` | `String.valueOf(10)` | `"10"` |
| `String.format(f, ...)` | `String` | `String.format("%05d", 42)` | `"00042"` |
| `String.join(s, ...)` | `String` | `String.join("-", "a", "b")` | `"a-b"` |

---

## Exemplo completo explicado

Uma classe utilitária de texto com tarefas comuns: gerar **slug** para URL, **mascarar** dados, **capitalizar** nomes, detectar **palíndromo**, contar palavras e **truncar** texto.

```java
import java.text.Normalizer;
import java.util.*;
import java.util.stream.Collectors;

public final class TextoUtils {

    private static final Set<String> LIGACOES = Set.of("da", "de", "do", "das", "dos", "e");

    private TextoUtils() { }

    /** "Programação Orientada a Objetos!" -> "programacao-orientada-a-objetos" */
    public static String slug(String texto) {
        String semAcento = Normalizer.normalize(texto, Normalizer.Form.NFD)
                .replaceAll("\\p{M}", "");                     // remove os acentos
        return semAcento.toLowerCase(Locale.ROOT)
                .replaceAll("[^a-z0-9]+", "-")                  // tudo que não é letra/dígito vira "-"
                .replaceAll("^-+|-+$", "");                     // tira "-" do começo e do fim
    }

    /** "gabriel@exemplo.com" -> "g*****l@exemplo.com" */
    public static String mascararEmail(String email) {
        int arroba = email.indexOf('@');
        String usuario = email.substring(0, arroba);
        String dominio = email.substring(arroba);
        if (usuario.length() <= 2) {
            return "*".repeat(usuario.length()) + dominio;
        }
        return usuario.charAt(0)
                + "*".repeat(usuario.length() - 2)
                + usuario.charAt(usuario.length() - 1)
                + dominio;
    }

    /** "12345678901" -> "123.***.***-01" */
    public static String mascararCpf(String cpf) {
        return cpf.replaceAll("(\\d{3})(\\d{3})(\\d{3})(\\d{2})", "$1.***.***-$4");
    }

    /** "maria da SILVA e souza" -> "Maria da Silva e Souza" */
    public static String titulo(String texto) {
        return Arrays.stream(texto.strip().toLowerCase().split("\\s+"))
                .map(p -> LIGACOES.contains(p) ? p : p.substring(0, 1).toUpperCase() + p.substring(1))
                .collect(Collectors.joining(" "));
    }

    public static boolean ehPalindromo(String texto) {
        String limpo = Normalizer.normalize(texto, Normalizer.Form.NFD)
                .replaceAll("\\p{M}", "")
                .toLowerCase(Locale.ROOT)
                .replaceAll("[^a-z0-9]", "");
        return new StringBuilder(limpo).reverse().toString().equals(limpo);
    }

    public static int contarPalavras(String texto) {
        String limpo = texto.strip();
        return limpo.isEmpty() ? 0 : limpo.split("\\s+").length;
    }

    public static String truncar(String texto, int maximo) {
        if (texto.length() <= maximo) {
            return texto;
        }
        return texto.substring(0, maximo - 3).stripTrailing() + "...";
    }

    public static boolean saoAnagramas(String a, String b) {
        return ordenar(a).equals(ordenar(b));
    }

    private static String ordenar(String s) {
        char[] c = s.toCharArray();
        Arrays.sort(c);
        return new String(c);
    }

    public static Map<Character, Integer> frequencia(String texto) {
        Map<Character, Integer> mapa = new TreeMap<>();
        for (char c : texto.toCharArray()) {
            mapa.merge(c, 1, Integer::sum);
        }
        return mapa;
    }
}
```

Resultados:

| Chamada | Resultado |
|---|---|
| `slug("Programação Orientada a Objetos!")` | `programacao-orientada-a-objetos` |
| `slug("  Olá,   Mundo -- Java 21  ")` | `ola-mundo-java-21` |
| `mascararEmail("gabriel@exemplo.com")` | `g*****l@exemplo.com` |
| `mascararEmail("jo@x.com")` | `**@x.com` |
| `mascararCpf("12345678901")` | `123.***.***-01` |
| `titulo("maria da SILVA e souza")` | `Maria da Silva e Souza` |
| `ehPalindromo("Socorram-me, subi no ônibus em Marrocos")` | `true` |
| `ehPalindromo("Java")` | `false` |
| `contarPalavras("  Java é   legal  ")` | `3` |
| `contarPalavras("   ")` | `0` |
| `truncar("Spring Boot com Redis é rápido", 15)` | `Spring Boot...` |
| `saoAnagramas("amor", "roma")` | `true` |
| `frequencia("banana")` | `{a=3, b=1, n=2}` |

### Explicação

| Trecho | O que acontece |
|---|---|
| `Normalizer.normalize(texto, NFD)` | Separa cada letra acentuada em **letra + acento** (`ã` vira `a` e `~`) |
| `replaceAll("\\p{M}", "")` | Remove as marcas de acento (a categoria Unicode `M`), restando só as letras |
| `toLowerCase(Locale.ROOT)` | Minúsculas independentes do idioma da máquina |
| `replaceAll("[^a-z0-9]+", "-")` | Qualquer sequência que não seja letra ou dígito vira um único hífen |
| `replaceAll("^-+\|-+$", "")` | `^` e `$` ancoram o começo e o fim: remove hífens sobrando nas pontas |
| `email.indexOf('@')` e `substring` | Separa o usuário do domínio |
| `"*".repeat(n)` | Gera os asteriscos da máscara com o tamanho certo |
| `usuario.length() <= 2` | Evita mascarar de menos: nomes curtos ficam totalmente ocultos |
| `$1.***.***-$4` | Reaproveita os grupos 1 e 4 do regex e troca os do meio por `***` |
| `split("\\s+")` com `LIGACOES` | Quebra em palavras e mantém "da", "de", "e" em minúsculas |
| `new StringBuilder(limpo).reverse()` | Inverte o texto para comparar com o original (palíndromo) |
| `texto.strip()` com `isEmpty()` | Evita que `"   ".split(...)` conte uma "palavra" vazia |
| `substring(0, maximo - 3)` e `stripTrailing()` | Corta deixando espaço para as reticências e remove espaço no fim do corte |
| `toCharArray()`, `Arrays.sort`, `new String` | Ordena as letras: `amor` e `roma` viram `amor` |
| `mapa.merge(c, 1, Integer::sum)` | Conta cada caractere: soma 1 ou cria com 1 |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| O método "não faz nada" | O resultado não foi guardado (Strings são imutáveis) | `texto = texto.strip();` |
| `StringIndexOutOfBoundsException` | `charAt` ou `substring` com índice fora de `0..length()` | Conferir `length()` antes |
| `split(".")` devolve array vazio | `.` é regex ("qualquer caractere") | `split("\\.")` ou `Pattern.quote(".")` |
| `split("\|")` quebra em cada letra | `\|` é "ou" em regex | `split("\\\|")` |
| `split` perde campos vazios no final | Comportamento padrão (limite 0) | `split(",", -1)` |
| `replaceAll(".", "-")` troca tudo | `.` é regex | Usar `replace(".", "-")` |
| `replaceAll` com `$` na troca falha | `$` referencia grupos | `Matcher.quoteReplacement(...)` |
| `matches` dá `false` com o texto "contendo" o padrão | `matches` exige que a String **inteira** case | Usar `.*padrao.*` ou `Matcher.find()` |
| `trim()` não remove um espaço | Espaço Unicode ou não separável (`\u00a0`) | `strip()` e `replace('\u00a0', ' ')` |
| `toLowerCase()` se comporta diferente em outro computador | Depende do `Locale` padrão | `toLowerCase(Locale.ROOT)` |
| `String.format` imprime `3,14` em um lugar e `3.14` em outro | `Locale` padrão da máquina | Passar o `Locale` explicitamente |
| `String.format("%d", "texto")` falha | Marcador incompatível com o tipo | Conferir `%s`, `%d`, `%f` com os valores |
| `Arrays.sort` põe "Zebra" antes de "abelha" | Maiúsculas vêm antes na ordem natural | `String.CASE_INSENSITIVE_ORDER` |
| Palavras acentuadas no fim da lista ordenada | A ordem natural usa o código Unicode | `Collator` do idioma |
| `array.equals(outro)` dá `false` | Compara referências | `Arrays.equals(a, b)` |
| Imprimir um array mostra `[Ljava.lang.String;@...` | `toString` de array não mostra o conteúdo | `Arrays.toString(array)` |
| `new String[3]` tem elementos `null` | Elementos de objeto começam `null` | `Arrays.fill(array, "")` |
| `String.valueOf(null)` não compila ou dá `NullPointerException` | Escolhe a versão `char[]` | `String.valueOf((Object) null)` ou `Objects.toString` |
| `"".chars().allMatch(...)` dá `true` | `allMatch` em coleção vazia é verdadeiro | Checar `!texto.isEmpty()` |
| `NullPointerException` em qualquer método | A String é `null` | Checar `null` antes ou usar `"literal".equals(x)` |

---

## Boas práticas

- [x] Guardar sempre o retorno dos métodos (Strings são imutáveis)
- [x] Comparar conteúdo com `equals` e colocar o literal na frente
- [x] Verificar `null` e `isBlank()` antes de usar o texto
- [x] Preferir `strip()` a `trim()` em projetos novos
- [x] Usar `toLowerCase(Locale.ROOT)` e `toUpperCase(Locale.ROOT)` em comparações técnicas
- [x] Usar `replace` para texto literal e `replaceAll` só quando precisar de regex
- [x] Escapar caracteres especiais no `split` (`"\\."`, `"\\|"`) ou usar `Pattern.quote`
- [x] Usar `split(sep, -1)` quando campos vazios no final importam (CSV)
- [x] Compilar `Pattern` uma vez e reutilizar em laços, em vez de chamar `matches` milhares de vezes
- [x] Informar o `Locale` em `format`, `toLowerCase` e ordenação de textos para pessoas
- [x] Usar `Collator` para ordenar texto com acentos
- [x] Usar `StringBuilder` para montar texto em laços
- [x] Normalizar (`Normalizer`) antes de comparar textos de fontes diferentes
- [x] Validar e-mail e CPF com Bean Validation (`@Email`, `@Pattern`) em APIs Spring
- [x] Nunca montar SQL concatenando texto de usuário: usar parâmetros

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
String entrada = "  Ana.Silva  ";

entrada.trim();                                   // resultado perdido
entrada.toLowerCase();                            // resultado perdido
if (entrada == "ana.silva") { ... }               // compara referência

String[] partes = entrada.split(".");             // array vazio: "." é regex
String limpo = entrada.replaceAll(".", "");       // apaga TUDO

for (int i = 0; i <= entrada.length(); i++) {     // <= causa StringIndexOutOfBoundsException
    char c = entrada.charAt(i);
}

String saida = "";
for (String p : partes) {
    saida += p + ",";                             // milhares de Strings temporárias
}

String.format("%d", "10");                        // IllegalFormatConversionException
```

</details>

## Referências

- [Javadoc: classe `java.lang.String`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [Javadoc: sintaxe de `java.util.Formatter` (`String.format`)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Formatter.html)
- [Javadoc: `java.util.regex.Pattern` (sintaxe das expressões regulares)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html)
- [Javadoc: `java.text.Collator`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/Collator.html)
- [Javadoc: `java.text.Normalizer`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/text/Normalizer.html)
- [Dev.java: tutorial de Strings](https://dev.java/learn/numbers-strings/strings/)
- [Dev.java: expressões regulares](https://dev.java/learn/regex/)
- [Guia anterior deste repositório: String em Java](string.md)
