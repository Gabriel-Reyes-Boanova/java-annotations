## Java: Classes Wrapper, o que são e onde usar

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Pacote](https://img.shields.io/badge/pacote-java.lang-blue)

Guia conceitual sobre as **classes Wrapper**: os objetos que "embrulham" os tipos primitivos. Os métodos ficam no arquivo [02-wrappers-metodos.md](02-wrappers-metodos.md).

> [!IMPORTANT]
> Os construtores como `new Integer(10)` estão **obsoletos** (desde o Java 9). Use `Integer.valueOf(10)` ou o **autoboxing**.

##  Sumário

- [O que é um Wrapper](#o-que-é-um-wrapper)
- [As oito classes](#as-oito-classes)
- [Cada classe e onde é usada](#cada-classe-e-onde-é-usada)
- [Autoboxing e unboxing](#autoboxing-e-unboxing)
- [Primitivo ou Wrapper?](#primitivo-ou-wrapper)
- [Cache e comparação](#cache-e-comparação)
- [Erros comuns](#erros-comuns)
- [Referências](#-referências)

## O que é um Wrapper

Um primitivo (`int`, `double`...) guarda **apenas o valor**. Um Wrapper é um **objeto** que guarda esse valor e, por isso:

| Capacidade | Primitivo | Wrapper |
|---|---|---|
| Aceitar `null` | Não | Sim |
| Entrar em coleções e genéricos (`List<T>`) | Não | Sim |
| Ter métodos | Não | Sim |
| Desempenho e memória | Melhor | Pior |

Todas são **imutáveis** e `final`: "alterar" um valor cria (ou reaproveita) outro objeto.

## As oito classes

| Primitivo | Wrapper | Tamanho | Faixa |
|---|---|---|---|
| `byte` | `Byte` | 8 bits | -128 a 127 |
| `short` | `Short` | 16 bits | -32.768 a 32.767 |
| `int` | `Integer` | 32 bits | cerca de ±2,1 bilhões |
| `long` | `Long` | 64 bits | cerca de ±9,2 quintilhões |
| `float` | `Float` | 32 bits | decimal, cerca de 7 dígitos |
| `double` | `Double` | 64 bits | decimal, cerca de 15 dígitos |
| `char` | `Character` | 16 bits | `'\u0000'` a `'\uffff'` |
| `boolean` | `Boolean` | não definido | `true` ou `false` |

```mermaid
classDiagram
    Object <|-- Number
    Object <|-- Character
    Object <|-- Boolean
    Number <|-- Byte
    Number <|-- Short
    Number <|-- Integer
    Number <|-- Long
    Number <|-- Float
    Number <|-- Double
```

## Cada classe e onde é usada

### Byte
Número inteiro muito pequeno. Aparece na leitura de **arquivos, imagens e protocolos de rede** (normalmente como `byte[]`).

### Short
Inteiro pequeno. Raro no dia a dia: **formatos binários**, áudio, sensores e sistemas legados.

### Integer
O inteiro mais usado. **Quantidades, idades, páginas, contadores**, chaves de `Map` e campos opcionais em DTOs.

### Long
Inteiro grande. É o tipo comum para **IDs de entidades JPA** (`private Long id;`), timestamps em milissegundos e tamanhos de arquivo.

### Float
Decimal de precisão simples. **Gráficos, jogos e sensores**, quando memória importa mais que precisão.

### Double
Decimal padrão do Java. **Medidas, médias, coordenadas e cálculos científicos**.

### Character
Um caractere. **Validação de senha, CPF, placas** e análise de texto.

### Boolean
Verdadeiro ou falso. **Flags** e campos com três estados (`true`, `false`, `null` = "não informado").

> [!WARNING]
> **Nunca use `Float` ou `Double` para dinheiro.** `0.1 + 0.2` resulta em `0.30000000000000004`. Use `BigDecimal` (que não é um Wrapper de primitivo).

## Autoboxing e unboxing

```java
Integer a = 10;          // autoboxing: Integer.valueOf(10)
int b = a;               // unboxing: a.intValue()

List<Integer> notas = new ArrayList<>();
notas.add(8);            // autoboxing
int soma = notas.get(0) + 2;   // unboxing

Integer vazio = null;
int x = vazio;           // NullPointerException
```

## Primitivo ou Wrapper?

| Situação | Escolha |
|---|---|
| Variável local, contador, cálculo | Primitivo |
| Coleções e genéricos | Wrapper |
| ID de entidade JPA (ainda não salva) | `Long` |
| Coluna que aceita `NULL` no banco | Wrapper |
| Campo obrigatório de DTO validado com `@NotNull` | Wrapper |
| Muitos cálculos em um loop | Primitivo |

## Cache e comparação

`valueOf` (e o autoboxing) **reaproveita objetos** em algumas faixas:

| Classe | Faixa em cache |
|---|---|
| `Byte`, `Short`, `Long` | -128 a 127 |
| `Integer` | -128 a 127 (o limite superior pode ser ampliado pela JVM) |
| `Character` | 0 a 127 |
| `Boolean` | `Boolean.TRUE` e `Boolean.FALSE` |
| `Float`, `Double` | Sem cache garantido |

```java
Integer a = 127, b = 127;
System.out.println(a == b);        // true (mesmo objeto do cache)

Integer c = 128, d = 128;
System.out.println(c == d);        // false, na configuração padrão
System.out.println(c.equals(d));   // true
```

## Erros comuns

| Problema | Causa e solução |
|---|---|
| Comparar com `==` | Compara referências. Use `equals` ou `Objects.equals` |
| `NullPointerException` em uma conta | Unboxing de `null`. Verifique antes |
| Acumulador `Long soma` em loop | Cria muitos objetos. Use `long` |
| `lista.remove(1)` em `List<Integer>` | Remove o **índice** 1. Para o valor, use `lista.remove(Integer.valueOf(1))` |

##  Referências

- [Java 17 API: pacote java.lang](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/package-summary.html)
- [Java Tutorials: Autoboxing and Unboxing](https://docs.oracle.com/javase/tutorial/java/data/autoboxing.html)