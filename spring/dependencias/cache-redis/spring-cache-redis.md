# Cache com Spring Boot e Redis

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7%2B-DC382D?logo=redis&logoColor=white)
![Status](https://img.shields.io/badge/status-estudo-blue)

## Sumário

- [O que é cache](#o-que-é-cache)
- [Como o cache funciona](#como-o-cache-funciona)
- [A abstração de cache do Spring](#a-abstração-de-cache-do-spring)
- [Por que Redis](#por-que-redis)
- [Instalação e configuração](#instalação-e-configuração)
- [Anotações de cache](#anotações-de-cache)
- [Chaves do cache](#chaves-do-cache)
- [Serialização dos valores](#serialização-dos-valores)
- [TTL e configuração por cache](#ttl-e-configuração-por-cache)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Invalidação do cache](#invalidação-do-cache)
- [Problemas clássicos de cache](#problemas-clássicos-de-cache)
- [Quando o Redis cai](#quando-o-redis-cai)
- [Usando o RedisTemplate diretamente](#usando-o-redistemplate-diretamente)
- [Monitoramento](#monitoramento)
- [Testes](#testes)
- [Produção](#produção)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é cache

**Cache** é uma cópia temporária de um dado que é caro de obter (consulta ao banco, chamada a uma API externa, cálculo pesado), guardada em um lugar rápido. Na próxima vez que o mesmo dado for pedido, a aplicação lê a cópia em vez de refazer o trabalho.

| Sem cache | Com cache |
|---|---|
| Toda requisição consulta o banco | A primeira consulta vai ao banco; as seguintes leem a cópia |
| Latência de milissegundos a segundos | Latência de microssegundos a poucos milissegundos |
| O banco recebe toda a carga de leitura | O banco só recebe o que o cache não tem |

> [!IMPORTANT]
> Cache troca **consistência** por **velocidade**. Enquanto a cópia existir, a aplicação pode devolver um dado desatualizado. Por isso todo cache precisa de uma estratégia de **expiração** (TTL) e de **invalidação**.

### Quando vale a pena

| Bom candidato | Mau candidato |
|---|---|
| Dados lidos com muita frequência | Dados que mudam a cada requisição |
| Dados que mudam pouco (catálogo, configurações, tabelas de domínio) | Dados que exigem consistência imediata (saldo, estoque no checkout) |
| Consultas lentas ou resultados de APIs externas | Consultas já rápidas e baratas |
| Dados iguais para muitos usuários | Dados únicos por requisição, que quase nunca se repetem |

## Como o cache funciona

O padrão usado pelo Spring é o **cache-aside** (também chamado de *lazy loading*): a aplicação consulta o cache primeiro e só vai à fonte original se não encontrar.

```mermaid
flowchart TD
    A["Requisição: buscar produto 42"] --> B{"Existe no cache?"}
    B -->|"Sim (cache hit)"| C["Devolve o valor do Redis"]
    B -->|"Não (cache miss)"| D["Consulta o banco de dados"]
    D --> E["Grava o resultado no Redis<br/>com TTL"]
    E --> F["Devolve o valor"]
```

| Termo | Significado |
|---|---|
| **Cache hit** | O dado estava no cache |
| **Cache miss** | O dado não estava; foi preciso buscar na origem |
| **Hit ratio** | Percentual de hits sobre o total de consultas (quanto maior, melhor) |
| **TTL** (*time to live*) | Tempo de vida de uma entrada; depois dele o Redis a apaga |
| **Invalidação** (*eviction*) | Remoção de uma entrada antes do TTL, porque o dado mudou |

## A abstração de cache do Spring

O Spring não é um cache: ele oferece uma **abstração** que permite trocar o armazenamento (memória, Redis, Caffeine, Hazelcast) sem mudar o código de negócio.

```mermaid
flowchart LR
    A["Controller"] --> B["Proxy do Spring<br/>(AOP)"]
    B --> C{"CacheManager<br/>Cache"}
    C -->|"hit"| B
    C -->|"miss"| D["ProdutoService<br/>(método real)"]
    D --> E[("Banco")]
    C -.->|"implementação"| F[("Redis")]
```

| Peça | Papel |
|---|---|
| `@EnableCaching` | Liga o processamento das anotações de cache |
| `@Cacheable`, `@CachePut`, `@CacheEvict` | Dizem **o que** cachear e quando invalidar |
| `CacheManager` | Fábrica e registro dos caches (aqui, o `RedisCacheManager`) |
| `Cache` | Um cache nomeado (por exemplo, `produtos`) |
| Proxy (AOP) | Intercepta a chamada do método, consulta o cache e decide se executa o método |

> [!NOTE]
> Como a mágica acontece em um **proxy**, o cache só funciona quando o método é chamado **de fora** da classe, por outro bean. Isso explica a armadilha da [autoinvocação](#armadilhas-comuns).

## Por que Redis

O Spring Boot usa por padrão um cache simples em memória (`ConcurrentHashMap`). Serve para estudar, mas tem limites. O **Redis** é um armazenamento chave-valor em memória, que roda como um serviço separado.

| Critério | Em memória (Caffeine, `ConcurrentHashMap`) | Redis |
|---|---|---|
| Onde fica | Dentro da JVM da aplicação | Servidor externo |
| Várias instâncias da aplicação | Cada instância tem seu cache (dados divergem) | **Cache compartilhado** entre todas |
| Sobrevive ao reinício da aplicação | Não | Sim |
| Velocidade | Mais rápido (sem rede) | Muito rápido, mas com ida pela rede |
| Tamanho | Limitado pela memória da JVM | Limitado pela memória do servidor Redis |
| Custo operacional | Nenhum | Precisa subir, monitorar e proteger um serviço |

> [!TIP]
> Em sistemas grandes é comum combinar os dois: um cache local pequeno (Caffeine) na frente e o Redis atrás. Para começar, só o Redis resolve a maioria dos casos.

O Redis também funciona como fila, *pub/sub*, contador, sessão e *rate limit*. Este guia trata só dele como **cache de aplicação**.

---

## Instalação e configuração

### Dependências

**Maven**

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-redis</artifactId>
</dependency>
```

**Gradle**

```groovy
implementation 'org.springframework.boot:spring-boot-starter-cache'
implementation 'org.springframework.boot:spring-boot-starter-data-redis'
```

| Starter | O que traz |
|---|---|
| `spring-boot-starter-cache` | A abstração de cache e as anotações |
| `spring-boot-starter-data-redis` | Spring Data Redis e o cliente **Lettuce** (o padrão) |

As versões são gerenciadas pelo Spring Boot. Quando o Redis está configurado e o Spring Data Redis está no classpath, o Boot configura sozinho um `RedisCacheManager`.

### Subindo o Redis com Docker

Arquivo `docker-compose.yml`:

```yaml
services:
  redis:
    image: redis:8-alpine
    container_name: redis-cache
    ports:
      - "6379:6379"
    command:
      - redis-server
      - --requirepass
      - ${REDIS_PASSWORD:-dev123}
      - --maxmemory
      - 256mb
      - --maxmemory-policy
      - allkeys-lru
    healthcheck:
      test: ["CMD", "redis-cli", "-a", "${REDIS_PASSWORD:-dev123}", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
```

```bash
docker compose up -d
docker exec -it redis-cache redis-cli -a dev123 ping    # PONG
```

| Opção | Para que serve |
|---|---|
| `--requirepass` | Exige senha. Nunca deixe o Redis sem senha fora do seu computador |
| `--maxmemory` | Limite de memória; sem ele o Redis cresce até esgotar a máquina |
| `--maxmemory-policy allkeys-lru` | Ao encher, apaga as chaves menos usadas recentemente (ideal para cache) |

### Configuração no `application.yml`

```yaml
spring:
  data:
    redis:
      host: ${REDIS_HOST:localhost}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD:dev123}
      database: 0
      timeout: 2s              # tempo máximo de espera por um comando
      connect-timeout: 2s      # tempo máximo para conectar

  cache:
    type: redis
    cache-names: produtos, categorias      # opcional: cria os caches na inicialização
    redis:
      time-to-live: 10m        # TTL padrão de todas as entradas
      cache-null-values: false # não guarda resultados nulos
      key-prefix: "meuapp::"   # prefixo para separar aplicações no mesmo Redis
      use-key-prefix: true
      enable-statistics: true  # habilita contagem de hits e misses
```

| Propriedade | Efeito |
|---|---|
| `spring.data.redis.*` | Conexão com o servidor Redis |
| `timeout` e `connect-timeout` | Evitam que a aplicação fique travada quando o Redis demora ou cai |
| `spring.cache.type` | Força o provedor de cache (`redis`, `none`, `simple`...) |
| `spring.cache.cache-names` | Caches criados na subida; sem isso, são criados sob demanda |
| `spring.cache.redis.time-to-live` | TTL padrão. **Sem ele, as entradas nunca expiram** |
| `spring.cache.redis.cache-null-values` | Se `false`, retornar `null` de um método com `@Cacheable` gera erro (veja [armadilhas](#armadilhas-comuns)) |
| `spring.cache.redis.key-prefix` | Prefixo antes do nome do cache |
| `spring.cache.redis.enable-statistics` | Necessário para as métricas de hit e miss |

> [!NOTE]
> Por padrão o Lettuce compartilha uma única conexão entre as threads da aplicação, o que é suficiente para cache na grande maioria dos casos. Um *pool* de conexões só é necessário em usos específicos, como transações e comandos bloqueantes.

### Ativando o cache

```java
@SpringBootApplication
@EnableCaching
public class MeuAppApplication {
    public static void main(String[] args) {
        SpringApplication.run(MeuAppApplication.class, args);
    }
}
```

> [!WARNING]
> Sem `@EnableCaching`, as anotações `@Cacheable`, `@CachePut` e `@CacheEvict` são **ignoradas em silêncio**. O código funciona, só que sem cache.

---

## Anotações de cache

| Anotação | Quando executa o método | O que faz com o cache |
|---|---|---|
| `@Cacheable` | Só se **não** houver valor no cache | Lê; se não achar, executa o método e grava o resultado |
| `@CachePut` | **Sempre** | Executa o método e atualiza o cache com o resultado |
| `@CacheEvict` | Sempre | Remove uma entrada (ou todas) do cache |
| `@Caching` | Conforme as anotações internas | Agrupa várias anotações de cache no mesmo método |
| `@CacheConfig` | Não se aplica | Define configurações comuns (nome do cache) para a classe |

### `@Cacheable`: ler com cache

```java
@Cacheable(cacheNames = "produtos", key = "#id")
public ProdutoResponse buscarPorId(Long id) {
    return repository.findById(id)
            .map(ProdutoResponse::from)
            .orElseThrow(() -> new ProdutoNaoEncontradoException(id));
}
```

Fluxo: o Spring calcula a chave (`produtos::42`), consulta o Redis e, se encontrar, **devolve sem executar o método**. Se não encontrar, executa o método e grava o retorno.

| Atributo | Para que serve | Exemplo |
|---|---|---|
| `cacheNames` / `value` | Nome do cache | `"produtos"` |
| `key` | Expressão SpEL que define a chave | `"#id"` |
| `condition` | Só usa o cache **se** for verdadeira (avaliada **antes** do método) | `"#id > 0"` |
| `unless` | **Não grava** se for verdadeira (avaliada **depois**, com acesso a `#result`) | `"#result == null"` |
| `sync` | Só uma thread calcula o valor de uma chave ausente (evita *stampede*) | `true` |

```java
@Cacheable(
    cacheNames = "produtos",
    key = "#id",
    condition = "#id > 0",                       // ignora o cache para ids inválidos
    unless = "#result.estoque() == 0"            // não guarda produtos sem estoque
)
public ProdutoResponse buscarPorId(Long id) { ... }
```

> [!TIP]
> Use `condition` para decidir **se o cache entra em cena** e `unless` para decidir **se o resultado deve ser guardado**. Só o `unless` enxerga o `#result`.

### `@CachePut`: atualizar o cache junto com o banco

```java
@CachePut(cacheNames = "produtos", key = "#id")
@Transactional
public ProdutoResponse atualizar(Long id, ProdutoRequest request) {
    Produto produto = repository.findById(id).orElseThrow();
    produto.atualizar(request);
    return ProdutoResponse.from(repository.save(produto));   // este retorno vai para o cache
}
```

O método sempre roda, e o retorno substitui a entrada antiga. Assim, a próxima leitura já encontra o dado novo.

> [!WARNING]
> Não coloque `@Cacheable` e `@CachePut` no mesmo método: um tenta pular a execução e o outro obriga a executar.

### `@CacheEvict`: remover

```java
@CacheEvict(cacheNames = "produtos", key = "#id")
public void remover(Long id) {
    repository.deleteById(id);
}

@CacheEvict(cacheNames = "produtos", allEntries = true)    // esvazia o cache inteiro
public void removerTodosDoCache() { }
```

| Atributo | Efeito |
|---|---|
| `key` | Remove só a entrada indicada |
| `allEntries = true` | Remove todas as entradas daquele cache |
| `beforeInvocation = true` | Remove **antes** de executar o método (por padrão, remove depois, e só se não houver exceção) |

### `@Caching`: combinar operações

```java
@Caching(
    put = { @CachePut(cacheNames = "produtos", key = "#result.id()") },
    evict = { @CacheEvict(cacheNames = "produtos-lista", allEntries = true) }
)
public ProdutoResponse criar(ProdutoRequest request) { ... }
```

Ao criar um produto, ele entra no cache individual e as listas guardadas são descartadas (elas ficaram desatualizadas).

### `@CacheConfig`: evitar repetição

```java
@Service
@CacheConfig(cacheNames = "produtos")
public class ProdutoService {

    @Cacheable(key = "#id")           // já sabe que o cache é "produtos"
    public ProdutoResponse buscarPorId(Long id) { ... }

    @CacheEvict(key = "#id")
    public void remover(Long id) { ... }
}
```

---

## Chaves do cache

No Redis, cada entrada é uma chave de texto. O Spring monta assim:

```text
<prefixo><nome do cache>::<chave>
meuapp::produtos::42
```

### Como a chave é calculada

| Situação | Chave padrão |
|---|---|
| Método sem parâmetros | Uma chave fixa (`SimpleKey []`) |
| Um parâmetro | O próprio valor do parâmetro |
| Vários parâmetros | Um `SimpleKey` com todos eles |

Por isso é melhor **declarar a chave explicitamente** com SpEL:

| Expressão | Resultado |
|---|---|
| `key = "#id"` | `42` |
| `key = "#request.id()"` | Campo de um objeto/record recebido |
| `key = "'categoria:' + #categoria"` | `categoria:eletronicos` |
| `key = "#categoria + ':' + #pagina"` | `eletronicos:0` |
| `key = "T(java.util.Objects).hash(#a, #b)"` | Hash de vários valores |
| `key = "#result.id()"` | Só em `@CachePut` e `unless`, usando o retorno |

```java
// Lista paginada: a chave precisa conter tudo o que muda o resultado
@Cacheable(
    cacheNames = "produtos-lista",
    key = "#categoria + ':' + #pageable.pageNumber + ':' + #pageable.pageSize + ':' + #pageable.sort"
)
public ListaProdutosResponse listar(String categoria, Pageable pageable) { ... }
```

> [!WARNING]
> Chave incompleta é um bug silencioso: se o resultado depende de `categoria` e `pagina` mas a chave só tem `categoria`, o usuário recebe a página errada.

> [!NOTE]
> O Redis precisa converter a chave em texto. Tipos simples (`Long`, `String`, `UUID`, enums) funcionam. Para objetos próprios, prefira montar a chave como `String` na expressão, ou garanta que o `toString()` seja estável (records já têm um bom `toString()`).

---

## Serialização dos valores

O Redis guarda **bytes**. Alguém precisa converter o objeto Java em bytes ao gravar e de volta ao ler.

| Serializador | Formato | Vantagens | Desvantagens |
|---|---|---|---|
| **JDK** (padrão do `RedisCacheConfiguration`) | Binário do Java | Funciona sem configuração | Ilegível no Redis, a classe precisa implementar `Serializable`, quebra se a classe mudar |
| **JSON** | Texto JSON | Legível, independente da classe, interoperável | Exige configuração; cuidado com tipos |

> [!IMPORTANT]
> Com o serializador JDK, uma classe sem `Serializable` gera `SerializationException` ao gravar. Para estudo funciona, mas **para um projeto real, use JSON**.

### Guarde DTOs, não entidades

```java
public record ProdutoResponse(Long id, String nome, BigDecimal preco, int estoque) {
    public static ProdutoResponse from(Produto p) {
        return new ProdutoResponse(p.getId(), p.getNome(), p.getPreco(), p.getEstoque());
    }
}
```

| Cachear a entidade JPA | Cachear o DTO |
|---|---|
| Arrasta proxies do Hibernate e relações `LAZY` (`LazyInitializationException`) | Objeto simples, sem proxies |
| Qualquer mudança na tabela afeta o formato guardado | O formato é um contrato estável |
| Pode expor campos sensíveis | Só tem o que deve aparecer |

### JSON no Spring Boot 4 (Jackson 3)

O Spring Data Redis 4 usa o **Jackson 3** (pacote `tools.jackson`). O serializador genérico antigo foi substituído:

| Jackson 2 (Spring Boot 3) | Jackson 3 (Spring Boot 4) |
|---|---|
| `GenericJackson2JsonRedisSerializer` | `GenericJacksonJsonRedisSerializer` |
| `Jackson2JsonRedisSerializer<T>` | `JacksonJsonRedisSerializer<T>` |

> [!WARNING]
> O `GenericJackson2JsonRedisSerializer` gravava o nome da classe dentro do JSON (*default typing*). O `GenericJacksonJsonRedisSerializer` **não faz isso por padrão**: sem configuração extra, o objeto volta como `LinkedHashMap` e causa `ClassCastException`. Quem quiser o comportamento antigo precisa habilitar o *default typing* pelo `builder()` do serializador.

Neste guia usamos a alternativa mais segura e simples nas duas versões: um **serializador tipado por cache**, que conhece a classe esperada. O JSON fica limpo, sem o nome da classe dentro, e não depende de *default typing*.

```json
{"id":42,"nome":"Teclado Mecânico","preco":299.90,"estoque":15}
```

<details>
<summary>Por que evitar o <i>default typing</i> em dados vindos do Redis</summary>

O *default typing* grava o nome da classe no JSON e usa esse nome para instanciar o objeto na leitura. Se alguém conseguir escrever no seu Redis (senha fraca, porta exposta), pode forjar um JSON que instancie classes arbitrárias, o que é a base de ataques de **desserialização insegura**. O serializador tipado só aceita a classe que você declarou.

</details>

---

## TTL e configuração por cache

Cada cache pode ter seu TTL e seu serializador. Isso é feito com um `RedisCacheManagerBuilderCustomizer`, que ajusta o `RedisCacheManager` criado pelo Spring Boot.

```java
import java.time.Duration;
import org.springframework.boot.cache.autoconfigure.RedisCacheManagerBuilderCustomizer;   // Spring Boot 4
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.data.redis.cache.RedisCacheConfiguration;
import org.springframework.data.redis.serializer.JacksonJsonRedisSerializer;              // Jackson 3
import org.springframework.data.redis.serializer.RedisSerializationContext.SerializationPair;

@Configuration
public class CacheConfig {

    @Bean
    RedisCacheManagerBuilderCustomizer cachesPersonalizados() {
        RedisCacheConfiguration base = RedisCacheConfiguration.defaultCacheConfig()
                .prefixCacheNameWith("meuapp::")
                .disableCachingNullValues();

        return builder -> builder
                .withCacheConfiguration("produtos",
                        base.entryTtl(Duration.ofMinutes(30))
                            .serializeValuesWith(json(ProdutoResponse.class)))
                .withCacheConfiguration("produtos-lista",
                        base.entryTtl(Duration.ofMinutes(5))
                            .serializeValuesWith(json(ListaProdutosResponse.class)))
                .withCacheConfiguration("categorias",
                        base.entryTtl(Duration.ofHours(6))
                            .serializeValuesWith(json(ListaCategoriasResponse.class)));
    }

    private static <T> SerializationPair<T> json(Class<T> tipo) {
        return SerializationPair.fromSerializer(new JacksonJsonRedisSerializer<>(tipo));
    }
}
```

<details>
<summary>Versão para o Spring Boot 3 (Jackson 2)</summary>

Muda o pacote do customizer e o serializador. No Jackson 2, o `ObjectMapper` do Spring Boot (que já conhece `java.time`) deve ser passado ao serializador:

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.boot.autoconfigure.cache.RedisCacheManagerBuilderCustomizer;   // Spring Boot 3
import org.springframework.data.redis.serializer.Jackson2JsonRedisSerializer;              // Jackson 2

@Configuration
public class CacheConfig {

    @Bean
    RedisCacheManagerBuilderCustomizer cachesPersonalizados(ObjectMapper mapper) {
        RedisCacheConfiguration base = RedisCacheConfiguration.defaultCacheConfig()
                .prefixCacheNameWith("meuapp::")
                .disableCachingNullValues();

        return builder -> builder
                .withCacheConfiguration("produtos",
                        base.entryTtl(Duration.ofMinutes(30))
                            .serializeValuesWith(json(mapper, ProdutoResponse.class)))
                .withCacheConfiguration("produtos-lista",
                        base.entryTtl(Duration.ofMinutes(5))
                            .serializeValuesWith(json(mapper, ListaProdutosResponse.class)));
    }

    private static <T> SerializationPair<T> json(ObjectMapper mapper, Class<T> tipo) {
        return SerializationPair.fromSerializer(new Jackson2JsonRedisSerializer<>(mapper, tipo));
    }
}
```

Alternativa mais simples no Boot 3, para todos os caches de uma vez: `.serializeValuesWith(SerializationPair.fromSerializer(new GenericJackson2JsonRedisSerializer()))`.

</details>

> [!NOTE]
> A assinatura exata dos construtores dos serializadores pode variar entre versões do Spring Data Redis. Se a IDE reclamar, confira o Javadoc da versão que o seu projeto usa (links nas [referências](#referências)).

### Como as peças se combinam

| Onde se configura | O que define | Quando usar |
|---|---|---|
| `application.yml` (`spring.cache.redis.*`) | TTL, prefixo e nulos padrão para **todos** os caches | Configuração simples e uniforme |
| `RedisCacheManagerBuilderCustomizer` | TTL e serializador **por cache** | Caches com necessidades diferentes |
| Bean `RedisCacheManager` próprio | Controle total | Casos avançados (você assume toda a configuração) |

> [!WARNING]
> Se você declarar um bean `RedisCacheConfiguration`, o Spring Boot passa a usá-lo como configuração-base, e as propriedades `spring.cache.redis.*` deixam de ter efeito sobre ela. Para misturar propriedades com ajustes por cache, prefira o customizer, como no exemplo acima.

### TTL variável (com sorteio, ou *jitter*)

Se muitas entradas são criadas ao mesmo tempo com o mesmo TTL, elas expiram juntas e o banco recebe uma avalanche de consultas. Um TTL com uma pequena variação aleatória espalha as expirações:

```java
RedisCacheConfiguration comJitter = RedisCacheConfiguration.defaultCacheConfig()
        .entryTtl((chave, valor) ->
                Duration.ofMinutes(30).plusSeconds(ThreadLocalRandom.current().nextInt(0, 300)));
```

---

## Exemplo completo explicado

Um catálogo de produtos: leitura individual e em lista com cache, atualização que refresca o cache e remoção que invalida.

### Estrutura

```text
src/main/java/com/exemplo/loja/
├── config/
│   └── CacheConfig.java
├── produto/
│   ├── Produto.java                       (entidade JPA)
│   ├── ProdutoRepository.java
│   ├── ProdutoRequest.java                (record)
│   ├── ProdutoResponse.java               (record, é o que vai para o Redis)
│   ├── ListaProdutosResponse.java         (record que embrulha a lista)
│   ├── ProdutoService.java
│   └── ProdutoController.java
```

### DTOs

```java
public record ProdutoRequest(
        @NotBlank String nome,
        @NotNull @Positive BigDecimal preco,
        @PositiveOrZero int estoque,
        @NotBlank String categoria) { }

public record ProdutoResponse(Long id, String nome, BigDecimal preco, int estoque, String categoria) {
    public static ProdutoResponse from(Produto p) {
        return new ProdutoResponse(p.getId(), p.getNome(), p.getPreco(), p.getEstoque(), p.getCategoria());
    }
}

// Embrulha a lista para o serializador tipado saber a classe exata
public record ListaProdutosResponse(List<ProdutoResponse> itens) { }
```

### Service

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class ProdutoService {

    private final ProdutoRepository repository;

    @Cacheable(cacheNames = "produtos", key = "#id", sync = true)
    public ProdutoResponse buscarPorId(Long id) {
        log.info("Consultando o banco: produto {}", id);          // só aparece em cache miss
        return repository.findById(id)
                .map(ProdutoResponse::from)
                .orElseThrow(() -> new ProdutoNaoEncontradoException(id));
    }

    @Cacheable(cacheNames = "produtos-lista", key = "#categoria")
    public ListaProdutosResponse listarPorCategoria(String categoria) {
        log.info("Consultando o banco: categoria {}", categoria);
        return new ListaProdutosResponse(
                repository.findByCategoria(categoria).stream().map(ProdutoResponse::from).toList());
    }

    @Caching(
        put = @CachePut(cacheNames = "produtos", key = "#result.id()"),
        evict = @CacheEvict(cacheNames = "produtos-lista", allEntries = true)
    )
    @Transactional
    public ProdutoResponse criar(ProdutoRequest request) {
        Produto salvo = repository.save(Produto.from(request));
        return ProdutoResponse.from(salvo);
    }

    @Caching(
        put = @CachePut(cacheNames = "produtos", key = "#id"),
        evict = @CacheEvict(cacheNames = "produtos-lista", allEntries = true)
    )
    @Transactional
    public ProdutoResponse atualizar(Long id, ProdutoRequest request) {
        Produto produto = repository.findById(id)
                .orElseThrow(() -> new ProdutoNaoEncontradoException(id));
        produto.atualizar(request);
        return ProdutoResponse.from(produto);
    }

    @Caching(evict = {
        @CacheEvict(cacheNames = "produtos", key = "#id"),
        @CacheEvict(cacheNames = "produtos-lista", allEntries = true)
    })
    @Transactional
    public void remover(Long id) {
        repository.deleteById(id);
    }
}
```

### Explicação linha por linha

| Trecho | O que acontece |
|---|---|
| `@Cacheable(cacheNames = "produtos", key = "#id", sync = true)` | Procura `meuapp::produtos::42`; se achar, devolve sem entrar no método |
| `sync = true` | Se 50 requisições pedirem o mesmo produto ausente ao mesmo tempo, só uma consulta o banco |
| `log.info("Consultando o banco...")` | Serve de prova: se aparecer na segunda chamada, o cache não está funcionando |
| `orElseThrow(...)` | Exceção **não é cacheada**: o Spring só grava retornos normais |
| `listarPorCategoria` retorna um record | A lista fica embrulhada, assim o serializador tipado sabe qual classe ler |
| `criar` com `@CachePut` em `#result.id()` | O produto novo já entra no cache; a chave usa o id **do retorno**, que só existe depois de salvar |
| `evict ... allEntries = true` em `produtos-lista` | Listas existentes ficaram desatualizadas e são descartadas |
| `atualizar` com `@CachePut` | Devolve o DTO novo e substitui o antigo no Redis |
| `remover` com `@CacheEvict` | Apaga a entrada individual e as listas |

### Controller

```java
@RestController
@RequestMapping("/produtos")
@RequiredArgsConstructor
public class ProdutoController {

    private final ProdutoService service;

    @GetMapping("/{id}")
    public ProdutoResponse buscar(@PathVariable Long id) {
        return service.buscarPorId(id);
    }

    @GetMapping
    public ListaProdutosResponse listar(@RequestParam String categoria) {
        return service.listarPorCategoria(categoria);
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public ProdutoResponse criar(@RequestBody @Valid ProdutoRequest request) {
        return service.criar(request);
    }

    @PutMapping("/{id}")
    public ProdutoResponse atualizar(@PathVariable Long id, @RequestBody @Valid ProdutoRequest request) {
        return service.atualizar(id, request);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public void remover(@PathVariable Long id) {
        service.remover(id);
    }
}
```

### Verificando no Redis

```bash
# 1ª chamada: log "Consultando o banco" aparece (miss)
curl http://localhost:8080/produtos/42

# 2ª chamada: nenhum log de banco (hit)
curl http://localhost:8080/produtos/42

# Conferir o que foi gravado
docker exec -it redis-cache redis-cli -a dev123
127.0.0.1:6379> SCAN 0 MATCH meuapp::produtos::* COUNT 100
127.0.0.1:6379> GET "meuapp::produtos::42"
127.0.0.1:6379> TTL "meuapp::produtos::42"      # segundos restantes
```

---

## Invalidação do cache

> "Existem apenas duas coisas difíceis na ciência da computação: invalidação de cache e dar nomes às coisas." (Phil Karlton)

### Estratégias

| Estratégia | Como funciona | Quando usar |
|---|---|---|
| **TTL** | A entrada expira sozinha | Sempre; é a rede de segurança |
| **Evict na escrita** (`@CacheEvict`) | Apaga ao alterar ou remover | Quando a próxima leitura pode recarregar |
| **Put na escrita** (`@CachePut`) | Atualiza o cache junto com o banco | Quando a escrita já devolve o objeto completo |
| **Evict em massa** (`allEntries`) | Apaga o cache inteiro | Listas, que dependem de muitos itens |
| **Evento externo** | Outro serviço avisa que algo mudou | Sistemas distribuídos |

> [!TIP]
> Combine sempre uma invalidação explícita **e** um TTL. A invalidação mantém o dado fresco no dia a dia; o TTL limita o estrago quando alguma alteração esquecer de invalidar (por exemplo, um `UPDATE` direto no banco).

### `allEntries` e o comando `KEYS`

Por padrão, para limpar um cache o Spring Data Redis usa `KEYS` + `DEL`. O `KEYS` percorre **todas** as chaves e bloqueia o servidor em bases grandes. A alternativa é usar `SCAN`, em lotes:

```java
RedisCacheWriter writer = RedisCacheWriter
        .nonLockingRedisCacheWriter(connectionFactory, BatchStrategies.scan(1000));

RedisCacheManager manager = RedisCacheManager.builder(writer)
        .cacheDefaults(RedisCacheConfiguration.defaultCacheConfig())
        .build();
```

> [!NOTE]
> O `SCAN` é totalmente suportado com o Lettuce (o padrão). Com o Jedis, só em modo não clusterizado.

### Invalidação e transações

Por padrão, o `@CacheEvict` roda **antes do commit** da transação. Entre o evict e o commit, outra requisição pode recarregar o dado **antigo** do banco e gravá-lo de volta no cache. Para adiar as operações de cache até depois do commit, use `transactionAware()`:

```java
@Bean
RedisCacheManagerBuilderCustomizer cacheAposCommit() {
    return builder -> builder.transactionAware();
}
```

---

## Problemas clássicos de cache

| Problema | O que é | Defesa |
|---|---|---|
| **Cache penetration** (penetração) | Consultas repetidas por chaves que **não existem** (por exemplo, `id = -1`) sempre passam pelo cache e batem no banco | Guardar o resultado vazio com TTL curto; validar a entrada antes |
| **Cache stampede** (estouro) | Uma chave popular expira e dezenas de requisições recarregam o mesmo dado ao mesmo tempo | `@Cacheable(sync = true)` |
| **Cache avalanche** (avalanche) | Muitas chaves expiram no mesmo instante e o banco recebe tudo de uma vez | TTL com variação aleatória (*jitter*) |
| **Dado obsoleto** (*stale*) | O banco mudou e o cache continua com o valor antigo | Invalidar na escrita; TTL curto |
| **Cache frio** | Depois de reiniciar o Redis, o cache está vazio e o banco sofre | Aquecer os caches mais importantes; subir o tráfego aos poucos |

> [!NOTE]
> O `sync = true` serializa o carregamento **dentro de uma instância** da aplicação. Com várias instâncias, cada uma ainda pode recarregar o dado uma vez. Para garantia entre instâncias seria preciso um lock distribuído, o que raramente compensa para dados de leitura.

### Resultados nulos

Se um método `@Cacheable` retorna `null` e o cache **não aceita nulos** (`cache-null-values: false` ou `disableCachingNullValues()`), o Spring lança `IllegalArgumentException`. Duas saídas:

```java
// 1) Não cachear nulos, mas sem quebrar
@Cacheable(cacheNames = "produtos", key = "#id", unless = "#result == null")
public ProdutoResponse buscarOuNulo(Long id) { ... }

// 2) Aceitar nulos (default do Spring Data Redis) e protegê-los com TTL curto
RedisCacheConfiguration.defaultCacheConfig().entryTtl(Duration.ofMinutes(1));
```

---

## Quando o Redis cai

Por padrão, se o Redis estiver indisponível, a exceção sobe e a **requisição inteira falha**, mesmo que o banco esteja saudável. O cache deve ser uma otimização, não um ponto único de falha. Um `CacheErrorHandler` faz a aplicação **ignorar o erro de cache e ir ao banco**:

```java
@Configuration
@EnableCaching
@Slf4j
public class CacheConfig implements CachingConfigurer {

    @Override
    public CacheErrorHandler errorHandler() {
        return new CacheErrorHandler() {
            @Override
            public void handleCacheGetError(RuntimeException e, Cache cache, Object key) {
                log.warn("Falha ao LER o cache {} (chave {}): {}", cache.getName(), key, e.getMessage());
            }
            @Override
            public void handleCachePutError(RuntimeException e, Cache cache, Object key, Object value) {
                log.warn("Falha ao GRAVAR no cache {} (chave {}): {}", cache.getName(), key, e.getMessage());
            }
            @Override
            public void handleCacheEvictError(RuntimeException e, Cache cache, Object key) {
                log.error("Falha ao INVALIDAR o cache {} (chave {}): {}", cache.getName(), key, e.getMessage());
            }
            @Override
            public void handleCacheClearError(RuntimeException e, Cache cache) {
                log.error("Falha ao LIMPAR o cache {}: {}", cache.getName(), e.getMessage());
            }
        };
    }
}
```

| Operação que falhou | Comportamento com o handler acima |
|---|---|
| Leitura (`get`) | Trata como *miss*: executa o método e segue |
| Gravação (`put`) | Devolve o resultado normalmente, sem cachear |
| Invalidação (`evict`) | Só registra o erro (veja o aviso abaixo) |

> [!WARNING]
> Se o `evict` falhar e você apenas registrar o erro, o Redis fica com dado **desatualizado** até o TTL vencer. Em dados críticos, deixe a exceção subir, ou use TTL curto.

> [!IMPORTANT]
> O handler só funciona se a chamada **falhar rápido**. Sem `timeout` e `connect-timeout` no `application.yml`, uma conexão pendurada deixa a requisição esperando por muito tempo antes de qualquer erro aparecer.

---

## Usando o RedisTemplate diretamente

As anotações cobrem o cache de métodos. Para outros usos (contadores, tokens com validade, bloqueios simples, listas), use o `StringRedisTemplate`, já configurado pelo Spring Boot:

```java
@Service
@RequiredArgsConstructor
public class LimitadorDeTentativas {

    private final StringRedisTemplate redis;

    public boolean permitir(String ip) {
        String chave = "login:tentativas:" + ip;

        Long tentativas = redis.opsForValue().increment(chave);       // INCR (atômico)
        if (tentativas != null && tentativas == 1) {
            redis.expire(chave, Duration.ofMinutes(15));              // TTL na primeira tentativa
        }
        return tentativas != null && tentativas <= 5;
    }
}
```

| Operação | Comando Redis | Uso comum |
|---|---|---|
| `opsForValue().set(k, v, ttl)` | `SET` com expiração | Valor simples com validade |
| `opsForValue().get(k)` | `GET` | Ler valor |
| `opsForValue().increment(k)` | `INCR` | Contadores atômicos |
| `opsForValue().setIfAbsent(k, v, ttl)` | `SET NX` | Lock simples, idempotência |
| `delete(k)` | `DEL` | Remover |
| `expire(k, ttl)` | `EXPIRE` | Definir ou renovar validade |

> [!NOTE]
> O `RedisTemplate<String, Object>` genérico usa serialização JDK por padrão, o que deixa os dados ilegíveis no Redis. Para valores de texto, use o `StringRedisTemplate`; para objetos, converta para JSON explicitamente ou configure serializadores no template.

---

## Monitoramento

### Pelo `redis-cli`

| Comando | O que mostra |
|---|---|
| `SCAN 0 MATCH meuapp::produtos::* COUNT 100` | Lista chaves de um cache (use no lugar de `KEYS`) |
| `GET "meuapp::produtos::42"` | Valor armazenado |
| `TTL "meuapp::produtos::42"` | Segundos restantes (`-1` = sem expiração, `-2` = não existe) |
| `DBSIZE` | Quantidade total de chaves |
| `INFO stats` | `keyspace_hits` e `keyspace_misses` do servidor |
| `INFO memory` | Uso de memória |
| `MONITOR` | Todos os comandos em tempo real (**só em desenvolvimento**, pesa muito) |
| `DEL "meuapp::produtos::42"` | Remove uma entrada manualmente |

> [!WARNING]
> Evite `KEYS *` e `FLUSHALL` em ambiente compartilhado. O primeiro bloqueia o servidor em bases grandes; o segundo apaga **todos** os dados de **todos** os bancos do Redis.

### Pelo Actuator

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-actuator</artifactId>
</dependency>
```

```yaml
management:
  endpoints:
    web:
      exposure:
        include: health, caches, metrics
  endpoint:
    health:
      show-details: when-authorized
```

| Endpoint | Para que serve |
|---|---|
| `GET /actuator/caches` | Lista os caches existentes |
| `DELETE /actuator/caches/produtos` | Limpa um cache |
| `GET /actuator/health` | Inclui o status do Redis |
| `GET /actuator/metrics/cache.gets?tag=result:hit` | Quantidade de hits (com `enable-statistics: true`) |
| `GET /actuator/metrics/cache.gets?tag=result:miss` | Quantidade de misses |

> [!WARNING]
> O endpoint `DELETE /actuator/caches` altera o estado da aplicação. Proteja o Actuator com o Spring Security e não o exponha publicamente.

O **hit ratio** é `hits / (hits + misses)`. Um cache com hit ratio baixo (por exemplo, abaixo de 50%) provavelmente guarda dados que quase nunca se repetem, ou tem TTL curto demais.

---

## Testes

### Desligar o cache nos testes de outras camadas

```yaml
# src/test/resources/application-test.yml
spring:
  cache:
    type: none
```

Com `type: none`, as anotações continuam no código, mas nada é gravado. Isso evita que um teste enxergue dados deixados por outro.

### Testar o cache de verdade com Testcontainers

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
```

```java
@SpringBootTest
@Testcontainers
class ProdutoServiceCacheTest {

    @Container
    @ServiceConnection(name = "redis")                    // injeta host e porta do container
    static GenericContainer<?> redis = new GenericContainer<>("redis:8-alpine").withExposedPorts(6379);

    @Autowired ProdutoService service;
    @Autowired CacheManager cacheManager;
    @MockitoSpyBean ProdutoRepository repository;

    @Test
    void segundaBuscaVemDoCache() {
        Long id = service.criar(new ProdutoRequest("Mouse", new BigDecimal("89.90"), 10, "perifericos")).id();
        cacheManager.getCache("produtos").clear();           // começa com o cache vazio

        service.buscarPorId(id);                             // miss: vai ao banco
        service.buscarPorId(id);                             // hit: vem do Redis

        verify(repository, times(1)).findById(id);           // o banco foi consultado só uma vez
        assertThat(cacheManager.getCache("produtos").get(id)).isNotNull();
    }

    @Test
    void atualizarRefrescaOCache() {
        Long id = service.criar(new ProdutoRequest("Mouse", new BigDecimal("89.90"), 10, "perifericos")).id();

        service.atualizar(id, new ProdutoRequest("Mouse Gamer", new BigDecimal("129.90"), 10, "perifericos"));

        assertThat(service.buscarPorId(id).nome()).isEqualTo("Mouse Gamer");
    }
}
```

| Verificação | O que prova |
|---|---|
| `verify(repository, times(1)).findById(id)` | A segunda chamada **não** foi ao banco |
| `cacheManager.getCache("produtos").get(id)` | A entrada existe no cache |
| Ler depois de `atualizar` | O `@CachePut` substituiu o valor antigo |

---

## Produção

| Item | Recomendação |
|---|---|
| **Senha** | Sempre. Guarde em variável de ambiente ou gerenciador de segredos, nunca no repositório |
| **Rede** | Redis só acessível pela rede interna da aplicação; nunca com a porta 6379 aberta para a internet |
| **TLS** | Ative `spring.data.redis.ssl.enabled=true` se o tráfego passar por rede não confiável (e use um Redis com TLS) |
| **Memória** | Defina `maxmemory` e `maxmemory-policy allkeys-lru` (ou `allkeys-lfu`) |
| **Persistência** | Para cache puro, pode desligar RDB e AOF; se o dado se perde, é só recarregar |
| **TTL** | Sempre defina um TTL padrão; cache sem expiração vira vazamento de memória |
| **Prefixo** | Use `key-prefix` quando várias aplicações dividem o mesmo Redis |
| **Alta disponibilidade** | Redis Sentinel ou Cluster; o Spring Data Redis suporta os dois |
| **Timeouts** | Defina `timeout` e `connect-timeout` curtos |
| **Serviços gerenciados** | AWS ElastiCache, Azure Cache for Redis, Redis Cloud ou Valkey (fork compatível com o protocolo) evitam operar o servidor |

```yaml
# Exemplo de produção com variáveis de ambiente
spring:
  data:
    redis:
      host: ${REDIS_HOST}
      port: ${REDIS_PORT:6379}
      password: ${REDIS_PASSWORD}
      ssl:
        enabled: true
      timeout: 1s
      connect-timeout: 1s
```

### Dados sensíveis no cache

Redis é memória compartilhada. Evite guardar senhas, tokens de terceiros e dados pessoais sem necessidade. Se precisar guardar dados de um usuário, **inclua o id do usuário na chave** (`key = "#usuarioId + ':' + #id"`), senão um usuário pode receber os dados de outro.

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| O cache não faz nada | Falta `@EnableCaching` | Adicionar a anotação em uma classe `@Configuration` |
| Segunda chamada ainda vai ao banco | **Autoinvocação**: o método cacheado foi chamado por outro método da mesma classe, sem passar pelo proxy | Mover o método para outro bean e injetá-lo |
| Cache ignorado em método `private` ou `final` | O proxy não consegue interceptar | Usar métodos `public` e classes não `final` |
| `SerializationException` ao gravar | Classe sem `Serializable` com serializador JDK | Usar serializador JSON, ou implementar `Serializable` |
| `ClassCastException` ao ler (valor virou `LinkedHashMap`) | Serializador genérico sem informação de tipo | Usar serializador tipado por cache |
| Erro com `LocalDateTime` no JSON (Boot 3) | `ObjectMapper` sem o módulo de datas | Passar o `ObjectMapper` do Spring Boot ao serializador |
| `IllegalArgumentException: ... does not allow 'null' values` | Cache com `disableCachingNullValues` e método retornando `null` | `unless = "#result == null"` ou aceitar nulos |
| Cache de `Page<T>` falha ao ler | `PageImpl` não tem construtor que o Jackson consiga usar | Cachear um record próprio (conteúdo, página, total) |
| Lista cacheada não reflete um novo item | Esqueceu de invalidar a lista ao criar, atualizar e remover | `@CacheEvict(allEntries = true)` nas escritas |
| Usuário vê dados de outro | A chave não contém o usuário | Incluir o id do usuário na chave |
| Dado antigo depois de um `UPDATE` direto no banco | O cache não sabe da mudança | TTL curto; invalidar manualmente |
| Entradas antigas ilegíveis depois de mudar a classe | O JSON guardado não bate mais com o DTO | Mudar o nome do cache (ou o prefixo) ao alterar o formato |
| Redis cheio, aplicação quebrando | Sem `maxmemory` e sem TTL | Definir TTL e política de remoção |
| Aplicação lenta quando o Redis cai | Sem `timeout` e sem `CacheErrorHandler` | Configurar os dois |
| `evict` roda mas o dado antigo volta | Evict antes do commit da transação | `transactionAware()` |
| `@Cacheable(sync = true)` dá erro | `sync` não aceita `unless`, nem vários caches, nem combinar com `@CacheEvict` no mesmo método | Remover o `unless`, ou tirar o `sync` |

### Autoinvocação (a armadilha mais comum)

```java
@Service
public class ProdutoService {

    public ProdutoResponse detalhar(Long id) {
        return buscarPorId(id);          // chamada interna: NÃO passa pelo proxy, o cache é ignorado
    }

    @Cacheable("produtos")
    public ProdutoResponse buscarPorId(Long id) { ... }
}
```

Correção: separar em dois beans.

```java
@Service
@RequiredArgsConstructor
public class ProdutoDetalheService {

    private final ProdutoConsultaService consulta;     // outro bean: a chamada passa pelo proxy

    public ProdutoResponse detalhar(Long id) {
        return consulta.buscarPorId(id);
    }
}

@Service
public class ProdutoConsultaService {

    @Cacheable("produtos")
    public ProdutoResponse buscarPorId(Long id) { ... }
}
```

### Cache de páginas

```java
public record PaginaProdutosResponse(
        List<ProdutoResponse> itens,
        int pagina,
        int tamanho,
        long totalElementos) {

    public static PaginaProdutosResponse from(Page<Produto> page) {
        return new PaginaProdutosResponse(
                page.getContent().stream().map(ProdutoResponse::from).toList(),
                page.getNumber(), page.getSize(), page.getTotalElements());
    }
}
```

---

## Boas práticas

- [x] Cachear **DTOs** (records), nunca entidades JPA
- [x] Usar **JSON** e um serializador tipado por cache
- [x] Definir **TTL** para todos os caches; nunca deixar entradas eternas
- [x] Declarar a **chave** explicitamente e incluir nela tudo o que muda o resultado
- [x] Combinar **invalidação explícita** com **TTL** como rede de segurança
- [x] Usar `sync = true` em chaves muito acessadas e caras de calcular
- [x] Variar o TTL (*jitter*) quando muitas entradas nascem ao mesmo tempo
- [x] Configurar `timeout`, `connect-timeout` e um `CacheErrorHandler`
- [x] Definir `maxmemory` e uma política de remoção no servidor Redis
- [x] Usar `key-prefix` quando o Redis é compartilhado por várias aplicações
- [x] Proteger o Redis com senha, rede interna e, se preciso, TLS
- [x] Medir o **hit ratio** antes de decidir se um cache vale a pena
- [x] Chamar métodos cacheados **de outro bean**, não da própria classe
- [x] Testar o cache com um Redis real (Testcontainers) e desligá-lo (`type: none`) nos demais testes
- [x] Cachear só o que é lido muito e muda pouco

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
@Service
public class ProdutoService {

    @Cacheable("produtos")                          // sem key e sem TTL configurado
    public Produto buscar(Long id, String usuario) { // entidade JPA no cache; "usuario" entra na chave por acaso
        return repository.findById(id).orElse(null); // retorna null: erro se o cache não aceita nulos
    }

    @Cacheable("produtos")
    @CachePut("produtos")                           // os dois no mesmo método
    public Produto atualizar(Produto p) {
        return repository.save(p);
    }

    public Produto detalhar(Long id) {
        return buscar(id, "x");                     // autoinvocação: o cache é ignorado
    }
}
```

```yaml
spring:
  data:
    redis:
      host: meu-redis.empresa.com                   # sem senha, sem timeout, sem TLS
```

</details>

## Referências

- [Spring Framework: Cache Abstraction](https://docs.spring.io/spring-framework/reference/integration/cache.html)
- [Spring Boot: Caching](https://docs.spring.io/spring-boot/reference/io/caching.html)
- [Spring Data Redis: Redis Cache](https://docs.spring.io/spring-data/data-redis/reference/redis/redis-cache.html)
- [Spring Data Redis: guia de migração (Jackson 3)](https://docs.spring.io/spring-data/data-redis/reference/upgrading.html)
- [Spring Data Redis: RedisTemplate](https://docs.spring.io/spring-data/data-redis/reference/redis/template.html)
- [Spring Boot: propriedades `CacheProperties.Redis`](https://docs.spring.io/spring-boot/api/java/org/springframework/boot/cache/autoconfigure/CacheProperties.Redis.html)
- [Spring Boot: Testcontainers e `@ServiceConnection`](https://docs.spring.io/spring-boot/reference/testing/testcontainers.html)
- [Redis: documentação oficial](https://redis.io/docs/latest/)
- [Redis: políticas de remoção de chaves (eviction)](https://redis.io/docs/latest/develop/reference/eviction/)
- [Guia de Markdown do GitHub (GFM)](https://docs.github.com/pt/get-started/writing-on-github)
