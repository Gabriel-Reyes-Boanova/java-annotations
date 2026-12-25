# Métodos do StringBuilder

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Classe](https://img.shields.io/badge/java.lang-StringBuilder-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia reúne os métodos do `StringBuilder`, com exemplos e resultados. Para entender **o que é** a classe, como ela funciona e quando usá-la, veja [StringBuilder em Java](stringbuilder.md). Os métodos da `String` (`split`, `matches`, `format`...) estão em [Métodos da classe String](metodos-string.md).

## Sumário

- [Visão geral](#visão-geral)
- [append](#append)
- [insert](#insert)
- [replace](#replace)
- [delete e deleteCharAt](#delete-e-deletecharat)
- [reverse](#reverse)
- [charAt e setCharAt](#charat-e-setcharat)
- [length, capacity e setLength](#length-capacity-e-setlength)
- [toString](#tostring)
- [Busca: indexOf e lastIndexOf](#busca-indexof-e-lastindexof)
- [Extração: substring e subSequence](#extração-substring-e-subsequence)
- [Outros métodos úteis](#outros-métodos-úteis)
- [Receitas prontas](#receitas-prontas)
- [Tabela-resumo](#tabela-resumo)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Exceções e mensagens de erro](#exceções-e-mensagens-de-erro)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## Visão geral

Ao contrário da `String`, o `StringBuilder` é **mutável**: os métodos de modificação alteram o **próprio objeto** e devolvem **a si mesmo**, o que permite encadear chamadas. Não é preciso guardar o retorno.

```java
StringBuilder sb = new StringBuilder("abc");
sb.append("def");                          // sb agora vale "abcdef"
sb.append("g").insert(0, "X").reverse();   // encadeamento
```

| Categoria | Métodos |
|---|---|
| **Adicionar** | `append`, `insert`, `appendCodePoint`, `repeat` (Java 21) |
| **Alterar** | `replace`, `setCharAt`, `reverse` |
| **Remover** | `delete`, `deleteCharAt`, `setLength` |
| **Consultar** | `charAt`, `length`, `capacity`, `isEmpty`, `indexOf`, `lastIndexOf`, `substring`, `subSequence`, `chars`, `codePointAt`, `getChars` |
| **Capacidade** | `ensureCapacity`, `trimToSize`, `setLength` |
| **Comparar** | `compareTo` (Java 11+) |
| **Converter** | `toString` |

Dois detalhes que valem para quase todos os métodos:

| Regra | Exemplo |
|---|---|
| A contagem de posições começa em **0** | O primeiro caractere é `charAt(0)` |
| Em intervalos, o **início é inclusivo** e o **fim é exclusivo** | `delete(1, 3)` apaga as posições 1 e 2 |

---

## append

Adiciona algo **ao final** do texto. É o método mais usado. Existe uma versão para cada tipo:

| Chamada | Acrescenta |
|---|---|
| `append("Olá")` | O texto |
| `append('!')` | Um caractere |
| `append(42)` | O número (`"42"`) |
| `append(10L)` | Um `long` |
| `append(2.5f)` / `append(3.5)` | `float` / `double` |
| `append(true)` | `"true"` |
| `append(new char[]{'o','i'})` | O conteúdo de um array de `char` |
| `append(obj)` | O resultado de `obj.toString()` |
| `append(cs, inicio, fim)` | Só um trecho de um `CharSequence` |
| `append(chars, offset, len)` | Só um trecho de um array de `char` |
| `appendCodePoint(cp)` | Um caractere Unicode pelo código |

```java
StringBuilder sb = new StringBuilder();
sb.append("Olá").append(' ').append(42).append(true).append(3.5).append(10L).append(2.5f);
System.out.println(sb);      // Olá 42true3.5102.5
```

```java
new StringBuilder().append(new char[]{'o', 'i'});                        // "oi"
new StringBuilder().append("abcdef", 1, 3);                              // "bc"   (posições 1 a 2)
new StringBuilder().append(new char[]{'a','b','c','d'}, 1, 2);           // "bc"   (a partir da posição 1, 2 caracteres)
new StringBuilder("x").append(new StringBuilder("yz"));                  // "xyz"
new StringBuilder().append(List.of(1, 2));                               // "[1, 2]"
new StringBuilder().appendCodePoint(65).appendCodePoint(0x1D11E);        // "A" seguido da clave de sol (𝄞)
```

### Cuidado com `char` e `int`

O `append` escolhe a versão pelo **tipo** do argumento, e uma conta com `char` vira `int`:

```java
new StringBuilder().append('a' + 1);              // "98"  (a conta resulta em int)
new StringBuilder().append((char) ('a' + 1));     // "b"
new StringBuilder().append('a' + 'b');            // "195"
new StringBuilder().append('a').append('b');      // "ab"
new StringBuilder().append((int) 'A');            // "65"
```

### Valores nulos

```java
String nulo = null;
new StringBuilder().append(nulo);                 // "null"   (o texto "null", sem exceção)
new StringBuilder().append((Object) null);        // "null"
```

> [!TIP]
> Para não deixar o texto `"null"` escapar para a saída, use `sb.append(Objects.toString(valor, ""))`.

> [!WARNING]
> Não concatene dentro do `append`. `sb.append("a" + b + "c")` cria uma String temporária que o `StringBuilder` existe para evitar. Prefira `sb.append("a").append(b).append("c")`.

---

## insert

Insere algo **em uma posição** (`offset`), empurrando o restante do texto para a direita. Aceita os mesmos tipos do `append`.

```java
new StringBuilder("abcdef").insert(0, "X");       // "Xabcdef"   (no começo)
new StringBuilder("abcdef").insert(3, "-");       // "abc-def"   (no meio)
new StringBuilder("abcdef").insert(6, "!");       // "abcdef!"   (no fim: offset = length)
new StringBuilder("ab").insert(1, 42);            // "a42b"
new StringBuilder("ab").insert(1, '_');           // "a_b"
```

```text
 a   b   c   d   e   f
^   ^   ^   ^   ^   ^   ^
0   1   2   3   4   5   6      posições válidas para insert: de 0 até length()
```

`insert(posição, algo)` coloca o conteúdo **antes** do caractere que está naquela posição.

```java
new StringBuilder("abcdef").insert(10, "x");     // StringIndexOutOfBoundsException (posição maior que length())
```

> [!WARNING]
> `insert(0, ...)` dentro de um laço grande é lento: cada inserção **desloca todo o texto** que já existe. Se possível, monte com `append` e inverta no final.

---

## replace

Troca um **trecho** (de `inicio` até `fim`, exclusivo) por outro texto. O texto novo pode ter tamanho diferente.

```java
new StringBuilder("hello").replace(0, 1, "J");       // "Jello"   (troca 1 caractere por 1)
new StringBuilder("hello").replace(1, 3, "ipp");     // "hipplo"  (troca 2 caracteres por 3)
new StringBuilder("hello").replace(0, 5, "oi");      // "oi"      (troca tudo)
new StringBuilder("ac").replace(1, 1, "b");          // "abc"     (trecho vazio: funciona como insert)
new StringBuilder("abcdef").replace(1, 3, "");       // "adef"    (texto vazio: funciona como delete)
new StringBuilder("hello").replace(2, 100, "X");     // "heX"     (fim maior que o tamanho é ajustado)
```

```java
new StringBuilder("abc").replace(5, 6, "x");         // StringIndexOutOfBoundsException (início maior que length())
```

> [!IMPORTANT]
> O `replace` do `StringBuilder` trabalha por **posição**, e **não** por conteúdo. É diferente do `String.replace("an", "AN")`, que procura o texto. O `StringBuilder` não tem um método "trocar todas as ocorrências"; é preciso combinar `indexOf` e `replace`:

```java
static StringBuilder substituirTodos(StringBuilder sb, String de, String para) {
    int pos = sb.indexOf(de);
    while (pos != -1) {
        sb.replace(pos, pos + de.length(), para);
        pos = sb.indexOf(de, pos + para.length());     // continua DEPOIS do trecho inserido
    }
    return sb;
}

substituirTodos(new StringBuilder("banana"), "an", "AN");     // "bANANa"
substituirTodos(new StringBuilder("a-b-c"), "-", "");         // "abc"
substituirTodos(new StringBuilder("aaa"), "a", "aa");         // "aaaaaa"
```

O `pos + para.length()` é essencial: sem ele, trocar `"a"` por `"aa"` voltaria a encontrar o `"a"` recém-inserido e entraria em **laço infinito**.

| Quero... | Use |
|---|---|
| Trocar um trecho conhecido por posição | `sb.replace(inicio, fim, novo)` |
| Trocar todas as ocorrências de um texto | O laço acima, ou converter: `sb.toString().replace(de, para)` |
| Trocar um único caractere | `sb.setCharAt(i, 'x')` |

---

## delete e deleteCharAt

### `delete(inicio, fim)`

Remove um **trecho** (início inclusivo, fim exclusivo).

```java
new StringBuilder("abcdef").delete(1, 3);        // "adef"    (apaga as posições 1 e 2)
new StringBuilder("abcdef").delete(2, 100);      // "ab"      (fim maior que o tamanho é ajustado)
new StringBuilder("abcdef").delete(0, 6);        // ""        (apaga tudo)
```

```java
new StringBuilder("abcdef").delete(4, 2);        // StringIndexOutOfBoundsException (início maior que o fim)
new StringBuilder("abc").delete(5, 6);           // StringIndexOutOfBoundsException (início maior que length())
```

### `deleteCharAt(indice)`

Remove **um** caractere.

```java
new StringBuilder("abcdef").deleteCharAt(2);     // "abdef"   (remove o 'c')
new StringBuilder("abcdef").deleteCharAt(6);     // StringIndexOutOfBoundsException (o último índice é 5)
```

### Apagar tudo

| Forma | Observação |
|---|---|
| `sb.setLength(0)` | A mais usada e eficiente: esvazia e mantém o buffer para reaproveitar |
| `sb.delete(0, sb.length())` | Equivalente, mais longa |
| `sb = new StringBuilder()` | Funciona, mas cria um objeto novo |

### Remover o último caractere ou o separador sobrando

```java
sb.deleteCharAt(sb.length() - 1);        // remove o último caractere
sb.setLength(sb.length() - 2);           // remove os dois últimos (por exemplo, ", ")
```

> [!NOTE]
> `deleteCharAt(sb.length() - 1)` em um `StringBuilder` **vazio** tenta apagar a posição `-1` e lança `StringIndexOutOfBoundsException`. Confira `sb.length() > 0` antes.

---

## reverse

**Inverte** o texto no próprio objeto.

```java
new StringBuilder("Java").reverse();                 // "avaJ"
new StringBuilder("abc").reverse().toString();       // "cba"
```

É a forma mais simples de inverter uma String em Java:

```java
String invertida = new StringBuilder("Java").reverse().toString();     // "avaJ"
```

O `reverse` trata corretamente os caracteres que ocupam **duas unidades `char`** (símbolos fora do plano básico do Unicode, como emojis), sem quebrá-los ao meio:

```java
String t = "a\uD834\uDD1Eb";        // "a", clave de sol (duas unidades char), "b"
new StringBuilder(t).reverse().toString().equals("b\uD834\uDD1Ea");     // true
```

### Aplicações

```java
// Palíndromo
static boolean ehPalindromo(String t) {
    return new StringBuilder(t).reverse().toString().equals(t);
}
ehPalindromo("arara");    // true
ehPalindromo("Java");     // false

// Inverter a ordem das palavras (e não das letras)
static String inverterPalavras(String t) {
    StringBuilder r = new StringBuilder();
    String[] palavras = t.split("\\s+");
    for (int i = palavras.length - 1; i >= 0; i--) {
        r.append(palavras[i]);
        if (i > 0) r.append(' ');
    }
    return r.toString();
}
inverterPalavras("Spring Boot com Redis");     // "Redis com Boot Spring"
```

---

## charAt e setCharAt

### `charAt(indice)`: ler um caractere

```java
StringBuilder sb = new StringBuilder("Java");
sb.charAt(0);                    // 'J'
sb.charAt(1);                    // 'a'
sb.charAt(sb.length() - 1);      // 'a'  (último)
sb.charAt(4);                    // StringIndexOutOfBoundsException: Index 4 out of bounds for length 4
```

### `setCharAt(indice, char)`: trocar um caractere

```java
StringBuilder sb = new StringBuilder("casa");
sb.setCharAt(0, 'm');
System.out.println(sb);          // masa
```

O `setCharAt` **não devolve** o `StringBuilder` (retorna `void`), então **não pode ser encadeado** no meio de uma sequência:

```java
sb.setCharAt(0, 'm').append("x");      // não compila
sb.setCharAt(0, 'm');                  // chamar separado
sb.append("x");
```

Isso é uma grande vantagem sobre a `String`, que não tem como trocar um caractere sem criar outra String:

```java
String s = "casa";
// s.charAt(0) = 'm';                  // não existe: a String é imutável
s = "m" + s.substring(1);              // cria uma String nova

StringBuilder sb2 = new StringBuilder("casa");
sb2.setCharAt(0, 'm');                 // altera no lugar
```

### Percorrer e transformar caractere por caractere

```java
StringBuilder sb = new StringBuilder("java");
for (int i = 0; i < sb.length(); i++) {
    if (sb.charAt(i) == 'a') {
        sb.setCharAt(i, '4');
    }
}
// "j4v4"
```

---

## length, capacity e setLength

### `length()` e `isEmpty()`

```java
new StringBuilder("Java").length();       // 4
new StringBuilder().isEmpty();            // true   (Java 15+)
```

### `capacity()`: quanto cabe sem ampliar

```java
new StringBuilder().capacity();           // 16
new StringBuilder("abc").capacity();      // 19
new StringBuilder(100).capacity();        // 100
```

| | `length()` | `capacity()` |
|---|---|---|
| O que é | Quantos caracteres o texto **tem** | Quantos caracteres **cabem** sem ampliar o buffer |
| Muda quando | O texto é alterado | O buffer precisa crescer |
| Regra | Sempre `length() <= capacity()` | |

Ao encher, a capacidade cresce aproximadamente ao dobro (`capacidade * 2 + 2`): 16, 34, 70, 142, 286...

### `ensureCapacity` e `trimToSize`

```java
StringBuilder sb = new StringBuilder();
sb.ensureCapacity(100);       // garante espaço para pelo menos 100 caracteres
sb.capacity();                // 100

sb.append("abc");
sb.trimToSize();              // reduz o buffer ao tamanho do texto
sb.capacity();                // 3
```

Uso raro: só ajuda em textos muito grandes, quando você quer evitar ampliações (`ensureCapacity`) ou liberar memória sobrando (`trimToSize`).

### `setLength(n)`: cortar, esvaziar ou estender

```java
StringBuilder sb = new StringBuilder("abcdef");

sb.setLength(3);          // "abc"     (corta)
sb.setLength(5);          // length 5; os dois novos espaços são o caractere nulo '\0'
sb.charAt(4);             // '\0'      (código 0, não aparece como espaço)
sb.setLength(0);          // ""        (esvazia)
sb.setLength(-1);         // StringIndexOutOfBoundsException
```

| Uso | Código |
|---|---|
| Esvaziar para reaproveitar | `sb.setLength(0)` |
| Cortar o final | `sb.setLength(sb.length() - 2)` |
| Truncar em um tamanho máximo | `if (sb.length() > max) sb.setLength(max)` |

> [!WARNING]
> Estender com `setLength` para um valor **maior** preenche com o caractere nulo `'\0'`, não com espaços. Raramente é o que se quer: para preencher com espaços, use `sb.append(" ".repeat(n))`.

---

## toString

Gera uma **`String` nova**, copiada do conteúdo atual do buffer.

```java
StringBuilder sb = new StringBuilder("abc");
String foto = sb.toString();        // "abc"
sb.append("def");

System.out.println(foto);           // abc      (a String já criada não muda)
System.out.println(sb);             // abcdef
```

| Detalhe | Explicação |
|---|---|
| Faz uma **cópia** | Alterar o `StringBuilder` depois não afeta a String já gerada |
| Custa uma cópia do texto | Chame **uma vez**, no fim da montagem, e não a cada volta de um laço |
| É chamado automaticamente | Em `System.out.println(sb)`, em `"texto" + sb` e em `String.valueOf(sb)` |

```java
System.out.println(sb);                   // chama toString() sozinho
"Resultado: " + sb;                       // idem
String.valueOf(sb);                       // idem
```

> [!NOTE]
> Se o `StringBuilder` for passado onde se espera uma `String`, o código não compila. Aí é preciso `sb.toString()` de forma explícita: `String s = sb;` é erro.

---

## Busca: indexOf e lastIndexOf

Funcionam como na `String`, mas só aceitam **texto** (`String`), não `char` solto. Devolvem a posição ou **`-1`** se não encontrarem.

```java
StringBuilder sb = new StringBuilder("banana");
sb.indexOf("an");            // 1
sb.indexOf("an", 2);         // 3   (procurando a partir da posição 2)
sb.lastIndexOf("an");        // 3
sb.indexOf("z");             // -1
```

| Método | O que faz |
|---|---|
| `indexOf(texto)` | Primeira ocorrência |
| `indexOf(texto, desde)` | Primeira ocorrência a partir de `desde` |
| `lastIndexOf(texto)` | Última ocorrência |

O `StringBuilder` não tem `contains`, `startsWith` ou `endsWith`. As formas equivalentes:

```java
sb.indexOf("an") >= 0;                       // equivale a contains
sb.indexOf("ba") == 0;                       // equivale a startsWith
sb.toString().contains("an");                // converter funciona (cria uma cópia)
```

---

## Extração: substring e subSequence

Devolvem uma **`String`** (e não um `StringBuilder`) com um trecho do texto, **sem alterar** o original.

```java
StringBuilder sb = new StringBuilder("Spring Boot");
sb.substring(7);             // "Boot"     (da posição 7 até o fim)
sb.substring(0, 6);          // "Spring"   (posições 0 a 5)
sb.subSequence(0, 6);        // "Spring"   (igual, tipado como CharSequence)
```

---

## Outros métodos úteis

| Método | O que faz | Exemplo | Resultado |
|---|---|---|---|
| `repeat(texto, n)` | Acrescenta o texto `n` vezes (**Java 21+**) | `new StringBuilder().repeat("ab", 3)` | `"ababab"` |
| `repeat(codePoint, n)` | Acrescenta um caractere `n` vezes (**Java 21+**) | `new StringBuilder().repeat('-', 5)` | `"-----"` |
| `chars()` | Stream dos códigos dos caracteres | `new StringBuilder("banana").chars().filter(c -> c == 'a').count()` | `3` |
| `codePointAt(i)` | Código Unicode na posição | `new StringBuilder("A").codePointAt(0)` | `65` |
| `compareTo(outro)` | Ordem alfabética (**Java 11+**) | `new StringBuilder("apple").compareTo(new StringBuilder("banana"))` | `-1` |
| `getChars(ini, fim, dest, pos)` | Copia um trecho para um array de `char` | veja abaixo | |
| `ensureCapacity(n)` | Reserva espaço | | |
| `trimToSize()` | Reduz o buffer | | |

```java
char[] destino = new char[3];
new StringBuilder("abcdef").getChars(1, 4, destino, 0);      // copia as posições 1 a 3
Arrays.toString(destino);                                    // [b, c, d]
```

Em versões do Java anteriores à 21, use `"ab".repeat(3)` (da `String`, disponível desde o Java 11) dentro do `append`:

```java
sb.append("ab".repeat(3));          // funciona do Java 11 em diante
```

---

## Receitas prontas

### Separador entre itens (sem vírgula sobrando)

```java
StringBuilder sb = new StringBuilder();
for (String nome : List.of("Ana", "Bia", "Caio")) {
    if (sb.length() > 0) {
        sb.append(", ");
    }
    sb.append(nome);
}
// "Ana, Bia, Caio"
```

### Cortar o separador final

```java
StringBuilder sb = new StringBuilder();
for (String nome : List.of("Ana", "Bia", "Caio")) {
    sb.append(nome).append(", ");
}
sb.setLength(sb.length() - 2);
// "Ana, Bia, Caio"
```

### Separador de milhar

Insere um ponto a cada 3 dígitos, **da direita para a esquerda**:

```java
static String milhar(long n) {
    StringBuilder sb = new StringBuilder(Long.toString(n));
    for (int i = sb.length() - 3; i > 0; i -= 3) {
        sb.insert(i, '.');
    }
    return sb.toString();
}

milhar(1234567);    // "1.234.567"
milhar(1000);       // "1.000"
milhar(999);        // "999"
milhar(0);          // "0"
```

### Remover todas as ocorrências de um caractere

```java
static String removerChar(String t, char c) {
    StringBuilder sb = new StringBuilder();
    for (char ch : t.toCharArray()) {
        if (ch != c) {
            sb.append(ch);
        }
    }
    return sb.toString();
}

removerChar("Programação em Java", 'a');       // "Progrmção em Jv"
```

### Converter para binário

```java
static String binario(int n) {
    if (n == 0) return "0";
    StringBuilder sb = new StringBuilder();
    while (n > 0) {
        sb.append(n % 2);
        n /= 2;
    }
    return sb.reverse().toString();
}

binario(10);       // "1010"
binario(255);      // "11111111"
```

### Remover espaços do final

O `StringBuilder` não tem `trim`. Para tirar os espaços do final no próprio buffer:

```java
StringBuilder sb = new StringBuilder("  oi  ");
while (sb.length() > 0 && sb.charAt(sb.length() - 1) == ' ') {
    sb.setLength(sb.length() - 1);
}
// "  oi"
```

Para o `trim` completo, converta: `sb.toString().strip()`.

---

## Tabela-resumo

| Método | Altera o builder? | Devolve | Exemplo (a partir de `"abcdef"`) | Resultado |
|---|---|---|---|---|
| `append(x)` | Sim | `StringBuilder` | `append("!")` | `"abcdef!"` |
| `insert(i, x)` | Sim | `StringBuilder` | `insert(0, "X")` | `"Xabcdef"` |
| `replace(i, f, s)` | Sim | `StringBuilder` | `replace(1, 3, "ZZ")` | `"aZZdef"` |
| `delete(i, f)` | Sim | `StringBuilder` | `delete(1, 3)` | `"adef"` |
| `deleteCharAt(i)` | Sim | `StringBuilder` | `deleteCharAt(2)` | `"abdef"` |
| `reverse()` | Sim | `StringBuilder` | `reverse()` | `"fedcba"` |
| `setCharAt(i, c)` | Sim | `void` | `setCharAt(0, 'Z')` | `"Zbcdef"` |
| `setLength(n)` | Sim | `void` | `setLength(3)` | `"abc"` |
| `charAt(i)` | Não | `char` | `charAt(1)` | `'b'` |
| `length()` | Não | `int` | `length()` | `6` |
| `capacity()` | Não | `int` | `new StringBuilder("abcdef").capacity()` | `22` |
| `isEmpty()` | Não | `boolean` | `isEmpty()` | `false` |
| `indexOf(s)` | Não | `int` | `indexOf("cd")` | `2` |
| `lastIndexOf(s)` | Não | `int` | `lastIndexOf("f")` | `5` |
| `substring(i, f)` | Não | `String` | `substring(1, 4)` | `"bcd"` |
| `toString()` | Não | `String` | `toString()` | `"abcdef"` |

---

## Exemplo completo explicado

Uma classe utilitária que reúne vários métodos do `StringBuilder`: separador de milhar, binário, substituição de texto, inversão de palavras, tabela e árvore de diretórios em texto.

```java
import java.util.List;
import java.util.Locale;

public final class TextoBuilder {

    private TextoBuilder() { }

    /** 1234567 -> "1.234.567" */
    public static String milhar(long n) {
        StringBuilder sb = new StringBuilder(Long.toString(n));
        for (int i = sb.length() - 3; i > 0; i -= 3) {
            sb.insert(i, '.');
        }
        return sb.toString();
    }

    /** 10 -> "1010" */
    public static String binario(int n) {
        if (n == 0) return "0";
        StringBuilder sb = new StringBuilder();
        while (n > 0) {
            sb.append(n % 2);
            n /= 2;
        }
        return sb.reverse().toString();
    }

    /** Troca todas as ocorrências de "de" por "para", no próprio builder. */
    public static StringBuilder substituirTodos(StringBuilder sb, String de, String para) {
        int pos = sb.indexOf(de);
        while (pos != -1) {
            sb.replace(pos, pos + de.length(), para);
            pos = sb.indexOf(de, pos + para.length());
        }
        return sb;
    }

    /** "Spring Boot com Redis" -> "Redis com Boot Spring" */
    public static String inverterPalavras(String texto) {
        StringBuilder r = new StringBuilder();
        String[] palavras = texto.split("\\s+");
        for (int i = palavras.length - 1; i >= 0; i--) {
            r.append(palavras[i]);
            if (i > 0) r.append(' ');
        }
        return r.toString();
    }

    /** Tabela ASCII com nomes e preços. */
    public static String tabela(List<String> nomes, List<Double> precos) {
        int largura = nomes.stream().mapToInt(String::length).max().orElse(0);
        StringBuilder sb = new StringBuilder();

        sb.append('+').append("-".repeat(largura + 2)).append('+').append("-".repeat(10)).append("+\n");
        for (int i = 0; i < nomes.size(); i++) {
            sb.append("| ").append(nomes.get(i))
              .append(" ".repeat(largura - nomes.get(i).length()))
              .append(" | ").append(String.format(Locale.US, "%8.2f", precos.get(i)))
              .append(" |\n");
        }
        sb.append('+').append("-".repeat(largura + 2)).append('+').append("-".repeat(10)).append('+');
        return sb.toString();
    }

    /** Lista de nome e nível, com indentação de 2 espaços por nível. */
    public static String arvore(String[][] itens) {
        StringBuilder sb = new StringBuilder();
        for (String[] item : itens) {
            int nivel = Integer.parseInt(item[1]);
            sb.append("  ".repeat(nivel)).append(item[0]).append('\n');
        }
        return sb.toString();
    }
}
```

Resultados:

| Chamada | Resultado |
|---|---|
| `milhar(1234567)` | `1.234.567` |
| `milhar(999)` | `999` |
| `milhar(1000)` | `1.000` |
| `binario(10)` | `1010` |
| `binario(255)` | `11111111` |
| `substituirTodos(new StringBuilder("banana"), "an", "AN")` | `bANANa` |
| `substituirTodos(new StringBuilder("aaa"), "a", "aa")` | `aaaaaa` |
| `inverterPalavras("Spring Boot com Redis")` | `Redis com Boot Spring` |

`tabela(List.of("Teclado", "Mouse"), List.of(299.9, 89.5))`:

```text
+---------+----------+
| Teclado |   299.90 |
| Mouse   |    89.50 |
+---------+----------+
```

`arvore(new String[][]{{"src","0"},{"main","1"},{"App.java","2"},{"test","1"}})`:

```text
src
  main
    App.java
  test
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `new StringBuilder(Long.toString(n))` | Começa com os dígitos do número, ainda sem pontos |
| `for (int i = sb.length() - 3; i > 0; i -= 3)` | Vai da direita para a esquerda, de 3 em 3: assim, as posições à esquerda **não se deslocam** antes de serem usadas |
| `sb.insert(i, '.')` | Coloca o ponto antes do grupo de 3 dígitos |
| `sb.append(n % 2)` e `reverse()` | Os restos da divisão por 2 saem do último para o primeiro dígito, então inverte-se no final |
| `sb.indexOf(de)` com `replace(pos, pos + de.length(), para)` | Localiza e troca o trecho **por posição** |
| `sb.indexOf(de, pos + para.length())` | Continua a busca **depois** do texto inserido, evitando laço infinito |
| `largura - nomes.get(i).length()` | Quantos espaços faltam para alinhar a coluna |
| `"-".repeat(n)` e `" ".repeat(n)` | Montam linhas e preenchimentos sem laço |
| `String.format(Locale.US, "%8.2f", ...)` | Número com 2 casas e largura 8, com ponto decimal fixo |
| `"  ".repeat(nivel)` | Indentação proporcional ao nível |
| Variável `sb` sempre local | Cada chamada tem o seu próprio builder: seguro com várias threads |

---

## Exceções e mensagens de erro

Os métodos com posições lançam `StringIndexOutOfBoundsException` quando recebem um índice inválido.

| Chamada (em um builder de tamanho indicado) | Erro |
|---|---|
| `charAt(4)` em `"Java"` | `Index 4 out of bounds for length 4` |
| `setCharAt(4, 'x')` em `"casa"` | `Index 4 out of bounds for length 4` |
| `deleteCharAt(6)` em `"abcdef"` | `Index 6 out of bounds for length 6` |
| `delete(4, 2)` em `"abcdef"` | `Range [4, 2) out of bounds for length 6` |
| `delete(5, 6)` em `"abc"` | `Range [5, 3) out of bounds for length 3` |
| `replace(5, 6, "x")` em `"abc"` | `Range [5, 3) out of bounds for length 3` |
| `insert(10, "x")` em `"abcdef"` | `Range [10, 6) out of bounds for length 6` |
| `setLength(-1)` | `String index out of range: -1` |
| `new StringBuilder((String) null)` | `NullPointerException` |

> [!NOTE]
> Os textos das mensagens são do Java 21 e mudam um pouco entre versões. O que importa é o tipo da exceção e a regra: o índice precisa estar entre `0` e `length() - 1` (ou até `length()` em `insert`, `replace` e `substring`).

Tolerâncias: o **fim** maior que o tamanho é **ajustado** (sem erro) em `delete(2, 100)` e `replace(2, 100, "X")`, mas o **início** nunca pode passar do tamanho.

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| `append('a' + 1)` acrescenta `98` | A conta com `char` resulta em `int` | `append((char) ('a' + 1))` |
| Aparece o texto `null` no resultado | `append` de valor nulo acrescenta `"null"` | `append(Objects.toString(valor, ""))` |
| `sb.setCharAt(...).append(...)` não compila | `setCharAt` e `setLength` retornam `void` | Chamar em linhas separadas |
| `delete(1, 3)` apagou menos do que esperado | O fim é **exclusivo** | `delete(inicio, inicio + quantidade)` |
| `replace` não trocou todas as ocorrências | Troca por posição, e não por texto | Laço com `indexOf` e `replace` |
| Laço infinito no `substituirTodos` | A busca recomeça dentro do texto inserido | Continuar a partir de `pos + para.length()` |
| `deleteCharAt(sb.length() - 1)` falha | O builder está vazio (posição `-1`) | Checar `sb.length() > 0` |
| `insert(0, x)` lento em laço grande | Cada inserção desloca o texto todo | `append` e `reverse()` no final |
| `sb1.equals(sb2)` dá `false` | `equals` compara identidade | `compareTo(...) == 0` ou `toString().equals(...)` |
| `sb.contains("x")` não compila | A classe não tem `contains` | `sb.indexOf("x") >= 0` |
| `String s = sb;` não compila | `StringBuilder` não é `String` | `sb.toString()` |
| `setLength(10)` deixou "buracos" invisíveis | Preenche com `'\0'` e não com espaços | `append(" ".repeat(n))` |
| `toString()` chamado em cada volta | Copia o texto todo a cada chamada | Chamar uma vez, depois do laço |
| Resultado "bagunçado" com várias threads | `StringBuilder` não é thread-safe | Um builder local por thread/método |
| `new StringBuilder('A')` vazio | O `char` vira capacidade | `new StringBuilder("A")` |
| `repeat` não existe | O método da classe só existe a partir do Java 21 | `append("ab".repeat(3))` |
| `capacity()` "não bate" com `length()` | São coisas diferentes | `length()` é o tamanho do texto |

---

## Boas práticas

- [x] Encadear: `sb.append(a).append(b).append(c)`
- [x] Não concatenar com `+` dentro de `append`
- [x] Usar `append` (e não `insert(0, ...)`) para montar texto em laços
- [x] Usar `setLength(0)` para reaproveitar o builder e `setLength(len - n)` para cortar o final
- [x] Conferir `length()` antes de `charAt`, `deleteCharAt`, `delete` e `insert`
- [x] Lembrar que o **fim** dos intervalos é exclusivo
- [x] Combinar `indexOf` e `replace` para trocar por conteúdo; para casos simples, converter e usar `String.replace`
- [x] Chamar `toString()` uma única vez, no fim
- [x] Usar `compareTo` ou `contentEquals` para comparar conteúdo
- [x] Manter o `StringBuilder` como variável local
- [x] Usar `Objects.toString(valor, "")` ao anexar valores que podem ser `null`
- [x] Informar a capacidade inicial só quando o tamanho final for grande e conhecido

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
StringBuilder sb = new StringBuilder('A');                // vazio: o char vira capacidade

for (int i = 0; i < itens.size(); i++) {
    sb.append(itens.get(i) + ", ");                       // concatenação dentro do append
    sb.insert(0, itens.get(i));                           // insert no começo em laço
    String parcial = sb.toString();                       // cópia a cada volta
}

sb.deleteCharAt(sb.length() - 1);                         // falha se estiver vazio
sb.append('a' + 1);                                       // acrescenta "98"
if (sb.equals(outroSb)) { ... }                           // compara identidade
sb.setCharAt(0, 'X').append("!");                         // não compila: setCharAt é void
```

</details>

## Referências

- [Javadoc: `java.lang.StringBuilder`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html)
- [Javadoc: `java.lang.AbstractStringBuilder` (métodos herdados)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html#methods-inherited-from-class-java.lang.Object)
- [Javadoc: `java.lang.CharSequence`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/CharSequence.html)
- [Dev.java: tutorial de Strings e StringBuilder](https://dev.java/learn/numbers-strings/strings/)
- [Guia deste repositório: StringBuilder em Java](stringbuilder.md)
- [Guia deste repositório: Métodos da classe String](metodos-string.md)
- [Guia deste repositório: String em Java](string.md)
