## Java: Métodos das Classes de Localização

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)

Referência de métodos. Os conceitos estão em [05-localizacao-conceitos.md](05-localizacao-conceitos.md).

##  Sumário

- [Locale](#locale)
- [ResourceBundle](#resourcebundle)
- [MessageFormat e ChoiceFormat](#messageformat-e-choiceformat)
- [Números e moedas](#números-e-moedas)
- [Currency](#currency)
- [Datas localizadas](#datas-localizadas)
- [Collator](#collator)
- [MessageSource (Spring)](#messagesource-spring)
- [Código completo](#código-completo)

## Locale

| Método | O que faz |
|---|---|
| `Locale.forLanguageTag("pt-BR")` | Cria a partir da etiqueta |
| `Locale.of("pt", "BR")` | Cria (**Java 19+**) |
| `Locale.US`, `Locale.FRANCE` | Constantes (não existe uma para o Brasil) |
| `getDefault()` / `setDefault(l)` | Locale da JVM |
| `getLanguage()` / `getCountry()` | `pt` / `BR` |
| `getDisplayLanguage(l)` / `getDisplayCountry(l)` | Nomes traduzidos |
| `toLanguageTag()` | `pt-BR` |

## ResourceBundle

| Método | O que faz |
|---|---|
| `getBundle("messages", locale)` | Carrega o arquivo adequado |
| `getString(chave)` | Lê o texto |
| `containsKey(chave)` | A chave existe? |
| `keySet()` | Todas as chaves |

## MessageFormat e ChoiceFormat

```java
MessageFormat mf = new MessageFormat("{0} comprou {1} itens", locale);
String texto = mf.format(new Object[]{"Ana", 3});

// plural
String padrao = "{0,choice,0#nenhum item|1#um item|1<{0,number,integer} itens}";
MessageFormat.format(padrao, 5);   // "5 itens"
```

`MessageFormat.format(...)` estático usa o locale padrão. Para escolher o idioma, use o construtor com `Locale`.

## Números e moedas

| Método | O que faz |
|---|---|
| `NumberFormat.getNumberInstance(l)` | Número comum |
| `getCurrencyInstance(l)` | Moeda |
| `getPercentInstance(l)` | Percentual (`0.15` vira 15%) |
| `getIntegerInstance(l)` | Sem casas decimais |
| `getCompactNumberInstance(l, Style.SHORT)` | Forma curta |
| `format(n)` | Número para texto |
| `parse(texto)` | Texto para `Number` (lança `ParseException`) |
| `setMinimumFractionDigits` / `setMaximumFractionDigits` | Casas decimais |
| `setRoundingMode(RoundingMode.HALF_UP)` | Arredondamento |

```java
DecimalFormatSymbols simbolos = DecimalFormatSymbols.getInstance(locale);
DecimalFormat df = new DecimalFormat("#,##0.00", simbolos);
```

| Símbolo | Significado |
|---|---|
| `0` | Dígito obrigatório |
| `#` | Dígito opcional |
| `,` | Separador de milhar (traduzido pelo locale) |
| `.` | Separador decimal (traduzido pelo locale) |

> [!WARNING]
> `NumberFormat` e `DecimalFormat` **não são thread-safe**. Crie uma instância por uso.

## Currency

| Método | O que faz |
|---|---|
| `Currency.getInstance("BRL")` | Pelo código ISO |
| `Currency.getInstance(locale)` | Pela região (precisa ter país) |
| `getCurrencyCode()` | `BRL` |
| `getSymbol(locale)` | `R$` |
| `getDisplayName(locale)` | Nome da moeda |
| `getDefaultFractionDigits()` | Casas decimais |

## Datas localizadas

```java
DateTimeFormatter f = DateTimeFormatter
        .ofLocalizedDate(FormatStyle.LONG)    // SHORT, MEDIUM, LONG, FULL
        .withLocale(locale);
String texto = LocalDate.of(2026, 12, 27).format(f);
```

Também existem `ofLocalizedTime` e `ofLocalizedDateTime`.

## Collator

| Método | O que faz |
|---|---|
| `Collator.getInstance(l)` | Comparador do idioma |
| `compare(a, b)` | Ordena dois textos |
| `setStrength(Collator.PRIMARY)` | Ignora acentos e maiúsculas |
| `equals(a, b)` | Iguais segundo a força definida |

```java
nomes.sort(Collator.getInstance(locale));
```

## MessageSource (Spring)

| Método | O que faz |
|---|---|
| `getMessage(codigo, args, locale)` | Lança `NoSuchMessageException` se não achar |
| `getMessage(codigo, args, textoPadrao, locale)` | Usa o texto padrão |
| `LocaleContextHolder.getLocale()` | Locale da requisição, útil em Services |

## Código completo

```java
import java.text.*;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.time.format.FormatStyle;
import java.util.*;

public class LocalizacaoDemo {
    public static void main(String[] args) throws ParseException {
        Locale br = Locale.forLanguageTag("pt-BR");

        for (Locale l : List.of(br, Locale.US, Locale.FRANCE)) {
            System.out.println(NumberFormat.getCurrencyInstance(l).format(1234.56));
            System.out.println(LocalDate.of(2026, 12, 27)
                    .format(DateTimeFormatter.ofLocalizedDate(FormatStyle.LONG).withLocale(l)));
        }

        Number lido = NumberFormat.getNumberInstance(br).parse("1.234,56");
        System.out.println(lido.doubleValue());

        List<String> nomes = new ArrayList<>(List.of("Zeca", "Álvaro", "Bruno"));
        nomes.sort(Collator.getInstance(br));
        System.out.println(nomes);

        System.out.println(new MessageFormat("Olá, {0}!", br)
                .format(new Object[]{"Ana"}));
    }
}
```