<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Automa%C3%A7%C3%A3o%20no%20Spring%20Boot&fontColor=ffffff&fontSize=34" />

# Automação no Spring Boot

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-6DB33F?logo=springboot&logoColor=white)
![Status](https://img.shields.io/badge/status-estudo-blue)

## Sumário

- [O que é automação](#o-que-é-automação)
- [Como o Spring automatiza](#como-o-spring-automatiza)
- [Ao iniciar a aplicação](#ao-iniciar-a-aplicação)
- [Por horário: @Scheduled](#por-horário-scheduled)
- [Por evento](#por-evento)
- [Em segundo plano: @Async](#em-segundo-plano-async)
- [Na falha: @Retryable](#na-falha-retryable)
- [Banco de dados: Flyway](#banco-de-dados-flyway)
- [Exemplo completo 1: pedidos que expiram](#exemplo-completo-1-pedidos-que-expiram)
- [Exemplo completo 2: importar CSV com Spring Batch](#exemplo-completo-2-importar-csv-com-spring-batch)
- [Horários criados pelo usuário: Quartz](#horários-criados-pelo-usuário-quartz)
- [Mapa da automação](#mapa-da-automação)
- [Erros comuns](#erros-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é automação

**Automação** é fazer o sistema executar uma tarefa **sem uma pessoa mandar** a cada vez. Toda automação tem três partes:

| Parte | Pergunta | Exemplo |
|---|---|---|
| **Gatilho** | Quando começa? | A cada hora |
| **Regra** | O que verificar? | Pedido pendente há mais de 48 h |
| **Ação** | O que fazer? | Cancelar e avisar o cliente |

Sem automação, alguém abriria o sistema, procuraria os pedidos vencidos e cancelaria um por um. Um endpoint comum **não** é automação: ele só roda quando alguém o chama.

```text
Requisição comum:  pessoa → controller → service → banco
Automação:         gatilho → service → banco → reação
```

---

## Como o Spring automatiza

Ao subir, o Spring cria os objetos da aplicação (os **beans**) e os guarda no seu contêiner. Como é ele que cria esses objetos, consegue **envolvê-los** e chamar métodos marcados com anotações.

| Gatilho | Ferramenta | Para ligar |
|---|---|---|
| A aplicação subiu | `ApplicationRunner` | Ser um bean |
| Chegou o horário | `@Scheduled` | `@EnableScheduling` |
| Algo aconteceu | `@EventListener` | Ser um bean |
| Não posso fazer quem chamou esperar | `@Async` | `@EnableAsync` |
| A chamada falhou | `@Retryable` | `@EnableResilientMethods` |
| O banco precisa mudar | Flyway | Starter e scripts |

> [!IMPORTANT]
> As anotações só funcionam em **beans** (`@Component`, `@Service`...). Um objeto criado com `new` é ignorado.

---

## Ao iniciar a aplicação

**O que faz:** o Spring chama `run` uma vez, logo depois de subir. Serve para carga inicial de dados.

```java
@Component
class CargaInicial implements ApplicationRunner {

    private final CategoriaRepository repository;

    CargaInicial(CategoriaRepository repository) {   // injeção pelo construtor
        this.repository = repository;
    }

    @Override
    public void run(ApplicationArguments args) {
        if (repository.count() == 0) {               // não duplica ao reiniciar
            repository.save(new Categoria("Geral"));
        }
    }
}
```

---

## Por horário: @Scheduled

**O que faz:** executa um método sozinho, conforme o horário. O método não recebe parâmetros.

```java
@Component
class Tarefas {

    @Scheduled(cron = "0 0 8 * * MON-FRI", zone = "America/Sao_Paulo")
    void relatorio() { }

    @Scheduled(fixedRate = 60_000)
    void aCadaMinuto() { }

    @Scheduled(initialDelay = 10_000, fixedDelay = 60_000)
    void depoisDeTerminar() { }
}
```

| Atributo | Significado |
|---|---|
| `cron` | Data e hora em formato de calendário |
| `zone` | Fuso horário usado pelo `cron` |
| `fixedRate` | Intervalo entre os **inícios** (milissegundos) |
| `fixedDelay` | Intervalo entre o **fim** de uma e o início da outra |
| `initialDelay` | Espera antes da primeira execução |

```text
"0  0  8  *  *  MON-FRI"
 │  │  │  │  │  └── dia da semana
 │  │  │  │  └───── mês
 │  │  │  └──────── dia do mês
 │  │  └─────────── hora
 │  └────────────── minuto
 └───────────────── segundo
```

Por padrão, as tarefas dividem **uma thread**: uma tarefa lenta atrasa as outras. Aumente com `spring.task.scheduling.pool.size=4`.

---

## Por evento

**O que faz:** um componente **publica** o que aconteceu e outros **reagem**. O service de pedidos não precisa conhecer o e-mail, o estoque ou o relatório.

| Peça | Papel |
|---|---|
| `record` | Os dados do evento |
| `ApplicationEventPublisher` | Publica o evento |
| `@EventListener` | Reage na hora, na mesma thread |
| `@TransactionalEventListener` | Reage **depois do commit** da transação |

Use o transacional para ações que não podem ser desfeitas, como enviar e-mail: se o banco der erro, o e-mail não sai.

---

## Em segundo plano: @Async

**O que faz:** executa o método em outra thread, e quem chamou não espera.

```java
@Async
public CompletableFuture<String> gerarRelatorio() {
    return CompletableFuture.completedFuture("pronto");
}
```

| Regra | Motivo |
|---|---|
| Chamar a partir de **outro** bean | Chamando na própria classe, o Spring não intercepta |
| Devolver `void` ou `CompletableFuture` | O resultado chega depois |
| Registrar os erros | Em métodos `void`, a exceção não volta para quem chamou |

---

## Na falha: @Retryable

**O que faz:** tenta de novo quando o método lança exceção. Vem no Spring Framework 7.

```java
@Configuration
@EnableResilientMethods
class ResilienciaConfig { }

@Service
class FreteService {
    private final FreteClient client;
    FreteService(FreteClient client) { this.client = client; }

    @Retryable(maxRetries = 3, delay = 1000)   // até 3 novas tentativas, com 1 s entre elas
    public String consultar(String cep) {
        return client.consultar(cep);
    }
}
```

Não repita cobranças ou envios sem proteção contra duplicidade.

---

## Banco de dados: Flyway

**O que faz:** aplica scripts SQL em ordem ao iniciar e anota quais já rodaram.

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-flyway</artifactId>
</dependency>
```

`src/main/resources/db/migration/V1__criar_categoria.sql`

```sql
CREATE TABLE categoria (
    id   BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

O nome segue `V<versão>__<descrição>.sql`, com **dois** sublinhados. Não edite um script já aplicado: crie o `V2`. Com PostgreSQL, adicione também `flyway-database-postgresql`.

---

## Exemplo completo 1: pedidos que expiram

**Problema:** pedido não pago deve ser cancelado sozinho, e o cliente avisado. O aviso aqui é um log, para rodar sem servidor de e-mail.

```text
ExpiracaoAgendada → ExpiracaoService → banco → PedidoCancelado → AvisoListener
     (gatilho)          (regra)                    (evento)        (reação)
```

### Dependências

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc</artifactId>
</dependency>
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

### application.properties

```properties
# valores curtos para ver funcionando
app.pedidos.validade=1m
app.pedidos.cron=*/20 * * * * *
```

### AutomacaoApplication.java

```java
@SpringBootApplication
@EnableScheduling
@EnableAsync
public class AutomacaoApplication {
    public static void main(String[] args) {
        SpringApplication.run(AutomacaoApplication.class, args);
    }
}
```

### Pedido.java

```java
public enum Status { PENDENTE, PAGO, CANCELADO }   // em Status.java

@Entity
public class Pedido {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    private String email;

    @Enumerated(EnumType.STRING)
    private Status status = Status.PENDENTE;

    private Instant criadoEm = Instant.now();

    protected Pedido() { }                          // exigido pelo JPA

    public Pedido(String email) { this.email = email; }

    public void cancelar() { this.status = Status.CANCELADO; }

    public Long getId() { return id; }
    public String getEmail() { return email; }
    public Status getStatus() { return status; }
}
```

### PedidoRepository.java

```java
public interface PedidoRepository extends JpaRepository<Pedido, Long> {
    List<Pedido> findByStatusAndCriadoEmBefore(Status status, Instant limite);
}
```

O Spring Data monta a consulta a partir do **nome do método**.

### PedidoCancelado.java

```java
public record PedidoCancelado(Long pedidoId, String email) { }
```

### ExpiracaoService.java

```java
@Service
public class ExpiracaoService {

    private final PedidoRepository repository;
    private final ApplicationEventPublisher eventos;
    private final Duration validade;

    public ExpiracaoService(PedidoRepository repository,
                            ApplicationEventPublisher eventos,
                            @Value("${app.pedidos.validade}") Duration validade) {
        this.repository = repository;
        this.eventos = eventos;
        this.validade = validade;
    }

    @Transactional
    public int cancelarVencidos() {
        Instant limite = Instant.now().minus(validade);
        List<Pedido> vencidos =
                repository.findByStatusAndCriadoEmBefore(Status.PENDENTE, limite);

        for (Pedido pedido : vencidos) {
            pedido.cancelar();   // o JPA grava no fim da transação, sem chamar save
            eventos.publishEvent(new PedidoCancelado(pedido.getId(), pedido.getEmail()));
        }
        return vencidos.size();
    }
}
```

### ExpiracaoAgendada.java

```java
@Component
public class ExpiracaoAgendada {

    private static final Logger log = LoggerFactory.getLogger(ExpiracaoAgendada.class);
    private final ExpiracaoService service;

    public ExpiracaoAgendada(ExpiracaoService service) { this.service = service; }

    @Scheduled(cron = "${app.pedidos.cron}")
    public void executar() {
        int total = service.cancelarVencidos();
        log.info("Pedidos cancelados: {}", total);
    }
}
```

### AvisoListener.java

```java
@Component
public class AvisoListener {

    private static final Logger log = LoggerFactory.getLogger(AvisoListener.class);

    @Async
    @TransactionalEventListener
    public void avisar(PedidoCancelado evento) {
        log.info("Avisando {}: pedido {} cancelado", evento.email(), evento.pedidoId());
    }
}
```

### PedidoController.java (para testar)

```java
@RestController
@RequestMapping("/pedidos")
public class PedidoController {

    private final PedidoRepository repository;

    public PedidoController(PedidoRepository repository) { this.repository = repository; }

    @PostMapping
    public Pedido criar(@RequestParam String email) {
        return repository.save(new Pedido(email));
    }

    @GetMapping
    public List<Pedido> listar() { return repository.findAll(); }
}
```

### Como testar

```bash
curl -X POST "localhost:8080/pedidos?email=ana@exemplo.com"
curl localhost:8080/pedidos          # status PENDENTE
# espere cerca de 1 minuto e meio
curl localhost:8080/pedidos          # status CANCELADO
```

No console aparecem `Pedidos cancelados: 1` e o aviso para `ana@exemplo.com`. Em produção, troque para `48h` e `0 0 * * * *`.

---

## Exemplo completo 2: importar CSV com Spring Batch

**O que é:** o Spring Batch processa muitos registros em **blocos**. Um **Job** tem um ou mais **Steps**, e cada step lê (`Reader`), transforma (`Processor`) e grava (`Writer`).

Use o projeto do exemplo 1 e adicione:

```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-batch</artifactId>
</dependency>
```

```properties
spring.batch.job.enabled=false
```

Essa propriedade impede o job de rodar sozinho na inicialização.

`dados/produtos.csv`

```text
nome,preco
Teclado,149.90
Mouse,79.50
```

```java
public record LinhaCsv(String nome, String preco) { }

@Entity
public class Produto {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nome;
    private BigDecimal preco;
    protected Produto() { }
    public Produto(String nome, BigDecimal preco) { this.nome = nome; this.preco = preco; }
}

public interface ProdutoRepository extends JpaRepository<Produto, Long> { }

@Configuration
public class ImportacaoConfig {

    @Bean
    FlatFileItemReader<LinhaCsv> leitor() {
        return new FlatFileItemReaderBuilder<LinhaCsv>()
                .name("leitorProdutos")
                .resource(new FileSystemResource("dados/produtos.csv"))
                .linesToSkip(1)                 // pula o cabeçalho
                .delimited()
                .names("nome", "preco")
                .targetType(LinhaCsv.class)
                .build();
    }

    @Bean
    Step importarStep(JobRepository repo, PlatformTransactionManager tx,
                      FlatFileItemReader<LinhaCsv> leitor, ProdutoRepository produtos) {
        ItemProcessor<LinhaCsv, Produto> conversor = linha ->
                linha.nome().isBlank() ? null   // null descarta a linha
                        : new Produto(linha.nome(), new BigDecimal(linha.preco()));

        ItemWriter<Produto> gravador = bloco -> produtos.saveAll(bloco.getItems());

        return new StepBuilder("importarStep", repo)
                .<LinhaCsv, Produto>chunk(100) // uma transação a cada 100 itens
                .transactionManager(tx)
                .reader(leitor)
                .processor(conversor)
                .writer(gravador)
                .build();
    }

    @Bean
    Job importarJob(JobRepository repo, Step importarStep) {
        return new JobBuilder("importarJob", repo).start(importarStep).build();
    }
}

@Component
public class AgendadorImportacao {

    private final JobOperator operator;
    private final Job importarJob;

    public AgendadorImportacao(JobOperator operator, Job importarJob) {
        this.operator = operator;
        this.importarJob = importarJob;
    }

    @Scheduled(cron = "0 0 3 * * *", zone = "America/Sao_Paulo")
    public void executar() throws Exception {
        operator.start(importarJob, new JobParametersBuilder()
                .addLong("inicio", System.currentTimeMillis())   // cada execução é única
                .toJobParameters());
    }
}
```

Para testar, troque o `cron` por `*/30 * * * * *`. Cada execução importa o arquivo **de novo**: em um sistema real, verifique se o produto já existe. Para guardar o andamento dos jobs no banco, use `spring-boot-starter-batch-jdbc`.

---

## Horários criados pelo usuário: Quartz

O `@Scheduled` tem horário definido no código. O **Quartz** permite criar agendamentos com a aplicação rodando.

```java
public class RelatorioJob extends QuartzJobBean {
    @Override
    protected void executeInternal(JobExecutionContext contexto) {
        long usuarioId = contexto.getMergedJobDataMap().getLong("usuarioId");
        LoggerFactory.getLogger(getClass()).info("Relatório do usuário {}", usuarioId);
    }
}

@Service
public class AgendaService {

    private final Scheduler scheduler;   // fornecido pelo spring-boot-starter-quartz

    public AgendaService(Scheduler scheduler) { this.scheduler = scheduler; }

    public void agendar(long usuarioId, String cron) throws SchedulerException {
        JobDetail job = JobBuilder.newJob(RelatorioJob.class)    // o que fazer
                .withIdentity("relatorio-" + usuarioId)
                .usingJobData("usuarioId", usuarioId)
                .build();

        Trigger trigger = TriggerBuilder.newTrigger()            // quando fazer
                .withSchedule(CronScheduleBuilder.cronSchedule(cron))
                .build();

        scheduler.scheduleJob(job, trigger);
    }
}
```

No Quartz, um `cron` de dias úteis usa `?` no dia do mês: `0 0 8 ? * MON-FRI`.

---

## Mapa da automação

```mermaid
flowchart LR
    H[Horário] --> S[Service com a regra]
    E[Evento] --> S
    I[Inicialização] --> S
    S --> B[(Banco)]
    S --> N[Notificação]
```

## Erros comuns

| Sintoma | Causa | Solução |
|---|---|---|
| Tarefa nunca roda | Falta `@EnableScheduling` | Anotar uma configuração |
| `@Async` não muda de thread | Chamada dentro da própria classe | Chamar de outro bean |
| Listener transacional não dispara | Publicação fora de transação | `@Transactional` no método que publica |
| Roda no horário errado | Fuso do servidor | Informar `zone` |
| Executa duas vezes | Duas instâncias | ShedLock ou Quartz em cluster |
| Job não encontra o CSV | Caminho relativo errado | Rodar na raiz do projeto |

## Boas práticas

- [x] Separar o **gatilho** da **regra**, para testar a regra sem esperar o relógio
- [x] Fazer tarefas que possam rodar de novo sem duplicar dados
- [x] Registrar o resultado em log
- [x] Deixar horários e prazos no `application.properties`
- [x] Começar pelo mais simples

## Referências

- [Spring: tarefas e agendamento](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring: eventos](https://docs.spring.io/spring-framework/reference/core/beans/context-introduction.html)
- [Spring Batch](https://docs.spring.io/spring-batch/reference/)
- [Quartz](https://www.quartz-scheduler.org)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />