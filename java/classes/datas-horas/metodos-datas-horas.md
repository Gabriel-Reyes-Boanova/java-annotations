## Java: Métodos das Classes de Data e Hora

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)

Referência de métodos. Os conceitos estão em [03-datas-horas-conceitos.md](03-datas-horas-conceitos.md).

##  Sumário

- [Padrão de nomes](#padrão-de-nomes)
- [LocalDate](#localdate)
- [LocalTime e LocalDateTime](#localtime-e-localdatetime)
- [Instant, fusos e deslocamentos](#instant-fusos-e-deslocamentos)
- [Duration, Period e ChronoUnit](#duration-period-e-chronounit)
- [Year, YearMonth, MonthDay e enums](#year-yearmonth-monthday-e-enums)
- [TemporalAdjusters](#temporaladjusters)
- [DateTimeFormatter](#datetimeformatter)
- [Clock](#clock)
- [Conversão com a API antiga](#conversão-com-a-api-antiga)
- [Código completo](#código-completo)

## Padrão de nomes

| Prefixo | Significado | Exemplo |
|---|---|---|
| `now` | Momento atual | `LocalDate.now()` |
| `of` | Cria a partir de valores | `LocalDate.of(2026, 12, 27)` |
| `parse` | Cria a partir de texto | `LocalDate.parse("2026-12-27")` |
| `get` | Lê um campo | `data.getYear()` |
| `with` | Cópia com um campo trocado | `data.withDayOfMonth(1)` |
| `plus` / `minus` | Cópia somada ou subtraída | `data.plusWeeks(2)` |
| `is` | Pergunta | `a.isBefore(b)` |
| `at` | Combina com outro objeto | `data.atTime(14, 30)` |
| `to` | Converte | `dataHora.toLocalDate()` |

## LocalDate

| Método | O que faz |
|---|---|
| `getDayOfMonth()`, `getMonthValue()`, `getYear()` | Lê as partes |
| `getDayOfWeek()`, `getDayOfYear()` | Dia da semana e do ano |
| `plusDays`, `plusMonths`, `plusYears`, `minusDays` | Aritmética |
| `isBefore`, `isAfter`, `isEqual` | Comparação |
| `isLeapYear()` | Ano bissexto |
| `lengthOfMonth()` | Dias do mês |
| `atStartOfDay()` | Vira `LocalDateTime` à meia-noite |

## LocalTime e LocalDateTime

| Método | O que faz |
|---|---|
| `LocalTime.of(14, 30)` | Cria um horário |
| `getHour()`, `getMinute()`, `getSecond()` | Lê as partes |
| `plusHours`, `plusMinutes` | Soma (a hora dá a volta após 23:59) |
| `LocalDateTime.of(data, hora)` | Junta data e hora |
| `toLocalDate()`, `toLocalTime()` | Separa |
| `truncatedTo(ChronoUnit.MINUTES)` | Descarta segundos |
| `atZone(zona)` | Vira `ZonedDateTime` |

## Instant, fusos e deslocamentos

| Método | O que faz |
|---|---|
| `Instant.now()` | Agora, em UTC |
| `Instant.ofEpochMilli(ms)` / `toEpochMilli()` | Milissegundos desde 1970 |
| `instant.atZone(zona)` | Mostra o instante em um fuso |
| `ZonedDateTime.now(zona)` | Agora em uma região |
| `withZoneSameInstant(zona)` | Converte mantendo o **mesmo momento** |
| `withZoneSameLocal(zona)` | Mantém o relógio e **muda o momento** |
| `toInstant()` | Volta para UTC |
| `ZoneId.of(...)`, `ZoneId.systemDefault()` | Obtém o fuso |
| `OffsetDateTime.of(dataHora, ZoneOffset.of("-03:00"))` | Cria com deslocamento |
| `OffsetTime.now()` | Hora com deslocamento |

## Duration, Period e ChronoUnit

| Método | O que faz |
|---|---|
| `Duration.between(a, b)` | Tempo entre dois horários ou instantes |
| `Duration.ofMinutes(15)` | Cria uma duração |
| `toDays()`, `toHours()`, `toMinutes()` | Total na unidade |
| `toMinutesPart()` | Só a parte dos minutos |
| `Period.between(a, b)` | Anos, meses e dias entre datas |
| `getYears()`, `getMonths()`, `getDays()` | Partes do período (`getDays` **não** é o total) |
| `ChronoUnit.DAYS.between(a, b)` | Total de dias |

## Year, YearMonth, MonthDay e enums

| Método | O que faz |
|---|---|
| `Year.isLeap(2028)` | `true` |
| `YearMonth.of(2027, 2).atEndOfMonth()` | `2027-02-28` |
| `MonthDay.of(12, 25).atYear(2026)` | Data do Natal de 2026 |
| `DayOfWeek.FRIDAY.plus(3)` | `MONDAY` |
| `Month.DECEMBER.getValue()` | `12` |
| `getDisplayName(TextStyle.FULL, locale)` | Nome traduzido do dia ou mês |

## TemporalAdjusters

```java
data.with(TemporalAdjusters.firstDayOfMonth());
data.with(TemporalAdjusters.lastDayOfMonth());
data.with(TemporalAdjusters.next(DayOfWeek.MONDAY));
data.with(TemporalAdjusters.previousOrSame(DayOfWeek.FRIDAY));
```

## DateTimeFormatter

| Método | O que faz |
|---|---|
| `ofPattern("dd/MM/uuuu")` | Padrão próprio |
| `ISO_LOCAL_DATE` | Padrão `2026-12-27` |
| `data.format(fmt)` | Objeto para texto |
| `LocalDate.parse(texto, fmt)` | Texto para objeto |
| `withResolverStyle(ResolverStyle.STRICT)` | Recusa datas como 31/02 |
| `withLocale(locale)` | Define o idioma |

| Símbolo | Significado |
|---|---|
| `dd` / `MM` / `uuuu` | Dia, mês, ano |
| `HH` / `mm` / `ss` | Hora (0 a 23), minuto, segundo |
| `EEEE` / `MMMM` | Nome do dia e do mês |

## Clock

`Clock.fixed(instant, zona)` "congela" o relógio. Receba um `Clock` no construtor e use `LocalDate.now(clock)` para **testar** regras que dependem de hoje.

## Conversão com a API antiga

| De | Para | Como |
|---|---|---|
| `Date` | `Instant` | `date.toInstant()` |
| `Instant` | `Date` | `Date.from(instant)` |
| `Calendar` | `Instant` | `calendar.toInstant()` |
| `java.sql.Date` | `LocalDate` | `sqlDate.toLocalDate()` |
| `Timestamp` | `LocalDateTime` | `timestamp.toLocalDateTime()` |

## Código completo

```java
import java.time.*;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.format.ResolverStyle;
import java.time.temporal.ChronoUnit;

public class DatasDemo {
    public static void main(String[] args) {
        DateTimeFormatter br = DateTimeFormatter.ofPattern("dd/MM/uuuu")
                .withResolverStyle(ResolverStyle.STRICT);

        LocalDate nascimento = LocalDate.parse("15/03/2005", br);
        LocalDate hoje = LocalDate.now();
        System.out.println("Idade: " + Period.between(nascimento, hoje).getYears());

        LocalDate vencimento = hoje.plusDays(30);
        System.out.println(vencimento.format(br));
        System.out.println(ChronoUnit.DAYS.between(hoje, vencimento));

        ZonedDateTime aqui = ZonedDateTime.now(ZoneId.of("America/Sao_Paulo"));
        System.out.println(aqui.withZoneSameInstant(ZoneId.of("Europe/Lisbon")));

        Instant expira = Instant.now().plus(Duration.ofMinutes(15));
        System.out.println(expira);

        try {
            LocalDate.parse("31/02/2026", br);
        } catch (DateTimeParseException e) {
            System.out.println("Data inválida");
        }
    }
}
```