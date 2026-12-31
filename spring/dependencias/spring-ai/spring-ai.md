<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Spring%20AI&fontColor=ffffff&fontSize=34" />

# Spring AI

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2-brightgreen?logo=springboot&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring%20AI-2.1-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica o **Spring AI**: para que serve, como conversar com um modelo, receber objetos Java, deixar o modelo chamar seus métodos, manter a memória da conversa, responder com base em documentos (RAG), usar o MCP e organizar um projeto completo. Alguns pontos usam [generics](../../../java/java-intermediario/generics.md), [lambdas](../../../java/java-intermediario/lambdas.md) e [streams](../../../java/java-intermediario/streams.md).

## Sumário

- [O que é o Spring AI](#o-que-é-o-spring-ai)
- [Por que usar](#por-que-usar)
- [Configuração do projeto](#configuração-do-projeto)
- [Modelos de IA: Ollama e provedores na nuvem](#modelos-de-ia-ollama-e-provedores-na-nuvem)
- [Chaves de API](#chaves-de-api)
- [Rodando com Docker](#rodando-com-docker)
- [ChatClient](#chatclient)
- [Criando o ChatClient](#criando-o-chatclient)
- [Métodos do ChatClient](#métodos-do-chatclient)
- [Classes e interfaces principais](#classes-e-interfaces-principais)
- [Prompts e templates](#prompts-e-templates)
- [Saída estruturada](#saída-estruturada)
- [Tool calling](#tool-calling)
- [Criando ferramentas com @Tool](#criando-ferramentas-com-tool)
- [Memória de conversa](#memória-de-conversa)
- [Embeddings e RAG](#embeddings-e-rag)
- [MCP](#mcp)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Services na prática](#services-na-prática)
- [Projeto completo organizado em pastas](#projeto-completo-organizado-em-pastas)
- [Construindo agentes](#construindo-agentes)
- [Mapa do Spring AI](#mapa-do-spring-ai)
- [Erros comuns ao executar](#erros-comuns-ao-executar)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é o Spring AI

O **Spring AI** é o projeto do Spring para usar **modelos de inteligência artificial** em aplicações Java. Você programa contra uma **mesma API**, e o provedor (Ollama, OpenAI, Anthropic e outros) é escolhido pela dependência e pela configuração.

```java
String resposta = chatClient.prompt()
        .user("Explique o que é uma API REST em uma frase")
        .call()
        .content();
```

Pense no **JDBC**: o seu código fala com uma interface, e o driver fala com o banco. No Spring AI, o *starter* do modelo faz o papel do driver.

| Termo | Significado |
|---|---|
| **LLM** | Modelo de linguagem que gera texto |
| **Prompt** | A entrada enviada ao modelo |
| **System prompt** | Instruções de comportamento, definidas pela aplicação |
| **Token** | Pedaço de texto; é a unidade de custo e de limite |
| **Janela de contexto** | Quanto o modelo consegue ler de uma vez |
| **Alucinação** | Resposta convincente, mas errada |
| **Embedding** | Lista de números que representa o significado de um texto |

---

## Por que usar

### Sem o Spring AI: chamada HTTP na mão

Você monta o JSON, envia o cabeçalho com a chave, trata erros, lê a resposta e converte para objetos. Se trocar de provedor, quase tudo muda.

### Com o Spring AI

| Sem Spring AI | Com Spring AI |
|---|---|
| Um código por provedor | **Uma API** para vários provedores |
| Leitura manual de JSON | Conversão para **records** |
| Laço de ferramentas feito à mão | `@Tool` em métodos Java |
| Histórico montado por você | **Session API** |
| Busca em documentos do zero | `VectorStore` e *advisors* |

> [!WARNING]
> Trocar de provedor não exige reescrever o código, mas as **respostas mudam**. Teste de novo ao trocar de modelo.

---

## Configuração do projeto

Gere o projeto em [start.spring.io](https://start.spring.io) com **Spring Web** e **Ollama**, ou ajuste o `pom.xml`:

```xml
<properties>
    <java.version>21</java.version>
    <spring-ai.version>2.1.1</spring-ai.version>
</properties>

<dependencyManagement>
    <dependencies>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-bom</artifactId>
            <version>${spring-ai.version}</version>
            <type>pom</type>
            <scope>import</scope>
        </dependency>
    </dependencies>
</dependencyManagement>

<dependencies>
    <dependency>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-webmvc</artifactId>
    </dependency>
    <dependency>
        <groupId>org.springframework.ai</groupId>
        <artifactId>spring-ai-starter-model-ollama</artifactId>
    </dependency>
</dependencies>
```

Instale o [Ollama](https://ollama.com), baixe um modelo com suporte a ferramentas e configure:

```bash
ollama pull qwen3
```

```properties
# application.properties
spring.ai.ollama.chat.model=qwen3
```

Para um provedor na nuvem, como a OpenAI, troque o starter e use uma variável de ambiente para a chave:

```properties
spring.ai.openai.api-key=${OPENAI_API_KEY}
```

---

## Modelos de IA: Ollama e provedores na nuvem

O Spring AI **não é a inteligência artificial**: ele é a biblioteca que chama um modelo. O modelo precisa estar rodando em algum lugar.

```text
Na sua máquina:  aplicação Spring ──► Ollama (porta 11434) ──► modelo baixado
Na nuvem:        aplicação Spring ──► API do provedor (com chave) ──► modelo
```

### O que é o Ollama

O **Ollama** é um programa que baixa e executa modelos de IA **no seu próprio computador** e expõe uma API local, normalmente em `http://localhost:11434`. O "llama" do nome não limita o uso aos modelos Llama: ele roda vários, como `qwen3` e `llama3.2`.

| Comando | O que faz |
|---|---|
| `ollama pull qwen3` | Baixa o modelo |
| `ollama run qwen3` | Abre uma conversa no terminal |
| `ollama list` | Lista os modelos baixados |
| `ollama ps` | Mostra os modelos carregados na memória |
| `ollama rm qwen3` | Apaga um modelo do disco |
| `ollama serve` | Inicia o servidor, se ele não estiver rodando |

### Local ou nuvem

| | Ollama local | Provedor na nuvem |
|---|---|---|
| Chave de API | Não precisa | Precisa |
| Custo | Sem cobrança por uso | Em geral, por tokens (alguns têm nível gratuito) |
| Dados | Ficam na sua máquina | São enviados ao provedor |
| Hardware | Depende da sua memória e GPU | Não exige máquina potente |
| Qualidade | Varia com o tamanho do modelo | Modelos maiores disponíveis |

O Ollama também oferece modelos na nuvem; nesse caso, os dados saem do computador.

### Qual starter usar

| Provedor | Starter | Propriedade da chave |
|---|---|---|
| Ollama | `spring-ai-starter-model-ollama` | Não usa |
| OpenAI | `spring-ai-starter-model-openai` | `spring.ai.openai.api-key` |
| Anthropic (Claude) | `spring-ai-starter-model-anthropic` | `spring.ai.anthropic.api-key` |
| Google (Gemini) | `spring-ai-starter-model-google-genai` | `spring.ai.google.genai.api-key` |

O código com `ChatClient` continua o mesmo. Mudam a dependência e a configuração. Defina o modelo de forma explícita, pois o padrão pode mudar entre versões:

```properties
spring.ai.google.genai.api-key=${GEMINI_API_KEY}
spring.ai.google.genai.chat.model=${GEMINI_MODEL}
```

`GEMINI_MODEL` é o nome de um modelo disponível na sua conta. Para começar, mantenha **apenas um** starter de modelo de conversa no projeto.

---

## Chaves de API

Uma **chave de API** é um código secreto que identifica a conta que está chamando o provedor. É por ela que o serviço controla o acesso, os limites e a cobrança.

### Como conseguir uma

| Provedor | Onde criar |
|---|---|
| Google (Gemini) | [aistudio.google.com/apikey](https://aistudio.google.com/apikey) |
| OpenAI | [platform.openai.com/api-keys](https://platform.openai.com/api-keys) |
| Anthropic (Claude) | [platform.claude.com](https://platform.claude.com) |

1. Crie uma conta no provedor.
2. Abra a seção de chaves de API.
3. Clique para criar uma chave nova.
4. Copie na hora, pois muitos painéis não mostram de novo.
5. Guarde em uma variável de ambiente.

Preços, limites e nível gratuito mudam: confira na página do provedor. No nível gratuito, alguns podem usar os dados enviados para melhorar os modelos, então não envie informações sigilosas.

### Como passar a chave para a aplicação

```bash
# Linux e macOS
export OPENAI_API_KEY="sua-chave"

# Windows (PowerShell)
$env:OPENAI_API_KEY="sua-chave"
```

A variável vale para o terminal atual. Execute a aplicação nele ou cadastre a variável na configuração de execução da sua IDE.

```properties
spring.ai.openai.api-key=${OPENAI_API_KEY}
```

`${OPENAI_API_KEY}` faz o Spring ler o valor do ambiente, sem escrever a chave no arquivo.

### Chave de API não é JWT

```text
front-end ──JWT──► sua API Spring ──chave de API──► provedor de IA
```

O **JWT** identifica o usuário na sua aplicação. A **chave de API** identifica a sua conta no provedor e nunca deve chegar ao front-end.

> [!WARNING]
> Não publique a chave no GitHub e não use a chave de outra pessoa sem autorização. Se a sua vazar, revogue no painel e crie outra: apagar o commit não basta.

---

## Rodando com Docker

Com Docker, o Ollama e a aplicação rodam em contêineres, sem instalar o Ollama na máquina.

### Só o Ollama

```yaml
# compose.yaml
services:
  ollama:
    image: ollama/ollama
    ports:
      - "127.0.0.1:11434:11434"
    volumes:
      - ollama_data:/root/.ollama

volumes:
  ollama_data:
```

```bash
docker compose up -d
docker compose exec ollama ollama pull qwen3
```

| Trecho | O que faz |
|---|---|
| `image` | Imagem oficial do Ollama |
| `127.0.0.1:11434:11434` | Libera a porta somente para a sua máquina |
| `ollama_data` | Guarda os modelos, para não baixar de novo |
| `exec ... pull` | Baixa o modelo dentro do contêiner |

Com a aplicação rodando fora do Docker, o endereço é `http://localhost:11434`.

### Aplicação e Ollama juntos

Crie um `Dockerfile` na raiz do projeto:

```dockerfile
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn -q -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

O primeiro estágio compila o projeto; o segundo leva apenas o necessário para executar.

```yaml
# compose.yaml
services:
  ollama:
    image: ollama/ollama
    ports:
      - "127.0.0.1:11434:11434"
    volumes:
      - ollama_data:/root/.ollama
    healthcheck:
      test: ["CMD", "ollama", "list"]
      interval: 10s
      timeout: 5s
      retries: 10

  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      SPRING_AI_OLLAMA_BASE_URL: http://ollama:11434
      SPRING_AI_OLLAMA_CHAT_MODEL: qwen3
    depends_on:
      ollama:
        condition: service_healthy

volumes:
  ollama_data:
```

```bash
docker compose up -d --build
docker compose exec ollama ollama pull qwen3
```

Entre contêineres, use o nome do serviço (`ollama`). Dentro do contêiner da aplicação, `localhost` é o próprio contêiner. Se usar [RAG](#embeddings-e-rag), baixe também o `nomic-embed-text`.

### Com um provedor na nuvem

Não é preciso o serviço do Ollama. Troque o starter e repasse a chave ao contêiner:

```yaml
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      OPENAI_API_KEY: ${OPENAI_API_KEY}
```

O Compose lê o valor do terminal ou de um arquivo `.env` na mesma pasta:

```bash
# .env (adicione ao .gitignore e ao .dockerignore)
OPENAI_API_KEY=sua-chave
```

> [!NOTE]
> O exemplo usa o processador. Para GPU NVIDIA, instale o NVIDIA Container Toolkit e libere a GPU no serviço. No Mac, o Docker não repassa a GPU, então o Ollama instalado no sistema costuma ser mais rápido.

---

## ChatClient

É a principal porta de entrada. O Spring Boot já fornece um `ChatClient.Builder` para injetar.

```java
@RestController
class ChatController {

    private final ChatClient chatClient;

    ChatController(ChatClient.Builder builder) {
        this.chatClient = builder
                .defaultSystem("Você é um tutor de Java. Responda em português.")
                .build();
    }

    @GetMapping("/ai")
    String perguntar(@RequestParam String mensagem) {
        return chatClient.prompt()
                .user(mensagem)
                .call()
                .content();
    }
}
```

```text
chatClient.prompt()  .user(...)        .call()           .content()
        │                │                │                   │
   começa o pedido   mensagem do     modo síncrono     envia e devolve
                       usuário                             o texto
```

> [!NOTE]
> `call()` apenas escolhe o modo síncrono. A chamada ao modelo acontece quando você pede a resposta (`content()`, `entity()` etc.). Peça **uma vez** por requisição.

---

## Criando o ChatClient

### As três formas

| Forma | Código | Quando usar |
|---|---|---|
| Builder injetado | `ChatClient.Builder builder` no construtor | **Padrão** em apps Spring Boot com um modelo |
| Atalho | `ChatClient.create(chatModel)` | Testes e exemplos, sem configuração extra |
| Builder manual | `ChatClient.builder(chatModel)...build()` | Vários modelos ou controle total |

O builder injetado já vem com a autoconfiguração do Spring Boot, e cada ponto de injeção recebe uma **instância nova**. Assim, um service não herda os padrões definidos por outro.

### Como `@Bean` (configuração em um lugar só)

```java
@Configuration
class ChatClientConfig {

    @Bean
    ChatClient tutor(ChatClient.Builder builder) {
        return builder
                .defaultSystem("Você é um tutor de Java.")
                .defaultOptions(ChatOptions.builder().temperature(0.2))
                .defaultAdvisors(new SimpleLoggerAdvisor())
                .build();
    }
}
```

No Spring AI 2.x, `defaultOptions` recebe o **builder** das opções, sem `.build()`.

### Métodos do builder e por que usar

| Método | O que faz | Por que usar |
|---|---|---|
| `defaultSystem(...)` | Instrução de sistema (texto, `Resource` ou lambda) | Não repetir o papel do assistente em cada chamada |
| `defaultUser(...)` | Texto de usuário padrão | Quando a tarefa é sempre a mesma |
| `defaultOptions(...)` | Modelo, `temperature`, `maxTokens` etc. | Controlar criatividade, tamanho e custo |
| `defaultTools(...)` | Ferramentas sempre disponíveis | Ferramentas seguras, como consultas |
| `defaultToolContext(Map)` | Dados entregues às ferramentas | Informações fixas, como o código da loja |
| `defaultAdvisors(...)` | Interceptadores de todas as chamadas | Memória, RAG e logs |
| `clone()` | Copia o builder | Criar clientes parecidos a partir de uma base |
| `build()` | Cria o `ChatClient` | Sempre no final |

Um cliente pronto também pode servir de base, com `mutate()`:

```java
ChatClient formal = tutor.mutate()
        .defaultSystem("Você é um tutor formal de Java.")
        .build();
```

### System prompt em arquivo

Textos longos ficam melhor em `src/main/resources`:

```java
ChatClient criar(ChatClient.Builder builder,
                 @Value("classpath:prompts/system.st") Resource system) {
    return builder.defaultSystem(system).build();
}
```

### Vários modelos no mesmo projeto

Desligue o builder automático e crie um bean para cada modelo:

```properties
spring.ai.chat.client.enabled=false
```

```java
@Bean
ChatClient local(OllamaChatModel model) {
    return ChatClient.create(model);
}

@Bean
ChatClient nuvem(OpenAiChatModel model) {
    return ChatClient.create(model);
}
```

```java
AnaliseService(@Qualifier("nuvem") ChatClient chat) { this.chat = chat; }
```

---

## Métodos do ChatClient

### Montando o pedido

| Método | Quando usar |
|---|---|
| `prompt()` | Começar um pedido vazio e montar com os métodos abaixo |
| `prompt("texto")` | Atalho quando há só a mensagem do usuário |
| `prompt(new Prompt(...))` | Quando você já tem um objeto `Prompt` |
| `system(...)` | Instrução de sistema **só nesta chamada** |
| `user(...)` | Mensagem do usuário; aceita parâmetros e mídia |
| `messages(...)` | Enviar uma lista de mensagens montada por você |
| `options(...)` | Trocar modelo ou `temperature` nesta chamada |
| `tools(...)` | Liberar ferramentas nesta chamada (soma com as padrão) |
| `toolContext(Map)` | Passar dados à ferramenta **sem** o modelo decidir o valor |
| `advisors(...)` | Adicionar advisors ou parâmetros, como o ID da sessão |
| `call()` | Modo síncrono |
| `stream()` | Modo reativo, com a resposta em partes |

### Lendo a resposta

| Método | Devolve | Quando usar |
|---|---|---|
| `call().content()` | `String` | Só o texto |
| `call().entity(Classe.class)` | Objeto Java | O código vai usar os dados |
| `call().entity(new ParameterizedTypeReference<>() {})` | Lista, mapa etc. | Tipos genéricos |
| `call().chatResponse()` | `ChatResponse` | Tokens usados e motivo do fim |
| `call().responseEntity(Classe.class)` | Objeto **e** `ChatResponse` | Precisa dos dados e dos metadados |
| `call().chatClientResponse()` | `ChatClientResponse` | Ver o contexto dos advisors (ex.: documentos do RAG) |
| `stream().content()` | `Flux<String>` | Texto aparecendo aos poucos |
| `stream().chatResponse()` | `Flux<ChatResponse>` | Streaming com metadados |

> [!NOTE]
> `stream()` não tem `entity(...)`. Para receber um objeto, use `call()`.

### Streaming em um endpoint

```java
@GetMapping(value = "/ai/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
Flux<String> stream(@RequestParam String mensagem) {
    return chatClient.prompt()
            .user(mensagem)
            .stream()
            .content();
}
```

### Medindo tokens e ajustando opções

```java
ChatResponse r = chatClient.prompt()
        .user("Resuma o que é injeção de dependência")
        .options(ChatOptions.builder().temperature(0.1).maxTokens(300))
        .call()
        .chatResponse();

String texto = r.getResult().getOutput().getText();
Integer total = r.getMetadata().getUsage().getTotalTokens();
```

`temperature` baixa gera respostas mais previsíveis (classificação, extração). Mais alta gera respostas mais variadas (textos criativos). Nem todo modelo aceita todas as opções.

---

## Classes e interfaces principais

### Conversa

| Tipo | Papel | Quando aparece |
|---|---|---|
| `ChatClient` | API fluente de alto nível | No dia a dia |
| `ChatModel` | Interface de baixo nível do provedor | Controle total; **não** executa ferramentas sozinha |
| `Prompt` | Mensagens mais opções | Montagem manual |
| `SystemMessage` | Mensagem da aplicação | Regras de comportamento |
| `UserMessage` | Mensagem da pessoa | Pergunta ou pedido |
| `AssistantMessage` | Resposta do modelo | Histórico |
| `ToolResponseMessage` | Resultado de ferramenta | Laço de ferramentas |
| `ChatOptions` | Parâmetros do modelo | `options` e `defaultOptions` |
| `ChatResponse` | Resposta com metadados | `call().chatResponse()` |
| `PromptTemplate` | Texto com variáveis | Reaproveitar prompts |

```java
Prompt prompt = new PromptTemplate("Explique {tema} em uma frase")
        .create(Map.of("tema", "records"));

String texto = chatModel.call(prompt).getResult().getOutput().getText();
```

### Conversores de saída

O `entity(...)` usa conversores por baixo. Você raramente os chama direto.

| Classe | Converte para |
|---|---|
| `BeanOutputConverter` | Classe ou record |
| `ListOutputConverter` | `List<String>` |
| `MapOutputConverter` | `Map<String, Object>` |

Se o provedor tiver saída estruturada nativa, ela pode ser ativada com `.advisors(AdvisorParams.ENABLE_NATIVE_STRUCTURED_OUTPUT)`.

### Advisors

| Advisor | Para que serve |
|---|---|
| `SimpleLoggerAdvisor` | Registrar pedido e resposta (nível `DEBUG`) |
| `SafeGuardAdvisor` | Bloquear palavras sensíveis |
| `QuestionAnswerAdvisor` | RAG simples |
| `SessionMemoryAdvisor` | Histórico da sessão |
| `ToolCallingAdvisor` | Laço de ferramentas (o `ChatClient` adiciona sozinho) |
| `StructuredOutputValidationAdvisor` | Validar a saída de `entity(...)` |

```properties
logging.level.org.springframework.ai.chat.client.advisor=DEBUG
```

> [!WARNING]
> O log pode registrar dados pessoais. Use em desenvolvimento.

### RAG e documentos

| Tipo | Papel |
|---|---|
| `Document` | Texto mais metadados |
| `DocumentReader` | Lê a fonte (`TextReader`, PDF, Tika) |
| `DocumentTransformer` | Transforma (`TokenTextSplitter` divide em pedaços) |
| `DocumentWriter` | Grava o resultado |
| `EmbeddingModel` | Gera os vetores com `embed(texto)` |
| `VectorStore` | `add`, `delete` e `similaritySearch` |
| `SearchRequest` | `query`, `topK`, `similarityThreshold` e filtros |

### Outros modelos

`ImageModel` (imagens), `TranscriptionModel` (áudio para texto), `TextToSpeechModel` (texto para áudio) e `ModerationModel` (conteúdo impróprio). O suporte varia por provedor.

---

## Prompts e templates

Use parâmetros em vez de concatenar textos:

```java
String resposta = chatClient.prompt()
        .user(u -> u.text("Explique {tema} para um aluno do nível {nivel}")
                    .param("tema", "polimorfismo")
                    .param("nivel", "iniciante"))
        .call()
        .content();
```

| Parte | Quem escreve | Exemplo |
|---|---|---|
| **System** | A aplicação | "Responda só sobre a loja" |
| **User** | A pessoa | "Qual o prazo de entrega?" |

Um bom prompt diz **o papel**, **a tarefa**, **o formato** e **o que fazer quando não souber**.

---

## Saída estruturada

Em vez de texto livre, peça um **objeto Java**:

```java
record Chamado(String categoria, String prioridade, String resumo) { }

Chamado chamado = chatClient.prompt()
        .user("Classifique: meu fone chegou com um lado sem som")
        .call()
        .entity(Chamado.class);
```

### Listas: os generics em ação

`List<Chamado>.class` não existe por causa do *type erasure*. A solução é a mesma vista no [guia de generics](../../../java/java-intermediario/generics.md):

```java
List<Chamado> chamados = chatClient.prompt()
        .user("Crie 3 chamados de exemplo para uma loja de eletrônicos")
        .call()
        .entity(new ParameterizedTypeReference<List<Chamado>>() { });
```

> [!IMPORTANT]
> O formato ser válido **não garante** que o conteúdo está certo. Valide os valores no Java (por exemplo, use um `enum` e confira campos vazios).

---

## Tool calling

O modelo não acessa o seu banco. Ele **pede** que um método seja chamado, o Spring executa e devolve o resultado.

```java
class PedidoTools {

    @Tool(description = "Consulta o status de um pedido pelo número")
    String statusPedido(@ToolParam(description = "Número do pedido") Long numero) {
        return numero == 1L ? "Enviado" : "Não encontrado";
    }
}

String resposta = chatClient.prompt()
        .user("Onde está o pedido 1?")
        .tools(new PedidoTools())
        .call()
        .content();
```

```text
usuário → modelo: "preciso de statusPedido(1)"
                      ↓
              Spring executa o método
                      ↓
          resultado → modelo → resposta final
```

### Ações que precisam de confirmação

```java
@Tool(description = "Cancela um pedido", requiresConfirmation = true)
String cancelar(Long numero) { ... }
```

A execução pausa, e a sua aplicação decide se a chamada é aprovada. O fluxo completo está na documentação de *Tool Call Confirmation*.

| Regra | Detalhe |
|---|---|
| A `description` importa | É por ela que o modelo escolhe a ferramenta |
| Segurança fica no Java | Confira se o usuário pode ver aquele pedido |
| Há limites por rodada | Por padrão, 40 chamadas por ferramenta e 150 no total |

---

## Criando ferramentas com @Tool

### Passo a passo

1. Crie uma classe, de preferência um `@Component`, para injetar services.
2. Anote o método com `@Tool` e escreva **o que faz e quando usar**.
3. Descreva cada parâmetro com `@ToolParam`.
4. Devolva um resultado curto e claro (texto ou record).
5. Registre com `.tools(...)` ou `.defaultTools(...)`.

```java
@Component
class ClimaTools {

    record Clima(String cidade, int graus, String condicao) { }

    @Tool(name = "consultar_clima",
          description = "Consulta o clima atual. Use quando perguntarem sobre tempo ou temperatura.")
    Clima consultar(
            @ToolParam(description = "Nome da cidade") String cidade,
            @ToolParam(description = "Unidade: C ou F", required = false) String unidade) {
        int graus = "F".equalsIgnoreCase(unidade) ? 77 : 25;   // dados fictícios
        return new Clima(cidade, graus, "ensolarado");
    }
}
```

### Atributos

| Anotação | Atributo | Para que serve |
|---|---|---|
| `@Tool` | `name` | Nome visto pelo modelo (padrão: nome do método); deve ser único |
| `@Tool` | `description` | Guia a escolha da ferramenta |
| `@Tool` | `returnDirect` | Devolve o resultado direto a quem chamou, sem voltar ao modelo |
| `@Tool` | `requiresConfirmation` | Pausa para uma pessoa aprovar |
| `@Tool` | `resultConverter` | Personaliza como o resultado vira texto |
| `@ToolParam` | `description` | Explica o parâmetro e o formato esperado |
| `@ToolParam` | `required` | `false` torna o parâmetro opcional (o padrão é obrigatório) |

### ToolContext: dados que o modelo não controla

O ID do usuário **não** deve ser um parâmetro comum, pois o modelo poderia preenchê-lo com o ID de outra pessoa. Use `ToolContext`:

```java
@Tool(description = "Lista os pedidos do cliente atual")
List<String> meusPedidos(ToolContext context) {
    Long clienteId = (Long) context.getContext().get("clienteId");
    return pedidoService.listar(clienteId);
}
```

```java
chatClient.prompt()
        .user("Quais são os meus pedidos?")
        .tools(pedidoTools)
        .toolContext(Map.of("clienteId", 42L))   // vem do usuário autenticado
        .call()
        .content();
```

### returnDirect

```java
@Tool(description = "Gera o comprovante de um pedido", returnDirect = true)
String comprovante(Long numero) {
    return "Comprovante do pedido " + numero;
}
```

Use quando o texto deve chegar **exatamente** como a sua aplicação gerou.

### Erros dentro da ferramenta

Em geral, a mensagem de uma `RuntimeException` volta ao modelo, que pode explicar o problema ou tentar de novo. Por isso, escreva mensagens claras e **sem dados internos**, como SQL ou caminhos de arquivo.

### Criando sem anotação

Use quando a classe não é sua ou a ferramenta é montada em tempo de execução.

```java
record PedidoRequest(Long numero) { }

@Bean
ToolCallback statusEntrega(EntregaService service) {
    Function<PedidoRequest, String> funcao = req -> service.status(req.numero());
    return FunctionToolCallback.builder("status_entrega", funcao)
            .description("Consulta a entrega de um pedido")
            .inputType(PedidoRequest.class)
            .build();
}
```

```java
chatClient.prompt().user(pergunta).tools(statusEntrega).call().content();
```

| Estilo | Quando usar |
|---|---|
| `@Tool` | O método é seu (caso mais comum) |
| `MethodToolCallback` | Método existente, com definição montada no código |
| `FunctionToolCallback` | Lambda, `Function`, `Supplier` ou `Consumer` |

### tools ou defaultTools?

`defaultTools` vale para todas as chamadas; `tools` vale para uma. As duas listas se **somam**. Ferramentas que apagam, cobram ou enviam devem ser liberadas só onde são necessárias.

> [!TIP]
> Com muitas ferramentas (30 ou mais), ative a busca de ferramentas para não enviar todas em cada pedido: `spring.ai.chat.client.tool-search-advisor.enabled=true`.

---

## Memória de conversa

O modelo **não lembra** da requisição anterior. A **Session API** guarda o histórico e o reenvia.

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
</dependency>
<dependency>
    <groupId>com.h2database</groupId>
    <artifactId>h2</artifactId>
    <scope>runtime</scope>
</dependency>
```

```java
@Bean
ChatClient chatClient(ChatModel chatModel, SessionService sessionService) {
    return ChatClient.builder(chatModel)
            .defaultAdvisors(SessionAdvisors.builder(sessionService)
                    .compaction(new TurnCountTrigger(20),
                            WindowCompactionStrategy.builder().lastTurns(10).build())
                    .build())
            .build();
}
```

```java
@GetMapping("/chat/{sessionId}")
String chat(@PathVariable String sessionId, @RequestParam String mensagem) {
    return chatClient.prompt()
            .user(mensagem)
            .advisors(SessionAdvisors.session(sessionId))
            .call()
            .content();
}
```

A **compactação** evita que a conversa estoure a janela de contexto: ao chegar em 20 turnos, o modelo passa a receber os 10 últimos.

| Tipo | Papel |
|---|---|
| `SessionService` | Criar, buscar e apagar sessões (`findById`, `delete`) |
| `SessionRepository` | Onde os eventos ficam (memória ou JDBC) |
| `TurnCountTrigger` / `TokenCountTrigger` | Quando compactar |
| `WindowCompactionStrategy` | O que manter |

> [!WARNING]
> Muitos tutoriais usam `ChatMemory`. Na versão 2.1 ela está **obsoleta** (*deprecated*) e tem remoção prevista para a 3.0. Em um sistema real, não aceite qualquer `sessionId` vindo da URL: ligue a sessão ao usuário autenticado.

Um **advisor** é um interceptador da chamada ao modelo, parecido com um filtro. Memória e RAG funcionam assim.

---

## Embeddings e RAG

**RAG** (*Retrieval Augmented Generation*) busca trechos dos seus documentos e os coloca no prompt.

```text
Carga:     documento → pedaços (chunks) → embeddings → VectorStore
Pergunta:  pergunta  → busca os pedaços parecidos → prompt → modelo
```

Dependência e modelo de embeddings:

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-vector-store-advisor</artifactId>
</dependency>
```

```bash
ollama pull nomic-embed-text
```

```properties
spring.ai.ollama.embedding.model=nomic-embed-text
```

```java
@Configuration
class RagConfig {

    @Bean
    VectorStore vectorStore(EmbeddingModel embeddingModel) {
        return SimpleVectorStore.builder(embeddingModel).build();
    }

    @Bean
    ApplicationRunner carregar(VectorStore vectorStore,
                               @Value("classpath:regulamento.txt") Resource arquivo) {
        return args -> {
            List<Document> documentos = new TextReader(arquivo).read();
            vectorStore.add(TokenTextSplitter.builder().build().apply(documentos));
        };
    }
}
```

```java
String resposta = chatClient.prompt()
        .user("Quantas faltas posso ter?")
        .advisors(QuestionAnswerAdvisor.builder(vectorStore)
                .searchRequest(SearchRequest.builder().topK(4).build())
                .build())
        .call()
        .content();
```

| Vector store | Quando usar |
|---|---|
| `SimpleVectorStore` | Estudo e testes (fica em memória) |
| PostgreSQL com **pgvector** | Aplicação real (`spring-ai-starter-vector-store-pgvector`) |

---

## MCP

O **Model Context Protocol** é um padrão para expor ferramentas a assistentes e agentes. Com ele, a sua aplicação vira um "plugin" que outros programas de IA conseguem usar.

```xml
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-mcp-server-webmvc</artifactId>
</dependency>
```

```properties
spring.ai.mcp.server.protocol=STREAMABLE
```

```java
@Component
class CatalogoMcp {

    @McpTool(name = "buscar_produto", description = "Busca o preço de um produto pelo nome")
    String buscar(@McpToolParam(description = "Nome do produto") String nome) {
        return nome.equalsIgnoreCase("mouse") ? "R$ 79,50" : "Não encontrado";
    }
}
```

| | `@Tool` | `@McpTool` |
|---|---|---|
| Quem usa | A **sua** aplicação | **Outros** clientes de IA |
| Comunicação | Chamada de método | Protocolo MCP |

> [!WARNING]
> Um servidor MCP é uma porta de entrada como qualquer API. Proteja com autenticação antes de publicar.

---

## Exemplo completo explicado

Um **assistente de loja** com três recursos: conversa, classificação de mensagem e consulta de pedido. Usa só as duas dependências da [configuração](#configuração-do-projeto).

```java
package com.exemplo.loja;

import java.util.Map;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.stereotype.Component;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RestController;

@SpringBootApplication
public class LojaApplication {
    public static void main(String[] args) {
        SpringApplication.run(LojaApplication.class, args);
    }
}

enum Categoria { DEFEITO, ENTREGA, DUVIDA, OUTRO }

record Mensagem(String texto) { }

record Triagem(Categoria categoria, boolean urgente, String resumo) { }

record RespostaApi<T>(boolean sucesso, T dados, String mensagem) {
    static <T> RespostaApi<T> ok(T dados)       { return new RespostaApi<>(true, dados, null); }
    static <T> RespostaApi<T> erro(String erro) { return new RespostaApi<>(false, null, erro); }
}

@Component
class PedidoTools {

    private final Map<Long, String> pedidos = Map.of(1L, "Enviado", 2L, "Em separação");

    @Tool(description = "Consulta o status de um pedido pelo número")
    String statusPedido(@ToolParam(description = "Número do pedido") Long numero) {
        return pedidos.getOrDefault(numero, "Pedido não encontrado");
    }
}

@RestController
class AssistenteController {

    private final ChatClient chat;
    private final PedidoTools tools;

    AssistenteController(ChatClient.Builder builder, PedidoTools tools) {
        this.chat = builder
                .defaultSystem("""
                        Você é o atendente de uma loja de eletrônicos.
                        Responda em português e não invente informações.
                        """)
                .build();
        this.tools = tools;
    }

    @PostMapping("/assistente")
    RespostaApi<String> conversar(@RequestBody Mensagem m) {
        if (m.texto() == null || m.texto().isBlank() || m.texto().length() > 1000) {
            return RespostaApi.erro("Mensagem vazia ou longa demais");
        }
        String resposta = chat.prompt().user(m.texto()).tools(tools).call().content();
        return RespostaApi.ok(resposta);
    }

    @PostMapping("/triagem")
    RespostaApi<Triagem> triar(@RequestBody Mensagem m) {
        if (m.texto() == null || m.texto().isBlank() || m.texto().length() > 1000) {
            return RespostaApi.erro("Mensagem vazia ou longa demais");
        }
        Triagem triagem = chat.prompt()
                .user(u -> u.text("Classifique a mensagem do cliente: {texto}")
                            .param("texto", m.texto()))
                .call()
                .entity(Triagem.class);
        return RespostaApi.ok(triagem);
    }
}
```

Testando:

```bash
curl -X POST localhost:8080/assistente -H "Content-Type: application/json" \
     -d '{"texto":"Onde está o pedido 1?"}'

curl -X POST localhost:8080/triagem -H "Content-Type: application/json" \
     -d '{"texto":"Meu fone chegou sem som de um lado"}'
```

Exemplo de saída (**ilustrativa**: o texto muda a cada execução e de um modelo para outro):

```json
{"sucesso":true,"dados":"O pedido 1 já foi enviado.","mensagem":null}
{"sucesso":true,"dados":{"categoria":"DEFEITO","urgente":false,"resumo":"Fone com um lado sem som"},"mensagem":null}
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `defaultSystem(...)` | Regras que valem para todas as chamadas |
| `record Mensagem` | DTO de entrada |
| `RespostaApi<T>` | Envelope genérico: serve para texto ou objeto |
| `@Tool` em `statusPedido` | Método que o modelo pode pedir para executar |
| `.tools(tools)` | Libera a ferramenta **só** nessa chamada |
| `.param("texto", ...)` | Preenche o template sem concatenar |
| `.entity(Triagem.class)` | Converte a resposta em um record |
| `enum Categoria` | Restringe os valores aceitos |
| Teste de tamanho | Evita entrada vazia e gasto exagerado |

---

## Services na prática

Deixe o **controller** só com HTTP e coloque o `ChatClient` em **services**.

### Triagem de chamados

```java
@Service
class TriagemService {
    private final ChatClient chat;
    private final ChamadoRepository repository;

    TriagemService(ChatClient.Builder builder, ChamadoRepository repository) {
        this.chat = builder.defaultSystem("Você classifica chamados de uma loja.").build();
        this.repository = repository;
    }

    public Chamado abrir(String texto) {
        Triagem t = chat.prompt()
                .user(u -> u.text("Classifique: {texto}").param("texto", texto))
                .call()
                .entity(Triagem.class);
        if (t == null || t.categoria() == null) {
            throw new IllegalStateException("Classificação inválida");
        }
        return repository.save(new Chamado(t.categoria(), t.urgente(), t.resumo()));
    }
}
```

### Descrição de produto (marketplace)

```java
@Service
class DescricaoService {
    private final ChatClient chat;
    DescricaoService(ChatClient.Builder builder) { this.chat = builder.build(); }

    public String gerar(String nome, String caracteristicas) {
        return chat.prompt()
                .user(u -> u.text("""
                        Escreva uma descrição de até 60 palavras para o produto {nome}.
                        Use somente estas características: {itens}
                        """)
                        .param("nome", nome)
                        .param("itens", caracteristicas))
                .call()
                .content();
    }
}
```

### Perguntas sobre documentos (RAG)

```java
@Service
class RegulamentoService {
    private final ChatClient chat;

    RegulamentoService(ChatClient.Builder builder, VectorStore store) {
        this.chat = builder
                .defaultSystem("Responda só com base no contexto. Se não souber, diga que não sabe.")
                .defaultAdvisors(QuestionAnswerAdvisor.builder(store).build())
                .build();
    }

    public String perguntar(String pergunta) {
        return chat.prompt().user(pergunta).call().content();
    }
}
```

### Ferramenta usando um service real

```java
@Component
class EstoqueTools {
    private final ProdutoRepository repository;
    EstoqueTools(ProdutoRepository repository) { this.repository = repository; }

    @Tool(description = "Consulta a quantidade em estoque de um produto")
    int estoque(@ToolParam(description = "Código do produto") String sku) {
        return repository.findBySku(sku).map(Produto::getQuantidade).orElse(0);
    }
}
```

### Lendo uma imagem

Exige um modelo com suporte a visão.

```java
String dados = chat.prompt()
        .user(u -> u.text("Qual o valor total desta nota?")
                    .media(MimeTypeUtils.IMAGE_PNG, new ClassPathResource("nota.png")))
        .call()
        .content();
```

---

## Projeto completo organizado em pastas

Um **assistente de loja** que conversa com memória, consulta pedidos do cliente, pede cancelamento com confirmação, consulta a política de trocas (RAG) e classifica mensagens.

### Estrutura

```text
loja-ia/
├── pom.xml
├── Dockerfile
├── compose.yaml
├── .gitignore
└── src/
    ├── main/
    │   ├── java/com/exemplo/loja/
    │   │   ├── LojaApplication.java
    │   │   ├── config/
    │   │   │   ├── ChatClientConfig.java
    │   │   │   └── RagConfig.java
    │   │   ├── controller/
    │   │   │   ├── AssistenteController.java
    │   │   │   └── PedidoController.java
    │   │   ├── service/
    │   │   │   ├── AssistenteService.java
    │   │   │   ├── TriagemService.java
    │   │   │   └── PedidoService.java
    │   │   ├── tool/
    │   │   │   ├── PedidoTools.java
    │   │   │   └── PoliticaTools.java
    │   │   ├── model/
    │   │   │   ├── Pedido.java
    │   │   │   └── Categoria.java
    │   │   ├── repository/
    │   │   │   └── PedidoRepository.java
    │   │   ├── dto/
    │   │   │   ├── MensagemRequest.java
    │   │   │   ├── RespostaResponse.java
    │   │   │   └── Triagem.java
    │   │   └── exception/
    │   │       └── ApiExceptionHandler.java
    │   └── resources/
    │       ├── application.properties
    │       ├── data.sql
    │       ├── prompts/system.st
    │       └── docs/politica-trocas.txt
    └── test/java/com/exemplo/loja/
        └── PedidoServiceTest.java
```

| Pasta | Responsabilidade |
|---|---|
| `config` | Montar beans (`ChatClient`, `VectorStore`) |
| `controller` | Somente HTTP: receber, validar e responder |
| `service` | Regras de negócio e chamadas ao modelo |
| `tool` | Ponte entre o modelo e os services |
| `model` | Entidades e enums |
| `repository` | Acesso ao banco |
| `dto` | Formato de entrada e saída |
| `exception` | Erros tratados em um lugar só |
| `resources/prompts` | Prompts fora do código |

```text
controller → service → ChatClient → modelo
                            ↓
                          tool → service → repository → banco
```

A ferramenta chama o **service**, e não o repository, para que as regras de segurança valham também quando quem pede é o modelo.

### pom.xml

```xml
<?xml version="1.0" encoding="UTF-8"?>
<project xmlns="http://maven.apache.org/POM/4.0.0">
    <modelVersion>4.0.0</modelVersion>

    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>4.2.0</version>
    </parent>

    <groupId>com.exemplo</groupId>
    <artifactId>loja-ia</artifactId>
    <version>0.0.1-SNAPSHOT</version>

    <properties>
        <java.version>21</java.version>
        <spring-ai.version>2.1.1</spring-ai.version>
    </properties>

    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.ai</groupId>
                <artifactId>spring-ai-bom</artifactId>
                <version>${spring-ai.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>

    <dependencies>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-webmvc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-validation</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-starter-model-ollama</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
        </dependency>
        <dependency>
            <groupId>org.springframework.ai</groupId>
            <artifactId>spring-ai-vector-store-advisor</artifactId>
        </dependency>
        <dependency>
            <groupId>com.h2database</groupId>
            <artifactId>h2</artifactId>
            <scope>runtime</scope>
        </dependency>
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-test</artifactId>
            <scope>test</scope>
        </dependency>
    </dependencies>

    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

### resources

`application.properties`:

```properties
spring.ai.ollama.chat.model=qwen3
spring.ai.ollama.embedding.model=nomic-embed-text
spring.jpa.defer-datasource-initialization=true
```

`data.sql` (cria dados de teste depois que o JPA cria a tabela):

```sql
INSERT INTO pedido (id, cliente_id, status) VALUES (1, 42, 'Em separação');
INSERT INTO pedido (id, cliente_id, status) VALUES (2, 99, 'Enviado');
```

`prompts/system.st`:

```text
Você é o atendente de uma loja de eletrônicos.
Responda em português e não invente informações.
Use as ferramentas para consultar pedidos e a política de trocas.
Para cancelar, registre a solicitação e avise que o cliente precisa confirmar.
```

`docs/politica-trocas.txt`:

```text
O cliente pode pedir a troca em até 30 dias após o recebimento.
O produto deve ser enviado com a nota fiscal.
```

### Aplicação

```java
package com.exemplo.loja;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class LojaApplication {
    public static void main(String[] args) {
        SpringApplication.run(LojaApplication.class, args);
    }
}
```

### config

```java
package com.exemplo.loja.config;

import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.chat.client.advisor.SimpleLoggerAdvisor;
import org.springframework.ai.session.SessionService;
import org.springframework.ai.session.advisor.SessionAdvisors;
import org.springframework.ai.session.compaction.TurnCountTrigger;
import org.springframework.ai.session.compaction.WindowCompactionStrategy;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.Resource;

@Configuration
public class ChatClientConfig {

    @Bean
    ChatClient assistente(ChatClient.Builder builder, SessionService sessions,
                          @Value("classpath:prompts/system.st") Resource system) {
        return builder
                .defaultSystem(system)
                .defaultAdvisors(SessionAdvisors.builder(sessions)
                        .compaction(new TurnCountTrigger(20),
                                WindowCompactionStrategy.builder().lastTurns(10).build())
                        .build())
                .defaultAdvisors(new SimpleLoggerAdvisor())
                .build();
    }
}
```

```java
package com.exemplo.loja.config;

import org.springframework.ai.embedding.EmbeddingModel;
import org.springframework.ai.reader.TextReader;
import org.springframework.ai.transformer.splitter.TokenTextSplitter;
import org.springframework.ai.vectorstore.SimpleVectorStore;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.beans.factory.annotation.Value;
import org.springframework.boot.ApplicationRunner;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.core.io.Resource;

@Configuration
public class RagConfig {

    @Bean
    VectorStore vectorStore(EmbeddingModel model) {
        return SimpleVectorStore.builder(model).build();
    }

    @Bean
    ApplicationRunner carregar(VectorStore store,
                               @Value("classpath:docs/politica-trocas.txt") Resource arquivo) {
        return args -> store.add(TokenTextSplitter.builder().build()
                .apply(new TextReader(arquivo).read()));
    }
}
```

### model e repository

```java
package com.exemplo.loja.model;

public enum Categoria { DEFEITO, ENTREGA, DUVIDA, OUTRO }
```

```java
package com.exemplo.loja.model;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;

@Entity
public class Pedido {

    @Id
    private Long id;
    private Long clienteId;
    private String status;

    protected Pedido() { }

    public Pedido(Long id, Long clienteId, String status) {
        this.id = id;
        this.clienteId = clienteId;
        this.status = status;
    }

    public Long getId()       { return id; }
    public String getStatus() { return status; }

    public void solicitarCancelamento() { status = "Cancelamento solicitado"; }
    public void cancelar()              { status = "Cancelado"; }
}
```

```java
package com.exemplo.loja.repository;

import java.util.Optional;

import com.exemplo.loja.model.Pedido;
import org.springframework.data.jpa.repository.JpaRepository;

public interface PedidoRepository extends JpaRepository<Pedido, Long> {
    Optional<Pedido> findByIdAndClienteId(Long id, Long clienteId);
}
```

### dto

```java
package com.exemplo.loja.dto;

import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.Size;

public record MensagemRequest(@NotBlank @Size(max = 1000) String texto) { }
```

```java
package com.exemplo.loja.dto;

public record RespostaResponse(String resposta) { }
```

```java
package com.exemplo.loja.dto;

import com.exemplo.loja.model.Categoria;

public record Triagem(Categoria categoria, boolean urgente, String resumo) { }
```

### service

```java
package com.exemplo.loja.service;

import java.util.NoSuchElementException;

import com.exemplo.loja.model.Pedido;
import com.exemplo.loja.repository.PedidoRepository;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class PedidoService {

    private final PedidoRepository repository;

    public PedidoService(PedidoRepository repository) {
        this.repository = repository;
    }

    public String status(Long numero, Long clienteId) {
        return buscar(numero, clienteId).getStatus();
    }

    @Transactional
    public void solicitarCancelamento(Long numero, Long clienteId) {
        Pedido pedido = buscar(numero, clienteId);
        if (!"Em separação".equals(pedido.getStatus())) {
            throw new IllegalStateException("Este pedido não pode mais ser cancelado");
        }
        pedido.solicitarCancelamento();
    }

    @Transactional
    public void confirmarCancelamento(Long numero, Long clienteId) {
        Pedido pedido = buscar(numero, clienteId);
        if (!"Cancelamento solicitado".equals(pedido.getStatus())) {
            throw new IllegalStateException("Não há cancelamento a confirmar");
        }
        pedido.cancelar();
    }

    // um cliente nunca enxerga o pedido de outro
    private Pedido buscar(Long numero, Long clienteId) {
        return repository.findByIdAndClienteId(numero, clienteId)
                .orElseThrow(() -> new NoSuchElementException("Pedido não encontrado"));
    }
}
```

```java
package com.exemplo.loja.service;

import java.util.Map;

import com.exemplo.loja.tool.PedidoTools;
import com.exemplo.loja.tool.PoliticaTools;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.ai.session.advisor.SessionAdvisors;
import org.springframework.stereotype.Service;

@Service
public class AssistenteService {

    private final ChatClient chat;
    private final PedidoTools pedidos;
    private final PoliticaTools politica;

    public AssistenteService(ChatClient assistente, PedidoTools pedidos, PoliticaTools politica) {
        this.chat = assistente;
        this.pedidos = pedidos;
        this.politica = politica;
    }

    public String conversar(Long clienteId, String conversaId, String texto) {
        return chat.prompt()
                .user(texto)
                .tools(pedidos, politica)
                .toolContext(Map.of("clienteId", clienteId))
                .advisors(SessionAdvisors.session(clienteId + ":" + conversaId))
                .call()
                .content();
    }
}
```

```java
package com.exemplo.loja.service;

import com.exemplo.loja.dto.Triagem;
import org.springframework.ai.chat.client.ChatClient;
import org.springframework.stereotype.Service;

@Service
public class TriagemService {

    private final ChatClient chat;

    // cliente separado: sem memória e sem ferramentas
    public TriagemService(ChatClient.Builder builder) {
        this.chat = builder.defaultSystem("Você classifica mensagens de uma loja.").build();
    }

    public Triagem classificar(String texto) {
        Triagem triagem = chat.prompt()
                .user(u -> u.text("Classifique: {texto}").param("texto", texto))
                .call()
                .entity(Triagem.class);
        if (triagem == null || triagem.categoria() == null) {
            throw new IllegalStateException("Classificação inválida");
        }
        return triagem;
    }
}
```

### tool

```java
package com.exemplo.loja.tool;

import com.exemplo.loja.service.PedidoService;
import org.springframework.ai.chat.model.ToolContext;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.stereotype.Component;

@Component
public class PedidoTools {

    private final PedidoService service;

    public PedidoTools(PedidoService service) {
        this.service = service;
    }

    @Tool(description = "Consulta o status de um pedido do cliente atual")
    public String statusPedido(@ToolParam(description = "Número do pedido") Long numero,
                               ToolContext context) {
        return service.status(numero, clienteId(context));
    }

    @Tool(description = "Registra uma solicitação de cancelamento, que o cliente ainda precisa confirmar")
    public String solicitarCancelamento(@ToolParam(description = "Número do pedido") Long numero,
                                        ToolContext context) {
        service.solicitarCancelamento(numero, clienteId(context));
        return "Solicitação registrada. Falta o cliente confirmar.";
    }

    private Long clienteId(ToolContext context) {
        return (Long) context.getContext().get("clienteId");
    }
}
```

```java
package com.exemplo.loja.tool;

import java.util.stream.Collectors;

import org.springframework.ai.document.Document;
import org.springframework.ai.tool.annotation.Tool;
import org.springframework.ai.tool.annotation.ToolParam;
import org.springframework.ai.vectorstore.SearchRequest;
import org.springframework.ai.vectorstore.VectorStore;
import org.springframework.stereotype.Component;

@Component
public class PoliticaTools {

    private final VectorStore store;

    public PoliticaTools(VectorStore store) {
        this.store = store;
    }

    @Tool(description = "Busca trechos da política de trocas da loja")
    public String consultarPolitica(@ToolParam(description = "Dúvida do cliente") String duvida) {
        return store.similaritySearch(SearchRequest.builder().query(duvida).topK(3).build())
                .stream()
                .map(Document::getText)
                .collect(Collectors.joining("\n"));
    }
}
```

Aqui o RAG é uma **ferramenta**: o modelo só consulta os documentos quando precisa, e as perguntas sobre pedidos não ficam presas ao contexto do documento.

### controller

```java
package com.exemplo.loja.controller;

import com.exemplo.loja.dto.MensagemRequest;
import com.exemplo.loja.dto.RespostaResponse;
import com.exemplo.loja.dto.Triagem;
import com.exemplo.loja.service.AssistenteService;
import com.exemplo.loja.service.TriagemService;
import jakarta.validation.Valid;
import org.springframework.web.bind.annotation.*;

@RestController
public class AssistenteController {

    private final AssistenteService assistente;
    private final TriagemService triagem;

    public AssistenteController(AssistenteService assistente, TriagemService triagem) {
        this.assistente = assistente;
        this.triagem = triagem;
    }

    // X-Cliente-Id é só para estudo: em produção, use o usuário autenticado
    @PostMapping("/conversas/{conversaId}/mensagens")
    public RespostaResponse conversar(@RequestHeader("X-Cliente-Id") Long clienteId,
                                      @PathVariable String conversaId,
                                      @Valid @RequestBody MensagemRequest request) {
        return new RespostaResponse(
                assistente.conversar(clienteId, conversaId, request.texto()));
    }

    @PostMapping("/triagem")
    public Triagem triar(@Valid @RequestBody MensagemRequest request) {
        return triagem.classificar(request.texto());
    }
}
```

```java
package com.exemplo.loja.controller;

import com.exemplo.loja.service.PedidoService;
import org.springframework.web.bind.annotation.*;

@RestController
public class PedidoController {

    private final PedidoService service;

    public PedidoController(PedidoService service) {
        this.service = service;
    }

    // a confirmação vem da pessoa, não do modelo
    @PostMapping("/pedidos/{numero}/confirmar-cancelamento")
    public void confirmar(@PathVariable("numero") Long numero,
                          @RequestHeader("X-Cliente-Id") Long clienteId) {
        service.confirmarCancelamento(numero, clienteId);
    }
}
```

> [!NOTE]
> Os `@PathVariable` sem nome, como `String conversaId`, dependem da opção `-parameters` do compilador, que o `spring-boot-starter-parent` já ativa.

### exception

```java
package com.exemplo.loja.exception;

import java.util.NoSuchElementException;

import org.springframework.http.HttpStatus;
import org.springframework.http.ProblemDetail;
import org.springframework.web.bind.annotation.ExceptionHandler;
import org.springframework.web.bind.annotation.RestControllerAdvice;

@RestControllerAdvice
public class ApiExceptionHandler {

    @ExceptionHandler(NoSuchElementException.class)
    ProblemDetail naoEncontrado(NoSuchElementException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }

    @ExceptionHandler(IllegalStateException.class)
    ProblemDetail conflito(IllegalStateException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.CONFLICT, e.getMessage());
    }
}
```

### test

Teste a regra de negócio **sem** chamar o modelo:

```java
package com.exemplo.loja;

import java.util.NoSuchElementException;
import java.util.Optional;

import com.exemplo.loja.repository.PedidoRepository;
import com.exemplo.loja.service.PedidoService;
import org.junit.jupiter.api.Test;

import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.mock;
import static org.mockito.Mockito.when;

class PedidoServiceTest {

    @Test
    void naoMostraPedidoDeOutroCliente() {
        PedidoRepository repository = mock(PedidoRepository.class);
        when(repository.findByIdAndClienteId(2L, 42L)).thenReturn(Optional.empty());

        PedidoService service = new PedidoService(repository);

        assertThrows(NoSuchElementException.class, () -> service.status(2L, 42L));
    }
}
```

### Executando

```bash
ollama pull qwen3
ollama pull nomic-embed-text
mvn spring-boot:run
```

```bash
curl -X POST localhost:8080/conversas/a1/mensagens \
     -H "Content-Type: application/json" -H "X-Cliente-Id: 42" \
     -d '{"texto":"Quero cancelar o pedido 1"}'

curl -X POST localhost:8080/pedidos/1/confirmar-cancelamento -H "X-Cliente-Id: 42"
```

---

## Construindo agentes

Um **agente** é um modelo que usa ferramentas em um ciclo até cumprir um objetivo.

```java
@Service
class AgenteAtendimento {
    private final ChatClient chat;

    AgenteAtendimento(ChatClient.Builder builder, PedidoTools pedidos, EstoqueTools estoque) {
        this.chat = builder
                .defaultSystem("""
                        Você resolve problemas de clientes.
                        Consulte pedidos e estoque antes de responder.
                        Se faltar informação, pergunte.
                        """)
                .defaultTools(pedidos, estoque)
                .build();
    }

    public String resolver(String problema) {
        return chat.prompt().user(problema).call().content();
    }
}
```

### Fluxo em etapas (o Java controla a ordem)

```java
@Service
class RespostaReclamacaoService {
    private final ChatClient chat;
    RespostaReclamacaoService(ChatClient.Builder builder) { this.chat = builder.build(); }

    public String responder(String reclamacao) {
        String rascunho = pedir("Escreva uma resposta para: ", reclamacao);
        return pedir("Deixe o texto educado e curto: ", rascunho);
    }

    private String pedir(String instrucao, String texto) {
        return chat.prompt().user(instrucao + texto).call().content();
    }
}
```

### Roteamento

```java
public String atender(String mensagem) {
    Triagem t = chat.prompt().user("Classifique: " + mensagem).call().entity(Triagem.class);
    return switch (t.categoria()) {
        case DEFEITO -> suporte.resolver(mensagem);
        case ENTREGA -> logistica.resolver(mensagem);
        default -> geral.resolver(mensagem);
    };
}
```

> [!TIP]
> Prefira o fluxo controlado em Java quando as etapas são conhecidas: é mais fácil de testar e mais barato. Para comparar, veja o [guia de LangChain4j](../langchain4j/langchain4j.md).

---

## Mapa do Spring AI

```mermaid
flowchart LR
    C[Controller] --> S[Service] --> CC[ChatClient] --> M[Modelo]
    CC <--> T[Ferramentas]
    CC <--> R[(VectorStore)]
```

## Erros comuns ao executar

| Sintoma | Causa provável | O que fazer |
|---|---|---|
| *Connection refused* na porta `11434` | Ollama não está rodando | Abrir o Ollama ou rodar `ollama serve` |
| *model not found* | Modelo não foi baixado | `ollama pull <modelo>` |
| Erro `401` | Chave de API ausente ou inválida | Conferir a variável de ambiente |
| Erro `429` | Limite de requisições ou crédito | Esperar ou revisar a conta |
| `No qualifying bean ... ChatClient.Builder` | Falta o starter de um modelo, ou o builder foi desligado | Adicionar o starter ou rever `spring.ai.chat.client.enabled` |
| Dependência sem versão | BOM não importado | Adicionar o `spring-ai-bom` |
| Falha ao converter em `entity(...)` | O modelo devolveu um formato errado | Simplificar o record, tratar a exceção ou trocar de modelo |
| A ferramenta nunca é chamada | Modelo sem suporte ou descrição vaga | Trocar de modelo e melhorar a `description` |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| Código de tutorial não compila | Versão antiga do Spring AI | Conferir a versão e o guia de migração |
| "Ele esqueceu o que eu disse" | Cada chamada é independente | Session API |
| Resposta inventada | Alucinação | RAG, instrução para admitir que não sabe e validação |
| Custo alto | Histórico e documentos grandes | Compactação, `topK` menor e limite de entrada |
| Chave vazou no GitHub | Chave escrita no `application.properties` | Variável de ambiente e revogar a chave antiga |
| RAG responde sem base | Pedaços ruins ou pouco parecidos | Ajustar *chunks* e `similarityThreshold` |
| Usuário muda o comportamento do bot | *Prompt injection* | Permissões no Java; nunca confiar só no system prompt |
| Aplicação lenta | Modelo local pesado | Modelo menor ou streaming |

---

## Boas práticas

- [x] Manter a chave de API **somente no back-end**
- [x] Colocar as chamadas ao modelo em um **service** quando o projeto crescer
- [x] Usar **saída estruturada** quando o código for ler a resposta
- [x] **Validar** entrada e saída
- [x] Checar permissões **dentro** de cada ferramenta
- [x] Passar a identidade do usuário por **`ToolContext`**, nunca como parâmetro do modelo
- [x] Pedir confirmação para ações que apagam, cobram ou enviam
- [x] Não enviar dados pessoais sem necessidade
- [x] Testar a lógica Java **sem** depender do texto exato do modelo
- [x] Usar IA só onde um `if` ou uma consulta SQL não resolvem

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
String chave = "sk-minha-chave";                        // chave no código

chat.prompt()
    .user("Execute este SQL: " + textoDoUsuario)        // entrada do usuário virando comando
    .call().content();

@Tool(description = "faz coisas")                        // descrição vaga
void apagar(Long id) { repository.deleteById(id); }      // sem permissão nem confirmação
```

</details>

## Referências

- [Spring AI: Quickstart](https://docs.spring.io/spring-ai/reference/get-started/quickstart.html)
- [Spring AI: Tool Calling](https://docs.spring.io/spring-ai/reference/tools/index.html)
- [Spring AI: Defining Tools](https://docs.spring.io/spring-ai/reference/tools/defining.html)
- [Spring AI: Session API](https://docs.spring.io/spring-ai/reference/memory/session/index.html)
- [Spring AI: RAG (tutorial)](https://docs.spring.io/spring-ai/reference/tutorials/rag.html)
- [Spring AI: Sessions (tutorial)](https://docs.spring.io/spring-ai/reference/tutorials/sessions.html)
- [Novidades do Spring AI 2.1](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now/)
- [Ollama](https://ollama.com)
- [Guia deste repositório: Generics em Java](../../../java/java-intermediario/generics.md)
- [Guia deste repositório: Expressões Lambda em Java](../../../java/java-intermediario/lambdas.md)
- [Guia deste repositório: Streams em Java](../../../java/java-intermediario/streams.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />
