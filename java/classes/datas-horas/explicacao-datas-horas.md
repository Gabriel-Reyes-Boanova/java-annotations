## Java: Datas e Horários, o que são as classes e onde usar

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![API](https://img.shields.io/badge/API-java.time-blue)

Guia conceitual do pacote **`java.time`**. Os métodos ficam em [04-datas-horas-metodos.md](04-datas-horas-metodos.md).

> [!IMPORTANT]
> Em código novo, use **`java.time`** (Java 8+). `Date`, `Calendar` e `SimpleDateFormat` são a API antiga: mutáveis e confusas.

##  Sumário

- [Ideias principais](#ideias-principais)
- [Qual classe usar](#qual-classe-usar)
- [As classes](#as-classes)
- [Classes antigas](#classes-antigas)
- [Banco de dados e JPA](#banco-de-dados-e-jpa)
- [Erros comuns](#erros-comuns)
- [Referências](#-referências)

## Ideias principais

- **Imutáveis e thread-safe:** `data.plusDays(1)` devolve um **novo** objeto.
- **Local:** data ou hora **sem fuso** ("o que está no calendário da parede").
- **Instant:** um ponto exato na linha do tempo, em UTC.
- **Zona:** regras de fuso de uma região, como `America/Sao_Paulo`.

## Qual classe usar

```mermaid
flowchart TD
    A{"O que você precisa?"} -->|Só a data| B["LocalDate"]
    A -->|Só a hora| C["LocalTime"]
    A -->|Data e hora sem fuso| D["LocalDateTime"]
    A -->|Momento exato| E{"Precisa da região?"}
    E -->|Não, registro técnico| F["Instant"]
    E -->|Só o deslocamento| G["OffsetDateTime"]
    E -->|Sim, regras do fuso| H["ZonedDateTime"]
    A -->|Quantidade de tempo| I{"Em quê?"}
    I -->|Anos, meses, dias| J["Period"]
    I -->|Horas, minutos, segundos| K["Duration"]
```

## As classes

| Classe | O que guarda | Exemplo de uso |
|---|---|---|
| `LocalDate` | `2026-12-27` | Data de nascimento, vencimento |
| `LocalTime` | `14:30:00` | Horário de abertura da loja |
| `LocalDateTime` | `2026-12-27T14:30` | Consulta marcada em um único local |
| `ZonedDateTime` | Data, hora e região | Reunião entre países |
| `OffsetDateTime` | Data, hora e `-03:00` | JSON de APIs, banco com fuso |
| `OffsetTime` | Hora e deslocamento | Uso raro |
| `Instant` | Ponto em UTC | `criadoEm`, logs, expiração de token |
| `Duration` | Segundos e nanos | Tempo de uma requisição, timeout |
| `Period` | Anos, meses e dias | Idade, prazo de garantia |
| `Year` | `2026` | Ano letivo, teste de bissexto |
| `YearMonth` | `2026-12` | Validade de cartão, fatura do mês |
| `MonthDay` | `--12-25` | Aniversário, feriado fixo |
| `DayOfWeek` / `Month` | Enums | Regras de dia útil, relatórios |
| `ZoneId` / `ZoneOffset` | Região / deslocamento | Conversão entre fusos |
| `DateTimeFormatter` | Padrão de texto | Exibir e ler datas |
| `ChronoUnit` | Unidade de tempo | Contar dias entre datas |
| `TemporalAdjusters` | Ajustes prontos | Último dia do mês |
| `Clock` | Relógio substituível | Testes automatizados |

> [!TIP]
> Guarde momentos em **UTC** (`Instant`) e converta para o fuso do usuário **só na hora de exibir**.

## Classes antigas

| Antiga | Problema | Substituta |
|---|---|---|
| `java.util.Date` | Mutável, mistura conceitos | `Instant` |
| `Calendar` | Meses começam em 0 | `ZonedDateTime` |
| `SimpleDateFormat` | Não é thread-safe | `DateTimeFormatter` |
| `TimeZone` | API limitada | `ZoneId` |
| `java.sql.Date` / `Timestamp` | Presas ao JDBC | `LocalDate` / `LocalDateTime` |

Você ainda as verá em **sistemas legados** e bibliotecas antigas.

## Banco de dados e JPA

| Java | Tipo comum no PostgreSQL |
|---|---|
| `LocalDate` | `DATE` |
| `LocalTime` | `TIME` |
| `LocalDateTime` | `TIMESTAMP` |
| `OffsetDateTime` / `Instant` | `TIMESTAMP WITH TIME ZONE` |

```java
@Column(name = "data_nascimento")
private LocalDate dataNascimento;

@Column(name = "criado_em", nullable = false, updatable = false)
private Instant criadoEm;
```

## Erros comuns

| Problema | Solução |
|---|---|
| Ignorar o retorno de `plusDays` | `data = data.plusDays(1);` |
| Padrão `YYYY` | É o ano baseado em semana. Use `yyyy` ou `uuuu` |
| Confundir `mm` e `MM` | `mm` = minuto, `MM` = mês |
| Fixar `-03:00` no código | Use `ZoneId.of("America/Sao_Paulo")` |
| `Duration` entre dois `LocalDate` | Lança exceção. Use `Period` ou `ChronoUnit.DAYS` |

##  Referências

- [Java 17 API: pacote java.time](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/time/package-summary.html)
- [Java Tutorials: Date Time](https://docs.oracle.com/javase/tutorial/datetime/)