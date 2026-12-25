# Consumindo outras APIs no Spring

![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![RestClient](https://img.shields.io/badge/RestClient-s%C3%ADncrono-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este material continua o [Consumindo outras APIs em Java](./consumindo-apis-em-java.md), que mostra o `java.net.http.HttpClient` "na mão". Aqui o foco é **como o Spring faz isso por você**, o que acontece por baixo dos panos e **quais dependências usar**.

## Sumário

- [A ideia central: o Spring não reinventa o HTTP](#a-ideia-central-o-spring-não-reinventa-o-http)
- [Os clientes HTTP do ecossistema Spring](#os-clientes-http-do-ecossistema-spring)
- [Dependências (Spring Boot 3 x Spring Boot 4)](#dependências-spring-boot-3-x-spring-boot-4)
- [Como funciona por dentro](#como-funciona-por-dentro)
- [Configurando o RestClient](#configurando-o-restclient)
- [Fazendo requisições: GET, POST, PUT, PATCH e DELETE](#fazendo-requisições-get-post-put-patch-e-delete)
- [Tratando a resposta e os erros](#tratando-a-resposta-e-os-erros)
- [JSON: a conversão automática](#json-a-conversão-automática)
- [Autenticação e interceptors](#autenticação-e-interceptors)
- [HTTP Interface: só declarar uma interface](#http-interface-só-declarar-uma-interface)
- [WebClient: quando usar](#webclient-quando-usar)
- [Resiliência: timeout, retry e cache](#resiliência-timeout-retry-e-cache)
- [Exemplo completo: API de consulta de CEP](#exemplo-completo-api-de-consulta-de-cep)
- [Testando sem chamar a API real](#testando-sem-chamar-a-api-real)
- [Boas práticas](#boas-práticas)
- [Erros comuns](#erros-comuns)
- [Referências](#referências)

---

## A ideia central: o Spring não reinventa o HTTP

No [.md anterior](./requisicoes.md), o ciclo de uma chamada era sempre este:

```
montar requisição → enviar → conferir status → converter JSON → tratar erros
```

O Spring **continua fazendo exatamente isso**, mas esconde a parte repetitiva. Ele funciona como uma **camada de conveniência** em cima de um cliente HTTP de verdade (o próprio `HttpClient` do JDK, Apache, Jetty ou Reactor Netty).

| O que você faz à mão no Java puro | O que o Spring faz por você |
|---|---|
| Criar e configurar o `HttpClient` | Injeta um `RestClient.Builder` **já configurado** |
| `ObjectMapper.readValue(...)` | `.body(Classe.class)` converte o JSON sozinho |
| `if (status >= 400) throw ...` | `.retrieve()` já lança exceção em `4xx` e `5xx` |
| `URLEncoder.encode(...)` e concatenar a URL | `.uri("/{cep}/json", cep)` substitui e codifica |
| `try/catch` de `IOException` em todo lugar | Traduz para `ResourceAccessException` (não verificada) |
| Registrar métricas e tracing manualmente | O Actuator/Micrometer instrumenta o builder injetado |

> [!NOTE]
> A grande vantagem não é "menos linhas". É que **a configuração (timeouts, SSL, Jackson, métricas) fica centralizada no Spring** e vale para todos os clientes da aplicação.

---

## Os clientes HTTP do ecossistema Spring

| Cliente | Estilo | Quando usar | Situação |
|---|---|---|---|
| **`RestClient`** | Síncrono, API fluente | Padrão para aplicações Spring MVC | ✅ Recomendado (Spring 6.1+) |
| **HTTP Interface** (`@HttpExchange`) | Declarativo (você escreve só uma interface) | Quando a API externa tem vários endpoints | ✅ Moderno, usa o `RestClient` por baixo |
| **`WebClient`** | Reativo (não bloqueante) | Aplicações WebFlux, streaming, SSE | ✅ Para o mundo reativo |
| `RestTemplate` | Síncrono, API antiga | Só em código legado | ⚠️ Modo de manutenção, evite em código novo |
| OpenFeign | Declarativo (Spring Cloud) | Projetos que já usam Spring Cloud | Biblioteca externa |
| `java.net.http.HttpClient` | Síncrono ou assíncrono | Fora do Spring ou dentro de libs | Pode ser usado, mas perde as integrações do Spring |

```mermaid
flowchart TD
    A[Preciso chamar outra API] --> B{Minha aplicação é reativa<br/>WebFlux?}
    B -->|Sim| C[WebClient]
    B -->|Não| D{A API externa tem vários endpoints<br/>ou vou reutilizar em vários lugares?}
    D -->|Sim| E[Interface com @HttpExchange<br/>por baixo roda o RestClient]
    D -->|Não, é uma chamada simples| F[RestClient direto]
```

> [!TIP]
> Com **Java 21+ e virtual threads** (`spring.threads.virtual.enabled=true`), o `RestClient` bloqueante escala bem e o código fica bem mais simples do que o reativo. Você **não** precisa migrar para WebFlux só para fazer chamadas HTTP.

---

## Dependências (Spring Boot 3 x Spring Boot 4)

Aqui está a maior armadilha de quem segue tutoriais antigos: **o Spring Boot 4 modularizou os starters**. O que funcionava só com `spring-boot-starter-web` no Boot 3 agora pede starters específicos.

| Você quer... | Spring Boot 3.x | Spring Boot 4.x |
|---|---|---|
| API REST (Controller) | `spring-boot-starter-web` | `spring-boot-starter-webmvc` |
| **`RestClient`** (chamar APIs) | já vem no `starter-web` | **`spring-boot-starter-restclient`** |
| **`WebClient`** (reativo) | `spring-boot-starter-webflux` | **`spring-boot-starter-webclient`** |
| JSON (Jackson) | já vem junto | já vem junto (**Jackson 3**) |
| Métricas e tracing | `spring-boot-starter-actuator` | `spring-boot-starter-actuator` |
| Cache | `spring-boot-starter-cache` | `spring-boot-starter-cache` |
| Testes | `spring-boot-starter-test` | `spring-boot-starter-test` |

### Spring Boot 4.x

```xml
<!-- Controllers (a sua API) -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>

<!-- Clientes HTTP bloqueantes: RestClient + HTTP Interface + auto-configuração -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-restclient</artifactId>
</dependency>

<!-- Testes -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

### Spring Boot 3.x

```xml
<!-- Já inclui Spring MVC, RestClient e Jackson -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```

> [!IMPORTANT]
> No Spring Boot 4, sem o `spring-boot-starter-restclient` o `RestClient.Builder` **não é configurado automaticamente** e a aplicação falha na partida com erros como `No qualifying bean of type RestClient.Builder`. É o erro número 1 de quem migra de versão.

### Dependências opcionais (e para que servem)

| Dependência | Para que serve |
|---|---|
| `spring-boot-starter-actuator` | Gera a métrica `http.client.requests` para cada chamada feita por clients criados pelo builder do Spring |
| `spring-boot-starter-cache` + `com.github.ben-manes.caffeine:caffeine` | `@Cacheable` com cache em memória |
| `org.apache.httpcomponents.client5:httpclient5` | Troca o cliente HTTP por baixo (Apache) e dá controle fino do *pool* de conexões |
| `io.github.resilience4j:*` | Circuit breaker, rate limiter e bulkhead (confira a compatibilidade com a sua versão do Boot) |
| `org.wiremock:wiremock-standalone` (teste) | Simula a API externa de verdade em testes |

> [!NOTE]
> Não precisa informar versão das dependências do Spring: o **BOM do Spring Boot** (`spring-boot-starter-parent`) já gerencia. As exceções são bibliotecas fora do BOM, como o WireMock e o Resilience4j.

---

## Como funciona por dentro

Entender estas peças evita 90% da confusão ao configurar timeouts, SSL e JSON.

```mermaid
flowchart LR
    S[Seu Service] --> RC[RestClient]
    RC --> I[Interceptors<br/>auth, log, correlation id]
    I --> F[ClientHttpRequestFactory]
    F --> H[Cliente HTTP real<br/>JDK / Apache / Jetty / Reactor Netty]
    H --> API[(API externa)]
    API --> H
    H --> SH[Status handlers<br/>4xx e 5xx viram exceção]
    SH --> MC[HttpMessageConverter<br/>Jackson: JSON ↔ objeto]
    MC --> S
```

| Peça | O que faz |
|---|---|
| **`RestClient`** | A API fluente que você escreve (`get()`, `uri()`, `retrieve()`, `body()`) |
| **`RestClient.Builder`** | Fábrica de `RestClient`. O Spring Boot a registra como *bean* (escopo *prototype*, uma cópia nova a cada injeção) já com conversores e *request factory* configurados |
| **`ClientHttpRequestFactory`** | A "ponte" para o cliente HTTP real. O Boot **detecta pelo classpath**: se houver Apache HttpClient 5, usa ele; senão tenta outros e cai no `HttpClient` do JDK |
| **`HttpMessageConverter`** | Converte o corpo: JSON ↔ objeto Java (Jackson), texto, bytes, etc. É o mesmo mecanismo usado pelo `@RequestBody` e `@ResponseBody` dos seus Controllers |
| **Interceptors** | Código que roda **antes e depois** de cada chamada (autenticação, logs, cabeçalho de correlação) |
| **Status handlers** | Decidem o que fazer com cada status. O padrão lança exceção em `4xx`/`5xx` |

### Por que injetar o `RestClient.Builder` em vez de `RestClient.create()`?

```java
// ✅ Recomendado: o builder vem do Spring, já configurado
public CepService(RestClient.Builder builder) {
    this.restClient = builder.baseUrl("https://viacep.com.br/ws").build();
}

// ⚠️ Funciona, mas "pula" a configuração do Spring
RestClient client = RestClient.create("https://viacep.com.br/ws");
```

Com o builder injetado você ganha, **sem escrever código**:

- Conversores de mensagem iguais aos do resto da aplicação (o mesmo `ObjectMapper`/Jackson configurado pelo Boot).
- Timeouts e SSL definidos em `application.yml`.
- Métricas e tracing do Actuator/Micrometer.
- Qualquer `RestClientCustomizer` que você registrar (veja abaixo).

### Customizando todos os clients de uma vez

Um *bean* `RestClientCustomizer` é aplicado a **todo** builder injetado. Útil para um cabeçalho comum a todas as chamadas:

```java
@Configuration
class RestClientGlobalConfig {

    @Bean
    RestClientCustomizer userAgentCustomizer() {                 // o Spring aplica em todo RestClient.Builder
        return builder -> builder.defaultHeader("User-Agent", "meu-app/1.0");
    }
}
```

> [!NOTE]
> O pacote do `RestClientCustomizer` mudou entre o Boot 3 (`org.springframework.boot.web.client`) e o Boot 4 (módulo `restclient`). Deixe a IDE sugerir o import correto para a versão que você usa.

---

## Configurando o RestClient

### Passo 1: propriedades externalizadas

Nada de URL e token no código. Use um *record* com `@ConfigurationProperties`:

```yaml
# application.yml
apis:
  github:
    base-url: https://api.github.com
    token: ${GITHUB_TOKEN:}          # lido da variável de ambiente; vazio se não existir
    connect-timeout: 3s
    read-timeout: 5s
```

```java
@ConfigurationProperties(prefix = "apis.github")        // liga as propriedades acima ao record
public record GithubProperties(
        String baseUrl,
        String token,
        Duration connectTimeout,                        // "3s" vira Duration automaticamente
        Duration readTimeout
) {}
```

Para ativar, use `@ConfigurationPropertiesScan` na classe principal (ou `@EnableConfigurationProperties(GithubProperties.class)` em uma `@Configuration`).

### Passo 2: criar o `RestClient` como *bean*

```java
@Configuration
class GithubClientConfig {

    @Bean
    RestClient githubRestClient(RestClient.Builder builder, GithubProperties props) {

        // Cliente HTTP real (o mesmo java.net.http.HttpClient do .md anterior)
        HttpClient jdkClient = HttpClient.newBuilder()
                .connectTimeout(props.connectTimeout())              // tempo para ESTABELECER a conexão
                .build();

        // A "ponte" entre o Spring e o HttpClient do JDK
        JdkClientHttpRequestFactory factory = new JdkClientHttpRequestFactory(jdkClient);
        factory.setReadTimeout(props.readTimeout());                 // tempo para RECEBER a resposta

        return builder
                .baseUrl(props.baseUrl())                            // toda chamada parte desta URL
                .requestFactory(factory)                             // usa o cliente configurado acima
                .defaultHeader("Accept", "application/vnd.github+json")
                .defaultHeader("X-GitHub-Api-Version", "2022-11-28")
                .build();
    }
}
```

> [!TIP]
> Se você **não precisa de controle manual**, defina só os timeouts por propriedade e deixe o Boot montar o `ClientHttpRequestFactory`. No Boot 3.4/3.5 as propriedades globais ficam em `spring.http.client.*` (`connect-timeout`, `read-timeout`); no Boot 4 ficam em `spring.http.clients.*`. Confira o nome exato na documentação da sua versão.

---

## Fazendo requisições: GET, POST, PUT, PATCH e DELETE

Os exemplos usam APIs públicas reais, ótimas para praticar:

- **ViaCEP** (`viacep.com.br`): consulta de CEP, só leitura.
- **JSONPlaceholder** (`jsonplaceholder.typicode.com`): API fake que aceita POST/PUT/PATCH/DELETE e responde como se tivesse gravado (**não grava de verdade**).

```java
@Service
public class PostService {

    private final RestClient restClient;

    public PostService(RestClient.Builder builder) {
        this.restClient = builder.baseUrl("https://jsonplaceholder.typicode.com").build();
    }
    // métodos abaixo...
}
```

```java
public record Post(Long id, Long userId, String title, String body) {}
public record NovoPost(Long userId, String title, String body) {}
```

### GET: buscar dados

```java
public Post buscar(long id) {
    return restClient.get()                  // 1) monta um GET
            .uri("/posts/{id}", id)          // 2) {id} é substituído e codificado pelo Spring
            .retrieve()                      // 3) envia e prepara a resposta (lança exceção em 4xx/5xx)
            .body(Post.class);               // 4) converte o JSON no record
}
```

**Lista** (por causa do apagamento de tipos dos *generics*, usa-se `ParameterizedTypeReference`):

```java
public List<Post> listarDoUsuario(long userId) {
    return restClient.get()
            .uri(uri -> uri.path("/posts")                   // monta a URL por partes, codificando tudo
                           .queryParam("userId", userId)     // ?userId=1
                           .build())
            .retrieve()
            .body(new ParameterizedTypeReference<List<Post>>() {});   // "é uma LISTA de Post"
}
```

> [!TIP]
> Prefira `.uri(uri -> uri.path(...).queryParam(...).build())` a concatenar `"?nome=" + valor`. O `UriBuilder` **codifica** os valores (espaços, acentos, `&`), o que no Java puro você fazia com `URLEncoder`.

### POST: criar um recurso

```java
public Post criar(NovoPost novo) {
    return restClient.post()
            .uri("/posts")
            .contentType(MediaType.APPLICATION_JSON)   // avisa que o corpo enviado é JSON
            .body(novo)                                // o record vira JSON automaticamente (Jackson)
            .retrieve()
            .body(Post.class);                         // a API devolve o recurso criado (com o id)
}
```

### PUT: substituir um recurso

```java
public Post substituir(long id, NovoPost dados) {
    return restClient.put()
            .uri("/posts/{id}", id)
            .contentType(MediaType.APPLICATION_JSON)
            .body(dados)                               // corpo COMPLETO do recurso
            .retrieve()
            .body(Post.class);
}
```

### PATCH: atualizar parte de um recurso

No Java puro era preciso usar `.method("PATCH", ...)`. No `RestClient` existe o atalho `.patch()`:

```java
public Post atualizarTitulo(long id, String novoTitulo) {
    return restClient.patch()
            .uri("/posts/{id}", id)
            .contentType(MediaType.APPLICATION_JSON)
            .body(Map.of("title", novoTitulo))         // só o campo que muda
            .retrieve()
            .body(Post.class);
}
```

### DELETE: remover um recurso

```java
public void remover(long id) {
    restClient.delete()
            .uri("/posts/{id}", id)
            .retrieve()
            .toBodilessEntity();                       // não há corpo para converter; só confere o status
}
```

### Quadro-resumo dos finais da cadeia

| Final da cadeia | Devolve | Quando usar |
|---|---|---|
| `.body(Classe.class)` | O objeto já convertido | Caso mais comum |
| `.body(new ParameterizedTypeReference<...>() {})` | Listas e tipos genéricos | JSON que é um array |
| `.toEntity(Classe.class)` | `ResponseEntity<T>` (status + cabeçalhos + corpo) | Quando você precisa ler cabeçalhos ou o status |
| `.toBodilessEntity()` | `ResponseEntity<Void>` | DELETE e respostas sem corpo |

---

## Tratando a resposta e os erros

### O que o `retrieve()` faz com os status

Diferente do `HttpClient` puro (que **não** lança exceção em `4xx`/`5xx`), o `retrieve()` lança uma exceção por padrão:

| Situação | Exceção lançada | Observação |
|---|---|---|
| Resposta `4xx` | `HttpClientErrorException` (e subclasses como `HttpClientErrorException.NotFound`) | A requisição está errada; repetir não adianta |
| Resposta `5xx` | `HttpServerErrorException` | Problema da API; pode valer retry |
| Sem rede, DNS, timeout | `ResourceAccessException` | Envolve o `IOException` original |
| JSON que não bate com o tipo | `RestClientException` (causa: erro do Jackson) | Veja o corpo recebido nos logs |

`HttpClientErrorException` e `HttpServerErrorException` herdam de `RestClientResponseException`, que dá acesso ao que a API devolveu:

```java
try {
    return restClient.get().uri("/posts/{id}", id).retrieve().body(Post.class);

} catch (HttpClientErrorException.NotFound e) {                // 404 especificamente
    throw new PostNaoEncontradoException(id);

} catch (HttpClientErrorException e) {                         // demais 4xx
    log.warn("API recusou a chamada: status={} corpo={}",
            e.getStatusCode(), e.getResponseBodyAsString());   // o corpo de erro que a API devolveu
    throw new RequisicaoInvalidaException(e.getMessage());

} catch (HttpServerErrorException | ResourceAccessException e) {   // 5xx ou rede/timeout
    throw new ServicoExternoIndisponivelException("JSONPlaceholder", e);
}
```

### Tratando status direto na cadeia com `onStatus`

Quando o tratamento é específico de uma chamada, fica mais limpo dentro da própria cadeia:

```java
return restClient.get()
        .uri("/posts/{id}", id)
        .retrieve()
        .onStatus(status -> status.value() == 404,                    // quando for 404...
                  (request, response) -> { throw new PostNaoEncontradoException(id); })
        .onStatus(HttpStatusCode::is5xxServerError,                   // quando for 5xx...
                  (request, response) -> { throw new ServicoExternoIndisponivelException("JSONPlaceholder"); })
        .body(Post.class);
```

### `retrieve()` ou `exchange()`?

| | `retrieve()` | `exchange()` |
|---|---|---|
| Uso | 90% dos casos | Quando você precisa de **controle total** da resposta |
| Tratamento de status | Automático (lança exceção) | **Manual**: você decide tudo |
| Gerenciamento da resposta | O Spring fecha a conexão por você | Você é responsável (use dentro do bloco do `exchange`) |

> [!WARNING]
> Existem APIs que devolvem **`200` com o erro dentro do JSON**. O ViaCEP faz isso: para um CEP que não existe (ex.: `99999999`) ele responde `200` com `{"erro": true}`, e só devolve `400` quando o formato do CEP é inválido. O Spring não tem como adivinhar isso: leia a documentação da API e trate no seu código (veja o [exemplo completo](#exemplo-completo-api-de-consulta-de-cep)).

---

## JSON: a conversão automática

No Java puro, você criava e usava o `ObjectMapper` manualmente. No Spring, **o conversor Jackson já está registrado** no `RestClient` e é o **mesmo** que atende os seus Controllers. Por isso:

```java
.body(Endereco.class)          // JSON → objeto: Spring + Jackson
.body(novoObjeto)              // objeto → JSON: idem, no corpo da requisição
```

Tudo o que você já sabe de Jackson continua valendo:

| Situação | Solução |
|---|---|
| A API devolve campos que você não declarou | `@JsonIgnoreProperties(ignoreUnknown = true)` no record |
| O nome do campo no JSON é diferente do seu | `@JsonProperty("localidade") String cidade` |
| Datas (`LocalDate`, `LocalDateTime`) | O Spring Boot já registra o suporte a `java.time` |
| Campo que pode não vir | Use tipos que aceitam `null` (`Integer` em vez de `int`, `Boolean` em vez de `boolean`) |
| Convenção `snake_case` na API | `@JsonNaming(PropertyNamingStrategies.SnakeCaseStrategy.class)` ou `spring.jackson.property-naming-strategy` |

> [!NOTE]
> O **Spring Boot 4 passou a usar a Jackson 3**: classes como `ObjectMapper` e `JsonMapper` mudaram para o pacote `tools.jackson...`, mas as **anotações** (`@JsonProperty`, `@JsonIgnoreProperties`) continuam em `com.fasterxml.jackson.annotation`. Para quem só usa records e anotações, quase nada muda.

### Não espalhe o formato da API externa

O formato de uma API externa pode mudar sem aviso. Crie um *record* para a resposta dela e converta para o **seu** modelo logo na borda:

```java
// Formato da API EXTERNA (você não controla)
record ViaCepResponse(String cep, String logradouro, String bairro, String localidade, String uf, Boolean erro) {}

// Formato do SEU sistema (estável, é o que o seu front enxerga)
public record EnderecoDto(String cep, String rua, String bairro, String cidade, String estado) {

    static EnderecoDto de(ViaCepResponse r) {                       // converte na borda
        return new EnderecoDto(r.cep(), r.logradouro(), r.bairro(), r.localidade(), r.uf());
    }
}
```

---

## Autenticação e interceptors

Um **interceptor** é um código que roda em **toda** chamada do client, ideal para autenticação, logs e cabeçalhos de rastreio.

### Bearer token fixo (API key, PAT do GitHub)

```java
public class BearerTokenInterceptor implements ClientHttpRequestInterceptor {

    private final String token;

    public BearerTokenInterceptor(String token) {
        this.token = token;
    }

    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body,
                                        ClientHttpRequestExecution execution) throws IOException {

        if (token != null && !token.isBlank()) {
            request.getHeaders().setBearerAuth(token);        // Authorization: Bearer <token>
        }
        return execution.execute(request, body);              // segue o fluxo: envia a requisição
    }
}
```

Registrando no `RestClient` da seção [Configurando](#configurando-o-restclient):

```java
return builder
        .baseUrl(props.baseUrl())
        .requestFactory(factory)
        .requestInterceptor(new BearerTokenInterceptor(props.token()))   // roda em toda chamada
        .build();
```

Para o Basic Auth, o `HttpHeaders` também tem atalho (nada de montar o Base64 na mão):

```java
.headers(h -> h.setBasicAuth(usuario, senha))
```

### Interceptor de log com tempo de resposta

```java
public class LogInterceptor implements ClientHttpRequestInterceptor {

    private static final Logger log = LoggerFactory.getLogger(LogInterceptor.class);

    @Override
    public ClientHttpResponse intercept(HttpRequest request, byte[] body,
                                        ClientHttpRequestExecution execution) throws IOException {
        long inicio = System.nanoTime();
        ClientHttpResponse response = execution.execute(request, body);
        long ms = (System.nanoTime() - inicio) / 1_000_000;

        // Loga método, URL e status. NUNCA logue o cabeçalho Authorization nem o corpo com dados sensíveis.
        log.info("{} {} -> {} ({} ms)", request.getMethod(), request.getURI(), response.getStatusCode(), ms);
        return response;
    }
}
```

> [!IMPORTANT]
> **Tokens e senhas nunca vão no código nem no GitHub.** Leia de variável de ambiente (`${GITHUB_TOKEN:}` no `application.yml`) ou de um cofre de segredos.

### OAuth2 (client credentials)

Quando a API usa OAuth2 e o token expira, não vale guardar o token fixo. O Spring Security tem integração com clients HTTP (`OAuth2ClientHttpRequestInterceptor`, com a dependência `spring-boot-starter-oauth2-client`) que **obtém e renova o token automaticamente**. É um assunto grande: vale um .md próprio.

---

## HTTP Interface: só declarar uma interface

Em vez de escrever `restClient.get().uri(...).retrieve()...` para cada endpoint, você **descreve a API como uma interface** e o Spring gera a implementação em tempo de execução (por trás é um *proxy* que usa o `RestClient`).

```java
@HttpExchange("/repos")                                            // prefixo comum a todos os métodos
public interface GithubApi {

    @GetExchange("/{owner}/{repo}")                                // GET /repos/{owner}/{repo}
    Repositorio buscarRepositorio(@PathVariable String owner,
                                  @PathVariable String repo);

    @GetExchange("/{owner}/{repo}/issues")                         // GET /repos/{owner}/{repo}/issues?state=open
    List<Issue> listarIssues(@PathVariable String owner,
                             @PathVariable String repo,
                             @RequestParam(defaultValue = "open") String state);

    @PostExchange("/{owner}/{repo}/issues")                        // POST com corpo JSON
    Issue criarIssue(@PathVariable String owner,
                     @PathVariable String repo,
                     @RequestBody NovaIssue issue);

    @DeleteExchange("/{owner}/{repo}/issues/{numero}/lock")        // sem corpo de retorno
    void destravar(@PathVariable String owner,
                   @PathVariable String repo,
                   @PathVariable int numero);
}
```

As anotações são **as mesmas dos Controllers**, só que o sentido inverso: em vez de *receber* a requisição, a interface *descreve* a que será enviada.

| Anotação | Equivale a |
|---|---|
| `@GetExchange`, `@PostExchange`, `@PutExchange`, `@PatchExchange`, `@DeleteExchange` | `.get()`, `.post()`, `.put()`, `.patch()`, `.delete()` |
| `@PathVariable` | `{variavel}` na URL |
| `@RequestParam` | `?chave=valor` (codificado) |
| `@RequestBody` | Corpo da requisição (objeto → JSON) |
| `@RequestHeader` | Cabeçalho da requisição |

O **tipo de retorno** define o que acontece: um objeto/`List<T>` converte o corpo; `void` descarta o corpo; `ResponseEntity<T>` entrega também status e cabeçalhos.

### Registrando a interface no Spring Boot 4

O Spring Framework 7 e o Boot 4 criaram um registro nativo. Você **não escreve factory nenhuma**:

```java
@Configuration
@ImportHttpServices(group = "github", types = GithubApi.class)     // 1 grupo = 1 serviço remoto
class HttpClientsConfig {
}
```

Se houver muitas interfaces, escaneie o pacote inteiro:

```java
@ImportHttpServices(group = "github", basePackages = "com.exemplo.clients.github")
```

E configure o **grupo** em propriedades (o nome do grupo liga a anotação às propriedades):

```yaml
spring:
  http:
    clients:                          # padrões globais para todos os clients
      connect-timeout: 2s
      read-timeout: 5s
    serviceclient:
      github:                         # nome do grupo (igual ao do @ImportHttpServices)
        base-url: https://api.github.com
        read-timeout: 10s             # sobrescreve o padrão global só para este grupo
        default-header:
          Accept: application/vnd.github+json
```

Para o que não cabe em propriedade (interceptor de token, por exemplo), existe o *configurer* por grupo:

```java
@Bean
RestClientHttpServiceGroupConfigurer githubGroupConfigurer(GithubProperties props) {
    return groups -> groups.filterByName("github")                 // só o grupo "github"
            .forEachClient((group, clientBuilder) ->
                    clientBuilder.requestInterceptor(new BearerTokenInterceptor(props.token())));
}
```

> [!NOTE]
> Os nomes exatos das classes e propriedades desse registro ainda são novos e evoluem entre as versões 7.0.x/4.x. Se algo não compilar, confira a documentação da sua versão.

### Registrando no Spring Boot 3 (forma manual)

No Boot 3 (Spring Framework 6), o registro é feito com a factory, um *bean* por interface:

```java
@Configuration
class GithubApiConfig {

    @Bean
    GithubApi githubApi(RestClient.Builder builder) {
        RestClient restClient = builder
                .baseUrl("https://api.github.com")
                .build();

        HttpServiceProxyFactory factory = HttpServiceProxyFactory
                .builderFor(RestClientAdapter.create(restClient))  // liga a interface ao RestClient
                .build();

        return factory.createClient(GithubApi.class);              // gera o proxy
    }
}
```

### Usando

O resto do sistema só injeta a interface, **sem saber que existe HTTP**:

```java
@Service
public class RepositorioService {

    private final GithubApi github;                                // é uma interface: fácil de mockar

    public RepositorioService(GithubApi github) {
        this.github = github;
    }

    public Repositorio detalhes(String owner, String repo) {
        return github.buscarRepositorio(owner, repo);
    }
}
```

### RestClient direto ou HTTP Interface?

| | `RestClient` direto | HTTP Interface |
|---|---|---|
| Código por endpoint | Mais (cadeia fluente) | Menos (1 assinatura de método) |
| Controle fino (`exchange`, tratamento custom) | Total | Limitado (use `ResponseEntity` ou volte ao `RestClient`) |
| Teste do serviço | Precisa de `MockRestServiceServer` | **Basta mockar a interface** com Mockito |
| Melhor para | 1 ou 2 chamadas simples | APIs com vários endpoints, reutilizadas |

---

## WebClient: quando usar

O `WebClient` é o cliente **reativo** (não bloqueante) e devolve `Mono`/`Flux` (do Project Reactor).

**Dependência:** `spring-boot-starter-webflux` (Boot 3) ou `spring-boot-starter-webclient` (Boot 4).

```java
@Service
public class CepReativoService {

    private final WebClient webClient;

    public CepReativoService(WebClient.Builder builder) {
        this.webClient = builder.baseUrl("https://viacep.com.br/ws").build();
    }

    public Mono<EnderecoDto> buscar(String cep) {
        return webClient.get()
                .uri("/{cep}/json/", cep)
                .retrieve()
                .bodyToMono(ViaCepResponse.class)        // Mono = "0 ou 1 resultado, que chega no futuro"
                .map(EnderecoDto::de);
    }
}
```

| Use `WebClient` quando... | Fique no `RestClient` quando... |
|---|---|
| A aplicação inteira é WebFlux | A aplicação é Spring MVC (Controllers tradicionais) |
| Precisa de **streaming** ou SSE | Faz chamadas simples de pedido e resposta |
| Compõe muitas chamadas em paralelo de forma reativa | Pode usar virtual threads para paralelizar |

> [!WARNING]
> **Não** adicione WebFlux a um projeto Spring MVC só para usar o `WebClient` e depois chamar `.block()` em tudo. Você ganha complexidade sem nenhum benefício. Em projeto MVC, use o `RestClient`.

---

## Resiliência: timeout, retry e cache

Chamar outra API **vai** falhar de vez em quando. O básico para não derrubar o seu sistema:

### 1. Timeouts (obrigatório)

Sem timeout, uma API lenta prende as suas threads até o sistema inteiro travar. Configure **sempre** o de conexão e o de leitura (veja [Configurando](#configurando-o-restclient)).

### 2. Retry nativo do Spring Framework 7

O Spring 7 trouxe suporte a retry no núcleo do framework (sem biblioteca externa). Primeiro habilite:

```java
@Configuration
@EnableResilientMethods                         // liga @Retryable e @ConcurrencyLimit
class ResilienceConfig {
}
```

Depois anote o método:

```java
@Component
public class ViaCepGateway {

    private final ViaCepApi api;

    public ViaCepGateway(ViaCepApi api) {
        this.api = api;
    }

    @Retryable(
            includes = { ResourceAccessException.class, HttpServerErrorException.class },  // SÓ falhas temporárias
            maxRetries = 3,                    // tentativas extras além da primeira
            delay = 500,                       // espera inicial: 500 ms
            multiplier = 2,                    // dobra a espera a cada falha (backoff exponencial)
            jitter = 100                       // variação aleatória para vários clients não baterem juntos
    )
    public ViaCepResponse buscar(String cep) {
        return api.buscarPorCep(cep);
    }
}
```

Note que o retry só cobre `ResourceAccessException` (rede/timeout) e `5xx`. **Nunca** repita `4xx`: a requisição está errada e vai errar de novo.

> [!WARNING]
> **Não aplique retry a `POST` sem saber se a API é idempotente.** Se a primeira chamada chegou ao servidor e só a resposta se perdeu, você pode criar o recurso duas vezes (cobrar o cliente duas vezes, por exemplo). Retry é seguro em `GET`, `PUT` e `DELETE`.

> [!NOTE]
> `@Retryable` é um proxy: só funciona quando o método é chamado **de outra classe** (por isso o `ViaCepGateway` separado). Chamar de dentro da mesma classe ignora a anotação. Os atributos exatos podem variar entre as versões 7.0.x, então confira o Javadoc.

### 3. Circuit breaker

Se a API externa está caindo, o ideal é **parar de chamá-la por um tempo** e devolver um *fallback*, em vez de empilhar threads esperando. O Spring 7 **não** tem circuit breaker nativo: para isso use o **Resilience4j** (`@CircuitBreaker`, `@RateLimiter`, `@Bulkhead`). Verifique a compatibilidade da versão dele com a do seu Spring Boot.

### 4. Cache

Dados que mudam pouco (CEP, cotações antigas, tabelas de referência) não precisam ser buscados toda hora. Isso reduz a latência e protege você do *rate limit* do fornecedor:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
<dependency>
    <groupId>com.github.ben-manes.caffeine</groupId>
    <artifactId>caffeine</artifactId>
</dependency>
```

```java
@Configuration
@EnableCaching                                   // liga o suporte a @Cacheable
class CacheConfig {
}
```

```java
@Cacheable(value = "ceps", key = "#cep")         // 2ª consulta do mesmo CEP nem chega na API
public EnderecoDto buscar(String cep) { ... }
```

```yaml
spring:
  cache:
    cache-names: ceps
    caffeine:
      spec: maximumSize=500,expireAfterWrite=24h   # no máx. 500 entradas, expiram em 24 horas
```

### 5. Chamadas em paralelo

Com **virtual threads** você dispara várias chamadas independentes e espera todas, sem programação reativa:

```yaml
spring:
  threads:
    virtual:
      enabled: true                  # Java 21+
```

```java
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<EnderecoDto> a = executor.submit(() -> cepService.buscar("01001000"));
    Future<EnderecoDto> b = executor.submit(() -> cepService.buscar("20040020"));

    EnderecoDto resultadoA = a.get();            // o tempo total é o da chamada mais lenta, não a soma
    EnderecoDto resultadoB = b.get();
}
```

> [!WARNING]
> **Não chame APIs externas dentro de uma transação de banco** (`@Transactional`). Você segura uma conexão do *pool* do banco enquanto espera a rede. Faça a chamada antes ou depois da transação.

---

## Exemplo completo: API de consulta de CEP

Um mini-projeto real: o **seu** sistema expõe `GET /enderecos/{cep}` e, por baixo, consulta o ViaCEP. Mostra todas as camadas trabalhando juntas.

```
src/main/java/com/exemplo/cep/
├── CepApplication.java
├── client/
│   ├── ViaCepApi.java                  # interface @HttpExchange (a API externa)
│   └── ViaCepResponse.java             # formato da API externa
├── config/
│   └── HttpClientsConfig.java          # @ImportHttpServices
├── controller/
│   └── EnderecoController.java         # a SUA API
├── dto/
│   └── EnderecoDto.java                # o formato do SEU sistema
├── exception/
│   ├── CepInvalidoException.java
│   ├── CepNaoEncontradoException.java
│   ├── ServicoExternoIndisponivelException.java
│   └── ApiExceptionHandler.java        # @RestControllerAdvice
└── service/
    └── EnderecoService.java
src/main/resources/application.yml
```

### `application.yml`

```yaml
spring:
  threads:
    virtual:
      enabled: true
  http:
    clients:
      connect-timeout: 2s
      read-timeout: 5s
    serviceclient:
      viacep:
        base-url: https://viacep.com.br
```

### `client/ViaCepResponse.java`

```java
@JsonIgnoreProperties(ignoreUnknown = true)      // ignora campos extras (ibge, gia, ddd, siafi...)
public record ViaCepResponse(
        String cep,
        String logradouro,
        String bairro,
        String localidade,
        String uf,
        Boolean erro                             // só vem (true) quando o CEP não existe
) {}
```

### `client/ViaCepApi.java`

```java
@HttpExchange("/ws")
public interface ViaCepApi {

    @GetExchange("/{cep}/json/")                 // GET https://viacep.com.br/ws/{cep}/json/
    ViaCepResponse buscarPorCep(@PathVariable String cep);
}
```

### `config/HttpClientsConfig.java` (Boot 4)

```java
@Configuration
@ImportHttpServices(group = "viacep", types = ViaCepApi.class)   // o grupo liga ao spring.http.serviceclient.viacep
public class HttpClientsConfig {
}
```

> [!TIP]
> No Spring Boot 3, no lugar desta classe, use o *bean* com `HttpServiceProxyFactory` mostrado na seção [HTTP Interface](#registrando-no-spring-boot-3-forma-manual) e coloque a `base-url` em uma propriedade sua.

### `dto/EnderecoDto.java`

```java
public record EnderecoDto(String cep, String rua, String bairro, String cidade, String estado) {

    public static EnderecoDto de(ViaCepResponse r) {              // converte o formato externo no nosso
        return new EnderecoDto(r.cep(), r.logradouro(), r.bairro(), r.localidade(), r.uf());
    }
}
```

### `exception/` (exceções do **seu** domínio)

```java
public class CepInvalidoException extends RuntimeException {
    public CepInvalidoException(String cep) {
        super("CEP inválido: " + cep + ". Informe 8 dígitos.");
    }
}

public class CepNaoEncontradoException extends RuntimeException {
    public CepNaoEncontradoException(String cep) {
        super("Nenhum endereço encontrado para o CEP " + cep);
    }
}

public class ServicoExternoIndisponivelException extends RuntimeException {
    public ServicoExternoIndisponivelException(String servico, Throwable causa) {
        super("O serviço " + servico + " está indisponível no momento", causa);
    }
}
```

### `service/EnderecoService.java`

```java
@Service
public class EnderecoService {

    private final ViaCepApi viaCep;

    public EnderecoService(ViaCepApi viaCep) {
        this.viaCep = viaCep;
    }

    public EnderecoDto buscar(String cep) {
        String cepLimpo = cep.replaceAll("\\D", "");               // "01001-000" vira "01001000"

        if (cepLimpo.length() != 8) {                              // valida ANTES de gastar uma chamada externa
            throw new CepInvalidoException(cep);
        }

        try {
            ViaCepResponse resposta = viaCep.buscarPorCep(cepLimpo);

            if (resposta == null || Boolean.TRUE.equals(resposta.erro())) {   // ViaCEP: 200 com {"erro": true}
                throw new CepNaoEncontradoException(cepLimpo);
            }
            return EnderecoDto.de(resposta);                       // devolve o NOSSO formato

        } catch (HttpClientErrorException e) {                     // ViaCEP responde 400 para formato inválido
            throw new CepInvalidoException(cep);

        } catch (HttpServerErrorException | ResourceAccessException e) {   // 5xx, rede ou timeout
            throw new ServicoExternoIndisponivelException("ViaCEP", e);
        }
    }
}
```

> [!NOTE]
> Repare na fronteira: o `EnderecoService` **traduz** as exceções do HTTP (`HttpClientErrorException`, `ResourceAccessException`) em exceções do **domínio** (`CepInvalidoException`...). O Controller e o front não precisam saber que existe uma API externa.

### `controller/EnderecoController.java`

```java
@RestController
@RequestMapping("/enderecos")
public class EnderecoController {

    private final EnderecoService service;

    public EnderecoController(EnderecoService service) {
        this.service = service;
    }

    @GetMapping("/{cep}")
    public EnderecoDto buscar(@PathVariable String cep) {
        return service.buscar(cep);
    }
}
```

### `exception/ApiExceptionHandler.java`

Traduz as exceções do domínio em respostas HTTP padronizadas (`ProblemDetail`, formato RFC 9457):

```java
@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(CepInvalidoException.class)
    ProblemDetail cepInvalido(CepInvalidoException e) {
        ProblemDetail problema = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_REQUEST, e.getMessage());
        problema.setTitle("CEP inválido");
        return problema;
    }

    @ExceptionHandler(CepNaoEncontradoException.class)
    ProblemDetail naoEncontrado(CepNaoEncontradoException e) {
        ProblemDetail problema = ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
        problema.setTitle("Endereço não encontrado");
        return problema;
    }

    @ExceptionHandler(ServicoExternoIndisponivelException.class)
    ProblemDetail indisponivel(ServicoExternoIndisponivelException e) {
        // 502: o SEU servidor está bem, mas a API de que ele depende falhou
        ProblemDetail problema = ProblemDetail.forStatusAndDetail(HttpStatus.BAD_GATEWAY, e.getMessage());
        problema.setTitle("Serviço externo indisponível");
        return problema;
    }
}
```

### O que acontece em cada caso

| Chamada ao seu sistema | O que acontece por baixo | Resposta |
|---|---|---|
| `GET /enderecos/01001000` | ViaCEP devolve `200` com o endereço | `200` + `EnderecoDto` |
| `GET /enderecos/01001-000` | O service limpa o hífen e consulta normalmente | `200` + `EnderecoDto` |
| `GET /enderecos/123` | Falha na validação, **nem chama** a API externa | `400` ProblemDetail |
| `GET /enderecos/99999999` | ViaCEP devolve `200` com `{"erro": true}` | `404` ProblemDetail |
| ViaCEP fora do ar ou lento | `ResourceAccessException` / `5xx` | `502` ProblemDetail |

```mermaid
sequenceDiagram
    participant F as Front-end
    participant C as EnderecoController
    participant S as EnderecoService
    participant P as ViaCepApi (proxy)
    participant V as ViaCEP

    F->>C: GET /enderecos/01001-000
    C->>S: buscar("01001-000")
    S->>S: limpa e valida o CEP
    S->>P: buscarPorCep("01001000")
    P->>V: GET /ws/01001000/json/
    V-->>P: 200 + JSON
    P-->>S: ViaCepResponse (Jackson converteu)
    S->>S: erro? não. Converte para EnderecoDto
    S-->>C: EnderecoDto
    C-->>F: 200 + JSON do seu sistema
```

---

## Testando sem chamar a API real

Teste que depende de internet e de API de terceiro é lento, instável e pode estourar *rate limit*. Há duas camadas de teste:

### 1. Testar o service: mockar a interface (Mockito)

É a grande vantagem da HTTP Interface: como `ViaCepApi` é uma interface, basta mockar.

```java
@ExtendWith(MockitoExtension.class)
class EnderecoServiceTest {

    @Mock
    ViaCepApi viaCep;

    @InjectMocks
    EnderecoService service;

    @Test
    void deveDevolverEnderecoNoFormatoDoSistema() {
        when(viaCep.buscarPorCep("01001000")).thenReturn(
                new ViaCepResponse("01001-000", "Praça da Sé", "Sé", "São Paulo", "SP", null));

        EnderecoDto resultado = service.buscar("01001-000");

        assertEquals("Praça da Sé", resultado.rua());
        assertEquals("São Paulo", resultado.cidade());
    }

    @Test
    void deveLancarExcecaoQuandoCepNaoExiste() {
        when(viaCep.buscarPorCep("99999999")).thenReturn(
                new ViaCepResponse(null, null, null, null, null, true));    // o {"erro": true} do ViaCEP

        assertThrows(CepNaoEncontradoException.class, () -> service.buscar("99999999"));
    }

    @Test
    void deveTraduzirFalhaDeRedeEmExcecaoDeDominio() {
        when(viaCep.buscarPorCep("01001000"))
                .thenThrow(new ResourceAccessException("timeout"));

        assertThrows(ServicoExternoIndisponivelException.class, () -> service.buscar("01001000"));
    }
}
```

### 2. Testar o client: `MockRestServiceServer`

Verifica se a interface monta a URL certa e **converte o JSON de verdade**, sem rede:

```java
class ViaCepApiTest {

    private MockRestServiceServer server;
    private ViaCepApi api;

    @BeforeEach
    void setUp() {
        RestClient.Builder builder = RestClient.builder().baseUrl("https://viacep.com.br");

        server = MockRestServiceServer.bindTo(builder).build();     // intercepta as chamadas do builder

        api = HttpServiceProxyFactory
                .builderFor(RestClientAdapter.create(builder.build()))
                .build()
                .createClient(ViaCepApi.class);
    }

    @Test
    void deveMontarAUrlEConverterOJson() {
        server.expect(requestTo("https://viacep.com.br/ws/01001000/json/"))   // confere a URL
              .andExpect(method(HttpMethod.GET))
              .andRespond(withSuccess("""
                      {"cep":"01001-000","logradouro":"Praça da Sé","bairro":"Sé",
                       "localidade":"São Paulo","uf":"SP","ibge":"3550308"}
                      """, MediaType.APPLICATION_JSON));                       // resposta simulada

        ViaCepResponse resposta = api.buscarPorCep("01001000");

        assertEquals("São Paulo", resposta.localidade());
        server.verify();                                                       // garante que a chamada aconteceu
    }

    @Test
    void deveLancarExcecaoEm5xx() {
        server.expect(requestTo("https://viacep.com.br/ws/01001000/json/"))
              .andRespond(withServerError());                                  // simula 500

        assertThrows(HttpServerErrorException.class, () -> api.buscarPorCep("01001000"));
    }
}
```

Imports estáticos usados:

```java
import static org.springframework.test.web.client.match.MockRestRequestMatchers.method;
import static org.springframework.test.web.client.match.MockRestRequestMatchers.requestTo;
import static org.springframework.test.web.client.response.MockRestResponseCreators.withServerError;
import static org.springframework.test.web.client.response.MockRestResponseCreators.withSuccess;
```

### 3. Quando usar o WireMock

O `MockRestServiceServer` **substitui o cliente HTTP**, então não testa timeout nem a camada de rede de verdade. O **WireMock** sobe um servidor HTTP real e simula a API externa, inclusive com **lentidão e falhas** (`withFixedDelay`, `Fault.CONNECTION_RESET_BY_PEER`). Use para validar timeouts e retry.

---

## Boas práticas

- [x] **Injetar o `RestClient.Builder`** do Spring (não `RestClient.create()`)
- [x] Definir **timeouts** de conexão e de leitura em todo client
- [x] **Externalizar** URL, token e timeouts (`application.yml` + variáveis de ambiente)
- [x] Um **`record` por API externa** e conversão para o seu modelo na borda
- [x] **Traduzir** exceções HTTP em exceções do seu domínio e mapear com `@RestControllerAdvice` e `ProblemDetail`
- [x] Usar **HTTP Interface** quando a API tem vários endpoints, e mockar a interface nos testes
- [x] **Retry** só em falhas temporárias (`ResourceAccessException`, `5xx`) e em chamadas idempotentes
- [x] **Circuit breaker** (Resilience4j) quando a dependência externa é crítica
- [x] **`@Cacheable`** em dados que mudam pouco
- [x] **Não chamar API externa dentro de `@Transactional`**
- [x] Habilitar **virtual threads** em vez de migrar tudo para reativo
- [x] Habilitar o **Actuator** e acompanhar a métrica `http.client.requests`
- [x] **Nunca** logar tokens, senhas ou dados pessoais
- [x] Ler a **documentação da API consumida**: limites de uso, formato de erro e autenticação
- [x] Testar com `MockRestServiceServer` ou WireMock, **nunca** contra a API real no CI

---

## Erros comuns

| Erro | Causa provável | Como resolver |
|---|---|---|
| `No qualifying bean of type 'RestClient.Builder'` | Boot 4 sem o `spring-boot-starter-restclient` | Adicionar o starter |
| `No qualifying bean of type 'ViaCepApi'` (Boot 4) | Interface não listada no `@ImportHttpServices` ou starter ausente | Registrar em `types`/`basePackages` e conferir o starter |
| `URI is not absolute` / `Target host is not specified` | `base-url` não configurada e `uri()` com caminho relativo | Definir `baseUrl(...)` ou a propriedade do grupo |
| `HttpClientErrorException$BadRequest` | O ViaCEP recebeu um CEP com formato inválido | Validar antes de chamar |
| `ResourceAccessException: I/O error ... timed out` | A API demorou mais que o `read-timeout` | Ajustar o timeout e/ou aplicar retry |
| `UnrecognizedPropertyException` | A API devolveu um campo que o record não declara | `@JsonIgnoreProperties(ignoreUnknown = true)` |
| O `@Retryable` não tenta de novo | Método chamado de dentro da mesma classe, ou `@EnableResilientMethods` ausente | Chamar de outro *bean* e habilitar a configuração |
| Aplicação MVC travando sob carga | Chamadas bloqueantes sem timeout em um *pool* pequeno de threads | Timeouts + virtual threads |
| Token vazou no GitHub | Credencial escrita no código | Revogar **imediatamente** e usar variável de ambiente |

---

## Referências

- [Spring Framework: REST Clients](https://docs.spring.io/spring-framework/reference/integration/rest-clients.html)
- [Spring Boot: Calling REST Services](https://docs.spring.io/spring-boot/reference/io/rest-client.html)
- [Spring Framework: Resilience (`@Retryable`, `@ConcurrencyLimit`)](https://docs.spring.io/spring-framework/reference/core/resilience.html)
- [Spring Boot: Actuator e métricas](https://docs.spring.io/spring-boot/reference/actuator/metrics.html)
- [WireMock](https://wiremock.org/docs/)
- [ViaCEP: API pública de CEPs](https://viacep.com.br/)
- [JSONPlaceholder: API fake para praticar](https://jsonplaceholder.typicode.com/)
- [GitHub REST API](https://docs.github.com/pt/rest)
