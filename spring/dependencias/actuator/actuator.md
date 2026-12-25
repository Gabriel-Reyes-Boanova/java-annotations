# Monitoramento com Spring Boot Actuator

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![Micrometer](https://img.shields.io/badge/Micrometer-metrics-1C6EA4)
![Prometheus](https://img.shields.io/badge/Prometheus-compat%C3%ADvel-E6522C?logo=prometheus&logoColor=white)
![Status](https://img.shields.io/badge/status-estudo-blue)

## Sumário

- [O que é o Actuator](#o-que-é-o-actuator)
- [Como o Actuator funciona](#como-o-actuator-funciona)
- [Instalação e configuração](#instalação-e-configuração)
- [Expondo e controlando endpoints](#expondo-e-controlando-endpoints)
- [Catálogo de endpoints](#catálogo-de-endpoints)
- [Health: a saúde da aplicação](#health-a-saúde-da-aplicação)
- [Liveness e readiness (Kubernetes)](#liveness-e-readiness-kubernetes)
- [Health indicator personalizado](#health-indicator-personalizado)
- [Info: identidade da aplicação](#info-identidade-da-aplicação)
- [Métricas com Micrometer](#métricas-com-micrometer)
- [Métricas personalizadas](#métricas-personalizadas)
- [Prometheus e Grafana](#prometheus-e-grafana)
- [Loggers: mudar o nível de log em tempo real](#loggers-mudar-o-nível-de-log-em-tempo-real)
- [Outros endpoints úteis](#outros-endpoints-úteis)
- [Endpoint personalizado](#endpoint-personalizado)
- [Segurança](#segurança)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Testes](#testes)
- [Produção](#produção)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é o Actuator

O **Spring Boot Actuator** adiciona à aplicação um conjunto de **endpoints prontos de operação**: saúde, métricas, configuração, logs, threads, mapeamentos e mais. Em vez de você escrever código para responder "a aplicação está viva?" ou "quanta memória ela usa?", o Actuator já responde.

| Sem Actuator | Com Actuator |
|---|---|
| Você descobre que a aplicação caiu quando o usuário reclama | O orquestrador consulta `/actuator/health` e reinicia o contêiner sozinho |
| Para saber o uso de memória, é preciso acessar o servidor | `GET /actuator/metrics/jvm.memory.used` |
| Mudar o nível de log exige novo deploy | `POST /actuator/loggers/...` muda em tempo real |
| Cada equipe inventa seu formato de métricas | Métricas padronizadas pelo Micrometer, prontas para Prometheus, Datadog etc. |

> [!IMPORTANT]
> O Actuator expõe informações **sensíveis** sobre a aplicação (configurações, beans, variáveis de ambiente, dump de memória). Por isso, quase tudo vem **desligado por padrão na web** e precisa ser exposto de forma consciente. Veja [Segurança](#segurança).

### O que o Actuator entrega

| Pilar | Pergunta que responde | Ferramenta principal |
|---|---|---|
| **Saúde** | A aplicação e suas dependências estão bem? | `/actuator/health` |
| **Métricas** | Como ela está se comportando (latência, memória, erros)? | `/actuator/metrics`, `/actuator/prometheus` |
| **Informação** | Que versão é esta? De qual commit? | `/actuator/info` |
| **Diagnóstico** | O que ela está fazendo agora (threads, logs, beans)? | `/actuator/threaddump`, `/actuator/loggers` |

## Como o Actuator funciona

Cada capacidade é um **endpoint** com um `id` (`health`, `info`, `metrics`...). Um endpoint pode ser exposto por **HTTP** e por **JMX**. O Spring Boot descobre os endpoints, aplica as regras de exposição e de acesso, e publica os que passarem.

```mermaid
flowchart LR
    A["Cliente<br/>(Prometheus, Kubernetes, você)"] -->|"HTTP /actuator/*"| B["Spring MVC / WebFlux"]
    B --> C{"Exposto?<br/>Acesso permitido?<br/>Autenticado?"}
    C -->|"Não"| D["404 / 401 / 403"]
    C -->|"Sim"| E["Endpoint<br/>(health, metrics, info...)"]
    E --> F["HealthIndicators"]
    E --> G["MeterRegistry<br/>(Micrometer)"]
    E --> H["InfoContributors"]
```

| Termo | Significado |
|---|---|
| **Endpoint** | Uma capacidade de operação com um `id` (`health`, `metrics`...) |
| **Exposição** (*exposure*) | Se o endpoint aparece por HTTP ou JMX |
| **Acesso** (*access*) | O que é permitido fazer: nada, só ler ou tudo |
| **Operação** | Uma ação do endpoint: leitura (`GET`), escrita (`POST`) ou remoção (`DELETE`) |
| **Micrometer** | Biblioteca de métricas usada pelo Actuator (a "SLF4J das métricas") |
| **Meter** | Uma métrica individual (contador, timer, medidor...) |
| **Tag** | Rótulo de uma métrica (`uri=/produtos`, `status=200`), usado para filtrar e agrupar |

> [!NOTE]
> O Actuator não é um painel. Ele **produz dados**. Quem os desenha em gráficos e dispara alertas é outra ferramenta, como Prometheus + Grafana. Veja [Prometheus e Grafana](#prometheus-e-grafana).

---

## Instalação e configuração

### Dependências

**Maven**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

**Gradle**

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

Só isso já habilita o Actuator. A versão é gerenciada pelo Spring Boot.

### Primeiro teste

```bash
curl http://localhost:8080/actuator
```

```json
{
  "_links": {
    "self":   { "href": "http://localhost:8080/actuator", "templated": false },
    "health": { "href": "http://localhost:8080/actuator/health", "templated": false },
    "health-path": { "href": "http://localhost:8080/actuator/health/{*path}", "templated": true }
  }
}
```

```bash
curl http://localhost:8080/actuator/health
# {"status":"UP"}
```

> [!NOTE]
> Por padrão, só `health` é exposto pela web. Os demais endpoints existem, mas não aparecem até você [expô-los](#expondo-e-controlando-endpoints).

### Configuração base no `application.yml`

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, metrics, prometheus, loggers   # lista explícita
      base-path: /actuator                                    # prefixo (padrão)
  endpoint:
    health:
      show-details: when-authorized
      probes:
        enabled: true
  info:
    env:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}                 # rótulo comum em todas as métricas

spring:
  application:
    name: loja-api

info:
  app:
    nome: Loja API
    descricao: API de catálogo de produtos
```

| Propriedade | Efeito |
|---|---|
| `management.endpoints.web.exposure.include` | Quais endpoints aparecem por HTTP |
| `management.endpoints.web.base-path` | Prefixo das URLs (padrão `/actuator`) |
| `management.endpoint.health.show-details` | Quanto detalhe o `/health` mostra |
| `management.endpoint.health.probes.enabled` | Liga os grupos `liveness` e `readiness` |
| `management.info.env.enabled` | Publica as propriedades `info.*` no `/info` |
| `management.metrics.tags.*` | Tags aplicadas a **todas** as métricas |

---

## Expondo e controlando endpoints

Dois conceitos independentes controlam cada endpoint:

| Conceito | Pergunta | Propriedade |
|---|---|---|
| **Exposição** | O endpoint aparece por HTTP/JMX? | `management.endpoints.web.exposure.include` / `exclude` |
| **Acesso** | O que é permitido fazer nele? | `management.endpoint.<id>.access` |

### Exposição

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "health,info,metrics,prometheus"     # só estes
        # include: "*"                                # TODOS (nunca em produção sem proteção)
        exclude: "heapdump,env"                       # exclude ganha de include
    jmx:
      exposure:
        include: "*"                                  # JMX: padrão é expor tudo
```

> [!WARNING]
> `include: "*"` expõe `env`, `heapdump`, `beans`, `threaddump` e `shutdown` (se habilitado). Em produção, **liste os endpoints um por um**.

### Acesso (Spring Boot 3.4+)

O nível de acesso substituiu a antiga propriedade `enabled`:

| Valor | Efeito |
|---|---|
| `none` | O endpoint não está disponível |
| `read-only` | Só operações de leitura (`GET`) |
| `unrestricted` | Todas as operações |

```yaml
management:
  endpoints:
    access:
      default: read-only             # padrão para todos
  endpoint:
    loggers:
      access: unrestricted           # este precisa de POST para mudar o nível
    shutdown:
      access: none                   # nunca
```

> [!TIP]
> Comece restritivo: `default: none` e libere só o que for usar. É mais seguro do que começar aberto e tentar fechar depois.

### Porta e endereço separados

Colocar o Actuator em **outra porta**, acessível só pela rede interna, é uma das melhores defesas:

```yaml
management:
  server:
    port: 9090
    address: 127.0.0.1      # só a própria máquina (ou a rede interna do contêiner)
```

| Cenário | Resultado |
|---|---|
| Mesma porta da aplicação (padrão) | `GET :8080/actuator/health` |
| `management.server.port: 9090` | `GET :9090/actuator/health`; a porta 8080 deixa de servir `/actuator` |

### Cache de respostas

Endpoints de leitura sem parâmetros podem guardar o resultado por um tempo:

```yaml
management:
  endpoint:
    beans:
      cache:
        time-to-live: 10s
```

---

## Catálogo de endpoints

| ID | Método | O que mostra ou faz | Sensível |
|---|---|---|---|
| `health` | GET | Saúde da aplicação e das dependências | Baixa (cuidado com detalhes) |
| `info` | GET | Versão, build, git, ambiente | Baixa |
| `metrics` | GET | Lista e consulta métricas | Média |
| `prometheus` | GET | Métricas no formato do Prometheus | Média |
| `loggers` | GET, POST | Níveis de log; permite alterá-los | **Alta** (POST) |
| `env` | GET | Propriedades e variáveis de ambiente | **Alta** |
| `configprops` | GET | Valores de todos os `@ConfigurationProperties` | **Alta** |
| `beans` | GET | Todos os beans do contexto | Média |
| `mappings` | GET | Todas as rotas (`@RequestMapping`) | Média |
| `conditions` | GET | Relatório de auto-configuração (o que ligou e por quê) | Média |
| `threaddump` | GET | Estado de todas as threads | Média |
| `heapdump` | GET | Arquivo com a memória da JVM | **Crítica** |
| `caches` | GET, DELETE | Lista e limpa caches (veja o [guia de cache](#integração-com-o-cache)) | Alta (DELETE) |
| `scheduledtasks` | GET | Tarefas `@Scheduled` | Baixa |
| `httpexchanges` | GET | Últimas requisições HTTP (exige um repositório) | Alta |
| `startup` | GET, POST | Linha do tempo da inicialização | Baixa |
| `sbom` | GET | Lista de componentes do software (SBOM) | Baixa |
| `flyway`, `liquibase` | GET | Migrações de banco aplicadas | Baixa |
| `auditevents` | GET | Eventos de auditoria do Spring Security | Alta |
| `shutdown` | POST | **Desliga a aplicação** | **Crítica** |

> [!WARNING]
> `heapdump` contém **tudo o que está na memória**: senhas, tokens, dados de usuários. `shutdown` derruba a aplicação. Mantenha os dois fechados, salvo necessidade real e com autenticação forte.

---

## Health: a saúde da aplicação

O `/actuator/health` agrega o resultado de vários **health indicators**. Cada dependência detectada (banco, Redis, disco, mensageria) ganha um indicador automático.

```bash
curl http://localhost:8080/actuator/health
```

```json
{
  "status": "UP",
  "components": {
    "db":        { "status": "UP", "details": { "database": "PostgreSQL", "validationQuery": "isValid()" } },
    "diskSpace": { "status": "UP", "details": { "total": 499963174912, "free": 91943821312, "threshold": 10485760 } },
    "ping":      { "status": "UP" },
    "redis":     { "status": "UP", "details": { "version": "8.0.0" } }
  }
}
```

### Status possíveis

| Status | Significado | HTTP padrão |
|---|---|---|
| `UP` | Funcionando | 200 |
| `DOWN` | Com falha | **503** |
| `OUT_OF_SERVICE` | Fora de serviço de propósito (manutenção) | **503** |
| `UNKNOWN` | Sem informação | 200 |

O status geral é o **pior** entre os componentes: se o Redis estiver `DOWN`, a aplicação inteira vira `DOWN`.

### Quanto detalhe mostrar

| `show-details` | Comportamento |
|---|---|
| `never` | Só o status geral (padrão) |
| `when-authorized` | Detalhes só para usuários autenticados com o papel exigido |
| `always` | Detalhes para todos |

```yaml
management:
  endpoint:
    health:
      show-details: when-authorized
      show-components: when-authorized      # mostra a lista de componentes (sem detalhes) conforme a regra
      roles: ACTUATOR                       # papéis que enxergam os detalhes
```

> [!WARNING]
> `show-details: always` revela versões, caminhos e nomes de bancos a qualquer um que alcance o endpoint. Em produção, use `when-authorized` ou `never`.

### Indicadores automáticos

| Indicador | Verifica | Aparece quando |
|---|---|---|
| `db` | Conexão com o banco (DataSource) | Há um `DataSource` |
| `redis` | `PING` no Redis | Spring Data Redis no classpath |
| `diskSpace` | Espaço livre em disco | Sempre |
| `ping` | Resposta simples `UP` | Sempre |
| `mail` | Servidor SMTP | `JavaMailSender` configurado |
| `rabbit`, `kafka`... | Mensageria | Dependência presente |
| `ssl` | Validade dos certificados | Bundles SSL configurados |

```yaml
management:
  health:
    redis:
      enabled: false          # desliga um indicador específico
    diskspace:
      enabled: false
    defaults:
      enabled: true           # liga/desliga todos os automáticos de uma vez
```

> [!IMPORTANT]
> Um indicador de dependência **externa** no health geral é uma decisão de projeto. Se o Redis é só um cache e a aplicação funciona sem ele (veja o guia de cache), colocar o `redis` no health faria o orquestrador reiniciar uma aplicação saudável. Ajuste os [grupos de liveness e readiness](#liveness-e-readiness-kubernetes) com cuidado.

### Mapear status para HTTP

```yaml
management:
  endpoint:
    health:
      status:
        http-mapping:
          down: 503
          out-of-service: 503
          warning: 200              # status personalizado
        order: down, out-of-service, warning, up, unknown   # prioridade na agregação
```

### Grupos de health

Um **grupo** é um subconjunto de indicadores com URL própria:

```yaml
management:
  endpoint:
    health:
      group:
        banco:
          include: db
          show-details: always
        externos:
          include: redis, mail
```

```bash
curl http://localhost:8080/actuator/health/banco       # só o db
curl http://localhost:8080/actuator/health/db          # um componente específico
```

---

## Liveness e readiness (Kubernetes)

O Kubernetes faz duas perguntas diferentes, e o Actuator tem um grupo para cada:

| Probe | Pergunta | Se falhar | URL |
|---|---|---|---|
| **Liveness** | A aplicação está **viva**, ou travou de vez? | O contêiner é **reiniciado** | `/actuator/health/liveness` |
| **Readiness** | Ela está **pronta** para receber tráfego? | Sai do balanceamento (sem reiniciar) | `/actuator/health/readiness` |

```mermaid
flowchart TD
    A["Aplicação iniciando"] --> B["Readiness: REFUSING_TRAFFIC"]
    B --> C["Contexto carregado"]
    C --> D["Readiness: ACCEPTING_TRAFFIC<br/>recebe requisições"]
    D --> E{"Dependência essencial caiu?"}
    E -->|"Sim"| F["Readiness DOWN<br/>sai do balanceador, sem reiniciar"]
    E -->|"Aplicação travou"| G["Liveness DOWN<br/>Kubernetes reinicia"]
    F -->|"Dependência volta"| D
```

```yaml
management:
  endpoint:
    health:
      probes:
        enabled: true            # automático no Kubernetes; aqui forçamos para testes locais
      group:
        liveness:
          include: livenessState                  # só o estado interno: sem dependências externas
        readiness:
          include: readinessState, db             # pronta = estado interno + banco
```

```yaml
# deployment.yaml (trecho)
containers:
  - name: loja-api
    image: loja-api:1.0.0
    ports:
      - containerPort: 8080
    startupProbe:
      httpGet: { path: /actuator/health/liveness, port: 8080 }
      failureThreshold: 30
      periodSeconds: 5
    livenessProbe:
      httpGet: { path: /actuator/health/liveness, port: 8080 }
      periodSeconds: 10
    readinessProbe:
      httpGet: { path: /actuator/health/readiness, port: 8080 }
      periodSeconds: 5
```

> [!WARNING]
> **Nunca coloque dependências externas no liveness.** Se o banco cair e o liveness depender dele, o Kubernetes reiniciará **todas** as instâncias em cascata, sem resolver nada, e a aplicação demora mais para se recuperar. O liveness responde só "eu travei?"; o readiness responde "posso atender agora?".

### Desligamento gracioso

Combinado com o readiness, evita derrubar requisições em andamento:

```yaml
server:
  shutdown: graceful
spring:
  lifecycle:
    timeout-per-shutdown-phase: 30s
```

Ao receber `SIGTERM`, a aplicação passa o readiness para `REFUSING_TRAFFIC`, termina o que está em andamento e só então encerra.

---

## Health indicator personalizado

Para checar algo que o Spring não conhece (uma API de pagamento, um arquivo, uma fila interna), crie um bean `HealthIndicator`. O nome do componente vem do nome da classe sem o sufixo `HealthIndicator`.

```java
import org.springframework.boot.health.contributor.Health;             // Spring Boot 4
import org.springframework.boot.health.contributor.HealthIndicator;    // Spring Boot 4
import org.springframework.stereotype.Component;

@Component
public class PagamentoHealthIndicator implements HealthIndicator {    // componente: "pagamento"

    private final PagamentoClient cliente;

    public PagamentoHealthIndicator(PagamentoClient cliente) {
        this.cliente = cliente;
    }

    @Override
    public Health health() {
        try {
            long ms = cliente.medirLatenciaPing();
            if (ms > 2000) {
                return Health.status("WARNING")
                        .withDetail("latenciaMs", ms)
                        .withDetail("motivo", "resposta lenta")
                        .build();
            }
            return Health.up().withDetail("latenciaMs", ms).build();
        } catch (Exception e) {
            return Health.down(e).withDetail("servico", "gateway-pagamento").build();
        }
    }
}
```

<details>
<summary>Versão para o Spring Boot 3</summary>

A lógica é a mesma. Só mudam os pacotes: no Boot 3, as classes de health ficam em `org.springframework.boot.actuate.health`.

```java
import org.springframework.boot.actuate.health.Health;            // Spring Boot 3
import org.springframework.boot.actuate.health.HealthIndicator;   // Spring Boot 3
```

</details>

> [!NOTE]
> No Spring Boot 4, as classes de health (`Health`, `HealthIndicator`, `Status`, `AbstractHealthIndicator`...) foram movidas de `org.springframework.boot.actuate.health` para `org.springframework.boot.health.contributor`. Se a IDE não achar a classe depois de atualizar, o problema quase sempre é o `import`.

### Versão com `AbstractHealthIndicator`

A classe-base cuida do `try/catch` e marca `DOWN` automaticamente se uma exceção escapar:

```java
@Component
public class ArquivoHealthIndicator extends AbstractHealthIndicator {

    @Override
    protected void doHealthCheck(Health.Builder builder) {
        Path pasta = Path.of("/dados/uploads");
        if (Files.isWritable(pasta)) {
            builder.up().withDetail("pasta", pasta.toString());
        } else {
            builder.down().withDetail("pasta", pasta + " (sem permissão de escrita)");
        }
    }
}
```

### Pontos de atenção

| Cuidado | Por quê |
|---|---|
| Faça a verificação **rápida** (timeout curto) | O Kubernetes chama o health a cada poucos segundos; um check lento acumula chamadas |
| Evite consultas pesadas | O health roda com muita frequência |
| Não revele segredos em `withDetail` | Os detalhes podem ficar visíveis |
| Decida em qual **grupo** ele entra | Check de dependência externa geralmente não vai no liveness |

---

## Info: identidade da aplicação

O `/actuator/info` mostra metadados: nome, versão, commit, versão do Java.

```bash
curl http://localhost:8080/actuator/info
```

```json
{
  "app":   { "nome": "Loja API", "descricao": "API de catálogo de produtos" },
  "build": { "version": "1.4.2", "artifact": "loja-api", "time": "2026-12-15T18:30:00Z" },
  "git":   { "branch": "main", "commit": { "id": "a1b2c3d", "time": "2026-12-15T17:55:00Z" } },
  "java":  { "version": "21.0.5", "vendor": { "name": "Eclipse Adoptium" } },
  "os":    { "name": "Linux", "version": "6.8.0", "arch": "amd64" }
}
```

### Fontes de informação

| Fonte | Como ligar | Aparece como |
|---|---|---|
| Propriedades `info.*` | `management.info.env.enabled: true` | Chaves do `application.yml` sob `info:` |
| Dados do build | Goal `build-info` do plugin Maven/Gradle | `build` |
| Dados do git | Plugin `git-commit-id` | `git` |
| Java | `management.info.java.enabled: true` | `java` |
| Sistema operacional | `management.info.os.enabled: true` | `os` |
| Processo | `management.info.process.enabled: true` | `process` |

**Dados do build (Maven)**

```xml
<plugin>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-maven-plugin</artifactId>
    <executions>
        <execution>
            <goals>
                <goal>build-info</goal>      <!-- gera META-INF/build-info.properties -->
            </goals>
        </execution>
    </executions>
</plugin>
```

**Dados do git (Maven)**

```xml
<plugin>
    <groupId>io.github.git-commit-id</groupId>
    <artifactId>git-commit-id-maven-plugin</artifactId>
</plugin>
```

```yaml
management:
  info:
    git:
      mode: full         # padrão é simple (só branch, id e hora)
    java:
      enabled: true
    os:
      enabled: true
```

> [!TIP]
> Mostrar o **commit** e a **versão** no `/info` ajuda muito em incidentes: você confirma em segundos qual código está rodando em cada ambiente.

### `InfoContributor` personalizado

```java
@Component
public class EstatisticasInfoContributor implements InfoContributor {

    private final ProdutoRepository repository;

    public EstatisticasInfoContributor(ProdutoRepository repository) {
        this.repository = repository;
    }

    @Override
    public void contribute(Info.Builder builder) {
        builder.withDetail("catalogo", Map.of("totalProdutos", repository.count()));
    }
}
```

> [!NOTE]
> O `InfoContributor` roda a cada chamada ao `/info`. Evite consultas caras ou, se precisar, guarde o resultado em cache.

---

## Métricas com Micrometer

O Actuator mede a aplicação com o **Micrometer**. Ele já registra, sem nenhum código seu, dezenas de métricas.

```bash
curl http://localhost:8080/actuator/metrics
```

```json
{ "names": ["jvm.memory.used", "jvm.gc.pause", "http.server.requests", "hikaricp.connections.active", "system.cpu.usage", "..."] }
```

```bash
curl "http://localhost:8080/actuator/metrics/http.server.requests"
```

```json
{
  "name": "http.server.requests",
  "baseUnit": "seconds",
  "measurements": [
    { "statistic": "COUNT",      "value": 1523.0 },
    { "statistic": "TOTAL_TIME", "value": 48.7 },
    { "statistic": "MAX",        "value": 1.92 }
  ],
  "availableTags": [
    { "tag": "uri",    "values": ["/produtos/{id}", "/produtos"] },
    { "tag": "status", "values": ["200", "404", "500"] },
    { "tag": "method", "values": ["GET", "POST"] }
  ]
}
```

Para filtrar por tags:

```bash
curl "http://localhost:8080/actuator/metrics/http.server.requests?tag=status:500&tag=uri:/produtos/{id}"
```

### Métricas mais úteis

| Métrica | O que mede | Para que serve |
|---|---|---|
| `http.server.requests` | Requisições recebidas (contagem, tempo, máximo) | Latência, taxa de erro, tráfego por rota |
| `jvm.memory.used` / `jvm.memory.max` | Memória por área (`heap`, `nonheap`) | Vazamentos e dimensionamento |
| `jvm.gc.pause` | Pausas do coletor de lixo | Travamentos por GC |
| `jvm.threads.live` | Threads ativas | Excesso de threads |
| `system.cpu.usage` / `process.cpu.usage` | CPU do sistema e do processo | Saturação |
| `hikaricp.connections.active` / `.pending` | Pool de conexões do banco | Pool esgotado |
| `process.uptime` | Tempo desde o início | Detectar reinícios |
| `cache.gets` | Acertos e erros do cache (`result=hit` ou `miss`) | Hit ratio do cache |
| `logback.events` | Eventos de log por nível | Pico de `ERROR` |

### Configurações úteis

```yaml
management:
  metrics:
    tags:
      application: ${spring.application.name}       # identifica a aplicação em qualquer painel
      ambiente: ${AMBIENTE:dev}
    distribution:
      percentiles-histogram:
        http.server.requests: true                  # permite calcular p95/p99 no Prometheus
      slo:
        http.server.requests: 100ms, 500ms, 1s      # faixas de interesse (SLO)
    enable:
      jvm: true
      hikaricp: true
```

| Opção | Efeito |
|---|---|
| `tags.*` | Tag comum a todas as métricas |
| `percentiles-histogram` | Publica *buckets* para calcular percentis no servidor de métricas |
| `slo` | Faixas fixas de latência (por exemplo, "quantas respostas < 500 ms") |
| `enable.<prefixo>` | Liga ou desliga um grupo de métricas |

> [!WARNING]
> Cuidado com **alta cardinalidade**: tags com valores quase infinitos (id do usuário, URL completa com parâmetros, e-mail) criam uma série temporal para cada valor e podem esgotar a memória da aplicação e do servidor de métricas. Use valores de poucas variações (`status`, `metodo`, `tipo`).

---

## Métricas personalizadas

Injete o `MeterRegistry` e registre suas próprias métricas de negócio.

| Tipo | Uso | Exemplo |
|---|---|---|
| **Counter** | Valor que só **cresce** | Pedidos criados, erros de pagamento |
| **Gauge** | Valor que **sobe e desce** | Itens numa fila, usuários online |
| **Timer** | **Duração** e frequência | Tempo de um cálculo, de uma chamada externa |
| **DistributionSummary** | Distribuição de **tamanhos** | Tamanho de arquivos, valor de pedidos |

```java
@Service
public class PedidoService {

    private final Counter pedidosCriados;
    private final Timer tempoDeCalculoFrete;
    private final AtomicInteger pedidosEmProcessamento;

    public PedidoService(MeterRegistry registry) {
        this.pedidosCriados = Counter.builder("pedidos.criados")
                .description("Total de pedidos criados")
                .tag("canal", "web")
                .register(registry);

        this.tempoDeCalculoFrete = Timer.builder("frete.calculo")
                .description("Tempo do cálculo de frete")
                .publishPercentileHistogram()
                .register(registry);

        this.pedidosEmProcessamento = registry.gauge("pedidos.em.processamento", new AtomicInteger(0));
    }

    public Pedido criar(PedidoRequest request) {
        pedidosEmProcessamento.incrementAndGet();
        try {
            BigDecimal frete = tempoDeCalculoFrete.record(() -> calcularFrete(request));   // mede o tempo
            Pedido pedido = salvar(request, frete);
            pedidosCriados.increment();                                                     // conta
            return pedido;
        } finally {
            pedidosEmProcessamento.decrementAndGet();
        }
    }
}
```

```bash
curl http://localhost:8080/actuator/metrics/pedidos.criados
curl http://localhost:8080/actuator/metrics/frete.calculo
```

### Medir um método com anotação

```java
@Configuration
public class MetricsConfig {
    @Bean
    TimedAspect timedAspect(MeterRegistry registry) {      // sem este bean, @Timed fora de controllers é ignorado
        return new TimedAspect(registry);
    }
}

@Service
public class RelatorioService {

    @Timed(value = "relatorio.gerar", description = "Tempo de geração do relatório", percentiles = {0.95, 0.99})
    public Relatorio gerar() { ... }
}
```

> [!NOTE]
> Como no cache, a anotação funciona por **proxy (AOP)**: ela só mede chamadas vindas **de outro bean**. Uma chamada interna dentro da mesma classe não é medida. É a mesma [armadilha da autoinvocação](#armadilhas-comuns).

### Convenção de nomes

| Boa prática | Exemplo |
|---|---|
| Letras minúsculas separadas por ponto | `pedidos.criados` |
| Nome descreve **o que**, a tag descreve **qual** | `pedidos.criados` com `canal=web` (e não `pedidos.criados.web`) |
| Sem unidade no nome | `frete.calculo` (o Micrometer já usa segundos) |
| Tags com poucos valores distintos | `status`, `canal`, `tipo` |

O Prometheus converte os pontos em `_` e acrescenta sufixos: `pedidos.criados` vira `pedidos_criados_total`.

---

## Prometheus e Grafana

O Actuator **expõe** as métricas; o **Prometheus** as coleta periodicamente (*scrape*) e o **Grafana** as desenha.

```mermaid
flowchart LR
    A["Aplicação Spring<br/>/actuator/prometheus"] -->|"scrape a cada 15s"| B[("Prometheus")]
    B --> C["Grafana<br/>(painéis)"]
    B --> D["Alertmanager<br/>(alertas)"]
```

### Dependência

```xml
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-registry-prometheus</artifactId>
    <scope>runtime</scope>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, info, prometheus
```

```bash
curl http://localhost:8080/actuator/prometheus
```

```text
# HELP http_server_requests_seconds Duration of HTTP server request handling
# TYPE http_server_requests_seconds histogram
http_server_requests_seconds_count{application="loja-api",method="GET",status="200",uri="/produtos/{id}"} 1523.0
jvm_memory_used_bytes{application="loja-api",area="heap",id="G1 Eden Space"} 5.2428800E7
```

> [!NOTE]
> A biblioteca do cliente Prometheus mudou de geração nas versões recentes do Spring Boot. Se aparecer erro de classe ou de formato depois de atualizar, consulte o guia de migração da sua versão (links nas [referências](#referências)).

### Subindo tudo com Docker Compose

```yaml
services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml:ro

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    depends_on:
      - prometheus
```

```yaml
# prometheus.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: loja-api
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["host.docker.internal:8080"]      # a aplicação rodando na sua máquina
```

No Grafana, adicione o Prometheus como fonte de dados (`http://prometheus:9090`) e importe um painel pronto de JVM/Micrometer da biblioteca de painéis do Grafana.

### Consultas PromQL úteis

| Objetivo | Consulta |
|---|---|
| Requisições por segundo | `sum(rate(http_server_requests_seconds_count[1m]))` |
| Taxa de erros 5xx | `sum(rate(http_server_requests_seconds_count{status=~"5.."}[5m])) / sum(rate(http_server_requests_seconds_count[5m]))` |
| Latência p95 | `histogram_quantile(0.95, sum by (le) (rate(http_server_requests_seconds_bucket[5m])))` |
| Heap usado (%) | `sum(jvm_memory_used_bytes{area="heap"}) / sum(jvm_memory_max_bytes{area="heap"})` |
| Hit ratio do cache | `sum(rate(cache_gets_total{result="hit"}[5m])) / sum(rate(cache_gets_total[5m]))` |
| Pool de conexões saturado | `hikaricp_connections_pending > 0` |

> [!TIP]
> Quatro sinais cobrem a maior parte dos problemas (os "golden signals"): **latência**, **tráfego**, **erros** e **saturação**. Comece os alertas por eles.

---

## Loggers: mudar o nível de log em tempo real

O endpoint `loggers` lista e altera o nível de log de qualquer pacote ou classe **sem reiniciar**.

```bash
# Ver o nível de um logger
curl http://localhost:8080/actuator/loggers/com.exemplo.loja
# {"configuredLevel":null,"effectiveLevel":"INFO"}

# Subir para DEBUG só neste pacote
curl -X POST http://localhost:8080/actuator/loggers/com.exemplo.loja \
     -H "Content-Type: application/json" \
     -d '{"configuredLevel":"DEBUG"}'

# Voltar ao padrão (null limpa a configuração)
curl -X POST http://localhost:8080/actuator/loggers/com.exemplo.loja \
     -H "Content-Type: application/json" \
     -d '{"configuredLevel":null}'
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: loggers
  endpoint:
    loggers:
      access: unrestricted      # POST exige acesso total
```

| Situação | Como usar |
|---|---|
| Bug que só acontece em produção | Ligar `DEBUG` no pacote suspeito por alguns minutos, reproduzir, desligar |
| Investigar uma biblioteca | `org.hibernate.SQL` em `DEBUG` mostra as consultas |
| Reduzir ruído | Subir um logger barulhento para `WARN` |

> [!WARNING]
> A mudança vale só na **instância que recebeu** a chamada e é **perdida ao reiniciar**. Em várias instâncias, é preciso chamar cada uma. Lembre-se de **voltar o nível** depois: `DEBUG` em produção gera muito log e pode vazar dados em mensagens.

---

## Outros endpoints úteis

### `env` e `configprops`: configuração em vigor

```bash
curl http://localhost:8080/actuator/env/spring.data.redis.host
curl http://localhost:8080/actuator/configprops
```

Mostram **de onde** veio cada valor (arquivo, variável de ambiente, argumento) e qual venceu. O Spring Boot **mascara** valores com nomes como `password`, `secret`, `token`, `key`:

```yaml
management:
  endpoint:
    env:
      show-values: when-authorized       # never | when-authorized | always
    configprops:
      show-values: when-authorized
```

| `show-values` | Efeito |
|---|---|
| `never` | Todos os valores aparecem como `******` (padrão) |
| `when-authorized` | Valores visíveis só para usuários autorizados |
| `always` | Valores visíveis para todos (perigoso) |

> [!WARNING]
> A máscara é por **nome de propriedade**. Um segredo guardado em uma propriedade chamada `minha.credencial.interna` pode não ser reconhecido e aparecer em texto puro. Não confie só na máscara: proteja o endpoint.

### `beans`, `mappings` e `conditions`: entender o contexto

| Endpoint | Pergunta que responde |
|---|---|
| `beans` | Este bean existe? Quem o criou? De quem depende? |
| `mappings` | Qual controller atende esta URL? Quais rotas existem? |
| `conditions` | Por que a auto-configuração X **ligou** (ou não ligou)? |

O `conditions` é o melhor amigo de quem pergunta "por que o Spring não criou o meu bean?".

### `threaddump` e `heapdump`: diagnóstico

```bash
curl -H "Accept: application/json" http://localhost:8080/actuator/threaddump
curl -o heap.hprof http://localhost:8080/actuator/heapdump       # arquivo para analisar no VisualVM, Eclipse MAT...
```

| Sintoma | Comece por |
|---|---|
| Aplicação lenta, CPU alta | `threaddump` (procure threads `RUNNABLE` repetidas na mesma linha) |
| Aplicação travada | `threaddump` (procure `BLOCKED` e *deadlocks*) |
| Memória sempre subindo | `heapdump` (procure quem acumula objetos) |

### `startup`: por que a inicialização é lenta?

```java
@SpringBootApplication
public class LojaApplication {
    public static void main(String[] args) {
        SpringApplication app = new SpringApplication(LojaApplication.class);
        app.setApplicationStartup(new BufferingApplicationStartup(4096));   // registra os passos da inicialização
        app.run(args);
    }
}
```

```bash
curl http://localhost:8080/actuator/startup > startup.json
```

Cada passo registra quanto tempo levou para criar beans e configurar o contexto.

### `httpexchanges`: últimas requisições

Exige que exista um bean `HttpExchangeRepository`:

```java
@Bean
HttpExchangeRepository httpExchangeRepository() {
    return new InMemoryHttpExchangeRepository();     // guarda só as últimas 100, em memória
}
```

> [!NOTE]
> É um recurso de depuração, não de produção: guarda dados de requisições na memória e pode registrar cabeçalhos. Prefira *logs* estruturados e tracing distribuído.

### Integração com o cache

Se a aplicação usa o [cache com Redis](https://docs.spring.io/spring-boot/reference/io/caching.html), o Actuator ajuda a observá-lo:

| Endpoint | Uso |
|---|---|
| `GET /actuator/caches` | Lista os caches existentes |
| `DELETE /actuator/caches/produtos` | Limpa um cache (**exige proteção**) |
| `GET /actuator/metrics/cache.gets?tag=result:hit` | Quantidade de *hits* |
| `GET /actuator/health` (componente `redis`) | Saúde do Redis |

Para ter métricas de hit e miss no Redis, é necessário `spring.cache.redis.enable-statistics: true`.

---

## Endpoint personalizado

Você pode criar seus próprios endpoints, com o mesmo modelo de exposição e segurança.

```java
@Component
@Endpoint(id = "funcionalidades")                      // /actuator/funcionalidades
public class FuncionalidadesEndpoint {

    private final Map<String, Boolean> flags = new ConcurrentHashMap<>(
            Map.of("novo-checkout", false, "frete-gratis", true));

    @ReadOperation                                     // GET /actuator/funcionalidades
    public Map<String, Boolean> todas() {
        return flags;
    }

    @ReadOperation                                     // GET /actuator/funcionalidades/{nome}
    public Boolean uma(@Selector String nome) {
        return flags.get(nome);
    }

    @WriteOperation                                    // POST /actuator/funcionalidades/{nome}
    public void alterar(@Selector String nome, boolean ativa) {
        flags.put(nome, ativa);
    }

    @DeleteOperation                                   // DELETE /actuator/funcionalidades/{nome}
    public void remover(@Selector String nome) {
        flags.remove(nome);
    }
}
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, funcionalidades
  endpoint:
    funcionalidades:
      access: unrestricted
```

| Anotação | Verbo HTTP | Uso |
|---|---|---|
| `@ReadOperation` | `GET` | Consultar |
| `@WriteOperation` | `POST` | Alterar (o corpo JSON vira parâmetros do método) |
| `@DeleteOperation` | `DELETE` | Remover |
| `@Selector` | Parte da URL | Parâmetro de caminho (`/{nome}`) |

```bash
curl -X POST http://localhost:8080/actuator/funcionalidades/novo-checkout \
     -H "Content-Type: application/json" -d '{"ativa":true}'
```

> [!NOTE]
> O endpoint também fica disponível via JMX automaticamente. Para um endpoint específico da web, existem `@WebEndpoint` e `@JmxEndpoint`.

---

## Segurança

O Actuator expõe dados internos. Aplique **camadas** de proteção:

| Camada | Medida |
|---|---|
| 1. **Exposição mínima** | `include` só do necessário; nada de `*` em produção |
| 2. **Acesso mínimo** | `access: read-only` ou `none` onde possível |
| 3. **Rede** | Porta separada (`management.server.port`) acessível só pela rede interna |
| 4. **Autenticação** | Spring Security com papéis |
| 5. **Mascaramento** | `show-values` e `show-details` restritos |

### Spring Security

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>
```

```java
@Configuration
public class ActuatorSecurityConfig {

    @Bean
    @Order(1)                                                   // avaliada antes da cadeia da aplicação
    SecurityFilterChain actuator(HttpSecurity http) throws Exception {
        http
            .securityMatcher(EndpointRequest.toAnyEndpoint())   // só se aplica aos endpoints do Actuator
            .authorizeHttpRequests(auth -> auth
                .requestMatchers(EndpointRequest.to("health", "info")).permitAll()
                .requestMatchers(EndpointRequest.to("prometheus")).hasRole("METRICAS")
                .anyRequest().hasRole("ACTUATOR"))
            .httpBasic(Customizer.withDefaults())
            .csrf(csrf -> csrf.disable());                      // chamadas de máquina (POST do loggers)
        return http.build();
    }

    @Bean
    UserDetailsService usuarios(PasswordEncoder encoder,
                                @Value("${actuator.senha}") String senha) {
        return new InMemoryUserDetailsManager(
            User.withUsername("ops").password(encoder.encode(senha)).roles("ACTUATOR", "METRICAS").build());
    }

    @Bean
    PasswordEncoder passwordEncoder() {
        return new BCryptPasswordEncoder();
    }
}
```

| Trecho | O que faz |
|---|---|
| `EndpointRequest.toAnyEndpoint()` | Representa todas as URLs do Actuator, mesmo com `base-path` alterado |
| `EndpointRequest.to("health", "info")` | Só estes dois endpoints |
| `permitAll()` em `health` e `info` | O orquestrador pode sondar sem credencial |
| `hasRole("METRICAS")` | O Prometheus usa um usuário dedicado, só para métricas |
| `@Order(1)` | Garante que esta cadeia venha antes da cadeia geral da aplicação |

> [!NOTE]
> A localização da classe `EndpointRequest` e de outras classes de integração com o Spring Security mudou entre as versões do Spring Boot. Se o `import` falhar, confira o Javadoc da versão que o seu projeto usa.

```yaml
# Credencial do Prometheus
scrape_configs:
  - job_name: loja-api
    metrics_path: /actuator/prometheus
    basic_auth:
      username: ops
      password_file: /etc/prometheus/senha-actuator
    static_configs:
      - targets: ["loja-api:8080"]
```

> [!WARNING]
> Sem o Spring Security no classpath, os endpoints expostos ficam **abertos a qualquer um**. Se você habilitar `include: "*"` sem proteção, qualquer pessoa que alcance a porta pode baixar o `heapdump`.

> [!IMPORTANT]
> `permitAll()` em `/health` é comum, mas só com `show-details: never` (ou `when-authorized`). Com `always`, o endpoint público passa a revelar o que há dentro da sua infraestrutura.

---

## Exemplo completo explicado

Uma API de produtos com saúde, métricas, info, log dinâmico e segurança, pronta para Kubernetes e Prometheus.

### Estrutura

```text
src/main/java/com/exemplo/loja/
├── config/
│   ├── ActuatorSecurityConfig.java
│   └── MetricsConfig.java                  (TimedAspect)
├── actuator/
│   ├── PagamentoHealthIndicator.java
│   ├── EstatisticasInfoContributor.java
│   └── FuncionalidadesEndpoint.java
└── produto/
    └── ProdutoService.java                 (métricas de negócio)
```

### `application.yml`

```yaml
spring:
  application:
    name: loja-api

server:
  shutdown: graceful

management:
  server:
    port: 9090                                     # Actuator fora da porta pública
  endpoints:
    access:
      default: none                                # tudo fechado...
    web:
      exposure:
        include: health, info, prometheus, loggers # ...e só isto exposto
  endpoint:
    health:
      access: read-only
      show-details: when-authorized
      roles: ACTUATOR
      probes:
        enabled: true
      group:
        liveness:
          include: livenessState
        readiness:
          include: readinessState, db
    info:
      access: read-only
    prometheus:
      access: read-only
    loggers:
      access: unrestricted
  info:
    env:
      enabled: true
    java:
      enabled: true
  metrics:
    tags:
      application: ${spring.application.name}
    distribution:
      percentiles-histogram:
        http.server.requests: true

info:
  app:
    nome: Loja API
```

### O que cada parte resolve

| Trecho | O que acontece |
|---|---|
| `management.server.port: 9090` | O Actuator só responde na 9090; a porta 8080 serve só o negócio |
| `access.default: none` + `include` explícito | Postura "tudo fechado, abro só o necessário" |
| `readiness.include: readinessState, db` | O pod sai do balanceamento se o banco cair, sem ser reiniciado |
| `liveness.include: livenessState` | Nenhuma dependência externa no liveness |
| `show-details: when-authorized` | O orquestrador vê `UP`/`DOWN`; só quem tem o papel vê os detalhes |
| `metrics.tags.application` | Todo gráfico pode ser filtrado por aplicação |
| `percentiles-histogram` | O Prometheus calcula p95 e p99 reais |
| `loggers: unrestricted` | Permite subir o nível de log em um incidente |

### Verificando

```bash
# Saúde para o Kubernetes
curl http://localhost:9090/actuator/health/liveness
curl http://localhost:9090/actuator/health/readiness

# Saúde detalhada (autenticado)
curl -u ops:senha http://localhost:9090/actuator/health

# Métricas
curl -u ops:senha http://localhost:9090/actuator/prometheus | grep http_server_requests

# DEBUG temporário
curl -u ops:senha -X POST http://localhost:9090/actuator/loggers/com.exemplo.loja \
     -H "Content-Type: application/json" -d '{"configuredLevel":"DEBUG"}'
```

---

## Testes

### Verificar que a saúde responde

```java
@SpringBootTest
@AutoConfigureMockMvc
class ActuatorTest {

    @Autowired MockMvc mvc;

    @Test
    void healthDeveEstarUp() throws Exception {
        mvc.perform(get("/actuator/health"))
           .andExpect(status().isOk())
           .andExpect(jsonPath("$.status").value("UP"));
    }

    @Test
    void endpointFechadoNaoDeveExistir() throws Exception {
        mvc.perform(get("/actuator/heapdump"))
           .andExpect(status().isNotFound());                  // garante que ninguém o expôs sem querer
    }
}
```

> [!TIP]
> O segundo teste vale ouro: ele **quebra o build** se alguém colocar `include: "*"` por engano e expuser um endpoint perigoso.

### Testar um `HealthIndicator` sem subir o Spring

É uma classe comum; teste direto, simulando a dependência:

```java
class PagamentoHealthIndicatorTest {

    @Test
    void deveFicarDownQuandoOGatewayFalha() {
        PagamentoClient cliente = mock(PagamentoClient.class);
        when(cliente.medirLatenciaPing()).thenThrow(new RuntimeException("timeout"));

        Health health = new PagamentoHealthIndicator(cliente).health();

        assertThat(health.getStatus()).isEqualTo(Status.DOWN);
        assertThat(health.getDetails()).containsKey("servico");
    }

    @Test
    void deveFicarUpQuandoRapido() {
        PagamentoClient cliente = mock(PagamentoClient.class);
        when(cliente.medirLatenciaPing()).thenReturn(120L);

        assertThat(new PagamentoHealthIndicator(cliente).health().getStatus()).isEqualTo(Status.UP);
    }
}
```

### Testar uma métrica personalizada

```java
class PedidoServiceMetricasTest {

    @Test
    void criarPedidoIncrementaOContador() {
        MeterRegistry registry = new SimpleMeterRegistry();          // registro em memória, só para teste
        PedidoService service = new PedidoService(registry);

        service.criar(new PedidoRequest(/* ... */));

        assertThat(registry.get("pedidos.criados").counter().count()).isEqualTo(1.0);
    }
}
```

| Verificação | O que prova |
|---|---|
| `GET /actuator/health` retorna `UP` | O contexto sobe e o health está configurado |
| `GET /actuator/heapdump` retorna 404 | A exposição não vazou |
| `Status.DOWN` quando a dependência falha | O indicador reage à falha |
| `registry.get("...").counter().count()` | A métrica é registrada e incrementada |

---

## Produção

| Item | Recomendação |
|---|---|
| **Exposição** | Lista explícita (`health`, `info`, `prometheus`); nunca `*` |
| **Porta** | `management.server.port` separada, acessível só pela rede interna |
| **Autenticação** | Spring Security; usuário próprio para o Prometheus |
| **Detalhes do health** | `when-authorized` ou `never` |
| **Probes** | `liveness` sem dependências externas; `readiness` com as essenciais |
| **Shutdown gracioso** | `server.shutdown: graceful` com o readiness |
| **Tags comuns** | `application`, `ambiente`, `instancia` em todas as métricas |
| **Cardinalidade** | Revisar tags: nada de ids de usuário ou URLs completas |
| **heapdump e shutdown** | Fechados (`access: none`) |
| **Alertas** | Erro 5xx, latência p95, heap, pool de conexões, reinícios (`process.uptime`) |
| **Retenção** | Defina por quanto tempo o Prometheus guarda os dados |
| **Auditoria** | Registre quem mudou um logger ou limpou um cache |

```yaml
# Base segura para produção
management:
  server:
    port: 9090
  endpoints:
    access:
      default: none
    web:
      exposure:
        include: health, info, prometheus
  endpoint:
    health:
      access: read-only
      show-details: never
      probes:
        enabled: true
    info:
      access: read-only
    prometheus:
      access: read-only
```

### Alertas essenciais

| Alerta | Condição (exemplo) | Por quê |
|---|---|---|
| Taxa de erro alta | 5xx > 2% por 5 min | Usuários vendo falha |
| Latência alta | p95 > 1 s por 10 min | Experiência degradada |
| Heap quase cheio | heap > 90% por 10 min | Risco de `OutOfMemoryError` |
| Pool saturado | `hikaricp_connections_pending > 0` por 2 min | Requisições esperando conexão |
| Reinícios | `process_uptime_seconds < 120` repetido | *Crash loop* |
| Instância fora | `up == 0` | O Prometheus não consegue coletar |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| `/actuator/metrics` retorna 404 | O endpoint não está exposto | Adicionar em `management.endpoints.web.exposure.include` |
| `/actuator/prometheus` retorna 404 | Falta a dependência `micrometer-registry-prometheus` ou a exposição | Adicionar a dependência e expor o endpoint |
| `/actuator/health` só mostra `{"status":"UP"}` | `show-details: never` (o padrão) | Usar `when-authorized` e autenticar |
| Health vira `DOWN` por causa do Redis, e a aplicação funcionava | O `redis` entrou no health geral | Desligar o indicador ou excluí-lo dos grupos |
| Kubernetes reinicia todos os pods quando o banco cai | Banco no **liveness** | Liveness só com `livenessState` |
| `POST /actuator/loggers/...` retorna 405 ou 404 | `loggers` com acesso `read-only` ou `none` | `access: unrestricted` |
| `POST` retorna 403 com Spring Security | Proteção CSRF ativa | Desabilitar o CSRF só para a cadeia do Actuator (chamadas de máquina) |
| Endpoint customizado não aparece | Não está em `include`, ou o acesso é `none` | Expor e liberar o acesso |
| `@Timed` não gera métrica | Falta o bean `TimedAspect`, ou chamada interna na mesma classe | Declarar o bean e chamar de outro bean |
| Métrica personalizada não aparece | O `Meter` só é criado ao primeiro uso | Registrar no construtor |
| Gauge sempre `NaN` ou parado | O objeto monitorado foi coletado pelo GC (o Micrometer guarda referência fraca) | Manter uma referência forte ao objeto |
| Memória do Prometheus explode | **Alta cardinalidade** em tags | Remover tags com valores quase infinitos |
| Dado sensível no `/env` | A máscara é só por nome da propriedade | Não expor `env`, ou usar `show-values: never` |
| `heapdump` público | `include: "*"` sem Spring Security | Exposição explícita, autenticação e porta interna |
| Health lento, probe do Kubernetes falhando | Indicador com consulta pesada ou sem timeout | Check rápido, timeout curto |
| Indicador personalizado não é encontrado (Boot 4) | `import` do pacote antigo (`actuate.health`) | Usar `org.springframework.boot.health.contributor` |
| Em `/actuator/info` o `build` ou `git` não aparece | Faltam os plugins que geram os arquivos | Adicionar o goal `build-info` e o plugin do git |
| URLs do Actuator mudaram | `base-path` ou porta de gerenciamento alterados | Ajustar probes, Prometheus e testes |

### Alta cardinalidade (a armadilha mais cara)

```java
// ERRADO: uma série temporal nova para cada usuário
Counter.builder("pedidos.criados")
       .tag("usuarioId", String.valueOf(usuarioId))      // milhões de valores distintos
       .register(registry).increment();

// CERTO: poucas variações
Counter.builder("pedidos.criados")
       .tag("canal", canal)                              // web, app, loja
       .tag("pagamento", formaDePagamento)               // pix, cartao, boleto
       .register(registry).increment();
```

Cada combinação única de tags é uma **série** guardada em memória na aplicação **e** no Prometheus. Para o detalhe por usuário, use logs ou tracing, não métricas.

---

## Boas práticas

- [x] Expor **só os endpoints necessários**, por lista explícita; nunca `*` em produção
- [x] Começar com `access.default: none` e liberar um a um
- [x] Colocar o Actuator em **porta separada**, só na rede interna
- [x] Proteger com **Spring Security** e papéis distintos (operação, métricas)
- [x] Manter `heapdump` e `shutdown` **fechados**
- [x] Usar `show-details: when-authorized` (ou `never`) no health
- [x] **Liveness** só com o estado interno; **readiness** com as dependências essenciais
- [x] Habilitar `server.shutdown: graceful`
- [x] Escrever health indicators **rápidos**, com timeout
- [x] Adicionar a tag comum `application` (e o ambiente) a todas as métricas
- [x] Publicar `percentiles-histogram` das requisições para calcular p95 e p99
- [x] Criar métricas de **negócio** (pedidos, pagamentos), não só de infraestrutura
- [x] Evitar tags de **alta cardinalidade**
- [x] Expor commit e versão no `/info`
- [x] Criar **alertas** nos quatro sinais: latência, tráfego, erros e saturação
- [x] Testar que os endpoints perigosos **não** estão expostos

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"                       # expõe heapdump, env, beans, threaddump...
  endpoint:
    health:
      show-details: always                 # revela o interior da infraestrutura
    shutdown:
      access: unrestricted                 # qualquer um desliga a aplicação
```

```yaml
# Sem Spring Security, na mesma porta pública
server:
  port: 8080
```

```java
// Métrica com alta cardinalidade e health indicator lento
Counter.builder("acessos").tag("url", request.getRequestURI()).register(registry).increment();

@Component
public class LentoHealthIndicator implements HealthIndicator {
    public Health health() {
        repository.contarTudo();           // consulta pesada, chamada a cada poucos segundos pelo probe
        return Health.up().build();
    }
}
```

</details>

## Referências

- [Spring Boot: Actuator (visão geral)](https://docs.spring.io/spring-boot/reference/actuator/index.html)
- [Spring Boot: Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)
- [Spring Boot: Métricas](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [Spring Boot: Probes do Kubernetes](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.kubernetes-probes)
- [Spring Boot: Segurança dos endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html#actuator.endpoints.security)
- [Spring Boot 4: guia de migração](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [Spring Boot: pacote `health.contributor` (Boot 4)](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/health/contributor/package-summary.html)
- [Micrometer: documentação](https://docs.micrometer.io/micrometer/reference/)
- [Prometheus: documentação](https://prometheus.io/docs/introduction/overview/)
- [Grafana: documentação](https://grafana.com/docs/grafana/latest/)
- [Kubernetes: configurar probes](https://kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/)
- [Guia de Markdown do GitHub (GFM)](https://docs.github.com/pt/get-started/writing-on-github)
