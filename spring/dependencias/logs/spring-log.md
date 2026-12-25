# Logs com Spring Boot

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![SLF4J](https://img.shields.io/badge/SLF4J-2.x-2C6FBB)
![Logback](https://img.shields.io/badge/Logback-padr%C3%A3o-4A4A4A)
![Status](https://img.shields.io/badge/status-estudo-blue)

## Sumário

- [O que são logs](#o-que-são-logs)
- [Como o logging funciona no Spring](#como-o-logging-funciona-no-spring)
- [Primeiros passos](#primeiros-passos)
- [Níveis de log](#níveis-de-log)
- [Escrevendo boas mensagens](#escrevendo-boas-mensagens)
- [Configuração no `application.yml`](#configuração-no-applicationyml)
- [Formato e padrão da linha](#formato-e-padrão-da-linha)
- [Logs em arquivo e rotação](#logs-em-arquivo-e-rotação)
- [Configuração avançada com `logback-spring.xml`](#configuração-avançada-com-logback-springxml)
- [Logs estruturados (JSON)](#logs-estruturados-json)
- [MDC: contexto em cada linha](#mdc-contexto-em-cada-linha)
- [Tratamento de erros e logs](#tratamento-de-erros-e-logs)
- [Logs de requisições HTTP](#logs-de-requisições-http)
- [Rastreamento: traceId e OpenTelemetry](#rastreamento-traceid-e-opentelemetry)
- [Logs e o Actuator](#logs-e-o-actuator)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Desempenho](#desempenho)
- [Dados sensíveis](#dados-sensíveis)
- [Testes](#testes)
- [Produção e Kubernetes](#produção-e-kubernetes)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que são logs

**Logs** são o diário da aplicação: mensagens com data e hora que o programa escreve sobre o que está fazendo. Quando algo dá errado em produção, você não consegue "debugar" na máquina do usuário. Os logs contam o que aconteceu.

```text
2026-12-16T10:15:32.123-03:00  INFO 4821 --- [nio-8080-exec-1] c.e.loja.produto.ProdutoService : Produto 42 consultado
2026-12-16T10:15:33.870-03:00 ERROR 4821 --- [nio-8080-exec-2] c.e.loja.pedido.PedidoService   : Falha ao cobrar o pedido 981
```

| Sem logs úteis | Com logs úteis |
|---|---|
| "Deu erro, não sei por quê" | A mensagem diz **o que** falhou, **onde** e **com quais dados** |
| Reproduzir o problema na máquina local | Reconstruir o que aconteceu a partir do registro |
| Descobrir o erro quando o usuário reclama | Alerta automático quando os erros aumentam |

### Logs, métricas e traces

Os logs são um dos três pilares da **observabilidade**:

| Pilar | Responde | Exemplo | Ferramenta no Spring |
|---|---|---|---|
| **Logs** | O que aconteceu, em detalhe? | "Pagamento 981 recusado: saldo insuficiente" | SLF4J + Logback |
| **Métricas** | Como está o comportamento geral? | 120 requisições/s, 2% de erros | Micrometer + Actuator |
| **Traces** | Por onde a requisição passou? | API → Pedidos → Pagamento (340 ms) | Micrometer Tracing / OpenTelemetry |

> [!IMPORTANT]
> Log **não** é métrica. Para saber "quantos pedidos por minuto", use um contador (veja o guia do Actuator). Para saber "o que aconteceu com o pedido 981", use o log. Misturar os dois (contar linhas de log para obter números) é frágil e caro.

## Como o logging funciona no Spring

O Spring Boot usa uma **fachada**: você escreve no código contra uma interface, e a implementação por trás pode ser trocada sem alterar o código.

```mermaid
flowchart LR
    A["Seu código<br/>log.info(...)"] --> B["SLF4J<br/>(fachada / API)"]
    C["Bibliotecas<br/>(Hibernate, Spring, Tomcat)"] --> B
    B --> D["Logback<br/>(implementação padrão)"]
    D --> E["Console"]
    D --> F["Arquivo"]
    D --> G["Coletor / JSON"]
```

| Peça | Papel |
|---|---|
| **SLF4J** | Interface (`Logger`, `LoggerFactory`) usada no código |
| **Logback** | Implementação padrão: formata e escreve as mensagens |
| **Log4j2** | Implementação alternativa (opcional) |
| **Pontes** (*bridges*) | Redirecionam `java.util.logging`, Commons Logging e Log4j para o mesmo destino |
| **Appender** | Um destino de log (console, arquivo, rede) |
| **Encoder / Layout** | O formato da linha (texto ou JSON) |
| **Logger** | Um emissor de mensagens, nomeado por pacote ou classe |

> [!NOTE]
> Todo `spring-boot-starter-*` já traz o `spring-boot-starter-logging` (SLF4J + Logback). **Não é preciso adicionar nenhuma dependência** para ter logs funcionando.

### A hierarquia de loggers

Os loggers formam uma árvore pelos nomes dos pacotes. A configuração de um pai vale para os filhos, salvo se o filho definir a sua:

```text
root                                  ← INFO
└── com
    └── exemplo
        └── loja                      ← DEBUG (definido aqui)
            ├── produto               ← herda DEBUG
            │   └── ProdutoService    ← herda DEBUG
            └── pedido                ← herda DEBUG
```

Por isso `logging.level.com.exemplo.loja: DEBUG` liga o `DEBUG` em **todo** o seu código, sem afetar o Spring ou o Hibernate.

---

## Primeiros passos

### Criando o logger

```java
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;

@Service
public class PedidoService {

    private static final Logger log = LoggerFactory.getLogger(PedidoService.class);

    public Pedido criar(PedidoRequest request) {
        log.info("Criando pedido para o cliente {}", request.clienteId());
        // ...
    }
}
```

Com **Lombok**, a anotação `@Slf4j` gera exatamente esse campo:

```java
@Service
@Slf4j
public class PedidoService {

    public Pedido criar(PedidoRequest request) {
        log.info("Criando pedido para o cliente {}", request.clienteId());
        // ...
    }
}
```

| Detalhe | Por quê |
|---|---|
| `private static final` | Um logger por classe, criado uma vez |
| `getLogger(PedidoService.class)` | O nome da classe vira o nome do logger e aparece na linha |
| Importar de `org.slf4j` | **Nunca** de `java.util.logging` nem de `org.apache.log4j` |

### Primeira execução

Ao subir qualquer aplicação Spring Boot, você já vê logs no console, sem configuração:

```text
2026-12-16T10:00:00.001-03:00  INFO 4821 --- [loja-api] [main] c.e.loja.LojaApplication : Starting LojaApplication using Java 21
2026-12-16T10:00:03.540-03:00  INFO 4821 --- [loja-api] [main] o.s.b.w.embedded.tomcat.TomcatWebServer : Tomcat started on port 8080
```

---

## Níveis de log

Cada mensagem tem um nível de importância. Você escolhe a partir de qual nível quer ver as mensagens.

| Nível | Quando usar | Exemplo |
|---|---|---|
| `TRACE` | Detalhe extremo, quase sempre desligado | Cada passo de um algoritmo |
| `DEBUG` | Informação para o desenvolvedor investigar | Valores de variáveis, consultas executadas |
| `INFO` | Eventos normais e importantes do negócio | "Pedido 981 criado", "Aplicação iniciada" |
| `WARN` | Algo estranho que a aplicação contornou | "Redis fora do ar, consultando o banco" |
| `ERROR` | Falha que impediu uma operação | Exceção ao processar um pagamento |

```mermaid
flowchart LR
    A["TRACE"] --> B["DEBUG"] --> C["INFO"] --> D["WARN"] --> E["ERROR"]
    style A fill:#eee,stroke:#999
    style B fill:#eee,stroke:#999
    style C fill:#d6eaf8,stroke:#2980b9
    style D fill:#fdebd0,stroke:#e67e22
    style E fill:#fadbd8,stroke:#c0392b
```

Configurar um nível mostra **aquele e todos à direita**. Com `INFO` (o padrão), aparecem `INFO`, `WARN` e `ERROR`; `DEBUG` e `TRACE` ficam escondidos.

### Escolhendo o nível certo

| Situação | Nível |
|---|---|
| Usuário digitou uma senha errada | `INFO` ou `WARN` (é esperado; não é erro do sistema) |
| Produto buscado não existe (404) | `INFO` ou `WARN` (erro do cliente, não da aplicação) |
| Redis caiu e a aplicação foi ao banco | `WARN` |
| Banco de dados indisponível | `ERROR` |
| Exceção inesperada (`NullPointerException`) | `ERROR` |
| Valor intermediário de um cálculo | `DEBUG` |
| Corpo completo de uma requisição | `DEBUG` (e com cuidado: veja [dados sensíveis](#dados-sensíveis)) |

> [!TIP]
> Pergunte: **"alguém precisa ser acordado de madrugada por isso?"** Se sim, `ERROR`. Se for algo para olhar com calma, `WARN`. Erros do usuário (validação, 404) não são `ERROR`, senão o alerta de erros vira ruído.

---

## Escrevendo boas mensagens

### Use `{}` em vez de concatenar

```java
log.debug("Produto: " + produto);        // ERRADO: monta o texto mesmo com o DEBUG desligado
log.debug("Produto: {}", produto);       // CERTO: só monta se o nível estiver ativo
```

### Passe a exceção como último argumento

```java
try {
    cobrar(pedido);
} catch (Exception e) {
    log.error("Falha ao cobrar o pedido {}", pedido.getId(), e);    // e vai por último, sem {}
    throw e;
}
```

O SLF4J reconhece que o último argumento é uma exceção e imprime o *stack trace* completo.

| Forma | Resultado |
|---|---|
| `log.error("Falha: {}", e)` | Mostra só `e.toString()`; o *stack trace* se perde |
| `log.error("Falha: " + e.getMessage())` | Mostra só a mensagem; sem *stack trace* |
| `log.error("Falha no pedido {}", id, e)` | Mensagem **e** *stack trace* |
| `e.printStackTrace()` / `System.out.println()` | Ignoram níveis, formato e destino configurados. **Nunca use** |

### O que uma boa mensagem tem

| Ruim | Bom |
|---|---|
| `log.info("Erro")` | `log.error("Falha ao cobrar o pedido {} do cliente {}", pedidoId, clienteId, e)` |
| `log.info("Entrou no método")` | `log.info("Pedido {} criado com {} itens", id, itens)` |
| `log.info("Processando...")` (em um laço) | Um log no início e um no fim, com a contagem |
| `log.error("NullPointerException")` | A causa e o contexto: `"Cliente {} sem endereço ao calcular o frete"` |

> [!TIP]
> Uma boa mensagem responde: **o que** aconteceu, **com qual objeto** (ids) e, se falhou, **por quê**. Alguém que nunca viu o código deve entender a linha.

### API fluente do SLF4J 2 (pares chave-valor)

O SLF4J 2 permite anexar campos à mensagem. Com [logs em JSON](#logs-estruturados-json), cada campo vira uma chave pesquisável:

```java
log.atInfo()
   .setMessage("Pedido criado")
   .addKeyValue("pedidoId", pedido.getId())
   .addKeyValue("clienteId", pedido.getClienteId())
   .addKeyValue("valor", pedido.getTotal())
   .log();
```

---

## Configuração no `application.yml`

```yaml
logging:
  level:
    root: INFO                          # padrão para tudo
    com.exemplo.loja: DEBUG             # seu código em DEBUG
    org.hibernate.SQL: DEBUG            # mostra as consultas SQL
    org.springframework.web: WARN       # reduz o barulho do Spring
  group:
    banco: org.hibernate.SQL, org.springframework.jdbc.core   # grupo personalizado
```

| Propriedade | Efeito |
|---|---|
| `logging.level.root` | Nível padrão de todos os loggers |
| `logging.level.<pacote ou classe>` | Nível de um pacote ou classe |
| `logging.group.<nome>` | Agrupa loggers para configurar de uma vez |
| `logging.file.name` | Grava em arquivo (veja [adiante](#logs-em-arquivo-e-rotação)) |
| `logging.pattern.console` | Formato da linha no console |
| `logging.structured.format.console` | Formato JSON no console |
| `logging.config` | Caminho de um arquivo de configuração próprio |

### Usando um grupo

```yaml
logging:
  level:
    banco: DEBUG          # liga DEBUG em todos os loggers do grupo "banco"
    sql: DEBUG            # grupo já existente no Spring Boot (consultas SQL)
    web: DEBUG            # grupo já existente (Spring MVC, Tomcat...)
```

### Nível por ambiente

```yaml
# application-dev.yml
logging:
  level:
    com.exemplo.loja: DEBUG

# application-prod.yml
logging:
  level:
    com.exemplo.loja: INFO
    root: WARN
```

### Sem editar arquivos

| Forma | Exemplo |
|---|---|
| Variável de ambiente | `LOGGING_LEVEL_COM_EXEMPLO_LOJA=DEBUG` |
| Argumento de linha de comando | `java -jar app.jar --logging.level.com.exemplo.loja=DEBUG` |
| Modo debug do Spring | `java -jar app.jar --debug` (mais detalhe da inicialização e da auto-configuração) |
| Em tempo real | [Endpoint `loggers`](#logs-e-o-actuator) do Actuator |

> [!WARNING]
> `--debug` e `logging.level.root: DEBUG` geram **muito** volume e podem mostrar dados sensíveis. Use `DEBUG` apenas no pacote que você investiga, e por pouco tempo.

---

## Formato e padrão da linha

O Spring Boot define este padrão para o console:

```text
2026-12-16T10:15:32.123-03:00  INFO 4821 --- [loja-api] [nio-8080-exec-1] c.e.loja.produto.ProdutoService : Produto 42 consultado
└────────── data e hora ─────┘ └nível┘ └pid┘     └ app ┘ └──── thread ───┘ └────────── logger ──────────┘   └── mensagem ──┘
```

### Personalizando

```yaml
logging:
  pattern:
    console: "%d{HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"
    dateformat: "yyyy-MM-dd HH:mm:ss.SSS"
  charset:
    console: UTF-8

spring:
  output:
    ansi:
      enabled: always       # cores no console
```

| Símbolo | Significa |
|---|---|
| `%d{...}` | Data e hora |
| `%-5level` | Nível, alinhado em 5 caracteres |
| `%thread` | Nome da thread |
| `%logger{36}` | Nome do logger, abreviado a 36 caracteres |
| `%msg` | A mensagem |
| `%n` | Quebra de linha |
| `%X{chave}` | Valor do [MDC](#mdc-contexto-em-cada-linha) |
| `%ex` | A exceção (*stack trace*) |

> [!NOTE]
> Com o Micrometer Tracing no classpath, o Spring Boot inclui automaticamente a **correlação** (`[loja-api,traceId,spanId]`) na linha. Veja [Rastreamento](#rastreamento-traceid-e-opentelemetry).

---

## Logs em arquivo e rotação

Por padrão, o Spring Boot escreve **só no console**. Para gravar também em arquivo:

```yaml
logging:
  file:
    name: logs/loja-api.log             # ou use logging.file.path para só indicar a pasta
  logback:
    rollingpolicy:
      max-file-size: 10MB               # gira o arquivo ao atingir 10 MB
      max-history: 14                   # guarda 14 dias de arquivos
      total-size-cap: 1GB               # limite total de todos os arquivos
      clean-history-on-start: false
      file-name-pattern: "logs/loja-api.%d{yyyy-MM-dd}.%i.log.gz"
```

| Propriedade | Efeito |
|---|---|
| `logging.file.name` | Caminho completo do arquivo (`logs/app.log`) |
| `logging.file.path` | Só a pasta; o arquivo se chama `spring.log` |
| `max-file-size` | Tamanho máximo antes de **girar** (*rotate*) o arquivo |
| `max-history` | Quantos arquivos antigos manter |
| `total-size-cap` | Teto de espaço de todos os arquivos juntos |
| `file-name-pattern` | Nome dos arquivos antigos (`.gz` já compacta) |

> [!WARNING]
> Sem rotação, um arquivo de log cresce **até encher o disco** e derrubar a máquina. Sempre defina `max-file-size`, `max-history` e `total-size-cap`.

> [!TIP]
> Em **contêineres e Kubernetes**, prefira escrever só no console e deixar a plataforma coletar. Arquivo dentro do contêiner some junto com ele. Veja [Produção e Kubernetes](#produção-e-kubernetes).

---

## Configuração avançada com `logback-spring.xml`

As propriedades do `application.yml` cobrem a maioria dos casos. Para necessidades maiores (vários destinos, filtros, logs assíncronos), use um arquivo próprio em `src/main/resources/logback-spring.xml`.

> [!IMPORTANT]
> O nome deve ser **`logback-spring.xml`**, e não `logback.xml`. Só com o sufixo `-spring` o Spring Boot consegue aplicar `<springProfile>` e `<springProperty>`.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<configuration>

    <include resource="org/springframework/boot/logging/logback/defaults.xml"/>
    <springProperty scope="context" name="app" source="spring.application.name" defaultValue="app"/>

    <!-- Console -->
    <include resource="org/springframework/boot/logging/logback/console-appender.xml"/>

    <!-- Arquivo com rotação -->
    <appender name="ARQUIVO" class="ch.qos.logback.core.rolling.RollingFileAppender">
        <file>logs/${app}.log</file>
        <rollingPolicy class="ch.qos.logback.core.rolling.SizeAndTimeBasedRollingPolicy">
            <fileNamePattern>logs/${app}.%d{yyyy-MM-dd}.%i.log.gz</fileNamePattern>
            <maxFileSize>10MB</maxFileSize>
            <maxHistory>14</maxHistory>
            <totalSizeCap>1GB</totalSizeCap>
        </rollingPolicy>
        <encoder>
            <pattern>${FILE_LOG_PATTERN}</pattern>
        </encoder>
    </appender>

    <!-- Torna a escrita em arquivo assíncrona -->
    <appender name="ARQUIVO_ASYNC" class="ch.qos.logback.classic.AsyncAppender">
        <queueSize>1024</queueSize>
        <discardingThreshold>0</discardingThreshold>
        <neverBlock>true</neverBlock>
        <appender-ref ref="ARQUIVO"/>
    </appender>

    <!-- Por ambiente -->
    <springProfile name="dev">
        <root level="INFO">
            <appender-ref ref="CONSOLE"/>
        </root>
        <logger name="com.exemplo.loja" level="DEBUG"/>
    </springProfile>

    <springProfile name="prod">
        <root level="WARN">
            <appender-ref ref="CONSOLE"/>
            <appender-ref ref="ARQUIVO_ASYNC"/>
        </root>
        <logger name="com.exemplo.loja" level="INFO"/>
    </springProfile>

</configuration>
```

| Elemento | Para que serve |
|---|---|
| `<include resource=".../defaults.xml">` | Reaproveita os padrões do Spring Boot (cores, `FILE_LOG_PATTERN`...) |
| `<springProperty>` | Lê uma propriedade do Spring (`application.yml`) para uso no XML |
| `<springProfile name="...">` | Aplica um bloco só em determinado perfil |
| `<appender>` | Define um destino |
| `<root>` e `<logger>` | Ligam loggers aos appenders e definem níveis |
| `AsyncAppender` | Escreve em outra thread, para não atrasar a requisição |

> [!WARNING]
> Com `neverBlock=true`, se a fila encher, as mensagens são **descartadas** em vez de travar a aplicação. É uma troca consciente entre desempenho e completude. Dimensione a fila e monitore a perda.

<details>
<summary>Trocando o Logback pelo Log4j2</summary>

Raramente é necessário. Faça só se a empresa já padronizou em Log4j2 ou se você precisar de um recurso específico dele.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
    <exclusions>
        <exclusion>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-logging</artifactId>
        </exclusion>
    </exclusions>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-log4j2</artifactId>
</dependency>
```

A exclusão do `spring-boot-starter-logging` precisa valer para **todos** os starters que o trazem. Senão, os dois frameworks ficam no classpath e o SLF4J reclama de múltiplas implementações. A configuração passa a ser `log4j2-spring.xml`.

</details>

---

## Logs estruturados (JSON)

Logs em texto livre são ótimos para ler no console, mas péssimos para **buscar** em sistemas como Elasticsearch, Loki e Datadog. O formato **JSON** transforma cada linha em um objeto com campos:

```json
{"@timestamp":"2026-12-16T10:15:32.123-03:00","log.level":"INFO","service.name":"loja-api","message":"Pedido criado","pedidoId":981,"valor":259.90,"trace.id":"4bf92f3577b34da6a3ce929d0e0e4736"}
```

### Ligando no Spring Boot (3.4+)

Sem nenhuma dependência extra:

```yaml
logging:
  structured:
    format:
      console: ecs          # ecs | logstash | gelf
      file: ecs             # também funciona para arquivo
```

| Formato | Origem | Quando usar |
|---|---|---|
| `ecs` | Elastic Common Schema | Stack Elastic; também é um bom padrão geral |
| `logstash` | Logstash JSON | Stack Logstash/ELK |
| `gelf` | Graylog Extended Log Format | Graylog |

### Personalizando os campos

```yaml
logging:
  structured:
    ecs:
      service:
        name: loja-api
        version: 1.4.2
        environment: ${AMBIENTE:dev}
    json:
      add:
        ambiente: ${AMBIENTE:dev}         # campo fixo em todas as linhas
      exclude: "process.pid"              # remove campos que você não quer
```

> [!NOTE]
> Os nomes exatos dos campos dependem do formato escolhido. Na dúvida, rode a aplicação, veja uma linha de saída e use os nomes dela nas opções `include`, `exclude`, `rename` e `add`. Confira também as propriedades `logging.structured.json.*` na documentação da sua versão.

### O que entra no JSON automaticamente

| Origem | Aparece como |
|---|---|
| Mensagem, nível, logger, thread | Campos padrão |
| Exceção | Campo com o *stack trace* |
| [MDC](#mdc-contexto-em-cada-linha) | Cada chave do MDC vira um campo |
| Pares da API fluente (`addKeyValue`) | Campos extras |
| `traceId` e `spanId` | Com o Micrometer Tracing ativo |

### Texto no desenvolvimento, JSON em produção

```yaml
# application.yml (comum)
logging:
  level:
    root: INFO

# application-prod.yml
logging:
  structured:
    format:
      console: ecs
```

Assim você lê logs legíveis na sua máquina e envia logs estruturados em produção.

> [!TIP]
> Para versões do Spring Boot anteriores à 3.4, ou para formatos muito personalizados, a biblioteca `logstash-logback-encoder` oferece o mesmo recurso com mais controle de campos.

---

## MDC: contexto em cada linha

O **MDC** (*Mapped Diagnostic Context*) é um mapa associado à **thread atual**. Tudo o que você colocar nele pode aparecer em **toda** mensagem daquela requisição, sem passar o valor como argumento em cada `log.info`.

```mermaid
flowchart LR
    A["Requisição chega"] --> B["Filtro: MDC.put('requestId', ...)"]
    B --> C["Controller → Service → Repository<br/>cada log.info já leva o requestId"]
    C --> D["Filtro: MDC.clear()"]
```

### Filtro que gera um id por requisição

```java
@Component
@Order(Ordered.HIGHEST_PRECEDENCE)
public class RequestIdFilter extends OncePerRequestFilter {

    private static final String CABECALHO = "X-Request-Id";

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String requestId = Optional.ofNullable(request.getHeader(CABECALHO))
                .filter(id -> id.length() <= 64)                     // não confie cegamente no cliente
                .orElseGet(() -> UUID.randomUUID().toString());

        MDC.put("requestId", requestId);
        response.setHeader(CABECALHO, requestId);                   // o cliente também pode citar o id
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear();                                            // essencial: threads são reaproveitadas
        }
    }
}
```

### Mostrando o MDC no texto

```yaml
logging:
  pattern:
    level: "%5p [%X{requestId:-sem-id}]"       # :- define um valor padrão
```

Com JSON estruturado, o `requestId` aparece sozinho como campo.

### Colocando dados de negócio

```java
MDC.put("clienteId", String.valueOf(clienteId));
try {
    // todos os logs desta execução levam o clienteId
} finally {
    MDC.remove("clienteId");
}
```

Ou, com escopo automático:

```java
try (MDC.MDCCloseable ignored = MDC.putCloseable("clienteId", String.valueOf(clienteId))) {
    // logs com clienteId
}
```

> [!WARNING]
> O MDC é **por thread**. Em `@Async`, `CompletableFuture`, `ExecutorService` e programação reativa, o valor **não** passa para a outra thread automaticamente. Se o `requestId` sumir dos logs assíncronos, é isso. Registre um `TaskDecorator` (ou o `ContextPropagatingTaskDecorator`, com o Micrometer Context Propagation) no executor.

> [!WARNING]
> Sempre limpe o MDC em um `finally`. As threads do servidor são **reaproveitadas**, e um valor esquecido vaza para a requisição de outro usuário.

---

## Tratamento de erros e logs

Erros precisam ser registrados, mas **uma vez só**, no lugar certo. Logar e relançar em cada camada produz a mesma exceção repetida cinco vezes no log.

### Regra prática

| Camada | O que fazer |
|---|---|
| Repositório / serviço | **Não logue** a exceção que vai ser relançada; deixe subir (ou envolva com contexto) |
| Ponto central de tratamento (`@RestControllerAdvice`) | **Logue aqui**, uma vez, com o nível adequado |
| Ponto em que você **trata e engole** a exceção | Logue (é o único lugar onde ela seria perdida) |

```java
// ERRADO: loga e relança em cada camada
try {
    repository.save(p);
} catch (Exception e) {
    log.error("Erro ao salvar", e);      // aparece aqui...
    throw e;                              // ...e de novo no handler global
}
```

### Handler global

```java
@RestControllerAdvice
@Slf4j
public class TratadorDeErros {

    @ExceptionHandler(ProdutoNaoEncontradoException.class)
    public ProblemDetail naoEncontrado(ProdutoNaoEncontradoException e) {
        log.info("Produto não encontrado: {}", e.getMessage());            // esperado: sem stack trace
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(MethodArgumentNotValidException.class)
    public ProblemDetail validacao(MethodArgumentNotValidException e) {
        log.warn("Requisição inválida: {} erro(s) de validação", e.getErrorCount());
        return ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, "Dados inválidos");
    }

    @ExceptionHandler(Exception.class)
    public ProblemDetail inesperado(Exception e) {
        log.error("Erro inesperado", e);                                   // stack trace completo
        return ProblemDetail.forStatusAndDetail(HttpStatus.INTERNAL_SERVER_ERROR, "Erro interno");
    }
}
```

| Tipo de erro | Nível | *Stack trace*? |
|---|---|---|
| Não encontrado (404), regra de negócio | `INFO` | Não |
| Validação (400) | `WARN` ou `INFO` | Não |
| Falha de dependência externa tratada | `WARN` | Opcional |
| Erro inesperado (500) | `ERROR` | **Sim** |

> [!IMPORTANT]
> Nunca devolva o *stack trace* ou a mensagem interna da exceção ao cliente. Logue o detalhe no servidor e responda com uma mensagem genérica. Assim você não revela a estrutura interna da aplicação.

### Embrulhando a exceção com contexto

```java
try {
    gateway.cobrar(pedido);
} catch (GatewayException e) {
    throw new PagamentoFalhouException("Cobrança do pedido " + pedido.getId() + " falhou", e);   // preserva a causa
}
```

O handler global registra o erro **com a cadeia de causas** completa.

---

## Logs de requisições HTTP

Registrar cada requisição ajuda a investigar integrações. O Spring tem um filtro simples:

```java
@Bean
CommonsRequestLoggingFilter requestLoggingFilter() {
    var filter = new CommonsRequestLoggingFilter();
    filter.setIncludeQueryString(true);
    filter.setIncludeClientInfo(false);
    filter.setIncludeHeaders(false);         // evita vazar Authorization e cookies
    filter.setIncludePayload(false);         // evita corpos com dados pessoais
    return filter;
}
```

```yaml
logging:
  level:
    org.springframework.web.filter.CommonsRequestLoggingFilter: DEBUG
```

| Opção | Risco |
|---|---|
| `includeQueryString` | Baixo (mas cuidado com tokens em parâmetros de URL) |
| `includeHeaders` | **Alto**: `Authorization`, `Cookie` |
| `includePayload` | **Alto**: senhas, dados pessoais, cartões |

> [!NOTE]
> Para registrar requisições **e respostas** com máscara de dados sensíveis, existem bibliotecas dedicadas (como o *Zalando Logbook*). Para métricas de requisições, não use logs: o Actuator já mede `http.server.requests`.

### Log de acesso do Tomcat

```yaml
server:
  tomcat:
    accesslog:
      enabled: true
      directory: logs
      pattern: "%h %t \"%r\" %s %b %D"      # IP, hora, requisição, status, bytes, tempo (ms)
```

---

## Rastreamento: traceId e OpenTelemetry

Em sistemas com vários serviços, uma requisição passa por vários logs em máquinas diferentes. O **traceId** é um identificador único que acompanha a requisição entre os serviços, e permite filtrar todos os logs dela em um só lugar.

```mermaid
flowchart LR
    A["API Gateway<br/>traceId=abc123"] --> B["Serviço de Pedidos<br/>traceId=abc123"]
    B --> C["Serviço de Pagamento<br/>traceId=abc123"]
    B --> D["Serviço de Estoque<br/>traceId=abc123"]
```

### Ativando o Micrometer Tracing

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-tracing-bridge-otel</artifactId>
</dependency>
<dependency>
    <groupId>io.opentelemetry</groupId>
    <artifactId>opentelemetry-exporter-otlp</artifactId>
</dependency>
```

```yaml
spring:
  application:
    name: loja-api                    # aparece na correlação

management:
  tracing:
    sampling:
      probability: 1.0                # padrão é 0.1 (10%); use 1.0 para estudo
```

Com o tracing ativo, cada linha de log ganha automaticamente a correlação:

```text
2026-12-16T10:15:32.123-03:00  INFO 4821 --- [loja-api] [nio-8080-exec-1] [4bf92f3577b34da6a3ce929d0e0e4736-00f067aa0ba902b7] c.e.l.PedidoService : Pedido criado
```

| Campo | Significado |
|---|---|
| `traceId` | Identifica a requisição **inteira**, atravessando serviços |
| `spanId` | Identifica uma etapa (por exemplo, uma chamada HTTP) dentro do trace |

### Caminho do OpenTelemetry (Spring Boot 4)

O Spring Boot 4 tem o `spring-boot-starter-opentelemetry`, que reúne a API do OpenTelemetry e a exportação dos sinais do Micrometer por **OTLP**.

```yaml
management:
  opentelemetry:
    logging:
      export:
        otlp:
          endpoint: http://localhost:4318/v1/logs
```

> [!NOTE]
> O Spring Boot sabe **exportar** logs por OTLP, mas não instala sozinho o *appender* do OpenTelemetry no Logback. É preciso registrar esse appender na configuração do Logback. Muitos times preferem o caminho mais simples: **JSON no console**, coletado pela plataforma (veja [Produção e Kubernetes](#produção-e-kubernetes)). Confira a página de observabilidade da sua versão do Spring Boot antes de decidir.

---

## Logs e o Actuator

O Actuator **não escreve** logs, mas ajuda a controlá-los e observá-los.

| Recurso | O que faz |
|---|---|
| `GET /actuator/loggers` | Lista os loggers e seus níveis |
| `POST /actuator/loggers/{nome}` | **Muda o nível em tempo real**, sem reiniciar |
| `GET /actuator/logfile` | Lê o arquivo de log pela web (exige `logging.file.name`) |
| Métrica `logback.events` | Conta eventos por nível (`ERROR`, `WARN`...) |

### Mudando o nível ao vivo

```bash
# Ver o nível de um logger
curl http://localhost:8080/actuator/loggers/com.exemplo.loja
# {"configuredLevel":null,"effectiveLevel":"INFO"}

# Subir para DEBUG
curl -X POST http://localhost:8080/actuator/loggers/com.exemplo.loja \
     -H "Content-Type: application/json" \
     -d '{"configuredLevel":"DEBUG"}'

# Voltar ao padrão
curl -X POST http://localhost:8080/actuator/loggers/com.exemplo.loja \
     -H "Content-Type: application/json" \
     -d '{"configuredLevel":null}'
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, loggers, metrics
  endpoint:
    loggers:
      access: unrestricted          # POST exige acesso total
```

> [!WARNING]
> A mudança vale só na **instância que recebeu** a chamada e é **perdida ao reiniciar**. Com várias instâncias, chame cada uma. E lembre-se de **voltar o nível**: `DEBUG` em produção gera volume e pode expor dados. Proteja o endpoint `loggers` e o `logfile` como qualquer endpoint sensível (veja o guia do Actuator).

### Alerta com `logback.events`

```text
# Prometheus: mais de 5 erros por minuto durante 5 minutos
sum(rate(logback_events_total{level="error"}[1m])) * 60 > 5
```

É uma forma barata de alertar sobre aumento de erros **sem** ler o conteúdo dos logs.

---

## Exemplo completo explicado

Uma API de pedidos com logs úteis: id da requisição, mensagens de negócio, erros tratados em um só ponto e JSON em produção.

### Estrutura

```text
src/main/java/com/exemplo/loja/
├── config/
│   └── RequestIdFilter.java               (MDC com requestId)
├── erro/
│   └── TratadorDeErros.java               (@RestControllerAdvice)
└── pedido/
    ├── PedidoController.java
    └── PedidoService.java
src/main/resources/
├── application.yml
└── application-prod.yml
```

### Service

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class PedidoService {

    private final PedidoRepository repository;
    private final PagamentoClient pagamento;

    @Transactional
    public Pedido criar(PedidoRequest request) {
        log.debug("Iniciando criação de pedido: {} itens", request.itens().size());

        Pedido pedido = repository.save(Pedido.from(request));

        try {
            pagamento.cobrar(pedido);
        } catch (GatewayIndisponivelException e) {
            log.warn("Gateway de pagamento indisponível; pedido {} ficará pendente", pedido.getId());
            pedido.marcarPendente();
            return pedido;                                              // tratado: não relança
        }

        log.atInfo()
           .setMessage("Pedido criado")
           .addKeyValue("pedidoId", pedido.getId())
           .addKeyValue("clienteId", pedido.getClienteId())
           .addKeyValue("valor", pedido.getTotal())
           .log();
        return pedido;
    }
}
```

### Configuração

```yaml
# application.yml
spring:
  application:
    name: loja-api

logging:
  level:
    root: INFO
    com.exemplo.loja: INFO
  pattern:
    level: "%5p [%X{requestId:-sem-id}]"

management:
  endpoints:
    web:
      exposure:
        include: health, loggers
  endpoint:
    loggers:
      access: unrestricted
```

```yaml
# application-prod.yml
logging:
  structured:
    format:
      console: ecs
    ecs:
      service:
        environment: prod
```

### O que cada parte resolve

| Trecho | O que acontece |
|---|---|
| `RequestIdFilter` | Todo log da requisição leva o mesmo `requestId`; o cliente o recebe no cabeçalho e pode citá-lo no suporte |
| `log.debug("Iniciando...")` | Só aparece se o nível estiver em `DEBUG` (e a mensagem nem é montada antes disso) |
| `log.warn(...)` no `catch` | O erro é **tratado e engolido**, então este é o único lugar onde ele é registrado |
| `log.atInfo()...addKeyValue` | No JSON, `pedidoId`, `clienteId` e `valor` viram campos filtráveis |
| `TratadorDeErros` | Erros inesperados são registrados **uma vez**, com *stack trace* |
| `application-prod.yml` | Texto legível em desenvolvimento; JSON em produção |
| Sem `catch` + `log.error` + `throw` | Evita a mesma exceção repetida em várias camadas |

### Verificando

```bash
curl -X POST http://localhost:8080/pedidos -H "Content-Type: application/json" -d '{"clienteId":7,"itens":[{"produtoId":42,"qtd":2}]}'
```

```text
2026-12-16T10:15:32.123-03:00  INFO [a7c1-...-9f02] c.e.l.pedido.PedidoService : Pedido criado
```

Em produção (JSON), a mesma linha traz `pedidoId`, `clienteId`, `valor` e `requestId` como campos separados.

---

## Desempenho

Logar tem custo: formatar texto, escrever em disco ou rede, e bloquear a thread.

| Cuidado | Por quê | O que fazer |
|---|---|---|
| Concatenar texto no log | Monta a string mesmo com o nível desligado | Usar `{}` |
| Chamar métodos caros nos argumentos | O cálculo roda sempre | Usar a forma com lambda ou guardar com `isDebugEnabled()` |
| Logar dentro de laços | Milhões de linhas | Logar o resumo no fim (contagem, tempo) |
| Escrita síncrona em disco | A requisição espera o disco | `AsyncAppender` |
| `DEBUG` ligado em produção | Volume e custo | `INFO` ou `WARN` |
| *Stack traces* de erros previsíveis | Linhas enormes sem valor | Logar só a mensagem em erros esperados |

```java
// Argumento caro: só calcula se o DEBUG estiver ligado
log.atDebug().log(() -> "Estado do carrinho: " + carrinho.serializarParaDebug());

// Forma clássica
if (log.isDebugEnabled()) {
    log.debug("Estado do carrinho: {}", carrinho.serializarParaDebug());
}
```

> [!NOTE]
> `log.debug("Produto: {}", produto)` com um objeto simples **não** precisa de `isDebugEnabled()`: o `toString()` só é chamado se a mensagem for gerada. O cuidado vale para argumentos que exigem **cálculo** antes da chamada (`produto.calcularAlgoCaro()`).

---

## Dados sensíveis

Logs são copiados para vários lugares (arquivos, coletores, painéis de busca) e ficam guardados por muito tempo. **Um dado que entrou no log dificilmente é apagado.**

| Nunca logue | Alternativa |
|---|---|
| Senhas, tokens, chaves de API, segredos | Nada. Nem parcialmente |
| Número completo de cartão, CVV | Últimos 4 dígitos |
| CPF, e-mail, telefone, endereço completos | Mascarar (`***.***.***-12`) ou usar o id do usuário |
| Cabeçalho `Authorization`, cookies | Não registrar cabeçalhos |
| Corpos de requisição inteiros | Registrar só campos escolhidos |
| Objetos inteiros via `toString()` | Registrar só ids e campos necessários |

> [!WARNING]
> Cuidado com o `toString()` de entidades e DTOs: ele costuma incluir **todos** os campos. `log.info("Cliente: {}", cliente)` pode gravar CPF, e-mail e senha criptografada sem você perceber. Em *records*, o `toString()` automático também imprime todos os campos. Sobrescreva-o ou registre apenas o id.

### Exemplo de mascaramento

```java
public final class Mascara {
    private Mascara() { }

    public static String cpf(String cpf) {
        if (cpf == null || cpf.length() < 11) return "***";
        return "***.***.***-" + cpf.substring(cpf.length() - 2);
    }
}

log.info("Cadastro do cliente com CPF {}", Mascara.cpf(cpf));
```

### Proteção contra injeção de log (*log injection*)

Se você registra texto vindo do usuário, ele pode incluir quebras de linha para forjar linhas falsas:

```text
nome=Ana\n2026-12-16 INFO Login de admin realizado com sucesso
```

| Defesa | Como |
|---|---|
| **Logs em JSON** | A quebra de linha vira `\n` dentro do campo; não forja uma linha nova |
| Sanitizar entradas | Remover `\r` e `\n` de valores do usuário antes de logar |
| Validar entradas | Rejeitar caracteres de controle na API |

---

## Testes

### Verificar uma mensagem de log

O Spring Boot oferece o `OutputCaptureExtension`, que captura o que foi escrito no console:

```java
@ExtendWith(OutputCaptureExtension.class)
class PedidoServiceLogTest {

    @Test
    void deveRegistrarAvisoQuandoOGatewayEstaIndisponivel(CapturedOutput output) {
        PagamentoClient pagamento = mock(PagamentoClient.class);
        doThrow(new GatewayIndisponivelException()).when(pagamento).cobrar(any());
        PedidoService service = new PedidoService(repositoryFake(), pagamento);

        service.criar(pedidoValido());

        assertThat(output).contains("Gateway de pagamento indisponível");
    }
}
```

### Capturar eventos com um appender de teste

Mais preciso que ler texto: você inspeciona o nível e a mensagem de cada evento.

```java
class PedidoServiceLogbackTest {

    private ListAppender<ILoggingEvent> appender;
    private ch.qos.logback.classic.Logger logger;

    @BeforeEach
    void antes() {
        logger = (ch.qos.logback.classic.Logger) LoggerFactory.getLogger(PedidoService.class);
        appender = new ListAppender<>();
        appender.start();
        logger.addAppender(appender);
    }

    @AfterEach
    void depois() {
        logger.detachAppender(appender);
    }

    @Test
    void deveRegistrarWarnSemStackTrace() {
        // ... executa o cenário

        assertThat(appender.list)
            .anySatisfy(evento -> {
                assertThat(evento.getLevel()).isEqualTo(Level.WARN);
                assertThat(evento.getFormattedMessage()).contains("ficará pendente");
                assertThat(evento.getThrowableProxy()).isNull();
            });
    }
}
```

### Testar que dados sensíveis não vazam

```java
@Test
void naoDeveLogarOCpfCompleto(CapturedOutput output) {
    service.cadastrar(new ClienteRequest("Ana", "12345678901"));

    assertThat(output).doesNotContain("12345678901");
}
```

| Verificação | O que prova |
|---|---|
| `output.contains(...)` | A mensagem esperada foi emitida |
| `evento.getLevel()` | O nível está correto |
| `getThrowableProxy()` nulo ou não | Houve (ou não) *stack trace* |
| `doesNotContain(cpf)` | O dado sensível não vazou |

> [!NOTE]
> Os pacotes de `OutputCaptureExtension` e das classes de teste do Spring Boot podem mudar entre versões. Se o `import` falhar, confira o Javadoc da versão que o seu projeto usa. Evite testar **todas** as mensagens: teste as que têm valor operacional (alertas, erros, auditoria).

---

## Produção e Kubernetes

| Item | Recomendação |
|---|---|
| **Destino** | Console (stdout). A plataforma coleta; não grave arquivo dentro do contêiner |
| **Formato** | JSON estruturado (`logging.structured.format.console`) |
| **Nível** | `INFO` no seu código; `WARN` no restante; `DEBUG` só ligado temporariamente via Actuator |
| **Correlação** | `traceId` com Micrometer Tracing; `requestId` pelo MDC |
| **Coleta** | Coletor na infraestrutura (OpenTelemetry Collector, Fluent Bit, Promtail) |
| **Armazenamento** | Loki, Elasticsearch, Datadog, CloudWatch, Google Cloud Logging... |
| **Retenção** | Defina por quanto tempo guardar (custo e privacidade) |
| **Alertas** | Sobre `logback.events` (nível `error`) e sobre padrões específicos |
| **Dados sensíveis** | Revisar `toString()`, cabeçalhos e corpos; mascarar |
| **Fuso horário** | Padronizar em UTC (ou garantir o mesmo fuso em todos os serviços) |
| **Acesso aos logs** | Restrito: logs contêm informação interna |

```mermaid
flowchart LR
    A["Pod: aplicação Spring<br/>JSON no stdout"] --> B["Nó do Kubernetes<br/>captura o stdout"]
    B --> C["Coletor<br/>(DaemonSet)"]
    C --> D[("Loki / Elasticsearch / Datadog")]
    D --> E["Grafana / Kibana<br/>busca e alertas"]
```

```bash
# Lendo logs de um pod
kubectl logs loja-api-7d9f8b-abcde
kubectl logs -f deployment/loja-api              # acompanha em tempo real
kubectl logs loja-api-7d9f8b-abcde --previous    # do contêiner anterior (depois de um reinício)
```

> [!TIP]
> Quando um pod reinicia por falha, `kubectl logs --previous` guarda o log do contêiner que morreu. É o primeiro lugar para olhar depois de um *crash*. Em um sistema real, o coletor já terá enviado tudo para o armazenamento central.

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| Nenhum log aparece | Nível acima do esperado, ou o logger/pacote está errado | Conferir `logging.level.<pacote>` e o nome do pacote |
| `DEBUG` configurado, mas não aparece | A propriedade está no pacote errado, ou há um `logback.xml` sobrescrevendo | Usar `logback-spring.xml`; verificar o pacote |
| `<springProfile>` ignorado | O arquivo se chama `logback.xml` | Renomear para `logback-spring.xml` |
| *Stack trace* sumiu | Exceção passada em `{}` ou concatenada | Passar a exceção como **último** argumento |
| Mesma exceção várias vezes no log | Loga e relança em cada camada | Logar uma vez, no tratador central |
| `LinkageError` / múltiplas implementações de SLF4J | Logback e Log4j2 juntos no classpath | Excluir o `spring-boot-starter-logging` ao usar Log4j2 |
| Disco cheio | Arquivo de log sem rotação | Configurar `rollingpolicy` com limites |
| `/actuator/logfile` retorna 404 | `logging.file.name` não está definido (ou o endpoint não está exposto) | Definir o arquivo e expor o endpoint |
| `requestId` some em tarefas assíncronas | O MDC é por thread | `TaskDecorator` ou propagação de contexto |
| `requestId` aparece na requisição errada | MDC não foi limpo | `MDC.clear()` em `finally` |
| `traceId` não aparece nos logs | Falta o Micrometer Tracing, ou `spring.application.name` | Adicionar a ponte de tracing e o nome da aplicação |
| Traces faltando | Amostragem padrão de 10% | `management.tracing.sampling.probability` |
| JSON com campos inesperados | Formato escolhido muda os nomes | Ver uma linha real e ajustar `include`, `exclude` e `rename` |
| Linhas de log "quebradas" no coletor | *Stack trace* em texto com várias linhas | Usar JSON (o *stack trace* vira um campo só) |
| Dados pessoais nos logs | `toString()` de DTO/entidade | Logar só ids; mascarar |
| Aplicação lenta com muito log | Escrita síncrona, `DEBUG` ligado, logs em laço | `AsyncAppender`, nível adequado, resumir logs de laço |
| Logs de bibliotecas poluindo | `root: DEBUG` | Manter `root` em `INFO` e ligar `DEBUG` só no seu pacote |
| Hora errada nos logs | Fuso do servidor diferente | Padronizar o fuso (UTC) |

### Armadilha: log de erro em cada `catch`

```java
// ERRADO: o erro é registrado aqui e de novo no handler global
public Produto buscar(Long id) {
    try {
        return repository.findById(id).orElseThrow();
    } catch (Exception e) {
        log.error("Erro ao buscar produto", e);
        throw e;
    }
}

// CERTO: deixa subir; o @RestControllerAdvice registra uma vez, com o nível certo
public Produto buscar(Long id) {
    return repository.findById(id).orElseThrow(() -> new ProdutoNaoEncontradoException(id));
}
```

---

## Boas práticas

- [x] Usar **SLF4J** (`@Slf4j` ou `LoggerFactory`) e nunca `System.out` nem `printStackTrace()`
- [x] Usar **`{}`** em vez de concatenar texto
- [x] Passar a **exceção como último argumento** para ter o *stack trace*
- [x] Escolher o **nível** pelo impacto: erro do sistema é `ERROR`; erro do usuário não é
- [x] Registrar cada erro **uma vez**, em um ponto central
- [x] Incluir **identificadores** (pedido, cliente, requisição) em toda mensagem relevante
- [x] Usar **MDC** para `requestId` e limpar sempre em `finally`
- [x] Manter `INFO` em produção; ligar `DEBUG` temporariamente pelo Actuator
- [x] Usar **JSON estruturado** em produção e texto legível em desenvolvimento
- [x] Escrever no **console** em contêineres e deixar a plataforma coletar
- [x] Definir **rotação** e limites quando gravar em arquivo
- [x] Habilitar **traceId** (Micrometer Tracing) em sistemas com vários serviços
- [x] **Nunca** logar senhas, tokens, cartões ou dados pessoais completos
- [x] Revisar o `toString()` de objetos que vão para o log
- [x] Usar **métricas** (não logs) para contar e medir
- [x] Proteger `loggers` e `logfile` do Actuator
- [x] Testar as mensagens operacionais importantes e a ausência de dados sensíveis

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
@Service
public class PedidoService {

    public Pedido criar(PedidoRequest request, Cliente cliente) {
        System.out.println("criando pedido");                              // sem nível, sem formato, sem destino
        log.info("Dados: " + request + " cliente: " + cliente);           // concatena; toString() pode vazar CPF e senha
        try {
            return salvar(request);
        } catch (Exception e) {
            e.printStackTrace();                                           // ignora o logging configurado
            log.error("Erro: " + e.getMessage());                          // sem stack trace
            throw e;                                                       // e vai logar de novo no handler global
        }
    }

    public void processarLote(List<Item> itens) {
        for (Item item : itens) {
            log.info("Processando {}", item);                              // milhões de linhas
        }
    }
}
```

```yaml
logging:
  level:
    root: DEBUG                  # em produção: volume enorme, dados sensíveis, custo alto
```

</details>

## Referências

- [Spring Boot: Logging](https://docs.spring.io/spring-boot/reference/features/logging.html)
- [Spring Boot: Logs estruturados](https://docs.spring.io/spring-boot/reference/features/logging.html#features.logging.structured)
- [Spring Boot: Observabilidade (Micrometer e OpenTelemetry)](https://docs.spring.io/spring-boot/reference/actuator/observability.html)
- [Spring Boot: Tracing](https://docs.spring.io/spring-boot/reference/actuator/tracing.html)
- [Spring Boot: endpoint `loggers`](https://docs.spring.io/spring-boot/api/rest/actuator/loggers.html)
- [SLF4J: manual](https://www.slf4j.org/manual.html)
- [SLF4J: API fluente](https://www.slf4j.org/manual.html#fluent)
- [Logback: manual](https://logback.qos.ch/manual/index.html)
- [Spring Blog: OpenTelemetry com Spring Boot](https://spring.io/blog/2025/11/18/opentelemetry-with-spring-boot/)
- [Spring Boot 4: guia de migração](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [OWASP: Logging Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Logging_Cheat_Sheet.html)
- [Guia de Markdown do GitHub (GFM)](https://docs.github.com/pt/get-started/writing-on-github)
