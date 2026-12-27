## Java: Localização, o que são as classes e onde usar

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Tema](https://img.shields.io/badge/i18n-l10n-blue)

Guia conceitual sobre adaptar um sistema a **idiomas e regiões**. Os métodos ficam em [06-localizacao-metodos.md](06-localizacao-metodos.md).

##  Sumário

- [i18n e l10n](#i18n-e-l10n)
- [O fluxo](#o-fluxo)
- [As classes e onde usar](#as-classes-e-onde-usar)
- [Arquivos de mensagens](#arquivos-de-mensagens)
- [No Spring Boot](#no-spring-boot)
- [Erros comuns](#erros-comuns)
- [Referências](#-referências)

## i18n e l10n

| Termo | Significado |
|---|---|
| **Internacionalização (i18n)** | Preparar o código para vários idiomas, sem textos fixos |
| **Localização (l10n)** | Adaptar a uma região: tradução, moeda, datas, números |

| Item | `pt-BR` | `en-US` |
|---|---|---|
| Número | 1.234,56 | 1,234.56 |
| Moeda | R$ 1.234,56 | $1,234.56 |
| Data curta | 27/12/2026 | 12/27/26 |

> [!NOTE]
> A formatação exata pode mudar entre versões do JDK. Evite testes que dependam de cada espaço ou caractere.

## O fluxo

```mermaid
flowchart LR
    A["Usuário"] --> B["Locale (pt-BR, en-US...)"]
    B --> C["ResourceBundle: textos"]
    B --> D["NumberFormat: números e moeda"]
    B --> E["DateTimeFormatter: datas"]
    B --> F["Collator: ordenação"]
```

## As classes e onde usar

| Classe | O que é | Onde usar |
|---|---|---|
| `Locale` | Idioma e região | Ponto de partida de tudo |
| `ResourceBundle` | Carrega textos traduzidos | Menus, mensagens de erro |
| `MessageFormat` | Texto com parâmetros | "Olá, {0}" |
| `ChoiceFormat` | Texto conforme um número | Plural simples |
| `NumberFormat` | Formata e lê números | Preços, percentuais |
| `DecimalFormat` | Padrão numérico próprio | Relatórios |
| `DecimalFormatSymbols` | Separadores de um idioma | Junto com `DecimalFormat` |
| `CompactNumberFormat` | Forma curta ("mil", "K") | Painéis e redes sociais |
| `Currency` | Moeda (ISO 4217) | Sistemas com várias moedas |
| `DateTimeFormatter` | Datas localizadas | Telas e e-mails |
| `Collator` | Compara textos por idioma | Ordenar nomes com acentos |
| `ZoneId` | Fuso horário | Horário do usuário |

> [!IMPORTANT]
> **Locale não define fuso nem converte moeda.** `en-US` muda o formato, mas não transforma reais em dólares.

## Arquivos de mensagens

Ficam em `src/main/resources`:

```text
messages.properties          (padrão)
messages_pt_BR.properties    (português do Brasil)
messages_en.properties       (inglês)
```

```properties
# messages.properties
saudacao=Olá, {0}!

# messages_en.properties
saudacao=Hello, {0}!
```

O `ResourceBundle` procura do mais específico para o mais geral (`pt_BR`, depois `pt`). Se não achar o idioma pedido, ainda tenta o **locale padrão da JVM** antes do arquivo base.

## No Spring Boot

| Peça | Função |
|---|---|
| `MessageSource` | Busca mensagens pelo código e `Locale` |
| `LocaleResolver` | Descobre o idioma da requisição |
| `AcceptHeaderLocaleResolver` | Usa o cabeçalho `Accept-Language` |
| `LocaleContextHolder` | Locale da requisição atual |

```properties
spring.messages.basename=messages
spring.messages.encoding=UTF-8
```

```java
@RestController
public class SaudacaoController {
    private final MessageSource messages;

    public SaudacaoController(MessageSource messages) {
        this.messages = messages;
    }

    @GetMapping("/saudacao")
    public String saudacao(@RequestParam String nome, Locale locale) {
        return messages.getMessage("saudacao", new Object[]{nome}, locale);
    }
}
```

## Erros comuns

| Problema | Solução |
|---|---|
| `new Locale("pt_BR")` | Use `Locale.forLanguageTag("pt-BR")` (com hífen) |
| Depender de `Locale.getDefault()` no servidor | Passe o `Locale` explicitamente |
| `MissingResourceException` | Confira nome e pasta do arquivo base |
| Apóstrofo some no `MessageFormat` | Escreva `''` |
| Concatenar frases traduzidas | Use uma frase inteira com `{0}` |

##  Referências

- [Java 17 API: Locale](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Locale.html)
- [Java Tutorials: Internationalization](https://docs.oracle.com/javase/tutorial/i18n/)
- [Spring Boot: Internationalization](https://docs.spring.io/spring-boot/reference/features/internationalization.html)