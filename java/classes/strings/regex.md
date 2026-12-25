# Expressões Regulares (Regex) em Java

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Pacote](https://img.shields.io/badge/java.util.regex-Pattern%20%7C%20Matcher-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica **o que é** uma expressão regular, **quando usar** e **quais funções do Java aceitam regex**. Os métodos `matches`, `replaceAll` e `split` da String aparecem em detalhe no guia [Métodos da classe String](metodos-string.md#expressões-regulares-matches-replaceall-e-split).

## Sumário

- [O que é uma expressão regular](#o-que-é-uma-expressão-regular)
- [Quando usar (e quando não usar)](#quando-usar-e-quando-não-usar)
- [Quais funções aceitam regex](#quais-funções-aceitam-regex)
- [Sintaxe essencial](#sintaxe-essencial)
- [Escapes em Java](#escapes-em-java)
- [Pattern e Matcher](#pattern-e-matcher)
- [Grupos e referências](#grupos-e-referências)
- [Guloso, preguiçoso e possessivo](#guloso-preguiçoso-e-possessivo)
- [Lookahead e lookbehind](#lookahead-e-lookbehind)
- [Flags](#flags)
- [Unicode e acentos](#unicode-e-acentos)
- [Padrões prontos](#padrões-prontos)
- [Desempenho e segurança](#desempenho-e-segurança)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Erros de sintaxe e exceções](#erros-de-sintaxe-e-exceções)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Ferramentas para testar](#ferramentas-para-testar)
- [Referências](#referências)

---

## O que é uma expressão regular

**Expressão regular** (*regex*, de *regular expression*) é um texto que descreve um **padrão** de outros textos. Em vez de procurar uma palavra exata, você descreve a **forma** do que procura: "três dígitos, um hífen e quatro dígitos", "qualquer sequência de letras seguida de `@`", "uma data no formato dd/mm/aaaa".

```java
"555-1234".matches("\\d{3}-\\d{4}");      // true:  três dígitos, hífen, quatro dígitos
"5551234".matches("\\d{3}-\\d{4}");       // false: falta o hífen
```

Uma regex responde a perguntas como:

| Pergunta | Exemplo |
|---|---|
| Este texto **tem o formato** esperado? (validar) | O CEP está no formato `99999-999`? |
| **Onde** aparece um padrão no texto? (procurar) | Quais e-mails existem neste parágrafo? |
| **Qual parte** do texto me interessa? (extrair) | Qual é o número do pedido nesta linha de log? |
| Como **trocar** tudo que segue um padrão? (substituir) | Remover tudo que não for dígito do telefone |
| Como **quebrar** o texto em um padrão complexo? (separar) | Separar por vírgula, ponto e vírgula ou espaços |

### Anatomia de uma regex

```text
\d{3}-\d{4}
│    │ │
│    │ └── \d{4}: quatro dígitos
│    └──── -:     um hífen literal
└───────── \d{3}: três dígitos
```

Uma regex mistura:

| Peça | Exemplo | Significado |
|---|---|---|
| **Literais** | `abc`, `-`, `@` | Casam com elas mesmas |
| **Classes de caracteres** | `\d`, `[aeiou]`, `.` | Casam com **um** caractere de um conjunto |
| **Quantificadores** | `+`, `*`, `{3}` | Dizem **quantas vezes** repetir |
| **Âncoras** | `^`, `$`, `\b` | Marcam **posições** (início, fim, limite de palavra) |
| **Grupos** | `( )` | Agrupam e **capturam** trechos |
| **Alternância** | `\|` | "Ou" |

> [!NOTE]
> Regex não é exclusiva do Java: existe em praticamente todas as linguagens e ferramentas (JavaScript, Python, `grep`, editores de código). A ideia é a mesma, mas há **diferenças de sintaxe** entre elas, os chamados *sabores* (*flavors*). Este guia trata do sabor do Java.

---

## Quando usar (e quando não usar)

### Use regex quando

| Situação | Exemplo |
|---|---|
| **Validar o formato** de um dado | CEP, CPF formatado, placa, hora, código de pedido |
| **Extrair** partes de um texto semiestruturado | Linhas de log, nomes de arquivo, mensagens |
| **Limpar** ou **normalizar** texto | Tirar não dígitos, colapsar espaços, remover acentos |
| **Substituir** com regras (não só texto fixo) | `17/12/2026` para `2026-12-17` |
| **Separar** por vários delimitadores | `"a, b;c  d"` em quatro partes |
| **Procurar várias ocorrências** de um padrão | Todos os e-mails de um texto |

### Não use regex quando

| Situação | Alternativa melhor |
|---|---|
| Procurar um **texto fixo** | `contains`, `indexOf`, `startsWith`, `endsWith`, `equals` |
| Trocar um **texto fixo** | `String.replace` |
| Separar por **um caractere simples** | `split` com o caractere escapado, ou `Pattern.quote` |
| Ler **HTML, XML ou JSON** | Um *parser* de verdade (Jsoup, Jackson, DOM). Esses formatos têm **estrutura aninhada**, que regex não consegue tratar com confiabilidade |
| Validar datas de verdade | `LocalDate.parse` (a regex não sabe que 31/02 não existe) |
| Validar e-mail "perfeito" | `@Email` do Bean Validation e confirmação por e-mail |
| Validar CPF e CNPJ | Regex só confere o **formato**; os dígitos verificadores exigem cálculo |
| Regras lógicas complexas | Código Java legível |

> [!TIP]
> Antes de escrever uma regex, pergunte: **um método simples da String resolve?** `"relatorio.pdf".endsWith(".pdf")` é mais claro, mais rápido e mais difícil de errar do que `matches(".*\\.pdf")`.

```mermaid
flowchart TD
    A["Preciso tratar um texto"] --> B{"O padrão é um texto fixo?"}
    B -->|"Sim"| C["contains, indexOf, replace,<br/>startsWith, endsWith"]
    B -->|"Não, tem formato variável"| D{"É HTML, XML ou JSON?"}
    D -->|"Sim"| E["Use um parser"]
    D -->|"Não"| F["Use regex"]
```

---

## Quais funções aceitam regex

Esta é a pergunta mais importante do dia a dia: **em que métodos o argumento é uma regex?** Alguns métodos parecem aceitar regex, mas tratam o argumento como texto comum, e é fonte de muitos erros.

### Resumo por classe

```mermaid
flowchart LR
    R["Regex em Java"] --> S["String<br/>matches, replaceAll,<br/>replaceFirst, split"]
    R --> P["Pattern e Matcher<br/>compile, find, group,<br/>results, replaceAll"]
    R --> C["Scanner<br/>useDelimiter, hasNext,<br/>findInLine, skip"]
    R --> F["Fluxos e NIO<br/>asPredicate, splitAsStream,<br/>getPathMatcher"]
    R --> W["Spring e Validation<br/>@Pattern, path variable,<br/>SpEL matches"]
```

### 1. Na classe `String`

| Método | Aceita regex? | O que faz |
|---|---|---|
| `matches(regex)` | **Sim** | A String **inteira** segue o padrão? |
| `replaceAll(regex, troca)` | **Sim** | Troca **todas** as ocorrências |
| `replaceFirst(regex, troca)` | **Sim** | Troca só a **primeira** |
| `split(regex)` e `split(regex, limite)` | **Sim** | Quebra o texto nas ocorrências |
| `splitWithDelimiters(regex, limite)` (Java 21) | **Sim** | Quebra **e mantém** os separadores no resultado |

```java
"12345".matches("\\d+");                              // true
"banana".replaceAll("[aeiou]", "*");                  // "b*n*n*"
"banana".replaceFirst("a", "A");                      // "bAnana"
"a, b;c  d".split("[,;\\s]+");                        // [a, b, c, d]
"a1b2c".splitWithDelimiters("\\d", 0);                // [a, 1, b, 2, c]
```

### 2. Nas classes `Pattern` e `Matcher`

É o conjunto completo, usado quando a regex é reutilizada, tem grupos ou há muitas ocorrências.

| Método | Faz |
|---|---|
| `Pattern.compile(regex)` e `compile(regex, flags)` | **Compila** a regex (a primeira coisa a fazer) |
| `Pattern.matches(regex, texto)` | Atalho: compila e testa o texto **inteiro** |
| `pattern.matcher(texto)` | Cria o `Matcher` para aplicar o padrão a um texto |
| `pattern.split(texto)` | Como `String.split`, com o padrão já compilado |
| `pattern.splitAsStream(texto)` | Separa e devolve um `Stream<String>` |
| `pattern.asPredicate()` | `Predicate` que testa se o texto **contém** o padrão |
| `pattern.asMatchPredicate()` | `Predicate` que testa se o texto **inteiro** segue o padrão (Java 11+) |
| `matcher.matches()` | O texto **inteiro** segue o padrão? |
| `matcher.find()` | Existe o padrão **em algum ponto**? (chame de novo para a próxima ocorrência) |
| `matcher.lookingAt()` | O texto **começa** com o padrão? |
| `matcher.group(...)`, `start()`, `end()` | Leem o que foi encontrado |
| `matcher.results()` | Todas as ocorrências como `Stream<MatchResult>` (Java 9+) |
| `matcher.replaceAll(...)`, `replaceFirst(...)` | Substituem (aceitam também uma função) |
| `matcher.appendReplacement(...)` e `appendTail(...)` | Substituição controlada, passo a passo |

### 3. Na classe `Scanner`

| Método | Faz |
|---|---|
| `useDelimiter(regex)` | Define o separador **como regex** |
| `hasNext(regex)` e `next(regex)` | O próximo item segue o padrão? / lê se seguir |
| `findInLine(regex)` | Procura o padrão na linha atual |
| `skip(regex)` | Pula o trecho que casar |

```java
Scanner sc = new Scanner("10, 20;30").useDelimiter("[,;]\\s*");
// lê 10, 20 e 30

new Scanner("pedido 15 total 99").findInLine("\\d+");     // "15"
new Scanner("abc 123").hasNext("\\d+");                   // false  (o próximo item é "abc")
```

### 4. Em fluxos de dados e arquivos

```java
Pattern vogal = Pattern.compile("[aeiou]");
Stream.of("sky", "java", "rhythm", "spring").filter(vogal.asPredicate()).toList();    // [java, spring]

Pattern.compile("[,;]").splitAsStream("a,b;c").toList();                              // [a, b, c]

// arquivos: o prefixo "regex:" faz o PathMatcher usar regex (o prefixo "glob:" usa curingas)
PathMatcher m = FileSystems.getDefault().getPathMatcher("regex:.*\\.java");
m.matches(Path.of("Main.java"));       // true
m.matches(Path.of("Main.txt"));        // false
```

### 5. No Spring e no Bean Validation

| Onde | Exemplo | Observação |
|---|---|---|
| **Bean Validation** | `@Pattern(regexp = "\\d{11}")` em um campo | O texto **inteiro** precisa casar, como em `matches` |
| **Variável de rota** do Spring MVC | `@GetMapping("/pedidos/{id:\\d+}")` | A rota só casa se `id` for numérico |
| **SpEL** (Spring Expression Language) | `#{ 'texto' matches '\\d+' }` | Operador `matches` |
| **Spring Security** | `RegexRequestMatcher` | Protege rotas por regex |

```java
public record UsuarioRequest(
        @NotBlank String nome,
        @Pattern(regexp = "\\d{11}", message = "CPF deve ter 11 dígitos") String cpf) { }

@GetMapping("/pedidos/{id:\\d+}")
public PedidoResponse buscar(@PathVariable Long id) { ... }
```

### 6. Em bancos de dados

Cada banco tem seu operador (`~` no PostgreSQL, `REGEXP` no MySQL), com sintaxe que **pode diferir** da do Java. Consultas com regex normalmente também **não usam índices**.

### Métodos que NÃO aceitam regex

| Método | Argumento é tratado como... | Comentário |
|---|---|---|
| `String.replace(a, b)` | Texto **literal** | Por isso `"a.b".replace(".", "-")` dá `a-b` |
| `String.contains`, `indexOf`, `lastIndexOf` | Texto literal | `"a.b".contains(".")` é `true` |
| `startsWith`, `endsWith`, `equals`, `compareTo` | Texto literal | |
| `String.join`, `repeat`, `strip`, `trim` | Não têm padrão | |
| `StringBuilder.replace`, `indexOf`, `delete` | Posições e texto literal | |
| `StringTokenizer` | Um **conjunto de caracteres** separadores | `new StringTokenizer("a.b,c", ".,")` usa `.` e `,` como separadores simples |

```java
"a.b".replace(".", "-");         // "a-b"   (literal)
"a.b".replaceAll(".", "-");      // "---"   (regex: o "." é "qualquer caractere")
"a.b".contains(".");             // true
"a.b".indexOf(".");              // 1
```

### Padrões que parecem regex, mas não são

| Padrão | Onde aparece | Sintaxe |
|---|---|---|
| `*.java` | `glob:` em `getPathMatcher`, terminal | **Glob** (curingas de arquivo) |
| `/api/**` | Rotas do Spring e Spring Security (Ant-style) | Curingas de caminho |
| `nome LIKE 'Ana%'` | SQL | `%` e `_` do SQL |
| `dd/MM/yyyy` | `DateTimeFormatter` | Padrão de data |
| `#,##0.00` | `DecimalFormat` | Padrão numérico |
| `%s`, `%d` | `String.format` | Formatação |

---

## Sintaxe essencial

### Caracteres especiais (metacaracteres)

Estes caracteres têm **significado próprio** na regex. Para casar com eles **literalmente**, é preciso escapá-los com `\`:

```text
.  ^  $  *  +  ?  (  )  [  ]  {  }  |  \
```

### Classes de caracteres

Casam com **um** caractere de um conjunto.

| Padrão | Casa com | Exemplo |
|---|---|---|
| `.` | Qualquer caractere (menos quebra de linha) | `a.c` casa com `abc`, `a-c` |
| `[abc]` | Um dos caracteres listados | `[aeiou]` casa com uma vogal |
| `[^abc]` | Qualquer um **menos** os listados | `[^aeiou]` casa com uma não vogal |
| `[a-z]` | Um caractere do intervalo | `[a-zA-Z0-9]` |
| `\d` | Dígito (`0` a `9`) | `\d+` casa com `2026` |
| `\D` | **Não** dígito | |
| `\w` | Letra **sem acento**, dígito ou `_` | `\w+` casa com `ana_1` |
| `\W` | O oposto de `\w` | |
| `\s` | Espaço em branco (espaço, tab, quebra de linha) | |
| `\S` | O oposto de `\s` | |
| `\R` | Qualquer quebra de linha (`\n`, `\r\n`) | `texto.split("\\R")` |
| `\p{L}` | Qualquer **letra**, com acento | `\p{L}+` casa com `Ação` |
| `\p{Lu}` | Letra maiúscula | |
| `\p{Punct}` | Pontuação | |
| `\p{M}` | Marca de acento combinante | Usada para remover acentos |

```java
todos("[aeiou]", "banana");        // [a, a, a]
todos("[^aeiou]", "banana");       // [b, n, n]
todos("\\d+", "a1b22c333");        // [1, 22, 333]
```

(`todos` é uma função auxiliar que lista todas as ocorrências; sua definição está em [Pattern e Matcher](#pattern-e-matcher).)

### Quantificadores

Dizem **quantas vezes** o item anterior se repete.

| Quantificador | Significado | Exemplo |
|---|---|---|
| `*` | Zero ou mais | `ab*` casa com `a`, `ab`, `abbb` |
| `+` | Um ou mais | `\d+` |
| `?` | Zero ou um (opcional) | `colou?r` casa com `color` e `colour` |
| `{n}` | Exatamente `n` | `\d{3}` |
| `{n,}` | No mínimo `n` | `a{2,}` |
| `{n,m}` | De `n` a `m` | `a{1,3}` |

```java
"color".matches("colou?r");       // true
"colour".matches("colou?r");      // true
"aaa".matches("a{2}");            // false (exatamente 2, e a String tem 3)
"aaa".matches("a{2,}");           // true
"".matches("a*");                 // true
"".matches("a+");                 // false
```

### Âncoras e limites

Não consomem caracteres: marcam **posições**.

| Âncora | Posição |
|---|---|
| `^` | Início do texto (ou de cada linha com `MULTILINE`) |
| `$` | Fim do texto (ou de cada linha com `MULTILINE`) |
| `\b` | Limite de palavra (entre `\w` e não `\w`) |
| `\B` | Onde **não** há limite de palavra |

```java
"java javascript".replaceAll("\\bjava\\b", "X");      // "X javascript" (só a palavra inteira)
```

> [!NOTE]
> Em `matches`, o texto **inteiro** já precisa casar, então `^` e `$` são desnecessários. Eles importam no `find`, em que o padrão pode aparecer em qualquer ponto.

### Alternância: "ou"

```java
"sim".matches("sim|não");                 // true
"sima".matches("sim|não");                // false
"cachorros".matches("(gato|cachorro)s?");   // true
```

O `|` tem a **menor precedência**: `sim|não` significa "`sim` inteiro ou `não` inteiro". Use parênteses para limitar o "ou": `(gato|cachorro)s?`.

---

## Escapes em Java

Em Java, a regex vive dentro de uma **String**, e a barra invertida já é o caractere de escape da String. Por isso, cada `\` da regex precisa ser **dobrado**:

| Regex | Escrita na String Java |
|---|---|
| `\d` | `"\\d"` |
| `\.` (ponto literal) | `"\\."` |
| `\\` (uma barra literal) | `"\\\\"` |
| `\(` (parêntese literal) | `"\\("` |

```java
"2026".matches("\\d{4}");                // regex: \d{4}
"a.b".matches("a\\.b");                  // regex: a\.b  (ponto literal)
"C:\\Users".matches("C:\\\\Users");      // regex: C:\\Users  (barra literal)
```

Dentro de **text blocks** a regra é a mesma. Já em *classes de caracteres* (`[...]`) vários símbolos perdem o significado especial: `[.]` casa com um ponto, sem precisar de `\\.`.

### Tratar texto como literal: `Pattern.quote`

Quando o texto vem de uma variável (do usuário, por exemplo) e **não** deve ser interpretado como regex:

```java
String separador = ".";
"a.b".split(Pattern.quote(separador));        // [a, b]
Pattern.quote("a.b");                          // \Qa.b\E   (tudo entre \Q e \E é literal)
```

### Texto de substituição: `Matcher.quoteReplacement`

No texto de troca do `replaceAll`, `$` e `\` também têm significado (`$1` é o grupo 1). Para usar literalmente:

```java
"preço".replaceAll("ç", Matcher.quoteReplacement("$"));       // "pre$o"
"x".replaceAll("x", "$");                                      // IllegalArgumentException: Illegal group reference
```

---

## Pattern e Matcher

Os métodos da String (`matches`, `replaceAll`, `split`) compilam a regex **a cada chamada**. Para usos repetidos, com grupos ou várias ocorrências, use diretamente `Pattern` e `Matcher`:

```mermaid
flowchart LR
    A["String regex"] -->|"Pattern.compile"| B["Pattern<br/>(regex compilada)"]
    B -->|"pattern.matcher(texto)"| C["Matcher<br/>(aplica ao texto)"]
    C --> D["matches / find / lookingAt"]
    D --> E["group, start, end,<br/>replaceAll, results"]
```

| Classe | Papel | Pode ser compartilhada entre threads? |
|---|---|---|
| `Pattern` | A regex **compilada** (imutável) | **Sim**: guarde em `static final` |
| `Matcher` | O **estado** da busca em um texto | **Não**: crie um por uso |

### `matches`, `find` e `lookingAt`

Três perguntas diferentes sobre o mesmo texto:

```java
Pattern p = Pattern.compile("\\d+");

p.matcher("123abc").matches();      // false: o texto INTEIRO precisa casar
p.matcher("123abc").lookingAt();    // true:  o texto COMEÇA com o padrão
p.matcher("123abc").find();         // true:  o padrão aparece EM ALGUM PONTO
```

| Método | Pergunta |
|---|---|
| `matches()` | O texto **inteiro** segue o padrão? |
| `lookingAt()` | O texto **começa** com o padrão? |
| `find()` | O padrão **aparece** em algum lugar? (e, chamado de novo, procura a próxima ocorrência) |

### Percorrendo todas as ocorrências

```java
Matcher m = Pattern.compile("(\\d{2})/(\\d{2})/(\\d{4})").matcher("Hoje é 17/12/2026 e amanhã 18/12/2026.");

while (m.find()) {
    System.out.println(m.group() + " | dia " + m.group(1) + " | início " + m.start() + " | fim " + m.end());
}
```

```text
17/12/2026 | dia 17 | início 7 | fim 17
18/12/2026 | dia 18 | início 27 | fim 37
```

| Método | Devolve |
|---|---|
| `group()` ou `group(0)` | O trecho inteiro encontrado |
| `group(n)` | O trecho capturado pelo grupo `n` |
| `group("nome")` | O trecho do grupo nomeado |
| `start()` e `end()` | Posição inicial e final (fim exclusivo) |
| `groupCount()` | Quantos grupos o padrão tem |

### Todas as ocorrências como lista (`results`)

```java
Pattern.compile("\\d+").matcher("a1b22c333").results()
        .map(MatchResult::group)
        .toList();                         // [1, 22, 333]

Pattern.compile("\\d+").matcher("abc 123 def 45").results()
        .mapToInt(r -> Integer.parseInt(r.group()))
        .sum();                            // 168
```

### Função auxiliar usada nos exemplos

Em vários exemplos deste guia, `todos(regex, texto)` lista todas as ocorrências de um padrão:

```java
static List<String> todos(String regex, String texto) {
    Matcher m = Pattern.compile(regex).matcher(texto);
    List<String> encontrados = new ArrayList<>();
    while (m.find()) {
        encontrados.add(m.group());
    }
    return encontrados;
}

todos("\\d+", "a1b22c333");       // [1, 22, 333]
```

### Substituição com função

```java
Pattern.compile("\\d+").matcher("a1b22").replaceAll(r -> String.valueOf(Integer.parseInt(r.group()) * 2));
// "a2b44"

// modelo de texto com {chaves}
Map<String, String> valores = Map.of("nome", "Ana", "id", "15");
Pattern.compile("\\{(\\w+)}").matcher("Olá {nome}, pedido {id}")
        .replaceAll(r -> valores.get(r.group(1)));
// "Olá Ana, pedido 15"
```

Para controle total (por exemplo, em versões antigas ou com `StringBuilder`):

```java
StringBuilder sb = new StringBuilder();
Matcher m = Pattern.compile("\\d+").matcher("a1b22c");
while (m.find()) {
    m.appendReplacement(sb, "<" + m.group() + ">");
}
m.appendTail(sb);
// "a<1>b<22>c"
```

### Reaproveitar o `Pattern`

```java
public class Validador {

    private static final Pattern CEP = Pattern.compile("\\d{5}-\\d{3}");      // compilado uma vez

    public static boolean cepValido(String texto) {
        return texto != null && CEP.matcher(texto).matches();
    }
}
```

---

## Grupos e referências

### Grupos de captura `( )`

Os parênteses fazem duas coisas: **agrupam** (para quantificar ou alternar) e **capturam** o trecho para uso posterior. Os grupos são numerados pela ordem do **parêntese de abertura**: `group(1)`, `group(2)`...

### Grupos nomeados `(?<nome>...)`

Mais legíveis que números:

```java
Matcher n = Pattern.compile("(?<dia>\\d{2})/(?<mes>\\d{2})/(?<ano>\\d{4})").matcher("17/12/2026");
if (n.matches()) {
    n.group("ano") + "-" + n.group("mes") + "-" + n.group("dia");      // "2026-12-17"
}
```

### Grupos que não capturam `(?:...)`

Agrupam sem guardar o trecho (e sem ocupar um número de grupo):

```java
Matcher m = Pattern.compile("(?:ab)+(c)").matcher("ababc");
m.find();
m.groupCount();     // 1  (só o (c) é capturado)
m.group(1);         // "c"
```

### Usar os grupos na substituição

No `replaceAll`, `$1`, `$2`... (ou `${nome}`) inserem os grupos capturados, e `$0` é o trecho inteiro:

```java
"2026-12-17".replaceAll("(\\d{4})-(\\d{2})-(\\d{2})", "$3/$2/$1");          // "17/12/2026"
"ab".replaceAll("\\w", "[$0]");                                              // "[a][b]"
"17/12".replaceAll("(?<d>\\d{2})/(?<m>\\d{2})", "${m}-${d}");                // "12-17"
"x".replaceAll("x", "$1");                                                   // IndexOutOfBoundsException: No group 1
```

### Referência ao que já foi capturado (`\1`)

Dentro da própria regex, `\1` repete **o mesmo texto** capturado pelo grupo 1. Serve para achar repetições:

```java
todos("(\\w)\\1", "aabbcd 11");                            // [aa, bb, 11]  (letra seguida dela mesma)
todos("\\b(\\w+)\\s+\\1\\b", "Eu quero quero café e e pão");   // [quero quero, e e]  (palavras repetidas)
```

Com grupo nomeado, a referência é `\k<nome>`.

---

## Guloso, preguiçoso e possessivo

Os quantificadores (`*`, `+`, `?`, `{n,m}`) são, por padrão, **gulosos**: pegam o **máximo** possível. É a maior fonte de resultados inesperados.

```java
String html = "<b>negrito</b><i>it</i>";

todos("<.+>", html);        // [<b>negrito</b><i>it</i>]       guloso: do primeiro < ao último >
todos("<.+?>", html);       // [<b>, </b>, <i>, </i>]           preguiçoso: o mínimo possível
todos("<[^>]+>", html);     // [<b>, </b>, <i>, </i>]           classe negada: "tudo que não seja >"
```

| Tipo | Sintaxe | Comportamento |
|---|---|---|
| **Guloso** (*greedy*) | `*`, `+`, `?`, `{n,m}` | Pega o máximo e volta atrás (*backtracking*) se precisar |
| **Preguiçoso** (*lazy*) | `*?`, `+?`, `??`, `{n,m}?` | Pega o mínimo e avança só se precisar |
| **Possessivo** | `*+`, `++`, `?+`, `{n,m}+` | Pega o máximo e **nunca devolve** (sem *backtracking*) |

```java
Pattern.compile("a+a").matcher("aaa").find();       // true  (o guloso devolve um 'a' para o segundo funcionar)
Pattern.compile("a++a").matcher("aaa").find();      // false (o possessivo não devolve nada)
```

> [!TIP]
> Para "tudo até um delimitador", a **classe negada** (`[^>]+`, `[^"]*`) costuma ser melhor do que `.+?`: é mais clara e mais rápida.

---

## Lookahead e lookbehind

São verificações de **contexto** que **não consomem** caracteres: o trecho olhado não entra no resultado.

| Sintaxe | Nome | Significa |
|---|---|---|
| `X(?=Y)` | Lookahead positivo | `X` **seguido de** `Y` |
| `X(?!Y)` | Lookahead negativo | `X` **não seguido de** `Y` |
| `(?<=Y)X` | Lookbehind positivo | `X` **precedido por** `Y` |
| `(?<!Y)X` | Lookbehind negativo | `X` **não precedido por** `Y` |

```java
todos("\\d+(?=%)", "50% de 200 e 30%");              // [50, 30]   (números seguidos de %; o % não entra)
todos("(?<=R\\$)\\d+", "R$100 e US$50 e R$7");       // [100, 7]   (números precedidos de R$)
todos("(?<!\\$)\\b\\d+", "R$100 e 50");              // [50]       (número não precedido de $)
```

### Validar várias condições de uma vez (senha)

Vários lookaheads em sequência, todos a partir do início, exigem **todas** as condições:

```java
String senha = "^(?=.*[a-z])(?=.*[A-Z])(?=.*\\d)(?=.*[^\\w\\s]).{8,}$";
//               minúscula  maiúscula   dígito    símbolo        8+ caracteres

"Abcdef1!".matches(senha);     // true
"abcdef1!".matches(senha);     // false (sem maiúscula)
"ABCDEF1!".matches(senha);     // false (sem minúscula)
"Abcdefg!".matches(senha);     // false (sem dígito)
"Abcdef12".matches(senha);     // false (sem símbolo)
"Ab1!".matches(senha);         // false (menos de 8 caracteres)
```

### Separar sem consumir nada

Um `split` com lookaround quebra em **posições**, sem perder caracteres:

```java
"camelCaseStringHttp".split("(?<=[a-z])(?=[A-Z])");     // [camel, Case, String, Http]

"camelCaseString".replaceAll("([a-z])([A-Z])", "$1_$2").toLowerCase();    // "camel_case_string"

"1234567".replaceAll("\\B(?=(\\d{3})+(?!\\d))", ".");   // "1.234.567"  (separador de milhar)
```

---

## Flags

Flags mudam o **comportamento** da regex. Podem ser passadas ao `Pattern.compile` ou escritas **dentro** da regex.

| Constante em `Pattern` | Inline | Efeito |
|---|---|---|
| `CASE_INSENSITIVE` | `(?i)` | Ignora maiúsculas e minúsculas |
| `MULTILINE` | `(?m)` | `^` e `$` valem para **cada linha** |
| `DOTALL` | `(?s)` | O `.` passa a casar também com **quebra de linha** |
| `COMMENTS` | `(?x)` | Ignora espaços e permite comentários `#` na regex |
| `UNICODE_CASE` | `(?u)` | Ignorar caixa também para letras acentuadas |
| `UNICODE_CHARACTER_CLASS` | `(?U)` | `\w`, `\d`, `\b` etc. passam a entender Unicode |
| `LITERAL` | | Trata a regex inteira como texto literal |

```java
"JAVA".matches("(?i)java");                                                       // true
Pattern.compile("java", Pattern.CASE_INSENSITIVE).matcher("Aprendo JAVA").find(); // true

// MULTILINE: ^ vale para cada linha
Pattern.compile("^\\w+", Pattern.MULTILINE).matcher("um dois\ntres quatro\ncinco").results()
        .map(MatchResult::group).toList();                    // [um, tres, cinco]
Pattern.compile("^\\w+").matcher("um dois\ntres quatro").results()
        .map(MatchResult::group).toList();                    // [um]   (sem MULTILINE: só o início do texto)

// DOTALL: o "." atravessa linhas
Pattern.compile("a.b").matcher("a\nb").find();                        // false
Pattern.compile("a.b", Pattern.DOTALL).matcher("a\nb").find();        // true

// várias flags juntas
Pattern.compile("java", Pattern.CASE_INSENSITIVE | Pattern.MULTILINE);
```

### Regex comentada (`COMMENTS`)

Com `COMMENTS`, regex longas ganham espaços e comentários, e ficam legíveis:

```java
Pattern telefone = Pattern.compile("""
        (\\d{3})   # três dígitos
        -          # hífen
        (\\d{4})   # quatro dígitos
        """, Pattern.COMMENTS);

telefone.matcher("555-1234").matches();      // true
```

---

## Unicode e acentos

Por padrão, `\w`, `[a-z]` e `\b` entendem **só letras ASCII**, e letras acentuadas **não** casam:

```java
"ação".matches("\\w+");                              // false
"ação".matches("[a-z]+");                            // false
"ação".matches("\\p{L}+");                           // true   (\p{L}: qualquer letra Unicode)
"ação".matches("[A-Za-zÀ-ÿ]+");                      // true   (intervalo que inclui acentos latinos)
"ação".matches("(?U)\\w+");                          // true   (flag UNICODE_CHARACTER_CLASS)
Pattern.compile("\\w+", Pattern.UNICODE_CHARACTER_CLASS).matcher("ação").matches();   // true
```

| Quero casar... | Use |
|---|---|
| Letras com acento | `\p{L}` |
| Letras maiúsculas | `\p{Lu}` |
| Pontuação | `\p{Punct}` |
| Apenas letras ASCII | `[A-Za-z]` ou `\p{Alpha}` |
| `\w`, `\d` e `\b` com Unicode | Flag `(?U)` |

### Remover acentos

```java
String semAcento = Normalizer.normalize("coração", Normalizer.Form.NFD)   // separa a letra do acento
        .replaceAll("\\p{M}", "");                                         // remove as marcas de acento
// "coracao"
```

---

## Padrões prontos

Todos testados com `matches` (o texto inteiro precisa casar).

| Objetivo | Regex (na String Java) | Casa | Não casa |
|---|---|---|---|
| Só dígitos | `\\d+` | `12345` | `12a45` |
| CEP | `\\d{5}-\\d{3}` | `95800-000` | `95800000` |
| CPF formatado | `\\d{3}\\.\\d{3}\\.\\d{3}-\\d{2}` | `123.456.789-01` | `12345678901` |
| CNPJ formatado | `\\d{2}\\.\\d{3}\\.\\d{3}/\\d{4}-\\d{2}` | `12.345.678/0001-95` | `12345678000195` |
| Telefone (com ou sem DDD formatado) | `\\(?\\d{2}\\)?\\s?9?\\d{4}-?\\d{4}` | `(51) 99999-1234`, `51999991234`, `(51) 3333-4444` | `1234` |
| E-mail (simples) | `[\\w.+-]+@[\\w-]+(\\.[\\w-]+)+` | `ana@exemplo.com`, `ana.silva+x@mail.exemplo.com.br` | `ana@`, `@exemplo.com`, `ana@exemplo` |
| Data dd/MM/aaaa | `(0[1-9]\|[12]\\d\|3[01])/(0[1-9]\|1[0-2])/\\d{4}` | `17/12/2026` | `32/12/2026`, `17/13/2026` |
| Hora HH:mm | `([01]\\d\|2[0-3]):[0-5]\\d` | `09:30`, `23:59` | `24:00`, `9:30` |
| Placa Mercosul | `[A-Z]{3}\\d[A-Z]\\d{2}` | `BRA2E19` | `ABC1234` |
| Placa antiga (com ou sem hífen) | `[A-Z]{3}-?\\d{4}` | `ABC-1234`, `ABC1234` | |
| Cor hexadecimal | `#[0-9a-fA-F]{6}` | `#1a2B3c` | `#12345` |
| URL http ou https | `https?://[\\w.-]+(:\\d+)?(/\\S*)?` | `https://exemplo.com`, `http://localhost:8080/api/v1?x=1` | `ftp://x.com`, `exemplo.com` |
| IPv4 | `((25[0-5]\|2[0-4]\\d\|1?\\d?\\d)\\.){3}(25[0-5]\|2[0-4]\\d\|1?\\d?\\d)` | `192.168.0.1`, `255.255.255.255` | `256.1.1.1`, `1.2.3` |
| Nome (letras e espaços simples) | `\\p{L}+( \\p{L}+)*` | `Maria da Silva`, `João` | `Ana 2`, `Ana  Silva` |
| Slug de URL | `[a-z0-9]+(-[a-z0-9]+)*` | `meu-slug-1` | `Meu-Slug`, `-x`, `a--b` |
| Usuário (3 a 20 caracteres) | `[\\w-]{3,20}` | `ana_01` | `ab`, `nome com espaço` |

Receitas de **limpeza e extração**:

| Objetivo | Código | Resultado |
|---|---|---|
| Deixar só dígitos | `"(51) 99999-1234".replaceAll("\\D", "")` | `51999991234` |
| Colapsar espaços | `"  a   b ".strip().replaceAll("\\s+", " ")` | `a b` |
| Mascarar CPF | `"123.456.789-01".replaceAll("\\d(?=(?:\\D*\\d){2})", "*")` | `***.***.***-01` |
| Achar e-mails em um texto | `[\\w.+-]+@[\\w-]+(\\.[\\w-]+)+` com `find()` | `[ana@exemplo.com, bia.silva@mail.com.br]` |
| Contar palavras com acento | `\\p{L}+` com `find()` em `"Olá, mundo! Java 21 é ótimo."` | 5 palavras |
| Separar linhas | `texto.split("\\R")` | Funciona com `\n` e `\r\n` |

> [!WARNING]
> Estas regex validam o **formato**, e não o **significado**. A data `31/02/2026` passa na regex de data, e `123.456.789-01` passa na de CPF mesmo com dígito verificador inválido. Para datas, use `LocalDate.parse`; para CPF e CNPJ, calcule os dígitos verificadores. A regex de e-mail é só uma triagem contra erros de digitação.

---

## Desempenho e segurança

### Compile uma vez

`String.matches`, `replaceAll` e `split` compilam a regex **a cada chamada**. Em laços e em código chamado muitas vezes, compile uma única vez:

```java
// Ruim: recompila a regex a cada linha
for (String linha : linhas) {
    if (linha.matches("\\d{5}-\\d{3}")) { ... }
}

// Bom: Pattern compilado uma vez e reutilizado
private static final Pattern CEP = Pattern.compile("\\d{5}-\\d{3}");

for (String linha : linhas) {
    if (CEP.matcher(linha).matches()) { ... }
}
```

| Objeto | Thread-safe? |
|---|---|
| `Pattern` | **Sim** (pode ser `static final`) |
| `Matcher` | **Não** (crie um novo por texto e por thread) |

### Backtracking catastrófico (ReDoS)

Certas regex, aplicadas a certos textos, levam um tempo **enorme**: o motor testa uma quantidade explosiva de combinações. Se o texto vem de um usuário, isso vira um **ataque de negação de serviço** (*ReDoS*): uma entrada curta e maliciosa trava uma thread do servidor.

Os ingredientes costumam ser **quantificadores aninhados** ou **alternativas que se sobrepõem**, seguidos de algo que falha no fim, como em `(a+)+b`, `(.*a){12}` e `(a|aa)+$`.

O Java atual (testado no 21) já protege alguns casos clássicos, como `(a+)+b`, mas **não todos**. Medição de um padrão que ainda degrada, sobre uma entrada de poucos caracteres:

```java
Pattern.compile("(.*a){12}").matcher("a".repeat(n) + "c").matches();
```

| Tamanho da entrada (`n`) | Tempo (uma execução de teste, Java 21) |
|---|---|
| 20 | ~90 ms |
| 24 | ~170 ms |
| 26 | ~400 ms |
| 28 | ~1.050 ms |
| 30 | ~2.600 ms |

Uma entrada de **31 caracteres** já ocupa uma thread por segundos, e cada caractere a mais piora. Para comparação, um padrão linear como `a+b` processa uma entrada de **100 mil** caracteres em poucos milissegundos.

> [!NOTE]
> Os tempos variam com o computador e a versão do Java. O que importa é a **forma da curva**: um padrão problemático explode com entradas minúsculas.

### Como se proteger

| Medida | Como |
|---|---|
| **Limitar o tamanho da entrada** antes da regex | `@Size(max = 100)` junto com `@Pattern`, ou `if (texto.length() > 100) rejeitar` |
| **Evitar quantificadores aninhados** | Evite `(x+)+`, `(x*)*`, `(.*x){n}` |
| **Evitar alternativas sobrepostas** | `(a\|aa)+`, `(a\|a)+` |
| **Preferir classes específicas** | `[^"]*` em vez de `.*` |
| **Usar possessivos ou grupos atômicos** quando o significado permitir | `a++`, `(?>...)` |
| **Ancorar o padrão** | `^...$`, para não tentar a partir de cada posição |
| **Testar com entradas longas e "quase certas"** | Um texto que casa quase até o fim e falha no último caractere |
| **Impor um prazo máximo** | O Java não tem *timeout* nativo, mas é possível limitar com um `CharSequence` que confere o tempo |

O truque do prazo: o `Matcher` lê o texto por `charAt`, então um `CharSequence` que lança exceção quando o tempo acaba interrompe a regex:

```java
final class ComPrazo implements CharSequence {
    private final CharSequence texto;
    private final long limiteNanos;

    ComPrazo(CharSequence texto, long prazoMs) {
        this.texto = texto;
        this.limiteNanos = System.nanoTime() + prazoMs * 1_000_000;
    }

    @Override public char charAt(int i) {
        if (System.nanoTime() > limiteNanos) {
            throw new IllegalStateException("Regex excedeu o prazo");
        }
        return texto.charAt(i);
    }
    @Override public int length() { return texto.length(); }
    @Override public CharSequence subSequence(int a, int b) {
        return new ComPrazo(texto.subSequence(a, b), (limiteNanos - System.nanoTime()) / 1_000_000);
    }
    @Override public String toString() { return texto.toString(); }
}

Pattern p = Pattern.compile("(.*a){12}");
p.matcher(new ComPrazo("a".repeat(30) + "c", 300)).matches();
// IllegalStateException: Regex excedeu o prazo   (após cerca de 300 ms)
```

---

## Exemplo completo explicado

Analisar um arquivo de **log** do Spring Boot: extrair data, hora, nível, thread, classe e mensagem de cada linha; contar linhas por nível; descobrir quais pedidos tiveram erro.

Linhas de entrada:

```text
2026-12-17 10:15:32 INFO  [http-nio-8080-exec-1] c.e.loja.PedidoService - Pedido #1523 criado por ana@exemplo.com
2026-12-17 10:15:40 WARN  [http-nio-8080-exec-2] c.e.loja.EstoqueService - Estoque baixo: produto 77 (restam 3)
2026-12-17 10:16:02 ERROR [http-nio-8080-exec-1] c.e.loja.PedidoService - Falha ao processar pedido #1523: timeout após 5000 ms
linha inválida sem formato
2026-12-17 10:17:11 ERROR [scheduling-1] c.e.loja.RelatorioJob - Falha ao gerar relatório do pedido #1601: arquivo bloqueado
```

Código:

```java
import java.util.*;
import java.util.regex.*;

public class AnalisadorLog {

    private static final Pattern LOG = Pattern.compile(
            "^(?<data>\\d{4}-\\d{2}-\\d{2}) (?<hora>\\d{2}:\\d{2}:\\d{2}) "
          + "(?<nivel>[A-Z]+)\\s+\\[(?<thread>[^\\]]+)] "
          + "(?<logger>[\\w.]+) - (?<msg>.*)$");

    private static final Pattern PEDIDO = Pattern.compile("pedido #(\\d+)", Pattern.CASE_INSENSITIVE);

    public static void analisar(List<String> linhas) {
        Map<String, Integer> porNivel = new TreeMap<>();
        Set<String> pedidosComErro = new TreeSet<>();
        int invalidas = 0;

        for (String linha : linhas) {
            Matcher m = LOG.matcher(linha);
            if (!m.matches()) {
                invalidas++;
                continue;
            }

            porNivel.merge(m.group("nivel"), 1, Integer::sum);
            System.out.println(m.group("hora") + " | " + m.group("nivel") + " | "
                    + m.group("logger") + " | " + m.group("msg"));

            if (m.group("nivel").equals("ERROR")) {
                Matcher pedido = PEDIDO.matcher(m.group("msg"));
                if (pedido.find()) {
                    pedidosComErro.add(pedido.group(1));
                }
            }
        }

        System.out.println("Por nível: " + porNivel);
        System.out.println("Pedidos com erro: " + pedidosComErro);
        System.out.println("Linhas inválidas: " + invalidas);
    }
}
```

Saída:

```text
10:15:32 | INFO | c.e.loja.PedidoService | Pedido #1523 criado por ana@exemplo.com
10:15:40 | WARN | c.e.loja.EstoqueService | Estoque baixo: produto 77 (restam 3)
10:16:02 | ERROR | c.e.loja.PedidoService | Falha ao processar pedido #1523: timeout após 5000 ms
10:17:11 | ERROR | c.e.loja.RelatorioJob | Falha ao gerar relatório do pedido #1601: arquivo bloqueado
Por nível: {ERROR=2, INFO=1, WARN=1}
Pedidos com erro: [1523, 1601]
Linhas inválidas: 1
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `private static final Pattern LOG` | Regex compilada **uma vez** e reutilizada em todas as linhas |
| `(?<data>\\d{4}-\\d{2}-\\d{2})` | Grupo **nomeado** com a data; o código lê `m.group("data")` em vez de um número |
| `(?<nivel>[A-Z]+)\\s+` | O nível (`INFO`, `WARN`, `ERROR`) e **um ou mais** espaços, pois o Spring alinha o nível com espaços |
| `\\[(?<thread>[^\\]]+)]` | Colchete literal, depois "tudo que não seja `]`" (classe negada), depois o colchete de fechamento |
| `(?<logger>[\\w.]+) - ` | Nome da classe (letras, dígitos, `_` e pontos) e o separador ` - ` |
| `(?<msg>.*)$` | O resto da linha é a mensagem |
| `^...$` com `matches()` | A linha **inteira** precisa seguir o formato; o que não segue é contado como inválido |
| `Pattern.CASE_INSENSITIVE` em `PEDIDO` | Acha "Pedido" e "pedido" |
| `pedido #(\\d+)` | O grupo 1 captura só o **número** do pedido |
| `pedido.find()` | Procura o padrão **no meio** da mensagem (não precisa casar a mensagem toda) |
| `Set` (`TreeSet`) | O pedido 1523 aparece duas vezes nos logs, mas o `Set` guarda uma só vez |

---

## Erros de sintaxe e exceções

Uma regex inválida lança `PatternSyntaxException` **ao compilar** (em `Pattern.compile` ou na primeira chamada de `matches`, `replaceAll` ou `split`).

| Regex | Problema | Descrição da exceção |
|---|---|---|
| `[a-` | Colchete não fechado | `Illegal character range` |
| `a(` | Parêntese não fechado | `Unclosed group` |
| `(abc` | Parêntese não fechado | `Unclosed group near index 4` |
| `*a` | Quantificador sem nada antes | `Dangling meta character '*'` |
| `a{2` | Chave não fechada | `Unclosed counted closure` |
| `\` | Barra no fim | `Unescaped trailing backslash` |

Outros erros comuns em tempo de execução:

| Situação | Exceção |
|---|---|
| `matcher.group()` sem um `find()` ou `matches()` bem-sucedido antes | `IllegalStateException: No match found` |
| `matcher.group(2)` com um grupo só | `IndexOutOfBoundsException: No group 2` |
| `replaceAll("x", "$1")` sem grupo 1 | `IndexOutOfBoundsException: No group 1` |
| `replaceAll("x", "$")` | `IllegalArgumentException: Illegal group reference` |

```java
Matcher m = Pattern.compile("a").matcher("b");
m.group();                  // IllegalStateException: No match found  (faltou chamar find())

Matcher ok = Pattern.compile("(a)").matcher("a");
if (ok.find()) {            // sempre teste o find() antes de ler os grupos
    ok.group(1);
}
```

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| `matches` dá `false` mas o texto "contém" o padrão | `matches` exige o texto **inteiro** | `find()` ou `.*padrao.*` |
| `split(".")` devolve array vazio | `.` é "qualquer caractere" | `split("\\.")` ou `Pattern.quote(".")` |
| `split("\|")` quebra em cada letra | `\|` é "ou" | `split("\\\|")` |
| `replaceAll(".", "-")` troca tudo | `.` é regex | `replace(".", "-")` |
| Esqueci de dobrar a barra: `"\d"` | `\d` não é um escape válido de String Java | `"\\d"` |
| `\w` não casa com `ç` e `ã` | `\w` é só ASCII por padrão | `\p{L}` ou a flag `(?U)` |
| `.+` pegou tudo até o último delimitador | Quantificador **guloso** | `.+?` ou classe negada (`[^>]+`) |
| `^` e `$` só funcionam na primeira e na última linha | Falta `MULTILINE` | `(?m)` ou `Pattern.MULTILINE` |
| `.` não atravessa quebra de linha | Padrão do `.` | `(?s)` ou `Pattern.DOTALL` |
| `replaceAll("x*", "-")` produz `-a-b-c-` em `"abc"` | `x*` casa com **vazio** em toda posição | Usar `x+` se não quiser casar vazio |
| `$` na troca lança exceção | `$` referencia grupos | `Matcher.quoteReplacement` |
| `group()` lança `No match found` | Faltou chamar `find()` ou `matches()` | `if (m.find()) { ... }` |
| Regex recompilada em laço | `String.matches` compila a cada chamada | `static final Pattern` |
| `Matcher` compartilhado entre threads | `Matcher` guarda estado | Um `Matcher` por uso |
| Regex de data aceita `31/02/2026` | Regex confere formato, não calendário | `LocalDate.parse` |
| Regex de e-mail "perfeita" enorme e frágil | O formato real de e-mail é complexo | Regex simples + `@Email` + confirmação por e-mail |
| Ler HTML com regex | HTML é aninhado | Jsoup |
| `\d` aceita dígitos de outros alfabetos? | Por padrão `\d` é só `0-9` | Só muda com `(?U)` |
| Texto do usuário usado direto como regex | Caracteres especiais mudam o significado (e abre porta para ReDoS) | `Pattern.quote(texto)` |
| `PatternSyntaxException` em produção | Regex montada dinamicamente e inválida | Validar ou tratar a exceção |

---

## Boas práticas

- [x] Perguntar antes: um método simples da String (`contains`, `startsWith`, `replace`) resolve?
- [x] Guardar `Pattern` em `static final` e reutilizar
- [x] Usar **grupos nomeados** em regex com mais de dois grupos
- [x] Preferir classes específicas (`[^"]*`, `\\d`) a `.*`
- [x] Ancorar com `^` e `$` (ou usar `matches`) ao validar
- [x] Escapar texto externo com `Pattern.quote` e `Matcher.quoteReplacement`
- [x] Limitar o tamanho da entrada antes de aplicar regex em dados de usuário
- [x] Evitar quantificadores aninhados e alternativas sobrepostas
- [x] Usar `COMMENTS` ou dividir a regex em partes para padrões longos
- [x] Escrever **testes** com casos que casam e casos que não casam
- [x] Usar `\\p{L}` para texto em português
- [x] Validar formato com regex e **significado** com código (datas, CPF)
- [x] Em APIs Spring, combinar `@NotBlank`, `@Size` e `@Pattern`
- [x] Nunca analisar HTML, XML ou JSON com regex
- [x] Testar a regex em uma ferramenta (veja abaixo) antes de colocá-la no código

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
for (String linha : milhaoDeLinhas) {
    if (linha.matches("(a+)+b")) { ... }              // recompila a regex a cada linha, e com padrão perigoso
}

String[] partes = entrada.split(".");                 // "." é regex: devolve array vazio
String limpo = entrada.replaceAll(".", "");           // apaga tudo
String regexDoUsuario = request.getFiltro();
texto.matches(regexDoUsuario);                        // regex vinda do usuário: ReDoS e exceções

Pattern.compile("<div>(.*)</div>").matcher(html);     // regex para ler HTML
"31/02/2026".matches("\\d{2}/\\d{2}/\\d{4}");         // true, mas a data não existe
```

</details>

## Ferramentas para testar

| Ferramenta | Para que serve |
|---|---|
| [regex101.com](https://regex101.com) | Testa a regex com explicação passo a passo (escolha o sabor **Java**) |
| [regexr.com](https://regexr.com) | Editor visual com referência rápida |
| **IntelliJ IDEA** | Dentro de uma String regex, `Alt+Enter` e "Check RegExp" permitem testar o padrão no editor |
| **Testes automatizados** | Um teste parametrizado com uma lista de entradas válidas e inválidas |

> [!NOTE]
> Nas ferramentas online, a regex é escrita **sem** a barra dobrada (`\d`, e não `\\d`). Ao copiar para o Java, dobre as barras.

## Referências

- [Javadoc: `java.util.regex.Pattern` (sintaxe completa)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Pattern.html)
- [Javadoc: `java.util.regex.Matcher`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/regex/Matcher.html)
- [Dev.java: expressões regulares](https://dev.java/learn/regex/)
- [Tutorial Oracle: Regular Expressions](https://docs.oracle.com/javase/tutorial/essential/regex/)
- [Regular-Expressions.info](https://www.regular-expressions.info/)
- [Hibernate Validator: `@Pattern`](https://docs.jboss.org/hibernate/validator/9.0/reference/en-US/html_single/)
- [Guia deste repositório: Métodos da classe String](metodos-string.md)
- [Guia deste repositório: String em Java](string.md)
