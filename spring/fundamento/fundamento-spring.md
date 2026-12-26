<img width="100%" alt="Fundamentos do Spring" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Fundamentos%20do%20Spring&fontColor=ffffff&fontSize=34" />

# Fundamentos do Spring

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Framework](https://img.shields.io/badge/Spring%20Framework-6DB33F?style=for-the-badge&logo=spring&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

Este guia apresenta os conceitos que formam a base do Spring e do Spring Boot. A proposta é entender como o framework organiza uma aplicação Java, cria e conecta objetos, lê configurações e inicia os componentes necessários.

O objetivo não é decorar anotações: é compreender **o que o Spring faz por nós e por que usamos seus recursos**. Com essa base, fica mais fácil avançar para Controllers, DTOs, Services, Repositories, banco de dados, validação e segurança.

> **Pré-requisitos recomendados:** classes e objetos, interfaces, construtores, modificadores de acesso, herança, polimorfismo, collections, exceptions e noções de Maven ou Gradle.

## Sumário

- [1. O que é o Spring?](#1-o-que-é-o-spring)
- [2. Spring Framework x Spring Boot](#2-spring-framework-x-spring-boot)
- [3. Estrutura de um projeto](#3-estrutura-de-um-projeto)
- [4. Inversão de controle (IoC)](#4-inversão-de-controle-ioc)
- [5. Injeção de dependência (DI)](#5-injeção-de-dependência-di)
- [6. Beans e estereótipos](#6-beans-e-estereótipos)
- [7. ApplicationContext e ciclo de vida](#7-applicationcontext-e-ciclo-de-vida)
- [8. Escopos dos Beans](#8-escopos-dos-beans)
- [9. Configurações da aplicação](#9-configurações-da-aplicação)
- [10. Profiles](#10-profiles)
- [11. Autoconfiguração e starters](#11-autoconfiguração-e-starters)
- [12. Inicialização da aplicação](#12-inicialização-da-aplicação)
- [13. Camadas e fluxo de uma requisição](#13-camadas-e-fluxo-de-uma-requisição)
- [14. Anotações fundamentais](#14-anotações-fundamentais)
- [15. @Configuration e @Bean](#15-configuration-e-bean)
- [16. @ConfigurationProperties](#16-configurationproperties)
- [17. Erros, logs e testes](#17-erros-logs-e-testes)
- [18. Dez exemplos práticos](#18-dez-exemplos-práticos)
- [19. Erros comuns](#19-erros-comuns)
- [20. O que estudar depois?](#20-o-que-estudar-depois)
- [Referências](#referências)

---

## 1. O que é o Spring?

O **Spring** é um ecossistema de ferramentas e projetos para desenvolver aplicações Java. Ele ajuda a organizar o código, gerenciar objetos, conectar componentes e integrar recursos como APIs HTTP, bancos de dados, segurança, mensageria e testes.

Sem um framework, o desenvolvedor precisa criar e conectar manualmente muitos objetos e cuidar de diversas tarefas de infraestrutura. O Spring oferece uma estrutura para organizar essas responsabilidades e automatizar boa parte do trabalho repetitivo.

Imagine uma aplicação de loja:

- Um Controller recebe uma requisição HTTP.
- Um Service executa as regras de negócio.
- Um Repository acessa os dados.
- As configurações definem como a aplicação deve funcionar.

O Spring consegue criar esses objetos e conectá-los para que trabalhem juntos.

### Principais projetos do ecossistema

| Projeto/recurso | Para que serve |
|---|---|
| Spring Core / Container | Gerencia objetos e suas dependências. |
| Spring MVC | Cria aplicações web e APIs HTTP. |
| Spring Data | Simplifica o acesso a bancos de dados. |
| Spring Security | Implementa autenticação e autorização. |
| Spring Test | Ajuda a testar componentes e aplicações. |
| Spring Boot | Simplifica a configuração e inicialização de aplicações Spring. |

Spring não é uma linguagem e não substitui o Java. É um conjunto de bibliotecas, ferramentas e convenções utilizadas no desenvolvimento Java.

## 2. Spring Framework x Spring Boot

Os dois estão relacionados, mas não são a mesma coisa.

### Spring Framework

É a base do ecossistema. Fornece funcionalidades como:

- Inversão de controle e injeção de dependência.
- Gerenciamento de Beans.
- Programação web com Spring MVC.
- Integração com transações e acesso a dados.
- Recursos para testes.

### Spring Boot

É um projeto construído sobre o Spring Framework que facilita a criação e configuração de aplicações.

Ele oferece:

- **Autoconfiguração:** configura componentes com base nas dependências e propriedades encontradas.
- **Starters:** conjuntos de dependências preparados para determinadas funcionalidades.
- **Servidor embutido:** permite executar uma aplicação web sem instalar e configurar um servidor externo separadamente.
- **Configuração simplificada:** reduz a quantidade de configuração manual necessária para começar.

```java
@SpringBootApplication
public class LojaApplication {

    public static void main(String[] args) {
        SpringApplication.run(LojaApplication.class, args);
    }
}
```

`@SpringBootApplication` reúne três funcionalidades importantes:

- `@SpringBootConfiguration`: indica que a classe pode fornecer configurações ao contexto Spring.
- `@EnableAutoConfiguration`: habilita a autoconfiguração do Spring Boot.
- `@ComponentScan`: habilita a busca por componentes no pacote da classe e nos subpacotes.

**Regra prática:** na maioria dos projetos atuais, usamos Spring Boot para iniciar e configurar uma aplicação que utiliza os recursos do Spring Framework.

## 3. Estrutura de um projeto

Uma estrutura comum de projeto Spring Boot:

```text
loja/
├── src/
│   ├── main/
│   │   ├── java/com/exemplo/loja/
│   │   │   ├── LojaApplication.java
│   │   │   ├── controller/
│   │   │   ├── service/
│   │   │   ├── repository/
│   │   │   ├── entity/
│   │   │   ├── dto/
│   │   │   └── config/
│   │   └── resources/
│   │       ├── application.properties
│   │       └── static/
│   └── test/java/
├── pom.xml
└── mvnw
```

| Pasta/arquivo | Responsabilidade |
|---|---|
| `controller/` | Receber e responder requisições HTTP. |
| `service/` | Concentrar regras e operações da aplicação. |
| `repository/` | Acessar e consultar dados persistidos. |
| `entity/` | Representar entidades persistidas, quando usamos JPA. |
| `dto/` | Definir os dados recebidos ou enviados pela API. |
| `config/` | Reunir configurações específicas. |
| `resources/` | Guardar configurações e outros recursos. |
| `test/` | Guardar testes automatizados. |
| `pom.xml` | Definir dependências e configurações do Maven. |

Essa organização é uma convenção, não uma regra obrigatória. A classe principal deve ficar em um pacote acima dos pacotes que contêm os componentes, para que o component scan padrão consiga encontrá-los.

## 4. Inversão de controle (IoC)

**Inversão de Controle (Inversion of Control — IoC)** é o princípio em que parte do controle da criação e organização dos objetos deixa de ser responsabilidade direta do nosso código e passa para um container ou framework.

Em Java puro, podemos criar e conectar objetos manualmente:

```java
Notificador notificador = new NotificadorEmail();
PedidoService service = new PedidoService(notificador);
```

Nosso código escolhe a implementação e cria os objetos.

Com Spring, declaramos os componentes e deixamos o container cuidar da criação e conexão:

```java
@Service
public class PedidoService {

    private final Notificador notificador;

    public PedidoService(Notificador notificador) {
        this.notificador = notificador;
    }
}
```

O Spring encontra os componentes registrados, identifica suas dependências e fornece os objetos necessários.

### Por que isso é útil?

- Diminui o acoplamento entre classes.
- Facilita trocar uma implementação por outra.
- Facilita criar testes com dependências substitutas.
- Centraliza o gerenciamento dos objetos.
- Evita que cada classe precise conhecer os detalhes de criação das outras.

**IoC é o princípio; injeção de dependência é uma das formas de aplicá-lo.**

## 5. Injeção de dependência (DI)

Uma classe possui uma dependência quando precisa de outro objeto para executar seu trabalho. Um `PedidoService`, por exemplo, pode precisar de um `PedidoRepository`.

Em vez de criar o Repository dentro do Service, recebemos essa dependência.

### Injeção pelo construtor — recomendada

```java
@Service
public class PedidoService {

    private final PedidoRepository repository;

    public PedidoService(PedidoRepository repository) {
        this.repository = repository;
    }
}
```

O Spring identifica o construtor e fornece um Bean compatível com `PedidoRepository`. Quando existe apenas um construtor, não é necessário colocar `@Autowired` nele nas versões atuais do Spring.

### Injeção por campo

```java
@Service
public class PedidoService {

    @Autowired
    private PedidoRepository repository;
}
```

Funciona, mas costuma ser menos recomendada porque dificulta testes unitários sem Spring, impede que o campo seja `final` e esconde as dependências da classe.

### Injeção por setter

```java
@Service
public class PedidoService {

    private PedidoRepository repository;

    @Autowired
    public void setRepository(PedidoRepository repository) {
        this.repository = repository;
    }
}
```

Pode ser útil quando a dependência é opcional ou precisa ser alterada após a construção. Para dependências obrigatórias, prefira o construtor.

### Por que usar `final`?

Quando a dependência é obrigatória, `final` garante que ela seja inicializada no construtor e não seja substituída depois.

### Atenção ao `new`

Se criarmos manualmente uma classe que depende de injeção do Spring, o container não gerenciará automaticamente esse objeto:

```java
PedidoService service = new PedidoService(repository);
```

Isso é válido em testes unitários e em código que não depende do container. O problema é esperar que o Spring injete dependências em qualquer objeto criado com `new`.

## 6. Beans e estereótipos

Um **Bean** é um objeto criado, configurado e gerenciado pelo container do Spring.

Quando anotamos uma classe com uma anotação reconhecida pelo component scan, ela pode ser registrada como Bean.

| Anotação | Finalidade |
|---|---|
| `@Component` | Registra um componente genérico. |
| `@Service` | Indica uma classe de serviço/regras de negócio. |
| `@Repository` | Indica uma classe de acesso a dados. |
| `@Controller` | Indica um Controller Spring MVC. |
| `@RestController` | Indica um Controller que normalmente retorna dados no corpo da resposta. |
| `@Configuration` | Declara uma classe de configuração. |
| `@Bean` | Registra como Bean o objeto retornado por um método. |

`@Service`, `@Repository` e `@Controller` são especializações de `@Component`. Além de deixar a intenção mais clara, algumas delas oferecem comportamentos específicos do Spring.

### Exemplo de componentes

```java
@Repository
public class ProdutoRepository {
    // Acesso aos dados
}

@Service
public class ProdutoService {

    private final ProdutoRepository repository;

    public ProdutoService(ProdutoRepository repository) {
        this.repository = repository;
    }
}

@RestController
public class ProdutoController {

    private final ProdutoService service;

    public ProdutoController(ProdutoService service) {
        this.service = service;
    }
}
```

### Duas implementações da mesma interface

Imagine duas classes que implementam `Notificador`:

```java
public interface Notificador {
    void enviar(String mensagem);
}

@Service
public class NotificadorEmail implements Notificador {
    public void enviar(String mensagem) {
        System.out.println("E-mail: " + mensagem);
    }
}

@Service
public class NotificadorSms implements Notificador {
    public void enviar(String mensagem) {
        System.out.println("SMS: " + mensagem);
    }
}
```

Se uma classe pedir apenas `Notificador`, o Spring encontrará duas opções e não saberá qual escolher. Podemos resolver com `@Primary` ou `@Qualifier`.

```java
@Service
@Primary
public class NotificadorEmail implements Notificador {
    // implementação
}
```

Ou escolher explicitamente:

```java
public PedidoService(@Qualifier("notificadorSms") Notificador notificador) {
    this.notificador = notificador;
}
```

O nome padrão do Bean é o nome da classe com a primeira letra minúscula. Também é possível definir o nome explicitamente na anotação.

## 7. ApplicationContext e ciclo de vida

O **ApplicationContext** é a interface central do container Spring. Ele mantém os Beans, conhece suas dependências e oferece recursos como eventos e integração com outros componentes.

De forma simplificada, durante a inicialização o Spring:

1. Lê as configurações.
2. Registra as definições dos Beans.
3. Cria os objetos necessários.
4. Resolve e injeta as dependências.
5. Executa etapas de inicialização.
6. Deixa o contexto pronto para uso.

```mermaid
flowchart TD
    A[Início da aplicação] --> B[Leitura das configurações]
    B --> C[Registro das definições de Beans]
    C --> D[Criação dos objetos]
    D --> E[Injeção das dependências]
    E --> F[Inicialização dos Beans]
    F --> G[ApplicationContext pronto]
    G --> H[Aplicação em execução]
    H --> I[Encerramento do contexto]
```

O ciclo real possui outras etapas, como pós-processadores e proxies. O diagrama é uma visão introdutória.

### Inicialização e encerramento

```java
@Component
public class Inicializacao {

    @PostConstruct
    public void iniciar() {
        System.out.println("Bean inicializado");
    }

    @PreDestroy
    public void encerrar() {
        System.out.println("Bean será encerrado");
    }
}
```

- `@PostConstruct`: executa depois que o Bean foi construído e suas dependências foram injetadas.
- `@PreDestroy`: executa antes de o container destruir o Bean, quando o encerramento gerenciado é aplicado.

## 8. Escopos dos Beans

O escopo define por quanto tempo uma instância de Bean é mantida e compartilhada.

| Escopo | Comportamento |
|---|---|
| `singleton` | Uma instância por container Spring. É o padrão. |
| `prototype` | Uma nova instância é criada cada vez que o container solicita o Bean. |
| `request` | Uma instância por requisição HTTP. |
| `session` | Uma instância por sessão HTTP. |
| `application` | Uma instância por `ServletContext`. |
| `websocket` | Uma instância por sessão WebSocket. |

### Singleton

```java
@Component
public class ContadorService {
    // Por padrão, uma instância é compartilhada pelo container.
}
```

**Cuidado:** Services normalmente são Singleton. Evite guardar dados específicos de um usuário ou requisição em atributos mutáveis da classe. Requisições diferentes podem acessar o mesmo objeto ao mesmo tempo.

Prefira variáveis locais e parâmetros de métodos.

### Prototype

```java
@Component
@Scope(ConfigurableBeanFactory.SCOPE_PROTOTYPE)
public class RelatorioTemporario {
}
```

O Spring cria uma nova instância quando o Bean Prototype é solicitado. Isso não significa que ele gerenciará automaticamente todo o ciclo de vida do objeto depois de entregá-lo. Os escopos web dependem de uma aplicação web e do contexto apropriado.

## 9. Configurações da aplicação

Aplicações possuem configurações que podem mudar conforme o ambiente: porta do servidor, endereço do banco, usuário, senha e serviços externos.

No Spring Boot, podemos usar arquivos `.properties`, `.yml`/`.yaml`, variáveis de ambiente e argumentos de linha de comando.

### application.properties

```properties
spring.application.name=loja
server.port=8081

loja.nome=Minha Loja
loja.frete=15.90
```

### application.yml

```yaml
spring:
  application:
    name: loja

server:
  port: 8081

loja:
  nome: Minha Loja
  frete: 15.90
```

### Lendo uma propriedade com @Value

```java
@Component
public class FreteService {

    @Value("${loja.frete}")
    private BigDecimal valorFrete;
}
```

Também podemos definir um valor padrão:

```java
@Value("${loja.taxa:0}")
private BigDecimal taxa;
```

Se `loja.taxa` não estiver configurada, será utilizado `0`.

### Variáveis de ambiente e segredos

```properties
spring.datasource.username=${DB_USERNAME}
spring.datasource.password=${DB_PASSWORD}
```

No ambiente de execução, definimos `DB_USERNAME` e `DB_PASSWORD`.

**Não coloque senhas reais, tokens ou chaves privadas no Git.** Utilize variáveis de ambiente ou um gerenciador de segredos adequado.

## 10. Profiles

Um Profile permite ativar configurações ou componentes diferentes conforme o ambiente. É comum separar:

- `dev`: desenvolvimento local.
- `test`: testes.
- `prod`: produção.

### Arquivos por ambiente

```text
src/main/resources/
├── application.properties
├── application-dev.properties
├── application-test.properties
└── application-prod.properties
```

O arquivo padrão guarda configurações comuns. Os arquivos específicos complementam ou sobrescrevem propriedades quando o Profile correspondente está ativo.

```properties
# application-dev.properties
server.port=8081
```

```properties
# application-prod.properties
server.port=8080
```

Ativando pela variável de ambiente:

```bash
SPRING_PROFILES_ACTIVE=prod
```

Ou pela linha de comando:

```bash
java -jar loja.jar --spring.profiles.active=prod
```

Em geral, é melhor escolher o ambiente no momento da execução, em vez de deixar `prod` fixo no projeto.

### Ativando Beans por Profile

```java
@Service
@Profile("dev")
public class NotificadorConsole implements Notificador {
    public void enviar(String mensagem) {
        System.out.println("[DEV] " + mensagem);
    }
}

@Service
@Profile("prod")
public class NotificadorEmail implements Notificador {
    public void enviar(String mensagem) {
        // Envio real de e-mail
    }
}
```

Com `dev` ativo, o Spring registra o `NotificadorConsole`; com `prod`, registra o `NotificadorEmail`. Se nenhum Profile estiver ativo, nenhuma dessas implementações será registrada. Se outro Bean exigir `Notificador`, a inicialização poderá falhar. Defina um Profile padrão ou uma implementação de fallback quando necessário.

## 11. Autoconfiguração e starters

### O que é autoconfiguração?

A autoconfiguração é um recurso do Spring Boot que tenta configurar automaticamente os componentes necessários com base nas dependências presentes e nas propriedades configuradas.

Por exemplo:

- Ao adicionar o starter web, o Boot configura componentes para uma aplicação web e um servidor embutido.
- Ao adicionar Spring Data JPA e um driver de banco, pode configurar a infraestrutura de persistência.
- Ao adicionar Spring Security, ativa uma configuração de segurança padrão, que pode ser personalizada.

A autoconfiguração segue condições; não é mágica. Podemos substituí-la ou ajustá-la com configurações próprias.

### O que são starters?

Starters são dependências que agrupam outras dependências comuns para determinada funcionalidade.

Exemplos Maven:

```xml
<!-- Aplicações web e APIs REST -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>

<!-- Persistência com JPA -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa</artifactId>
</dependency>

<!-- Segurança -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-security</artifactId>
</dependency>

<!-- Testes -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-test</artifactId>
    <scope>test</scope>
</dependency>
```

Os nomes exatos dos starters podem variar conforme a versão do Spring Boot. Consulte a documentação correspondente à versão do projeto.

Para visualizar decisões da autoconfiguração, execute com `--debug`:

```bash
./mvnw spring-boot:run -Dspring-boot.run.arguments=--debug
```

O relatório de condições mostra quais configurações foram aplicadas e os motivos.

## 12. Inicialização da aplicação

A classe principal normalmente contém o método `main`:

```java
@SpringBootApplication
public class LojaApplication {

    public static void main(String[] args) {
        SpringApplication.run(LojaApplication.class, args);
    }
}
```

O `SpringApplication.run()` inicia o processo de inicialização do Spring Boot.

De forma resumida:

1. A JVM executa `main`.
2. O Spring Boot prepara o ambiente e lê as configurações.
3. O contexto Spring é criado.
4. As configurações e os componentes são identificados.
5. Os Beans e suas dependências são preparados.
6. As autoconfigurações aplicáveis são processadas.
7. Se for uma aplicação web, o servidor embutido é iniciado.
8. A aplicação fica pronta para receber requisições.

```mermaid
flowchart TD
    A[main] --> B[SpringApplication.run]
    B --> C[Preparação do ambiente]
    C --> D[Criação do ApplicationContext]
    D --> E[Registro e configuração dos Beans]
    E --> F[Injeção das dependências]
    F --> G[Inicialização do servidor web]
    G --> H[Aplicação pronta]
```

Se uma dependência obrigatória não puder ser resolvida, uma propriedade estiver inválida ou um Bean falhar ao iniciar, a aplicação pode interromper a inicialização.

## 13. Camadas e fluxo de uma requisição

Em aplicações REST, é comum dividir responsabilidades:

| Camada | Responsabilidade |
|---|---|
| Controller | Recebe a requisição HTTP e monta a resposta. |
| Service | Executa regras de negócio e coordena operações. |
| Repository | Consulta, salva, atualiza e remove dados. |
| Entity | Representa dados persistidos, quando usamos JPA. |
| DTO | Define os dados que entram ou saem da API. |

```mermaid
flowchart TD
    A[Cliente: navegador ou aplicação] -->|HTTP| B[Controller]
    B --> C[Service]
    C --> D[Repository]
    D --> E[(Banco de dados)]
    E --> D
    D --> C
    C --> B
    B -->|HTTP + JSON| A
```

O fluxo é uma convenção arquitetural comum, não uma exigência rígida do Spring. O importante é manter responsabilidades claras.

### Exemplo simples

```java
@RestController
@RequestMapping("/saudacoes")
public class SaudacaoController {

    private final SaudacaoService service;

    public SaudacaoController(SaudacaoService service) {
        this.service = service;
    }

    @GetMapping
    public String saudar() {
        return service.mensagem();
    }
}
```

```java
@Service
public class SaudacaoService {

    public String mensagem() {
        return "Olá! Minha primeira API com Spring.";
    }
}
```

Ao acessar `GET /saudacoes`, o Controller recebe a requisição e chama o Service. O Spring MVC cuida do mapeamento da rota e da resposta HTTP. Esses detalhes serão aprofundados no material de Controllers.

## 14. Anotações fundamentais

| Anotação | Para que serve |
|---|---|
| `@SpringBootApplication` | Configura a aplicação Spring Boot. |
| `@Component` | Registra um componente no container. |
| `@Service` | Marca um componente de serviço. |
| `@Repository` | Marca um componente de persistência. |
| `@Controller` | Define um Controller MVC. |
| `@RestController` | Define um Controller REST. |
| `@Configuration` | Declara uma classe de configuração. |
| `@Bean` | Registra o objeto retornado por um método. |
| `@Autowired` | Solicita injeção de dependência; geralmente dispensável em construtor único. |
| `@Qualifier` | Seleciona um Bean pelo nome/qualificador. |
| `@Primary` | Define a opção preferencial entre Beans compatíveis. |
| `@Profile` | Restringe um Bean a determinados Profiles. |
| `@Value` | Injeta o valor de uma propriedade. |
| `@ConfigurationProperties` | Vincula um grupo de propriedades a um objeto tipado. |
| `@Scope` | Define o escopo do Bean. |
| `@PostConstruct` | Executa após a inicialização e injeção do Bean. |
| `@PreDestroy` | Executa antes da destruição gerenciada do Bean. |

Não é necessário decorar todas agora. O importante é reconhecer o propósito de cada uma.

## 15. @Configuration e @Bean

Nem todo objeto que precisamos utilizar pertence a uma classe que podemos anotar com `@Component`. Às vezes, queremos registrar um objeto de uma biblioteca externa ou configurar sua criação.

```java
@Configuration
public class AppConfig {

    @Bean
    public Clock clock() {
        return Clock.systemDefaultZone();
    }
}
```

O método retorna um objeto que será registrado como Bean. Depois, podemos injetá-lo:

```java
@Service
public class RelatorioService {

    private final Clock clock;

    public RelatorioService(Clock clock) {
        this.clock = clock;
    }
}
```

Essa abordagem é comum para configurar clientes HTTP, conversores e objetos de bibliotecas externas.

## 16. @ConfigurationProperties

`@Value` é prático para poucas propriedades. Quando temos várias configurações relacionadas, `@ConfigurationProperties` costuma ser mais organizado.

No `application.properties`:

```properties
loja.nome=Minha Loja
loja.frete=15.90
loja.pedido-minimo=50.00
```

Podemos criar um record:

```java
@ConfigurationProperties(prefix = "loja")
public record LojaProperties(
    String nome,
    BigDecimal frete,
    BigDecimal pedidoMinimo
) {
}
```

Para registrar essa classe, habilitamos o scan de propriedades:

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class LojaApplication {
    public static void main(String[] args) {
        SpringApplication.run(LojaApplication.class, args);
    }
}
```

Depois, injetamos o objeto:

```java
@Service
public class PedidoService {

    private final LojaProperties properties;

    public PedidoService(LojaProperties properties) {
        this.properties = properties;
    }

    public BigDecimal consultarFrete() {
        return properties.frete();
    }
}
```

A vantagem é reunir configurações relacionadas em um objeto tipado, facilitando organização, manutenção e validação.

## 17. Erros, logs e testes

### Tratamento de erros

Uma aplicação precisa lidar com dados inválidos, registros inexistentes, falhas de comunicação e erros internos.

O Spring permite tratar exceções de forma centralizada com `@ControllerAdvice` e `@ExceptionHandler`.

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    public ResponseEntity<String> tratarArgumentoInvalido(
            IllegalArgumentException exception) {

        return ResponseEntity
            .badRequest()
            .body(exception.getMessage());
    }
}
```

Esse exemplo trata `IllegalArgumentException` durante o processamento de requisições. O estudo de exceções HTTP e respostas padronizadas será aprofundado em material próprio.

### Logs

Logs registram informações importantes sobre o funcionamento da aplicação. Em vez de usar `System.out.println()` no código real, normalmente utilizamos uma API de logging.

```java
private static final Logger log =
    LoggerFactory.getLogger(PedidoService.class);

public void processarPedido() {
    log.info("Iniciando processamento do pedido");
}
```

Níveis comuns:

- `TRACE`: detalhes muito específicos.
- `DEBUG`: informações úteis durante o desenvolvimento.
- `INFO`: acontecimentos normais e relevantes.
- `WARN`: situações inesperadas que não interrompem necessariamente a execução.
- `ERROR`: falhas que precisam de atenção.

Não registre senhas, tokens ou dados pessoais sensíveis nos logs.

### Testes

- **Teste unitário:** testa uma classe isoladamente, sem precisar iniciar o Spring.
- **Teste de integração:** verifica a interação entre componentes reais.
- **Teste de contexto:** verifica se o contexto Spring consegue iniciar.

Teste unitário simples:

```java
class CalculadoraServiceTest {

    @Test
    void deveSomarDoisValores() {
        CalculadoraService service = new CalculadoraService();

        int resultado = service.somar(2, 3);

        assertEquals(5, resultado);
    }
}
```

Teste carregando o contexto:

```java
@SpringBootTest
class LojaApplicationTest {

    @Test
    void contextoDeveIniciar() {
    }
}
```

`@SpringBootTest` carrega o contexto da aplicação e costuma ser mais abrangente e lento do que um teste unitário. Os dois tipos se complementam.

## 18. Dez exemplos práticos

Os exemplos abaixo são pequenos exercícios de leitura e aplicação dos conceitos.

### 1 — Criar um componente

```java
@Component
public class GeradorCodigo {
    public String gerar() {
        return UUID.randomUUID().toString();
    }
}
```

O Spring pode registrar essa classe como Bean por meio do component scan.

### 2 — Injetar uma dependência pelo construtor

```java
@Service
public class CodigoService {

    private final GeradorCodigo gerador;

    public CodigoService(GeradorCodigo gerador) {
        this.gerador = gerador;
    }

    public String novoCodigo() {
        return gerador.gerar();
    }
}
```

O Service recebe o Bean sem precisar criá-lo com `new`.

### 3 — Criar um Bean com @Bean

```java
@Configuration
public class Configuracao {

    @Bean
    public Locale localePadrao() {
        return Locale.forLanguageTag("pt-BR");
    }
}
```

O objeto retornado pelo método é gerenciado pelo container.

### 4 — Escolher uma implementação com @Primary

```java
@Component
@Primary
public class PagamentoPix implements Pagamento {
    public void pagar() {
        System.out.println("Pagamento via Pix");
    }
}
```

Quando houver mais de um Bean do tipo `Pagamento`, esse será o escolhido por padrão, salvo um qualificador mais específico.

### 5 — Escolher uma implementação com @Qualifier

```java
public CompraService(
        @Qualifier("pagamentoCartao") Pagamento pagamento) {
    this.pagamento = pagamento;
}
```

O qualificador permite selecionar a implementação desejada.

### 6 — Ler uma propriedade com @Value

```properties
aplicacao.nome=Sistema de Vendas
```

```java
@Component
public class AplicacaoInfo {

    @Value("${aplicacao.nome}")
    private String nome;
}
```

O valor é obtido das configurações da aplicação.

### 7 — Usar um Profile

```java
@Component
@Profile("dev")
public class DadosDesenvolvimento {
}
```

Esse Bean só será registrado quando o Profile `dev` estiver ativo.

### 8 — Executar uma ação após a inicialização

```java
@Component
public class VerificadorInicializacao {

    @PostConstruct
    public void verificar() {
        System.out.println("Aplicação preparada");
    }
}
```

O método executa depois da construção e injeção do Bean.

### 9 — Criar um endpoint REST

```java
@RestController
@RequestMapping("/status")
public class StatusController {

    @GetMapping
    public Map<String, String> status() {
        return Map.of("situacao", "online");
    }
}
```

O Spring MVC mapeia a rota e converte o retorno para JSON.

### 10 — Criar um teste unitário

```java
class DescontoServiceTest {

    @Test
    void deveAplicarDezPorCentoDeDesconto() {
        DescontoService service = new DescontoService();

        BigDecimal resultado = service.aplicar(
            new BigDecimal("100.00")
        );

        assertEquals(new BigDecimal("90.00"), resultado);
    }
}
```

O teste cria a classe diretamente e não precisa iniciar o contexto Spring.

## 19. Erros comuns

| Erro | Possível causa | Como investigar |
|---|---|---|
| `NoSuchBeanDefinitionException` | O container não encontrou o Bean solicitado. | Confira anotações, component scan e configurações. |
| `NoUniqueBeanDefinitionException` | Existem vários Beans compatíveis. | Utilize `@Primary` ou `@Qualifier`. |
| Dependência `null` | Objeto criado manualmente ou dependência não injetada. | Verifique se o objeto é gerenciado e prefira construtor. |
| Aplicação não inicia | Bean falhou, propriedade inválida ou dependência ausente. | Leia a causa raiz no stack trace. |
| Controller não é encontrado | Pacote fora do component scan ou mapeamento incorreto. | Confira localização da classe principal e rota. |
| Propriedade não encontrada | Nome incorreto ou configuração não carregada. | Confira nome, arquivo e Profile ativo. |
| Conflito entre implementações | Mais de um Bean atende ao mesmo tipo. | Defina a implementação desejada. |
| Dependência circular | Beans dependem uns dos outros em ciclo. | Reavalie responsabilidades e extraia uma dependência comum. |
| Dados de usuários se misturam | Estado mutável guardado em Bean Singleton. | Não mantenha dados de requisição em atributos compartilhados. |
| Teste falha ao carregar contexto | Configuração ou Bean necessário não está disponível. | Confira Profiles, dependências e configurações de teste. |

## 20. O que estudar depois?

Depois de entender os fundamentos, uma sequência recomendada para começar a desenvolver APIs com Spring Boot é:

1. **Spring MVC e Controllers:** rotas, métodos HTTP, parâmetros, status HTTP e `ResponseEntity`.
2. **DTOs:** separar os dados da API das entidades internas.
3. **Services:** organizar regras de negócio e responsabilidades.
4. **Entities e JPA:** mapear objetos Java para tabelas.
5. **Repositories:** realizar operações de persistência com Spring Data JPA.
6. **Validação:** validar dados recebidos pela API.
7. **Tratamento de exceções:** padronizar respostas de erro.
8. **Banco de dados e migrations:** configurar PostgreSQL ou outro banco e versionar o esquema.
9. **Spring Security:** autenticação, autorização e proteção de endpoints.
10. **Testes:** testar regras, Controllers, persistência e integração.

### Checklist: estou pronto para começar?

- [ ] Sei explicar a diferença entre Spring Framework e Spring Boot.
- [ ] Entendo o que são IoC e injeção de dependência.
- [ ] Sei o que é um Bean e para que servem `@Component`, `@Service` e `@Repository`.
- [ ] Entendo por que a injeção pelo construtor é recomendada.
- [ ] Sei o que é o `ApplicationContext`.
- [ ] Entendo o escopo Singleton e por que evitar estado mutável em Services.
- [ ] Sei onde ficam as configurações da aplicação.
- [ ] Entendo como Profiles separam ambientes.
- [ ] Sei o que são starters e autoconfiguração.
- [ ] Consigo explicar como uma requisição percorre Controller, Service e Repository.

Não precisa dominar cada detalhe para avançar. O objetivo é reconhecer os conceitos e aprofundá-los conforme aparecerem nos projetos.

## Referências

- [Documentação oficial do Spring Framework](https://docs.spring.io/spring-framework/reference/)
- [Documentação oficial do Spring Boot](https://docs.spring.io/spring-boot/reference/)
- [Spring Guides — tutoriais oficiais](https://spring.io/guides)
- [Spring Initializr — criação de projetos](https://start.spring.io/)
- [Baeldung — Spring Framework](https://www.baeldung.com/spring-tutorial)

---

<p align="center">
  <i>Entenda os fundamentos antes de decorar as anotações. O Spring fica muito mais simples quando você entende o que acontece por trás delas.</i>
</p>

<img width="100%" alt="Rodapé" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />
