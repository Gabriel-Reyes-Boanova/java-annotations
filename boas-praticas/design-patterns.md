<div align="center">

<img width="100%" alt="Design Patterns mais usados" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Design%20Patterns%20mais%20usados&fontColor=ffffff&fontSize=31" />

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![POO](https://img.shields.io/badge/POO-design%20patterns-blue?style=for-the-badge)

</div>

# Design Patterns mais usados

Design Patterns (padrões de projeto) são soluções recorrentes para problemas comuns de design de software. Eles oferecem vocabulário compartilhado e ajudam a organizar o código, mas não são receitas obrigatórias.

## Sumário

- [Por que usar padrões?](#por-que-usar-padrões)
- [As três famílias](#as-três-famílias)
- [Strategy](#strategy)
- [Factory](#factory)
- [Builder](#builder)
- [Adapter](#adapter)
- [Decorator](#decorator)
- [Observer](#observer)
- [Padrões encontrados no Spring](#padrões-encontrados-no-spring)
- [Strategy com Spring](#strategy-com-spring)
- [Como escolher](#como-escolher)
- [Erros comuns](#erros-comuns)

## Por que usar padrões?

Um padrão descreve um problema, uma ideia de solução e as consequências dessa solução. Ele pode ajudar a:
- Reduzir acoplamento entre componentes.
- Facilitar a troca de implementações.
- Organizar a criação de objetos.
- Tornar o código mais fácil de testar.
- Comunicar uma solução usando nomes conhecidos.

Não aplique um padrão só porque ele existe. Uma solução simples costuma ser melhor do que uma arquitetura cheia de abstrações desnecessárias.

## As três famílias

| Família | Trata de | Exemplos |
|---|---|---|
| Criacionais | Como criar objetos | Factory, Builder, Singleton |
| Estruturais | Como organizar objetos e classes | Adapter, Decorator, Facade |
| Comportamentais | Como objetos colaboram | Strategy, Observer, Template Method |

## Strategy

Permite definir uma família de algoritmos, encapsular cada um e torná-los intercambiáveis. O código que usa a estratégia não precisa conhecer todos os detalhes de cada algoritmo.

Exemplo: diferentes formas de calcular frete.

```java
interface Frete {
    double calcular(double peso);
}

class FreteNormal implements Frete {
    public double calcular(double peso) {
        return 10 + peso;
    }
}

class FreteExpresso implements Frete {
    public double calcular(double peso) {
        return 20 + peso * 2;
    }
}

class CalculadoraFrete {
    double calcular(Frete estrategia, double peso) {
        return estrategia.calcular(peso);
    }
}
```

Uso:

```java
var calculadora = new CalculadoraFrete();
System.out.println(calculadora.calcular(new FreteNormal(), 3));
System.out.println(calculadora.calcular(new FreteExpresso(), 3));
```

A estratégia pode ser escolhida em tempo de execução, por configuração, tipo de pedido ou preferência do usuário.

## Factory

Centraliza ou encapsula a criação de objetos. É útil quando a lógica de construção varia ou quando o cliente não precisa conhecer a classe concreta criada.

```java
interface Frete {
    double calcular(double peso);
}

class FabricaFrete {
    static Frete criar(String tipo) {
        return switch (tipo.toUpperCase()) {
            case "NORMAL" -> peso -> 10 + peso;
            case "EXPRESSO" -> peso -> 20 + peso * 2;
            default -> throw new IllegalArgumentException("Tipo inválido: " + tipo);
        };
    }
}
```

Uso:

```java
Frete frete = FabricaFrete.criar("EXPRESSO");
System.out.println(frete.calcular(2));
```

Factory é uma ideia ampla: pode ser um método simples, uma classe fábrica ou uma estrutura mais elaborada. Não precisa criar uma fábrica para todo `new`.

## Builder

Ajuda a construir objetos com muitos campos opcionais ou configurações. Em vez de um construtor enorme com vários argumentos, o Builder permite montar o objeto em etapas.

```java
class Email {
    private final String destinatario;
    private final String assunto;
    private final String mensagem;

    private Email(Builder builder) {
        this.destinatario = builder.destinatario;
        this.assunto = builder.assunto;
        this.mensagem = builder.mensagem;
    }

    static Builder builder() {
        return new Builder();
    }

    static class Builder {
        private String destinatario;
        private String assunto;
        private String mensagem;

        Builder para(String valor) {
            destinatario = valor;
            return this;
        }

        Builder assunto(String valor) {
            assunto = valor;
            return this;
        }

        Builder mensagem(String valor) {
            mensagem = valor;
            return this;
        }

        Email build() {
            if (destinatario == null || destinatario.isBlank()) {
                throw new IllegalStateException("Destinatário obrigatório");
            }
            return new Email(this);
        }
    }
}
```

Uso:

```java
Email email = Email.builder()
        .para("ana@exemplo.com")
        .assunto("Pedido recebido")
        .mensagem("Seu pedido foi registrado.")
        .build();
```

Bibliotecas como Lombok oferecem `@Builder`, mas é importante entender o padrão antes de depender da geração automática.

## Adapter

Converte a interface de um componente para outra interface esperada pelo sistema. É comum ao integrar APIs ou bibliotecas de terceiros.

```java
import java.math.BigDecimal;

interface Pagamento {
    void pagar(BigDecimal valor);
}

class ApiExterna {
    void charge(long valorEmCentavos) {
        System.out.println("Cobrança em centavos: " + valorEmCentavos);
    }
}

class PagamentoAdapter implements Pagamento {
    private final ApiExterna api;

    PagamentoAdapter(ApiExterna api) {
        this.api = api;
    }

    public void pagar(BigDecimal valor) {
        long centavos = valor.movePointRight(2).longValueExact();
        api.charge(centavos);
    }
}
```

O restante do sistema depende da interface `Pagamento`, e não dos detalhes da API externa.

## Decorator

Adiciona comportamento a um objeto envolvendo-o com outro objeto que implementa a mesma interface. É uma alternativa à criação de muitas subclasses.

```java
interface Cafe {
    double preco();
}

record CafeSimples() implements Cafe {
    public double preco() {
        return 5.0;
    }
}

record CafeComLeite(Cafe base) implements Cafe {
    public double preco() {
        return base.preco() + 2.0;
    }
}

record CafeComChocolate(Cafe base) implements Cafe {
    public double preco() {
        return base.preco() + 3.0;
    }
}
```

Uso:

```java
Cafe cafe = new CafeComChocolate(new CafeComLeite(new CafeSimples()));
System.out.println(cafe.preco()); // 10.0
```

Cada decorador acrescenta uma responsabilidade sem alterar a classe original.

## Observer

Define uma relação de publicação e inscrição: quando um evento acontece, os observadores interessados recebem uma notificação.

Exemplo simplificado sem Spring:

```java
import java.util.ArrayList;
import java.util.List;
import java.util.function.Consumer;

class Publicador {
    private final List<Consumer<String>> ouvintes = new ArrayList<>();

    void inscrever(Consumer<String> ouvinte) {
        ouvintes.add(ouvinte);
    }

    void publicar(String mensagem) {
        ouvintes.forEach(ouvinte -> ouvinte.accept(mensagem));
    }
}
```

O publicador não precisa conhecer os detalhes de cada ouvinte.

## Padrões encontrados no Spring

O framework utiliza ideias de vários padrões. A tabela mostra associações comuns, não uma lista rígida de implementações isoladas.

| Padrão/ideia | Exemplo no ecossistema Spring |
|---|---|
| Singleton por contêiner | Escopo padrão dos beans |
| Proxy | Recursos como `@Transactional` e `@Async` |
| Template Method / Template | `JdbcTemplate` encapsula etapas repetitivas de acesso a dados |
| Observer / eventos | `ApplicationEventPublisher` e `@EventListener` |
| Factory | `BeanFactory` e `ApplicationContext` participam da criação e obtenção de beans |

O bean singleton do Spring é, por padrão, uma instância por contêiner e por definição de bean; não significa necessariamente um singleton global da JVM.

## Strategy com Spring

O Spring pode injetar todas as implementações de uma interface em uma coleção ou em um `Map`, usando o nome do bean como chave.

```java
public interface Frete {
    double calcular(double peso);
}

@Service("NORMAL")
class FreteNormal implements Frete {
    public double calcular(double peso) {
        return 10 + peso;
    }
}

@Service("EXPRESSO")
class FreteExpresso implements Frete {
    public double calcular(double peso) {
        return 20 + peso * 2;
    }
}

@Service
class CalculadoraFrete {
    private final Map<String, Frete> estrategias;

    CalculadoraFrete(Map<String, Frete> estrategias) {
        this.estrategias = estrategias;
    }

    double calcular(String tipo, double peso) {
        Frete estrategia = estrategias.get(tipo.toUpperCase());

        if (estrategia == null) {
            throw new IllegalArgumentException("Tipo de frete inválido");
        }

        return estrategia.calcular(peso);
    }
}
```

Em aplicações reais, considere validar os tipos permitidos e evitar que nomes arbitrários enviados pelo cliente sejam usados diretamente como chaves internas.

## Como escolher

| Problema | Padrão que pode ajudar |
|---|---|
| Algoritmos alternativos | Strategy |
| Criação varia conforme uma condição | Factory |
| Objeto possui muitos parâmetros de construção | Builder |
| API externa possui interface incompatível | Adapter |
| Adicionar comportamento sem alterar o objeto | Decorator |
| Notificar vários interessados sobre um evento | Observer |

## Erros comuns

- Decorar o código com padrões sem necessidade.
- Confundir Factory com Strategy: Factory cria objetos; Strategy representa comportamentos intercambiáveis.
- Usar Singleton global para compartilhar estado mutável.
- Criar interfaces sem uma necessidade real de abstração.
- Não testar as implementações alternativas de uma estratégia.
- Fazer um Adapter que espalha detalhes da API externa pelo domínio.


---

<div align="center">
<img width="100%" alt="Rodapé" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />
</div>
