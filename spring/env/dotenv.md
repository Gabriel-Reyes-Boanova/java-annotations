# Variáveis de Ambiente e Arquivos `.env` (dotenv)

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![spring-dotenv](https://img.shields.io/badge/spring--dotenv-5.x-6DB33F)
![dotenv-java](https://img.shields.io/badge/dotenv--java-3.x-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

## Sumário

- [O problema que o `.env` resolve](#o-problema-que-o-env-resolve)
- [Variáveis de ambiente em 2 minutos](#variáveis-de-ambiente-em-2-minutos)
- [O formato do arquivo `.env`](#o-formato-do-arquivo-env)
- [Quem vence quando o valor aparece em vários lugares](#quem-vence-quando-o-valor-aparece-em-vários-lugares)
- [Visão geral das opções](#visão-geral-das-opções)
- [Opção 1: Spring Boot nativo (sem dependência)](#opção-1-spring-boot-nativo-sem-dependência)
- [Opção 2: spring-dotenv](#opção-2-spring-dotenv)
- [Opção 3: dotenv-java](#opção-3-dotenv-java)
- [Opção 4: IDE e ferramentas de build](#opção-4-ide-e-ferramentas-de-build)
- [Opção 5: Docker e Docker Compose](#opção-5-docker-e-docker-compose)
- [Lendo as variáveis no código](#lendo-as-variáveis-no-código)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Vários ambientes: dev, teste e produção](#vários-ambientes-dev-teste-e-produção)
- [Segurança](#segurança)
- [Testes e CI](#testes-e-ci)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O problema que o `.env` resolve

Toda aplicação precisa de valores que **mudam conforme o ambiente** ou que **não podem ficar públicos**: senha do banco, chave do JWT, token de API, endereço do Redis. Escrever isso direto no `application.yml` cria dois problemas.

| Problema | Consequência |
|---|---|
| O segredo vai para o Git | Qualquer pessoa com acesso ao repositório (ou ao histórico) vê a senha |
| O mesmo arquivo serve para todos os ambientes | Para trocar um valor é preciso editar e recompilar o projeto |

A solução é a regra número 3 dos [Twelve-Factor Apps](https://12factor.net/pt_br/config): **guardar a configuração no ambiente**, fora do código. O arquivo `.env` é a forma prática de fazer isso na máquina de desenvolvimento.

```mermaid
flowchart LR
    A[".env<br/>(só na sua máquina)"] --> B["Biblioteca ou<br/>Spring Boot"]
    B --> C["application.yml<br/>usa ${DB_PASSWORD}"]
    C --> D["Aplicação rodando"]
    E["Servidor de produção<br/>variáveis reais"] -.->|"substitui o .env"| B
```

> [!IMPORTANT]
> O `.env` é uma **conveniência de desenvolvimento**. Em produção, as variáveis devem vir do próprio ambiente (servidor, contêiner, gerenciador de segredos), e o arquivo não deve ser enviado junto com a aplicação.

---

## Variáveis de ambiente em 2 minutos

Uma **variável de ambiente** é um par nome-valor que o sistema operacional entrega a cada processo que ele inicia.

```bash
# Linux e macOS
export DB_PASSWORD=minha-senha
echo $DB_PASSWORD

# Windows (PowerShell)
$env:DB_PASSWORD = "minha-senha"
echo $env:DB_PASSWORD
```

Em Java:

```java
String senha = System.getenv("DB_PASSWORD");        // null se não existir
Map<String, String> todas = System.getenv();
```

O problema do dia a dia: definir 10 variáveis no terminal toda vez que abrir o projeto é chato e fácil de errar. O arquivo `.env` guarda essas variáveis em um só lugar, e uma biblioteca (ou o próprio Spring) as carrega ao iniciar.

### Variáveis de ambiente e o Spring Boot

O Spring Boot já converte nomes de variáveis de ambiente em propriedades, sem nenhuma biblioteca. Isso se chama **relaxed binding**:

| Propriedade | Variável de ambiente equivalente |
|---|---|
| `spring.datasource.url` | `SPRING_DATASOURCE_URL` |
| `spring.data.redis.password` | `SPRING_DATA_REDIS_PASSWORD` |
| `server.port` | `SERVER_PORT` |
| `app.jwt.secret` | `APP_JWT_SECRET` |

Regra: letras maiúsculas, pontos e hifens viram `_`. Por isso, em produção, basta exportar `SPRING_DATASOURCE_PASSWORD` para trocar a senha do banco, sem tocar em arquivo algum.

---

## O formato do arquivo `.env`

```dotenv
# Comentário em linha própria
DB_HOST=localhost
DB_PORT=5432
DB_USER=loja_user
DB_PASSWORD=troque-esta-senha

# Valores com espaço ou caracteres especiais: use aspas
MAIL_FROM="Loja Exemplo <contato@exemplo.com>"
SENHA_COM_HASH="abc#123"
```

| Regra | Detalhe |
|---|---|
| Formato | `NOME=valor`, um por linha |
| Espaços | Sem espaços ao redor do `=` |
| Nomes | Convenção: `MAIUSCULAS_COM_UNDERSCORE` |
| Comentários | Linhas que começam com `#` |
| Valores com `#` ou espaços | Coloque entre aspas |
| Tipos | Tudo é texto; o Spring converte (`"2h"` vira `Duration`, `"5432"` vira `int`) |
| Nome do arquivo | `.env` (começa com ponto, por isso fica oculto em alguns sistemas) |

> [!NOTE]
> O formato exato (aspas, comentários no fim da linha, `export` no começo) **varia entre as ferramentas**: o `dotenv-java`, o Docker Compose e o importador de `.properties` do Spring Boot não interpretam tudo igual. Para o arquivo funcionar em todas, mantenha-o simples: `NOME=valor`, comentários em linha própria e aspas só quando necessário.

### O arquivo `.env.example`

Como o `.env` real **não vai para o Git**, o repositório leva um arquivo-modelo **sem segredos** que documenta quais variáveis existem:

```dotenv
# .env.example  (este SIM vai para o Git)
DB_HOST=localhost
DB_PORT=5432
DB_NAME=loja
DB_USER=
DB_PASSWORD=

JWT_SECRET=
JWT_EXPIRATION=2h

REDIS_HOST=localhost
REDIS_PASSWORD=
```

Quem clonar o projeto faz `cp .env.example .env` e preenche os valores.

---

## Quem vence quando o valor aparece em vários lugares

O mesmo nome pode estar definido em vários lugares. Do mais forte para o mais fraco:

```mermaid
flowchart TD
    A["1. Argumentos de linha de comando<br/>--server.port=9000"] --> B["2. Propriedades de sistema<br/>-Dserver.port=9000"]
    B --> C["3. Variáveis de ambiente do sistema<br/>SERVER_PORT=9000"]
    C --> D["4. Arquivos .env<br/>(spring-dotenv, dotenv-java)"]
    D --> E["5. Arquivos de configuração<br/>application.yml, application.properties"]
```

| Regra prática | Por que importa |
|---|---|
| **A variável real do sistema sempre ganha do `.env`** | Em produção você define a variável de verdade e o arquivo (se existir) é ignorado |
| Valor padrão no `application.yml` (`${VAR:padrao}`) só vale se nada acima definir a variável | Serve de rede de segurança para valores não sensíveis |
| Argumentos de linha de comando ganham de tudo | Útil para um ajuste pontual (`--server.port=9000`) |

> [!NOTE]
> O que é garantido em todas as opções é que **variáveis reais do sistema vencem o `.env`**. A posição exata do `.env` frente ao `application.yml` pode variar conforme a ferramenta; por isso o jeito mais previsível é usar o `.env` por meio de placeholders (`${VAR}`), em que essa disputa nem existe.

> [!TIP]
> Quando um valor "não muda mesmo eu editando o `.env`", a causa quase sempre é uma variável do sistema ou um argumento do IDE com o mesmo nome, vencendo o arquivo. No Spring Boot, o endpoint `/actuator/env` mostra de onde cada propriedade veio.

---

## Visão geral das opções

Há várias formas de carregar um `.env` em um projeto Java. Todas servem ao mesmo objetivo.

| Opção | Dependência | Quando usar |
|---|---|---|
| **1. Spring Boot nativo** (`spring.config.import`) | Nenhuma | Projeto Spring Boot, caso mais simples |
| **2. spring-dotenv** | `me.paulschwarz:springboot3-dotenv` ou `springboot4-dotenv` | Projeto Spring Boot, quer `.env` "de verdade" com relaxed binding |
| **3. dotenv-java** | `io.github.cdimascio:dotenv-java` | Java puro (sem Spring), scripts, ferramentas, testes |
| **4. IDE e build** | Plugin do IDE ou do Gradle | Carregar o `.env` só na hora de rodar pelo IDE |
| **5. Docker e Compose** | Nenhuma (recurso do Docker) | Rodar a aplicação e os serviços em contêineres |
| **Produção** | Recursos da plataforma | Segredos de verdade: variáveis do servidor, Docker/Kubernetes secrets, cofres de segredos |

As duas bibliotecas se relacionam: o **spring-dotenv** é uma camada fina que usa o **dotenv-java** por baixo e o transforma em uma fonte de propriedades do Spring.

```mermaid
flowchart LR
    A["dotenv-java<br/>lê e interpreta o .env"] --> B["spring-dotenv<br/>transforma em PropertySource"]
    B --> C["Spring Boot<br/>@Value, @ConfigurationProperties"]
```

---

## Opção 1: Spring Boot nativo (sem dependência)

Desde o Spring Boot 2.4, qualquer arquivo pode ser importado como configuração com `spring.config.import`. Como o `.env` não tem extensão, indica-se o formato entre colchetes:

```yaml
# application.yml
spring:
  config:
    import: optional:file:.env[.properties]
```

| Trecho | Significado |
|---|---|
| `optional:` | Se o arquivo não existir, a aplicação inicia normalmente (essencial para produção) |
| `file:.env` | Caminho relativo ao **diretório de trabalho** da aplicação |
| `[.properties]` | Interpretar o conteúdo como arquivo `.properties` (`CHAVE=valor`) |

Depois, use as chaves com placeholders:

```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME}
    username: ${DB_USER}
    password: ${DB_PASSWORD}
```

### Limitações

| Limitação | Detalhe |
|---|---|
| As chaves entram **como estão** | `DB_PASSWORD` vira a propriedade `DB_PASSWORD`. Use `${DB_PASSWORD}` no YAML; não espere que `SPRING_DATASOURCE_PASSWORD` no `.env` configure `spring.datasource.password` automaticamente |
| Formato `.properties` | Aspas **não são removidas** e comentários no fim da linha viram parte do valor |
| Sem relaxed binding no arquivo | Só funcionam as chaves escritas exatamente como o Spring espera (por exemplo, `spring.datasource.password=...`) |

> [!TIP]
> Para o caso mais simples, é uma ótima escolha: nenhuma biblioteca a mais para manter. Se você precisa de variáveis no estilo `SPRING_DATASOURCE_URL` dentro do `.env`, passe para a opção 2.

---

## Opção 2: spring-dotenv

O **spring-dotenv** (`me.paulschwarz`) lê o `.env` e o registra como uma fonte de propriedades do Spring **antes** de o contexto da aplicação ficar pronto. Ele usa o `dotenv-java` por baixo.

### Qual módulo escolher

A biblioteca publica um módulo por versão do Spring:

| Seu projeto | Artefato |
|---|---|
| Spring Boot 4 | `me.paulschwarz:springboot4-dotenv` |
| Spring Boot 3 | `me.paulschwarz:springboot3-dotenv` |
| Spring Framework puro (sem Boot) | `me.paulschwarz:spring-dotenv` |

Há também o `spring-dotenv-bom`, que mantém as versões alinhadas. A última versão que conferi foi a **5.1.0**; confira a mais recente no Maven Central.

> [!WARNING]
> Muitos tutoriais antigos usam `me.paulschwarz:spring-dotenv:2.x` ou `3.x` com um único artefato. Em projetos novos com Boot 3 ou 4, use o módulo específico da sua versão.

### Instalação

**Maven**

```xml
<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>me.paulschwarz</groupId>
            <artifactId>spring-dotenv-bom</artifactId>
            <version>5.1.0</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>me.paulschwarz</groupId>
        <artifactId>springboot4-dotenv</artifactId>      <!-- ou springboot3-dotenv -->
        <optional>true</optional>
    </dependency>
</dependencies>
```

**Gradle (Kotlin DSL)**

```kotlin
dependencies {
    implementation(platform("me.paulschwarz:spring-dotenv-bom:5.1.0"))
    developmentOnly("me.paulschwarz:springboot4-dotenv")     // ou springboot3-dotenv
}
```

> [!NOTE]
> O `<optional>true</optional>` do Maven **não** tira a biblioteca do JAR final; ele só impede que ela seja repassada a projetos que dependam do seu. No Gradle, `developmentOnly` exclui a biblioteca do pacote executável. Em qualquer caso o risco é pequeno: sem arquivo `.env` no servidor, a biblioteca simplesmente não carrega nada.

### Como usar

Não é preciso código. Crie o `.env` na raiz do projeto e use as variáveis:

```dotenv
# .env
DB_PASSWORD=troque-esta-senha
```

```yaml
# application.yml
spring:
  datasource:
    password: ${DB_PASSWORD}
```

### Relaxed binding também no `.env`

Nos módulos para Boot 3 e 4, as entradas do `.env` passam pelo relaxed binding do Spring. Isso permite escrever, direto no `.env`, os nomes que o Spring Boot já entende:

```dotenv
SPRING_DATASOURCE_URL=jdbc:postgresql://localhost:5432/loja
SPRING_DATASOURCE_USERNAME=loja_user
SPRING_DATASOURCE_PASSWORD=troque-esta-senha
SERVER_PORT=8081
```

Neste caso o `application.yml` nem precisa de placeholders: o Spring enxerga `SPRING_DATASOURCE_PASSWORD` como `spring.datasource.password`, exatamente como faria com uma variável real do sistema.

### Opções de configuração

Todas são opcionais, e os padrões são bons. Podem ser definidas como propriedade de sistema (`-D...`) ou como variável de ambiente:

| Propriedade de sistema | Variável de ambiente | Padrão | Para que serve |
|---|---|---|---|
| `springdotenv.enabled` | `SPRINGDOTENV_ENABLED` | `true` | Liga ou desliga a biblioteca |
| `springdotenv.directory` | `SPRINGDOTENV_DIRECTORY` | diretório de trabalho | Pasta onde procurar o arquivo |
| `springdotenv.filename` | `SPRINGDOTENV_FILENAME` | `.env` | Nome do arquivo (`.env.dev`, `dev.env`...) |
| `springdotenv.ignoreIfMalformed` | `SPRINGDOTENV_IGNORE_IF_MALFORMED` | `false` | Ignora linhas mal formadas em vez de falhar |
| `springdotenv.ignoreIfMissing` | `SPRINGDOTENV_IGNORE_IF_MISSING` | `true` | Se `false`, falha quando o arquivo não existe |
| `springdotenv.exportToSystemProperties` | `SPRINGDOTENV_EXPORT_TO_SYSTEM_PROPERTIES` | `false` | Copia as entradas do `.env` para as propriedades de sistema da JVM |

```bash
# Usar outro arquivo
java -Dspringdotenv.filename=.env.dev -jar app.jar

# Falhar se o .env estiver faltando (útil para detectar erro de configuração)
SPRINGDOTENV_IGNORE_IF_MISSING=false ./mvnw spring-boot:run
```

> [!NOTE]
> Versões antigas da biblioteca (anteriores à 4) configuravam essas opções em um arquivo `.env.properties`, e as versões 2.x exigiam o prefixo `env.` nas propriedades. Se você encontrar isso em um tutorial, é a forma antiga.

---

## Opção 3: dotenv-java

O **dotenv-java** (`io.github.cdimascio`) é a biblioteca base: sem dependências, Java puro, sem Spring. Ela lê o `.env` e entrega os valores por uma API simples.

```xml
<dependency>
    <groupId>io.github.cdimascio</groupId>
    <artifactId>dotenv-java</artifactId>
    <version>3.2.0</version>
</dependency>
```

```groovy
implementation 'io.github.cdimascio:dotenv-java:3.2.0'
```

> [!NOTE]
> O artefato antigo se chamava `java-dotenv`. O nome atual é **`dotenv-java`**. Confira a versão mais recente no Maven Central.

### Uso básico

```java
import io.github.cdimascio.dotenv.Dotenv;

public class Main {
    public static void main(String[] args) {
        Dotenv dotenv = Dotenv.load();                          // lê o .env do diretório atual

        String host = dotenv.get("DB_HOST");                    // null se não existir
        String porta = dotenv.get("DB_PORT", "5432");           // com valor padrão
    }
}
```

`Dotenv.get(...)` consulta o `.env` **e** as variáveis do sistema, e o sistema tem prioridade.

### Configurando

```java
Dotenv dotenv = Dotenv.configure()
        .directory("./config")        // pasta do arquivo (padrão: diretório atual)
        .filename(".env.dev")         // nome do arquivo (padrão: .env)
        .ignoreIfMissing()            // não falha se o arquivo não existir
        .ignoreIfMalformed()          // ignora linhas inválidas
        .systemProperties()           // também copia as entradas para System.getProperty
        .load();
```

| Método | Efeito |
|---|---|
| `directory(...)` | Procura o arquivo primeiro no sistema de arquivos, depois no classpath |
| `filename(...)` | Usa outro nome de arquivo |
| `ignoreIfMissing()` | Sem arquivo, usa só as variáveis do sistema |
| `ignoreIfMalformed()` | Pula linhas com formato inválido em vez de lançar exceção |
| `systemProperties()` | Disponibiliza também como `System.getProperty(...)` |
| `entries()` | Lista todas as entradas carregadas |

### Uma classe de configuração para Java puro

```java
public final class Config {

    private static final Dotenv DOTENV = Dotenv.configure().ignoreIfMissing().load();

    private Config() { }

    public static String obrigatoria(String nome) {
        String valor = DOTENV.get(nome);
        if (valor == null || valor.isBlank()) {
            throw new IllegalStateException("Variável obrigatória ausente: " + nome);
        }
        return valor;
    }

    public static String opcional(String nome, String padrao) {
        return DOTENV.get(nome, padrao);
    }
}
```

### Usando o dotenv-java dentro de um projeto Spring

É possível, sem o spring-dotenv, carregar o `.env` para as propriedades de sistema antes de iniciar o Spring:

```java
@SpringBootApplication
public class LojaApplication {

    public static void main(String[] args) {
        Dotenv.configure().ignoreIfMissing().systemProperties().load();   // antes do Spring
        SpringApplication.run(LojaApplication.class, args);
    }
}
```

Funciona, mas o spring-dotenv faz o mesmo sem código e com relaxed binding. Esta forma é útil só quando você não quer adicionar a segunda biblioteca.

---

## Opção 4: IDE e ferramentas de build

Muitas vezes o `.env` só é necessário quando você aperta o botão "Run" no IDE. Nesse caso nem é preciso biblioteca no projeto.

| Ferramenta | Como carregar o `.env` |
|---|---|
| **VS Code** (Extension Pack for Java) | No `launch.json`, a propriedade `"envFile": "${workspaceFolder}/.env"` |
| **IntelliJ IDEA** | Plugin **EnvFile** na configuração de execução. Versões recentes também permitem carregar arquivos `.env` pela própria tela de variáveis de ambiente (confira na sua versão) |
| **Eclipse / STS** | Aba *Environment* da configuração de execução; é preciso adicionar as variáveis manualmente ou usar o spring-dotenv |
| **Gradle** | Plugin da comunidade **Gradle Dotenv Plugin** (`co.uzzu.dotenv.gradle`), que expõe o `.env` ao script de build e às tarefas `run` e `test` |
| **Maven** | Não há um plugin consagrado; o caminho comum é usar `spring.config.import` ou o spring-dotenv |

```jsonc
// .vscode/launch.json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "java",
      "name": "Loja",
      "request": "launch",
      "mainClass": "com.exemplo.loja.LojaApplication",
      "envFile": "${workspaceFolder}/.env"
    }
  ]
}
```

> [!NOTE]
> Carregar o `.env` pelo IDE só vale para execuções iniciadas por ele. Quem rodar `./mvnw spring-boot:run` no terminal não terá as variáveis, a não ser que use uma das opções 1 a 3. Por isso, para um projeto compartilhado em equipe, a solução dentro do projeto (opção 1 ou 2) é mais previsível.

---

## Opção 5: Docker e Docker Compose

Os contêineres têm duas formas de receber um `.env`, e é fácil confundi-las.

| Recurso | O que faz |
|---|---|
| Arquivo `.env` ao lado do `compose.yaml` | O Compose o lê automaticamente para **substituir `${VARIAVEL}` dentro do próprio `compose.yaml`** |
| `env_file: .env` em um serviço | Passa todas as variáveis do arquivo **para dentro do contêiner** |
| `docker run --env-file .env` | O equivalente de `env_file` para o comando `docker run` |

```yaml
# compose.yaml
services:
  db:
    image: postgres:17-alpine
    environment:
      POSTGRES_DB: ${DB_NAME}                 # substituição pelo .env
      POSTGRES_USER: ${DB_USER}
      POSTGRES_PASSWORD: ${DB_PASSWORD}
    ports:
      - "5432:5432"

  redis:
    image: redis:8-alpine
    command: ["redis-server", "--requirepass", "${REDIS_PASSWORD}"]

  api:
    build: .
    env_file: .env                            # entrega as variáveis à aplicação
    environment:
      DB_HOST: db                             # dentro da rede do Compose, o host é o nome do serviço
      REDIS_HOST: redis
    depends_on:
      - db
      - redis
    ports:
      - "8080:8080"
```

O mesmo `.env` alimenta o banco, o Redis e a API, então a senha só é escrita em um lugar.

| Ponto de atenção | Detalhe |
|---|---|
| `environment` ganha de `env_file` | `DB_HOST: db` acima sobrescreve o `DB_HOST=localhost` do arquivo, o que é exatamente o desejado dentro do Compose |
| `localhost` dentro do contêiner | Aponta para o **próprio contêiner**, não para a sua máquina. Use o nome do serviço (`db`, `redis`) |
| O `.env` não entra na imagem | Não faça `COPY .env` no Dockerfile; passe as variáveis em tempo de execução |

```dockerfile
# Dockerfile: sem nenhuma referência ao .env
FROM eclipse-temurin:21-jre
COPY target/app.jar /app/app.jar
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
```

```text
# .dockerignore
.env
.env.*
!.env.example
```

---

## Lendo as variáveis no código

Qualquer uma das opções acima resulta no mesmo: os valores ficam disponíveis como **propriedades do Spring**. A leitura no código é a mesma de sempre.

### 1. Placeholder no `application.yml` (recomendado)

```yaml
spring:
  datasource:
    password: ${DB_PASSWORD}                  # obrigatória: sem valor, a aplicação não sobe
server:
  port: ${PORT:8080}                          # opcional: 8080 se não existir
```

| Sintaxe | Comportamento |
|---|---|
| `${VAR}` | Obrigatória. Se faltar, falha com `Could not resolve placeholder 'VAR'` |
| `${VAR:padrao}` | Usa `padrao` se a variável não existir |
| `${VAR:}` | Usa texto vazio se não existir |

> [!TIP]
> Dê valor padrão só a configurações **não sensíveis** (porta, host local). Para senhas e chaves, **não** coloque padrão: é melhor a aplicação falhar ao iniciar do que subir com uma senha fraca.

### 2. `@ConfigurationProperties` com validação (o mais robusto)

```java
@ConfigurationProperties(prefix = "app.jwt")
@Validated
public record JwtProperties(
        @NotBlank @Size(min = 32, message = "o segredo precisa ter pelo menos 32 caracteres") String secret,
        @NotNull Duration expiration) { }
```

```java
@SpringBootApplication
@ConfigurationPropertiesScan
public class LojaApplication { ... }
```

```yaml
app:
  jwt:
    secret: ${JWT_SECRET}
    expiration: ${JWT_EXPIRATION:2h}
```

```java
@Service
@RequiredArgsConstructor
public class JwtService {

    private final JwtProperties props;       // injeção por construtor

    public Instant expiraEm() {
        return Instant.now().plus(props.expiration());
    }
}
```

| Vantagem | Explicação |
|---|---|
| Falha rápida | Segredo ausente ou curto demais derruba a aplicação **na inicialização**, com mensagem clara |
| Tipagem | `2h` vira `Duration`, `5432` vira `int`, sem conversão manual |
| Centralização | Todas as configurações de um assunto ficam em um único tipo |

> [!NOTE]
> A validação (`@Validated`, `@NotBlank`) precisa do `spring-boot-starter-validation`. Veja o guia de Validation deste repositório.

### 3. `@Value` (para um valor isolado)

```java
@Value("${app.mail.remetente}")
private String remetente;

@Value("${app.mail.timeout:5s}")
private Duration timeout;
```

### 4. `Environment` (leitura programática)

```java
@Component
@RequiredArgsConstructor
public class Diagnostico {

    private final Environment env;

    public void verificar() {
        String perfil = env.getProperty("spring.profiles.active", "default");
        boolean temSegredo = env.getProperty("app.jwt.secret") != null;     // nunca registre o valor!
    }
}
```

| Forma | Quando usar |
|---|---|
| `${...}` no YAML | Sempre que possível; é o ponto de entrada de todas |
| `@ConfigurationProperties` | Grupos de configuração (JWT, e-mail, integrações) |
| `@Value` | Um valor solto e simples |
| `Environment` | Leitura dinâmica ou verificações |

---

## Exemplo completo explicado

Uma API de loja com PostgreSQL, Redis e JWT, rodando localmente com o `.env` e em produção com variáveis reais.

### Estrutura do projeto

```text
loja/
├── .env                      (local, NÃO vai para o Git)
├── .env.example              (modelo, vai para o Git)
├── .gitignore
├── .dockerignore
├── compose.yaml
├── pom.xml
└── src/main/
    ├── java/com/exemplo/loja/
    │   ├── LojaApplication.java
    │   └── config/JwtProperties.java
    └── resources/
        └── application.yml
```

### `.gitignore`

```text
# Configuração local e segredos
.env
.env.*
!.env.example
```

A terceira linha é uma exceção: ignora todos os `.env.*`, **menos** o `.env.example`.

### `.env`

```dotenv
DB_HOST=localhost
DB_PORT=5432
DB_NAME=loja
DB_USER=loja_user
DB_PASSWORD=senha-local-123

JWT_SECRET=um-segredo-local-com-no-minimo-32-caracteres
JWT_EXPIRATION=2h

REDIS_HOST=localhost
REDIS_PASSWORD=dev123
```

### `application.yml`

```yaml
spring:
  datasource:
    url: jdbc:postgresql://${DB_HOST:localhost}:${DB_PORT:5432}/${DB_NAME}
    username: ${DB_USER}
    password: ${DB_PASSWORD}

  data:
    redis:
      host: ${REDIS_HOST:localhost}
      password: ${REDIS_PASSWORD:}

app:
  jwt:
    secret: ${JWT_SECRET}
    expiration: ${JWT_EXPIRATION:2h}
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `${DB_NAME}` sem padrão | Obrigatória: sem ela, a aplicação não inicia |
| `${DB_HOST:localhost}` | Host local por padrão; em produção basta definir `DB_HOST` |
| `${REDIS_PASSWORD:}` | Redis sem senha é aceitável localmente (padrão vazio) |
| `${JWT_SECRET}` sem padrão | Obrigatória, e o `@Size(min = 32)` do `JwtProperties` ainda valida o tamanho |
| `${JWT_EXPIRATION:2h}` | Valor padrão seguro; o Spring converte `2h` em `Duration` |
| `.env` na raiz | Lido ao rodar a aplicação com o spring-dotenv (ou com `spring.config.import`) |

### Escolhendo a forma de carregar

| Você quer... | Use |
|---|---|
| Zero dependências, só placeholders | Opção 1: acrescente `spring.config.import: optional:file:.env[.properties]` |
| Nomes no estilo `SPRING_DATASOURCE_URL` dentro do `.env` | Opção 2: `springboot3-dotenv` ou `springboot4-dotenv` |
| Rodar a API e o banco juntos em contêineres | Opção 5: `compose.yaml` com `env_file` |

### Em produção

Nenhum arquivo `.env` é enviado ao servidor. As mesmas variáveis são definidas pela plataforma:

```bash
# Exemplo: unidade systemd em uma VM
# /etc/loja/loja.env  (permissão 600, dono = usuário do serviço)
DB_HOST=10.0.0.12
DB_NAME=loja
DB_USER=loja_user
DB_PASSWORD=<senha-forte-de-producao>
JWT_SECRET=<segredo-forte-de-producao>
REDIS_HOST=10.0.0.13
REDIS_PASSWORD=<senha-do-redis>
```

```ini
# /etc/systemd/system/loja.service
[Service]
EnvironmentFile=/etc/loja/loja.env
ExecStart=/usr/bin/java -jar /opt/loja/app.jar
User=loja
```

O `application.yml` é **idêntico** em desenvolvimento e em produção. Só a origem das variáveis muda.

---

## Vários ambientes: dev, teste e produção

| Abordagem | Como funciona | Quando usar |
|---|---|---|
| **Um `.env` por máquina** | Cada pessoa e cada servidor tem o seu | O caso mais comum e mais simples |
| **Arquivos por ambiente** | `.env.dev`, `.env.staging`, escolhidos com `springdotenv.filename` | Quando alterna ambientes na mesma máquina |
| **Perfis do Spring** | `application-dev.yml`, `application-prod.yml` para o que **não é segredo** | Configurações que mudam por ambiente (nível de log, URLs públicas) |

```bash
java -Dspringdotenv.filename=.env.staging -Dspring.profiles.active=staging -jar app.jar
```

> [!TIP]
> Divida assim: o que **muda e é segredo** vai para variáveis de ambiente (`.env`); o que **muda e não é segredo** vai para os arquivos de perfil. Assim os perfis podem ir para o Git sem risco.

---

## Segurança

### Regras de ouro

| Regra | Por quê |
|---|---|
| `.env` no `.gitignore` **antes do primeiro commit** | Depois de commitado, o segredo fica no histórico mesmo que você apague o arquivo |
| Commitar só o `.env.example`, sem valores reais | Documenta sem expor |
| `.env` no `.dockerignore` | Evita colocar segredos dentro da imagem, que é distribuída |
| Nunca registrar valores em log | Um `log.info("senha: {}", senha)` vaza para arquivos e ferramentas de monitoramento |
| Valores diferentes em cada ambiente | A senha de desenvolvimento nunca deve abrir a produção |
| Permissão restrita em servidores | `chmod 600` no arquivo de variáveis, dono apenas o usuário do serviço |

### Subi um segredo no Git. E agora?

1. **Troque o segredo imediatamente** (nova senha, novo token, nova chave). Isso é o mais importante.
2. Remova o arquivo do rastreamento: `git rm --cached .env` e adicione ao `.gitignore`.
3. Limpe o histórico com `git filter-repo` ou BFG Repo-Cleaner (se o repositório for público ou compartilhado).
4. Considere o segredo antigo como comprometido, mesmo depois da limpeza: qualquer clone ou fork pode ter uma cópia.

> [!WARNING]
> Apagar o arquivo em um novo commit **não** remove o segredo do histórico. Quem tiver acesso ao repositório consegue recuperá-lo.

### Prevenção automática

| Ferramenta | O que faz |
|---|---|
| **Push protection** e **secret scanning** do GitHub | Bloqueia ou avisa quando um segredo conhecido é enviado |
| **gitleaks** (como *pre-commit hook*) | Varre o commit antes de ele existir |

### O Actuator e as variáveis

Os endpoints `/actuator/env` e `/actuator/configprops` listam propriedades. Nas versões atuais do Spring Boot os valores vêm **mascarados por padrão**, controlados por `management.endpoint.env.show-values`. Mantenha assim e proteja o Actuator com o Spring Security.

---

## Testes e CI

### Testes locais não devem depender do seu `.env`

Um teste que passa só porque o seu `.env` tem a senha certa falha na máquina do colega e no CI. Dê valores de teste explícitos:

```yaml
# src/test/resources/application-test.yml
spring:
  datasource:
    url: jdbc:h2:mem:testdb
    username: sa
    password: ""

app:
  jwt:
    secret: segredo-de-teste-com-pelo-menos-32-caracteres
    expiration: 5m
```

```java
@SpringBootTest
@ActiveProfiles("test")
class JwtServiceTest { ... }
```

Valores pontuais podem ser definidos na própria anotação:

```java
@SpringBootTest(properties = "app.jwt.secret=segredo-de-teste-com-pelo-menos-32-caracteres")
```

Para desligar o spring-dotenv nos testes, de modo que um `.env` local nunca interfira:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <systemPropertyVariables>
            <springdotenv.enabled>false</springdotenv.enabled>
        </systemPropertyVariables>
    </configuration>
</plugin>
```

### CI (GitHub Actions)

No CI não existe `.env`. As variáveis vêm dos **segredos do repositório**:

```yaml
- name: Testes
  run: ./mvnw verify
  env:
    DB_PASSWORD: ${{ secrets.DB_PASSWORD }}
    JWT_SECRET: ${{ secrets.JWT_SECRET }}
```

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| `Could not resolve placeholder 'DB_PASSWORD'` | A variável não existe no `.env` nem no ambiente, ou o `.env` não foi encontrado | Conferir o nome, o local do arquivo e o diretório de trabalho |
| O `.env` existe, mas é ignorado | O programa roda em outra pasta (comum no IDE ou em projetos com vários módulos) | O arquivo é procurado no **diretório de trabalho**; configure o *working directory* do IDE ou use `springdotenv.directory` |
| Editei o `.env` e o valor não mudou | Uma variável do sistema, ou do IDE, com o mesmo nome tem prioridade | Remover a variável concorrente; usar `/actuator/env` para ver a origem |
| Aplicação não reflete a mudança no `.env` | O arquivo só é lido na inicialização | Reiniciar a aplicação |
| Aspas aparecem no valor | A opção 1 trata o arquivo como `.properties`, que não remove aspas | Escrever sem aspas, ou usar o spring-dotenv |
| Senha com `#` fica cortada | O `#` é lido como início de comentário | Colocar o valor entre aspas (spring-dotenv) ou evitar `#` |
| `SPRING_DATASOURCE_URL` no `.env` não surte efeito | Com `spring.config.import`, o relaxed binding não se aplica às chaves do arquivo | Usar o spring-dotenv, ou escrever `spring.datasource.url=...` no `.env` |
| `localhost` não funciona dentro do Docker | `localhost` é o próprio contêiner | Usar o nome do serviço (`db`, `redis`) |
| O segredo foi parar no Git | `.env` não estava no `.gitignore` no primeiro commit | Trocar o segredo e limpar o histórico (veja [Segurança](#segurança)) |
| `.env` dentro da imagem Docker | `COPY . .` sem `.dockerignore` | Criar o `.dockerignore` com `.env` |
| Dependência do spring-dotenv sem efeito | Módulo errado para a versão do Boot | `springboot3-dotenv` para Boot 3, `springboot4-dotenv` para Boot 4 |
| Aplicação sobe com senha vazia | Placeholder com padrão vazio (`${DB_PASSWORD:}`) | Remover o padrão das configurações sensíveis |
| Testes passam só na minha máquina | Dependem do `.env` local | Perfil `test` com valores próprios e `springdotenv.enabled=false` |

---

## Boas práticas

- [x] Colocar `.env` no `.gitignore` **antes** do primeiro commit
- [x] Manter um `.env.example` atualizado e sem segredos no repositório
- [x] Nunca dar valor padrão a senhas, chaves e tokens nos placeholders
- [x] Validar as configurações críticas com `@ConfigurationProperties` e `@Validated`
- [x] Usar nomes em `MAIUSCULAS_COM_UNDERSCORE`, agrupados por assunto (`DB_`, `JWT_`, `REDIS_`)
- [x] Manter o `application.yml` igual em todos os ambientes; só as variáveis mudam
- [x] Usar valores diferentes (e fortes) em cada ambiente
- [x] Colocar `.env` no `.dockerignore` e nunca fazer `COPY .env`
- [x] Em produção, usar variáveis reais, Docker ou Kubernetes secrets, ou um cofre de segredos, e não um arquivo `.env` enviado junto com a aplicação
- [x] Nunca registrar valores de segredos em log
- [x] Usar secret scanning ou gitleaks para pegar vazamentos antes do push
- [x] Dar ao teste valores próprios, independentes do `.env` de quem roda
- [x] Documentar no README como criar o `.env` (`cp .env.example .env`)
- [x] Trocar imediatamente qualquer segredo que tenha sido exposto

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```yaml
# application.yml commitado no Git
spring:
  datasource:
    password: minha-senha-de-producao      # segredo no código
app:
  jwt:
    secret: ${JWT_SECRET:123456}           # padrão fraco: a aplicação sobe "funcionando" sem segredo real
```

```dockerfile
FROM eclipse-temurin:21-jre
COPY . /app                                # leva o .env junto para dentro da imagem
```

```java
log.info("Conectando com a senha {}", senha);   // vazamento em log
```

</details>

### Para além do `.env`: gerenciadores de segredos

Quando o projeto cresce, o arquivo (e até as variáveis soltas) deixam de ser suficientes: não há auditoria, rotação automática nem controle de quem acessa o quê.

| Solução | Para que serve |
|---|---|
| **Docker secrets** com `spring.config.import=optional:configtree:/run/secrets/` | Cada segredo é um arquivo em `/run/secrets`; o Spring Boot importa a pasta como propriedades |
| **Kubernetes Secrets** | Segredos montados como variáveis ou arquivos no pod |
| **HashiCorp Vault** (Spring Cloud Vault) | Cofre central com controle de acesso e rotação |
| **AWS Secrets Manager**, **Azure Key Vault**, **Google Secret Manager** | Equivalentes dos provedores de nuvem |

Todos entregam o valor à aplicação como **propriedade do Spring**, então o código (`${DB_PASSWORD}` ou `@ConfigurationProperties`) continua o mesmo.

## Referências

- [Spring Boot: Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/external-config.html)
- [Spring Boot: Importing Additional Data (`spring.config.import`)](https://docs.spring.io/spring-boot/reference/features/external-config.html#features.external-config.files.importing)
- [spring-dotenv no GitHub](https://github.com/paulschwarz/spring-dotenv)
- [spring-dotenv no Maven Central](https://central.sonatype.com/artifact/me.paulschwarz/spring-dotenv)
- [dotenv-java no GitHub](https://github.com/cdimascio/dotenv-java)
- [Twelve-Factor App: Configurações](https://12factor.net/pt_br/config)
- [Docker Compose: variáveis de ambiente](https://docs.docker.com/compose/how-tos/environment-variables/)
- [GitHub: secret scanning e push protection](https://docs.github.com/pt/code-security/secret-scanning)
- [gitleaks](https://github.com/gitleaks/gitleaks)
