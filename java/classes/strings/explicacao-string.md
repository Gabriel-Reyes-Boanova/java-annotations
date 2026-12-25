# String em Java: o que é, como criar e como funciona

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Classe](https://img.shields.io/badge/java.lang-String-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica **o que é** uma String e **como ela funciona por dentro**. Para a lista de métodos (`length`, `split`, `replace`, `format`...), veja o guia [Métodos da classe String](metodos-string.md).

## Sumário

- [O que é uma String](#o-que-é-uma-string)
- [Criando Strings](#criando-strings)
- [Strings são imutáveis](#strings-são-imutáveis)
- [O String Pool](#o-string-pool)
- [Comparando Strings](#comparando-strings)
- [Caracteres, Unicode e encoding](#caracteres-unicode-e-encoding)
- [Concatenação e desempenho](#concatenação-e-desempenho)
- [StringBuilder e StringBuffer](#stringbuilder-e-stringbuffer)
- [Nulo, vazio e em branco](#nulo-vazio-e-em-branco)
- [Caracteres especiais e escapes](#caracteres-especiais-e-escapes)
- [Text blocks](#text-blocks)
- [Convertendo de e para String](#convertendo-de-e-para-string)
- [Strings em projetos Spring](#strings-em-projetos-spring)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é uma String

**String** é a classe do Java (`java.lang.String`) usada para representar **texto**: uma sequência de caracteres, como `"Olá, mundo"`, `"gabriel@exemplo.com"` ou `""` (texto vazio).

```java
String nome = "Gabriel";
String vazia = "";
```

Duas coisas importam desde o início:

| Característica | O que significa |
|---|---|
| **É um objeto**, não um tipo primitivo | `String` começa com maiúscula, pode ser `null` e tem métodos (`nome.length()`) |
| **É imutável** | Depois de criada, uma String **nunca muda**; qualquer "alteração" cria outra String |

Mesmo sendo uma classe, a String tem tratamento especial na linguagem: pode ser escrita como **literal** (`"texto"`) e concatenada com `+`, coisas que nenhuma outra classe permite.

### String x char

| | `char` | `String` |
|---|---|---|
| Representa | **Um** caractere | **Zero ou mais** caracteres |
| Tipo | Primitivo | Objeto |
| Aspas | Simples: `'A'` | Duplas: `"A"` |
| Pode ser `null` | Não | Sim |
| Tem métodos | Não (usa-se a classe `Character`) | Sim |

```java
char letra = 'A';          // um caractere
String texto = "A";        // uma String com um caractere (não é a mesma coisa)
```

### O que a classe `String` implementa

| Interface | Para que serve |
|---|---|
| `CharSequence` | Permite que métodos aceitem `String`, `StringBuilder` e outros de forma intercambiável |
| `Comparable<String>` | Define a **ordem natural** (alfabética por código de caractere), usada em `sort` |
| `Serializable` | Pode ser gravada e transmitida |

A classe também é `final`: **ninguém pode estendê-la** (`class MinhaString extends String` não compila).

---

## Criando Strings

| Forma | Exemplo | Observação |
|---|---|---|
| **Literal** | `String s = "Java";` | A mais comum e a recomendada |
| `new String(...)` | `String s = new String("Java");` | Cria um objeto novo; raramente é necessário |
| De um `char[]` | `new String(new char[]{'o','i'})` | Resulta em `"oi"` |
| De bytes | `new String(bytes, StandardCharsets.UTF_8)` | Sempre informe o charset |
| `String.valueOf(...)` | `String.valueOf(42)` | Converte qualquer tipo em texto |
| Concatenação | `"Olá, " + nome` | Veja [Concatenação](#concatenação-e-desempenho) |
| `String.join` | `String.join("-", "a", "b", "c")` | Resulta em `a-b-c` |
| `repeat` | `"x".repeat(3)` | Resulta em `xxx` (Java 11+) |
| `StringBuilder` | `sb.toString()` | Para montar texto aos poucos |
| **Text block** | `"""..."""` | Texto com várias linhas (Java 15+) |
| `String.format` / `formatted` | `"Olá, %s".formatted("Ana")` | Texto com valores inseridos |

```java
String a = "Java";                                   // literal
String b = new String("Java");                       // objeto novo (evite)
String c = String.valueOf(2026);                     // "2026"
String d = String.join(", ", "Ana", "Bia", "Caio");  // "Ana, Bia, Caio"
String e = "-".repeat(10);                           // "----------"
```

> [!TIP]
> Prefira sempre o **literal**. `new String("Java")` cria um objeto desnecessário e leva à confusão entre `==` e `equals` (veja o [String Pool](#o-string-pool)).

---

## Strings são imutáveis

**Imutável** significa que o conteúdo de uma String não pode ser alterado depois de criada. Os métodos que parecem alterar, na verdade **devolvem uma nova String** e deixam a original intacta.

```java
String s = "Java";
s.toUpperCase();            // cria "JAVA", mas ninguém guardou o resultado
System.out.println(s);      // Java   (continua igual)

s = s.toUpperCase();        // guarda o resultado na variável
System.out.println(s);      // JAVA
```

```mermaid
flowchart LR
    A["s"] --> B["'Java'"]
    subgraph depois["Depois de s = s.toUpperCase()"]
        C["s"] --> D["'JAVA' (objeto novo)"]
        E["'Java' (objeto antigo, sem referência)"]
    end
```

A variável `s` é só uma **referência**. O que muda é para qual objeto ela aponta; o objeto `"Java"` original não foi alterado.

> [!WARNING]
> O erro mais comum de quem começa: chamar `texto.trim()`, `texto.replace(...)` ou `texto.toLowerCase()` e **esquecer de guardar o resultado**. O código compila, não dá erro e simplesmente não faz nada.

### Por que as Strings são imutáveis

| Vantagem | Explicação |
|---|---|
| **Segurança entre threads** | Um objeto que nunca muda pode ser compartilhado por várias threads sem risco |
| **Segurança** | Valores usados como nome de arquivo, URL ou usuário não podem ser alterados "por baixo dos panos" depois de validados |
| **Reaproveitamento** | A JVM pode compartilhar a mesma String em vários pontos (o [String Pool](#o-string-pool)) |
| **Chaves de `Map` e `Set`** | O `hashCode` não muda, então a String é uma chave confiável |
| **Cache do hash** | O `hashCode` é calculado uma vez e guardado |

O custo: cada "alteração" cria um objeto novo. Em laços que montam textos grandes, isso pesa, e é por isso que existe o [`StringBuilder`](#stringbuilder-e-stringbuffer).

---

## O String Pool

Como Strings são imutáveis, a JVM mantém uma área de memória chamada **String Pool** onde guarda **uma única cópia** de cada literal. Quando você escreve o mesmo literal duas vezes, as duas variáveis apontam para o mesmo objeto.

```java
String a = "java";
String b = "java";
String c = new String("java");

System.out.println(a == b);          // true   (mesmo objeto do pool)
System.out.println(a == c);          // false  (new cria outro objeto, fora do pool)
System.out.println(a.equals(c));     // true   (mesmo conteúdo)
System.out.println(a == c.intern()); // true   (intern() devolve o objeto do pool)
```

```mermaid
flowchart LR
    subgraph pilha["Variáveis"]
        A["a"]
        B["b"]
        C["c"]
    end
    subgraph heap["Memória (heap)"]
        P["String Pool: 'java'"]
        N["Objeto criado por new: 'java'"]
    end
    A --> P
    B --> P
    C --> N
```

| Expressão | Resultado | Motivo |
|---|---|---|
| `"abc" == "ab" + "c"` | `true` | O compilador junta constantes em tempo de compilação, e o resultado é um literal do pool |
| `"abc" == x + "c"` (com `String x = "ab"`) | `false` | A concatenação com variável acontece **em tempo de execução** e cria um objeto novo |
| `"abc" == (x + "c").intern()` | `true` | `intern()` devolve a versão do pool |

> [!IMPORTANT]
> O pool é um detalhe interno. **Não programe baseado nele.** Para comparar o conteúdo de duas Strings, use sempre `equals`.

---

## Comparando Strings

| Operador / método | O que compara |
|---|---|
| `==` | Se as duas variáveis apontam para o **mesmo objeto** (identidade) |
| `equals` | Se o **conteúdo** é igual |
| `equalsIgnoreCase` | Conteúdo igual, ignorando maiúsculas e minúsculas |
| `compareTo` | Ordem alfabética (negativo, zero ou positivo) |

```java
String entrada = new Scanner(System.in).nextLine();   // por exemplo, o usuário digita "sim"

if (entrada == "sim") { ... }          // ERRADO: pode ser false mesmo digitando "sim"
if (entrada.equals("sim")) { ... }     // correto
if ("sim".equals(entrada)) { ... }     // correto e protegido contra null
```

> [!TIP]
> Escreva o **literal na frente**: `"admin".equals(usuario)`. Se `usuario` for `null`, o resultado é `false`; já `usuario.equals("admin")` lançaria `NullPointerException`.

Os detalhes de `equals`, `equalsIgnoreCase` e `compareTo` estão no guia de [métodos](metodos-string.md#comparação).

---

## Caracteres, Unicode e encoding

Por dentro, uma String é uma sequência de unidades `char` de 16 bits (codificação **UTF-16**). Quase todos os caracteres do português cabem em uma unidade, mas **alguns símbolos ocupam duas** (os chamados *surrogate pairs*): emojis, ideogramas raros, símbolos musicais.

```java
String t = "Olá 𝄞";                                   // o último símbolo é a clave de sol musical

System.out.println(t.length());                        // 6  (conta unidades char)
System.out.println(t.codePointCount(0, t.length()));   // 5  (conta caracteres reais)
```

| Método | O que conta |
|---|---|
| `length()` | Unidades `char` (UTF-16) |
| `codePointCount(0, length())` | Caracteres Unicode de verdade |

Para a maior parte dos textos em português, `length()` basta. A diferença só aparece com emojis e símbolos fora do plano básico.

### Texto e bytes: o charset

Para gravar em arquivo ou enviar pela rede, a String vira **bytes**, e o número de bytes depende do **charset**:

```java
"é".getBytes(StandardCharsets.UTF_8).length;        // 2 bytes
"é".getBytes(StandardCharsets.ISO_8859_1).length;   // 1 byte
"𝄞".getBytes(StandardCharsets.UTF_8).length;        // 4 bytes (símbolo fora do plano básico)
```

Ler bytes com o charset errado estraga o texto (o famoso "olÃ¡" no lugar de "olá"):

```java
byte[] bytes = "olá".getBytes(StandardCharsets.UTF_8);

new String(bytes, StandardCharsets.UTF_8);        // "olá"
new String(bytes, StandardCharsets.ISO_8859_1);   // texto corrompido (4 caracteres em vez de 3)
```

> [!IMPORTANT]
> Informe **sempre** o charset (`StandardCharsets.UTF_8`) ao converter entre String e bytes. Desde o Java 18 o padrão da plataforma é UTF-8, mas deixar explícito evita surpresas em sistemas e versões mais antigos.

### Acentos: duas formas de escrever o mesmo "é"

O Unicode permite escrever o "é" de duas formas visualmente iguais: um caractere só (`\u00e9`) ou um "e" seguido de um acento combinante (`e\u0301`).

```java
String composto = "\u00e9";
String decomposto = "e\u0301";

composto.length();                  // 1
decomposto.length();                // 2
composto.equals(decomposto);        // false (apesar de parecerem idênticas)

Normalizer.normalize(decomposto, Normalizer.Form.NFC).equals(composto);   // true
```

Se o texto vem de fontes diferentes (arquivo, formulário, outro sistema), normalize com `Normalizer` antes de comparar.

---

## Concatenação e desempenho

O operador `+` junta textos, mas segue regras que surpreendem:

```java
"a" + 1 + 2;          // "a12"  (da esquerda para a direita: vira texto no primeiro "+")
1 + 2 + "a";          // "3a"   (1 + 2 é soma; depois vira texto)
'a' + 'b';            // 195    (dois char somados viram int!)
"" + 'a' + 'b';       // "ab"   (começando com texto, tudo vira texto)

String n = null;
"valor: " + n;        // "valor: null"   (null vira o texto "null", sem exceção)
```

### Concatenar em laço

Cada `+` cria uma String nova. Em um laço grande isso gera milhares de objetos descartados:

```java
// Ruim: uma String nova a cada volta
String resultado = "";
for (int i = 0; i < 10_000; i++) {
    resultado += i + ",";
}

// Bom: um único StringBuilder
StringBuilder sb = new StringBuilder();
for (int i = 0; i < 10_000; i++) {
    sb.append(i).append(',');
}
String resultado2 = sb.toString();
```

| Situação | Melhor escolha |
|---|---|
| Juntar poucos pedaços, fora de laço | `+` (o compilador já otimiza) |
| Montar texto dentro de um laço | `StringBuilder` |
| Juntar uma coleção com separador | `String.join` ou `Collectors.joining` |
| Texto com valores formatados | `String.format` ou `formatted` |

---

## StringBuilder e StringBuffer

Uma `String` não muda; o `StringBuilder` é o contrário: **um texto mutável**, feito para ser montado e alterado sem criar objetos a cada passo.

```java
StringBuilder sb = new StringBuilder("abc");
sb.append("def");          // abcdef
sb.insert(0, "X");         // Xabcdef
sb.reverse();              // fedcbaX
String texto = sb.toString();
```

| Método | O que faz | Exemplo (parte de `"abcdef"`) |
|---|---|---|
| `append(x)` | Adiciona ao fim (aceita qualquer tipo) | `append(42)` |
| `insert(pos, x)` | Insere em uma posição | `insert(0, "X")` dá `Xabcdef` |
| `deleteCharAt(i)` | Remove um caractere | `deleteCharAt(2)` dá `abdef` |
| `delete(ini, fim)` | Remove um intervalo (fim exclusivo) | em `Zbdef`, `delete(1, 3)` dá `Zef` |
| `replace(ini, fim, s)` | Troca um trecho | em `hello`, `replace(0, 1, "J")` dá `Jello` |
| `setCharAt(i, c)` | Troca um caractere | `setCharAt(0, 'Z')` |
| `reverse()` | Inverte | `abc` vira `cba` |
| `indexOf(s)`, `length()`, `charAt(i)` | Como na String | |
| `setLength(0)` | Esvazia o conteúdo | |
| `toString()` | Gera a `String` final | |

```java
StringBuilder sb = new StringBuilder();
sb.append("Olá").append(' ').append(42).append(true);
System.out.println(sb);      // Olá 42true
```

### StringBuilder x StringBuffer x String

| | `String` | `StringBuilder` | `StringBuffer` |
|---|---|---|---|
| Mutável | Não | Sim | Sim |
| Seguro entre threads | Sim (imutável) | **Não** | Sim (métodos `synchronized`) |
| Velocidade ao montar texto | Lenta | **Rápida** | Mais lenta que o `StringBuilder` |
| Uso típico | Valores de texto em geral | Montagem de texto em uma só thread | Código antigo ou compartilhado entre threads |

> [!NOTE]
> Na prática, use `StringBuilder`. O `StringBuffer` é de uma época anterior e raramente é a melhor opção hoje.

`StringJoiner` é uma alternativa para juntar itens com separador, prefixo e sufixo:

```java
StringJoiner sj = new StringJoiner(", ", "[", "]");
sj.add("x").add("y");
System.out.println(sj);      // [x, y]
```

---

## Nulo, vazio e em branco

Três situações diferentes, que muitas vezes são tratadas como se fossem uma só:

| Valor | `null` | `""` (vazia) | `"   "` (em branco) |
|---|---|---|---|
| Existe um objeto? | Não | Sim | Sim |
| `length()` | `NullPointerException` | `0` | `3` |
| `isEmpty()` | `NullPointerException` | `true` | `false` |
| `isBlank()` | `NullPointerException` | `true` | `true` |

```java
String texto = null;
texto.length();                        // NullPointerException
```

### Verificação segura

```java
// "não tem conteúdo útil": null, vazia ou só espaços
if (texto == null || texto.isBlank()) {
    // tratar como ausente
}
```

| Técnica | Exemplo | Resultado |
|---|---|---|
| Literal na frente | `"admin".equals(usuario)` | `false` se for `null` |
| `Objects.toString` | `Objects.toString(texto, "")` | `""` se for `null` |
| `Objects.requireNonNullElse` | `Objects.requireNonNullElse(texto, "padrão")` | `"padrão"` se for `null` |
| `Objects.equals` | `Objects.equals(a, b)` | Compara com segurança, mesmo com `null` |

---

## Caracteres especiais e escapes

Dentro de uma String, a barra invertida (`\`) começa uma **sequência de escape**:

| Escape | Significado |
|---|---|
| `\n` | Nova linha |
| `\t` | Tabulação |
| `\r` | Retorno de carro |
| `\"` | Aspas duplas |
| `\'` | Aspas simples |
| `\\` | Uma barra invertida |
| `\uXXXX` | Caractere Unicode pelo código (`\u00e9` é "é") |

```java
String s1 = "Ele disse: \"Olá\"";          // Ele disse: "Olá"
String s2 = "C:\\Users\\gabriel";          // C:\Users\gabriel
String s3 = "Linha 1\nLinha 2";            // duas linhas
String s4 = "Nome\tIdade";                 // com tabulação
```

> [!NOTE]
> Em **expressões regulares** a barra precisa ser escrita duas vezes: o regex `\d` vira `"\\d"` na String. Veja a seção de regex no guia de [métodos](metodos-string.md#expressões-regulares-matches-replaceall-e-split).

---

## Text blocks

Desde o Java 15, textos com **várias linhas** podem ser escritos como *text blocks*, delimitados por três aspas duplas, sem precisar de `\n` e de `+`:

```java
String mensagem = """
        Olá, %s!
          Seu pedido #%d foi confirmado.
        Total: R$ %.2f
        """.formatted("Ana", 15, 99.9);
```

Resultado:

```text
Olá, Ana!
  Seu pedido #15 foi confirmado.
Total: R$ 99.90
```

| Regra | Detalhe |
|---|---|
| Abertura | `"""` seguido de **quebra de linha** (o texto começa na linha de baixo) |
| Indentação | O compilador remove a indentação em comum; a posição do `"""` de fechamento também conta |
| Espaços no fim da linha | São removidos automaticamente |
| Aspas duplas dentro | Podem ser escritas diretamente (só `"""` precisa de escape) |
| `\` no fim da linha | Junta a linha seguinte, sem quebra |
| `\s` | Mantém um espaço no fim da linha |
| Fechamento na mesma linha do texto | Não adiciona a quebra de linha final |

```java
String json = """
        {"nome": "Ana", "idade": 30}\
        """;
// uma linha só, sem \n no fim: {"nome": "Ana", "idade": 30}
```

Os text blocks são ideais para **JSON, SQL, HTML e mensagens**:

```java
String sql = """
        SELECT id, nome
          FROM produtos
         WHERE categoria = ?
         ORDER BY nome
        """;
```

> [!NOTE]
> No exemplo da mensagem, `99.90` usa **ponto** porque o `formatted` segue o idioma padrão da máquina. Em um sistema configurado em português do Brasil sairia `99,90`. Veja a seção de formatação no guia de [métodos](metodos-string.md#formatação-stringformat-printf-e-formatted).

---

## Convertendo de e para String

### De String para número

| Conversão | Código | Observação |
|---|---|---|
| Para `int` | `Integer.parseInt("42")` | Devolve o primitivo |
| Para `Integer` | `Integer.valueOf("7")` | Devolve o objeto |
| Para `long` | `Long.parseLong("9999999999")` | |
| Para `double` | `Double.parseDouble("3.14")` | Usa **ponto**; `"3,14"` falha |
| Para `boolean` | `Boolean.parseBoolean("TRUE")` | `true` (ignora maiúsculas); qualquer outro texto, como `"sim"`, dá `false` |
| Com outra base | `Integer.parseInt("ff", 16)` | Resulta em `255` |

```java
int idade = Integer.parseInt("30");            // 30
double preco = Double.parseDouble("19.90");    // 19.9
```

Se o texto não for um número válido, lança `NumberFormatException`:

| Entrada | Mensagem |
|---|---|
| `Integer.parseInt("abc")` | `For input string: "abc"` |
| `Integer.parseInt("")` | `For input string: ""` |
| `Integer.parseInt(" 42")` | `For input string: " 42"` (o espaço é inválido) |
| `Integer.parseInt("9999999999")` | `For input string: "9999999999"` (estoura o `int`) |
| `Double.parseDouble("3,14")` | `For input string: "3,14"` |

```java
static Integer lerInteiro(String texto) {
    try {
        return Integer.parseInt(texto.strip());     // strip() resolve espaços nas pontas
    } catch (NumberFormatException e) {
        return null;                                // ou um valor padrão
    }
}
```

### De número e outros tipos para String

| Conversão | Código |
|---|---|
| `String.valueOf(...)` | `String.valueOf(10)` dá `"10"`; `String.valueOf(true)` dá `"true"` |
| `Integer.toString(...)` | `Integer.toString(255, 2)` dá `"11111111"` (base 2) |
| Binário e hexadecimal | `Integer.toBinaryString(10)` dá `"1010"`; `Integer.toHexString(255)` dá `"ff"` |
| Concatenação | `"" + 10` dá `"10"` (funciona, mas é menos claro) |
| `char[]` para String | `new String(chars)` ou `String.valueOf(chars)` |
| String para `char[]` | `texto.toCharArray()` |
| Lista e array para texto | `String.join(", ", lista)`, `Arrays.toString(array)` |

> [!WARNING]
> Chamar `toString()` direto em um `char[]` ou em um array **não** mostra o conteúdo: devolve algo como `[C@1b6d3586`. Use `String.valueOf(chars)` para `char[]` e `Arrays.toString(array)` para os demais.

---

## Strings em projetos Spring

Em APIs Spring, as Strings aparecem nos DTOs, nos parâmetros e nas validações. As anotações do Bean Validation lidam com os três casos da seção [Nulo, vazio e em branco](#nulo-vazio-e-em-branco):

| Anotação | `null` | `""` | `"   "` | `"Ana"` |
|---|---|---|---|---|
| `@NotNull` | Rejeita | Aceita | Aceita | Aceita |
| `@NotEmpty` | Rejeita | Rejeita | Aceita | Aceita |
| `@NotBlank` | Rejeita | Rejeita | Rejeita | Aceita |

```java
public record UsuarioRequest(
        @NotBlank(message = "Nome é obrigatório")
        @Size(min = 2, max = 100)
        String nome,

        @NotBlank @Email
        String email,

        @Pattern(regexp = "\\d{11}", message = "CPF deve ter 11 dígitos")
        String cpf) { }
```

Para campos de texto obrigatório, **`@NotBlank` é quase sempre a escolha certa**. Veja o guia de Validation deste repositório.

O Spring também traz `org.springframework.util.StringUtils`, com `hasText(texto)`: devolve `true` só se o texto não for `null`, nem vazio, nem composto só de espaços. É o equivalente a `texto != null && !texto.isBlank()`.

---

## Exemplo completo explicado

Normalizar os dados de um formulário de cadastro: nome, e-mail e telefone chegam "sujos" (espaços extras, maiúsculas erradas, pontuação) e precisam ser padronizados.

```java
import java.util.*;
import java.util.stream.Collectors;

public class FormularioCadastro {

    private static final Set<String> LIGACOES = Set.of("da", "de", "do", "das", "dos", "e");

    static String normalizarNome(String nome) {
        if (nome == null || nome.isBlank()) {
            throw new IllegalArgumentException("Nome é obrigatório");
        }
        return Arrays.stream(nome.strip().toLowerCase().split("\\s+"))
                .map(p -> LIGACOES.contains(p) ? p : p.substring(0, 1).toUpperCase() + p.substring(1))
                .collect(Collectors.joining(" "));
    }

    static String normalizarEmail(String email) {
        if (email == null || email.isBlank()) {
            throw new IllegalArgumentException("E-mail é obrigatório");
        }
        String limpo = email.strip().toLowerCase(Locale.ROOT);
        if (!limpo.matches("[\\w.+-]+@[\\w-]+\\.[\\w.-]+")) {
            throw new IllegalArgumentException("E-mail inválido: " + limpo);
        }
        return limpo;
    }

    static String normalizarTelefone(String telefone) {
        String digitos = telefone == null ? "" : telefone.replaceAll("\\D", "");
        return switch (digitos.length()) {
            case 11 -> digitos.replaceAll("(\\d{2})(\\d{5})(\\d{4})", "($1) $2-$3");
            case 10 -> digitos.replaceAll("(\\d{2})(\\d{4})(\\d{4})", "($1) $2-$3");
            default -> throw new IllegalArgumentException("Telefone inválido: " + telefone);
        };
    }

    static String mensagemBoasVindas(String nome, String email, String telefone) {
        int espaco = nome.indexOf(' ');
        String primeiroNome = espaco == -1 ? nome : nome.substring(0, espaco);
        return """
                Olá, %s!
                Seu cadastro foi recebido com sucesso.
                  E-mail: %s
                  Telefone: %s
                """.formatted(primeiroNome, email, telefone);
    }

    public static void main(String[] args) {
        String nome = normalizarNome("   maria   DA  silva ");
        String email = normalizarEmail("  Maria.Silva@Exemplo.COM ");
        String tel = normalizarTelefone("(51) 99999-1234");

        System.out.print(mensagemBoasVindas(nome, email, tel));
    }
}
```

Saída:

```text
Olá, Maria!
Seu cadastro foi recebido com sucesso.
  E-mail: maria.silva@exemplo.com
  Telefone: (51) 99999-1234
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `nome == null \|\| nome.isBlank()` | Rejeita `null`, vazio e só espaços **antes** de usar a String (evita `NullPointerException`) |
| `nome.strip().toLowerCase()` | Cada chamada **devolve uma nova String**, e o resultado é encadeado |
| `split("\\s+")` | Quebra por qualquer sequência de espaços, e `"maria   DA  silva"` vira três palavras |
| `LIGACOES.contains(p)` | Palavras como "da" e "de" ficam em minúsculas: `maria da silva` vira `Maria da Silva` |
| `p.substring(0, 1).toUpperCase() + p.substring(1)` | Primeira letra maiúscula, resto como está |
| `Collectors.joining(" ")` | Junta as palavras de volta com um espaço |
| `toLowerCase(Locale.ROOT)` | Minúsculas independentes do idioma da máquina (veja o guia de [métodos](metodos-string.md#tolowercase-e-touppercase)) |
| `matches("[\\w.+-]+@...")` | Valida o formato do e-mail com regex (a String **inteira** precisa casar) |
| `replaceAll("\\D", "")` | Remove tudo que não for dígito: `(51) 99999-1234` vira `51999991234` |
| `switch` pelo `length()` | 11 dígitos é celular, 10 é fixo, e o resto é inválido |
| `"($1) $2-$3"` | Reaproveita os grupos do regex para reformatar o número |
| `"""..."""` com `formatted` | Mensagem de várias linhas com os valores inseridos |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| `texto.trim()` "não faz nada" | O resultado não foi guardado: Strings são imutáveis | `texto = texto.trim();` |
| `if (a == b)` dá `false` com textos iguais | `==` compara a referência, não o conteúdo | Usar `a.equals(b)` |
| `NullPointerException` ao comparar | `variavel.equals("x")` com variável `null` | `"x".equals(variavel)` |
| `NumberFormatException` | Texto com espaço, vírgula, vazio ou letras | `strip()` antes, trocar `,` por `.` e tratar a exceção |
| `'a' + 'b'` dá `195` | Dois `char` somados viram `int` | Começar com texto: `"" + 'a' + 'b'` |
| `1 + 2 + "a"` dá `"3a"` | A soma acontece antes da concatenação | Usar parênteses ou começar com texto |
| Programa lento ao montar texto grande | `+=` dentro de laço cria milhares de objetos | `StringBuilder` |
| Acentos viram `Ã©`, `Ã§` | Charset errado na leitura ou gravação | Informar `StandardCharsets.UTF_8` |
| Textos "iguais" que `equals` diz serem diferentes | Acento composto x decomposto | `Normalizer.normalize(..., NFC)` |
| `"".chars().allMatch(Character::isDigit)` dá `true` | `allMatch` em coleção vazia é verdadeiro | Checar também `!texto.isEmpty()` |
| `length()` diferente do número de "letras" | Emojis e símbolos ocupam duas unidades `char` | `codePointCount` |
| `texto.toString()` em `char[]` mostra `[C@...` | `toString` de array não mostra o conteúdo | `String.valueOf(chars)` ou `Arrays.toString` |
| Senha guardada em `String` fica na memória | Strings imutáveis não podem ser apagadas | Em código sensível, usar `char[]` e zerar depois do uso |

---

## Boas práticas

- [x] Guardar o resultado dos métodos: `texto = texto.strip();`
- [x] Comparar conteúdo com `equals`, nunca com `==`
- [x] Colocar o literal na frente: `"admin".equals(usuario)`
- [x] Tratar `null`, vazio e em branco **antes** de usar a String (`isBlank`)
- [x] Preferir literais a `new String(...)`
- [x] Usar `StringBuilder` para montar texto em laços
- [x] Usar `String.join` ou `Collectors.joining` para juntar coleções
- [x] Usar text blocks para JSON, SQL e mensagens de várias linhas
- [x] Informar sempre o charset (`StandardCharsets.UTF_8`) ao converter para bytes
- [x] Usar `Locale.ROOT` em comparações técnicas e `Locale` explícito em textos para pessoas
- [x] Tratar `NumberFormatException` ao converter texto de usuário em número
- [x] Em DTOs Spring, usar `@NotBlank` para textos obrigatórios
- [x] Não construir SQL concatenando texto de usuário: usar parâmetros (`?`) e `PreparedStatement` ou JPA
- [x] Não registrar em log textos sensíveis (senhas, tokens)

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
String entrada = lerDoUsuario();

entrada.trim();                                    // resultado perdido
if (entrada == "sim") { ... }                      // compara referência
if (entrada.equals("sim")) { ... }                 // NullPointerException se entrada for null

String relatorio = "";
for (Pedido p : pedidos) {
    relatorio += p.getId() + ";";                  // milhares de Strings temporárias
}

String sql = "SELECT * FROM usuarios WHERE nome = '" + entrada + "'";   // risco de SQL Injection

int idade = Integer.parseInt(entrada);             // NumberFormatException sem tratamento
```

</details>

## Referências

- [Javadoc: classe `java.lang.String`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [Javadoc: `StringBuilder`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html)
- [Java Language Specification: literais e text blocks](https://docs.oracle.com/javase/specs/jls/se21/html/jls-3.html#jls-3.10.6)
- [JEP 378: Text Blocks](https://openjdk.org/jeps/378)
- [JEP 400: UTF-8 por padrão](https://openjdk.org/jeps/400)
- [Dev.java: tutorial de Strings](https://dev.java/learn/numbers-strings/strings/)
- [Hibernate Validator: `@NotBlank`, `@NotEmpty` e `@NotNull`](https://docs.jboss.org/hibernate/validator/9.0/reference/en-US/html_single/)
