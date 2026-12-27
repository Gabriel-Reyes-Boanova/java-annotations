## Java: Métodos das Classes Wrapper

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)

Referência de métodos. Os conceitos estão em [01-wrappers-conceitos.md](01-wrappers-conceitos.md).

##  Sumário

- [Métodos em comum](#métodos-em-comum)
- [Integer e Long](#integer-e-long)
- [Byte e Short](#byte-e-short)
- [Float e Double](#float-e-double)
- [Character](#character)
- [Boolean](#boolean)
- [Código completo](#código-completo)

## Métodos em comum

| Método | O que faz | Exemplo |
|---|---|---|
| `valueOf(x)` | Devolve o **Wrapper** | `Integer.valueOf("10")` |
| `parseXxx(s)` | Converte texto em **primitivo** (não existe em `Character`) | `Integer.parseInt("10")` |
| `xxxValue()` | Extrai o primitivo | `obj.intValue()` |
| `toString(v)` | Converte em texto | `Integer.toString(10)` |
| `equals(o)` | Compara valor **e tipo** | `Long.valueOf(1).equals(1)` é `false` |
| `compareTo(o)` | Ordena: negativo, zero ou positivo | `a.compareTo(b)` |
| `compare(a, b)` | Versão estática, ótima em `Comparator` | `Integer.compare(3, 5)` |
| `hashCode()` | Usado em `HashMap` e `HashSet` | `obj.hashCode()` |

As seis classes numéricas herdam de `Number`: `byteValue()`, `shortValue()`, `intValue()`, `longValue()`, `floatValue()` e `doubleValue()`.

> [!WARNING]
> Converter para um tipo menor pode **perder dados**: `Integer.valueOf(200).byteValue()` resulta em `-56`.

## Integer e Long

`Long` tem os equivalentes da maioria destes métodos (`parseLong`, `Long.sum`...).

| Método | O que faz | Exemplo → resultado |
|---|---|---|
| `parseInt(s)` | Texto para `int` | `parseInt("42")` → `42` |
| `parseInt(s, base)` | Texto em outra base | `parseInt("101", 2)` → `5` |
| `sum(a, b)` | Soma | `sum(2, 3)` → `5` |
| `max` / `min` | Maior ou menor | `max(2, 9)` → `9` |
| `signum(n)` | Sinal: -1, 0 ou 1 | `signum(-7)` → `-1` |
| `toBinaryString(n)` | Binário | `10` → `"1010"` |
| `toOctalString(n)` | Octal | `10` → `"12"` |
| `toHexString(n)` | Hexadecimal | `255` → `"ff"` |
| `decode(s)` | Entende prefixos `0x` e `0` | `decode("0x1F")` → `31` |
| `bitCount(n)` | Quantidade de bits 1 | `bitCount(7)` → `3` |
| `reverse(n)` | Inverte os bits | `reverse(1)` → `MIN_VALUE` |
| `parseUnsignedInt(s)` | Lê sem sinal | até `4294967295` |

Constantes: `MIN_VALUE`, `MAX_VALUE`, `SIZE` (bits) e `BYTES`.

**Onde usar:** ler parâmetros de texto, ordenar listas, `map.merge(chave, 1, Integer::sum)` para contagem.

> [!NOTE]
> `Integer.MAX_VALUE + 1` **não lança erro**: o valor "dá a volta". Para detectar, use `Math.addExact`.

## Byte e Short

| Método | O que faz |
|---|---|
| `Byte.parseByte(s)` / `Short.parseShort(s)` | Texto para primitivo |
| `Byte.toUnsignedInt(b)` | Lê o byte como 0 a 255 |
| `Short.toUnsignedInt(s)` | Lê o short como 0 a 65535 |
| `Short.reverseBytes(s)` | Troca a ordem dos bytes |

**Onde usar:** arquivos binários, redes, hardware.

## Float e Double

| Método | O que faz | Exemplo |
|---|---|---|
| `parseDouble(s)` / `parseFloat(s)` | Texto para decimal (ponto, não vírgula) | `parseDouble("3.5")` |
| `isNaN(v)` | É "não é número"? | `isNaN(0.0 / 0.0)` → `true` |
| `isInfinite(v)` | É infinito? | `isInfinite(1.0 / 0)` → `true` |
| `isFinite(v)` | É um número comum? | `isFinite(2.5)` → `true` |
| `compare(a, b)` | Compara tratando `NaN` e `-0.0` | `compare(1.0, 2.0)` → negativo |
| `sum`, `max`, `min` | Operações | `Double.sum(1.5, 2)` |

> [!IMPORTANT]
> `Double.MIN_VALUE` é o **menor positivo**, não o menor número. O mais negativo é `-Double.MAX_VALUE`.

**Onde usar:** validar resultados de cálculos e ler medidas. Para texto no formato brasileiro (`3,5`), veja o guia de localização.

## Character

| Método | O que faz | Exemplo → resultado |
|---|---|---|
| `isDigit(c)` | É dígito? | `'7'` → `true` |
| `isLetter(c)` | É letra? | `'ç'` → `true` |
| `isLetterOrDigit(c)` | Letra ou dígito? | `'#'` → `false` |
| `isWhitespace(c)` | É espaço, tab, quebra? | `' '` → `true` |
| `isUpperCase(c)` / `isLowerCase(c)` | Maiúscula ou minúscula? | `'A'` |
| `toUpperCase(c)` / `toLowerCase(c)` | Converte | `'a'` → `'A'` |
| `getNumericValue(c)` | Valor numérico | `'8'` → `8` |
| `digit(c, base)` | Valor na base | `digit('f', 16)` → `15` |

**Onde usar:** força de senha, limpeza de CPF e telefone, contagem de letras.

## Boolean

| Método | O que faz | Exemplo → resultado |
|---|---|---|
| `parseBoolean(s)` | `true` só se o texto for "true" (ignora maiúsculas) | `"sim"` → `false` |
| `valueOf(x)` | `Boolean.TRUE` ou `FALSE` | `valueOf("TRUE")` |
| `logicalAnd` / `logicalOr` / `logicalXor` | Operações lógicas, úteis em `reduce` | `logicalXor(true, false)` → `true` |
| `Boolean.TRUE.equals(x)` | Teste seguro contra `null` | |

**Onde usar:** ler configurações e variáveis de ambiente, flags opcionais.

## Código completo

```java
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class WrappersDemo {
    public static void main(String[] args) {
        int idade = Integer.parseInt("20");
        System.out.println(Integer.toBinaryString(idade));

        String senha = "Abc123";
        boolean temMaiuscula = senha.chars().anyMatch(Character::isUpperCase);
        boolean temDigito = senha.chars().anyMatch(Character::isDigit);
        System.out.println(temMaiuscula && temDigito);

        Map<Character, Integer> contagem = new HashMap<>();
        for (char c : "banana".toCharArray()) {
            contagem.merge(c, 1, Integer::sum);
        }
        System.out.println(contagem);

        List<Double> notas = List.of(7.5, 9.0, 6.0);
        double media = notas.stream().mapToDouble(Double::doubleValue).average().orElse(0);
        System.out.println(media);

        try {
            Integer.parseInt("abc");
        } catch (NumberFormatException e) {
            System.out.println("Entrada inválida");
        }
    }
}
```