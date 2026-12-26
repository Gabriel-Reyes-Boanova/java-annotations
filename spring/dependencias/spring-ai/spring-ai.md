<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Spring%20AI&fontColor=ffffff&fontSize=34" />

# Spring AI

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2-brightgreen?logo=springboot&logoColor=white)
![Spring AI](https://img.shields.io/badge/Spring%20AI-2.1-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica o **Spring AI**: para que serve, como conversar com um modelo, receber objetos Java, deixar o modelo chamar seus métodos, manter a memória da conversa, responder com base em documentos (RAG) e usar o MCP. Alguns pontos usam [generics](../../../java/java-intermediario/generics.md), [lambdas](../../../java/java-intermediario/lambdas.md) e [streams](../../../java/java-intermediario/streams.md).

## Sumário

- [O que é o Spring AI](#o-que-é-o-spring-ai)
- [Por que usar](#por-que-usar)
- [Configuração do projeto](#configuração-do-projeto)
- [ChatClient](#chatclient)
- [Prompts e templates](#prompts-e-templates)
- [Saída estruturada](#saída-estruturada)
- [Tool calling](#tool-calling)
- [Memória de conversa](#memória-de-conversa)
- [Embeddings e RAG](#embeddings-e-rag)
- [MCP](#mcp)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Services na prática](#services-na-prática)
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
   começa o pedido   mensagem do     envia e espera     texto da resposta
                       usuário
```

### Resposta em partes (streaming)

```java
Flux<String> partes = chatClient.prompt()
        .user(mensagem)
        .stream()
        .content();
```

| Método | Devolve | Quando usar |
|---|---|---|
| `call().content()` | `String` | Resposta inteira de uma vez |
| `call().entity(...)` | Objeto Java | Quando o código vai usar os dados |
| `call().chatResponse()` | `ChatResponse` | Para ver metadados e tokens |
| `stream().content()` | `Flux<String>` | Texto aparecendo aos poucos |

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
| `No qualifying bean ... ChatClient.Builder` | Falta o starter de um modelo | Adicionar o starter |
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
- [Spring AI: RAG (tutorial)](https://docs.spring.io/spring-ai/reference/tutorials/rag.html)
- [Spring AI: Sessions (tutorial)](https://docs.spring.io/spring-ai/reference/tutorials/sessions.html)
- [Novidades do Spring AI 2.1](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now/)
- [Ollama](https://ollama.com)
- [Guia deste repositório: Generics em Java](../../../java/java-intermediario/generics.md)
- [Guia deste repositório: Expressões Lambda em Java](../../../java/java-intermediario/lambdas.md)
- [Guia deste repositório: Streams em Java](../../../java/java-intermediario/streams.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />