<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=LangChain4j%3A%20services%20e%20agentes&fontColor=ffffff&fontSize=34" />

# LangChain4j: services e agentes

![Java](https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.x-6DB33F?logo=springboot&logoColor=white)
![LangChain4j](https://img.shields.io/badge/LangChain4j-1.24.1-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> **LangChain4j** é uma biblioteca Java para aplicações e agentes com modelos de linguagem. É uma alternativa ao [Spring AI](../spring-ai/spring-ai.md): aprenda os dois e escolha **um** por projeto.

## Sumário

- [Conceitos](#conceitos)
- [Configuração](#configuração)
- [AI Service: a ideia central](#ai-service-a-ideia-central)
- [Saída estruturada](#saída-estruturada)
- [Ferramentas](#ferramentas)
- [Memória por usuário](#memória-por-usuário)
- [RAG](#rag)
- [Construindo services](#construindo-services)
- [Construindo agentes](#construindo-agentes)
- [Como uma chamada funciona](#como-uma-chamada-funciona)
- [Escrevendo bons prompts](#escrevendo-bons-prompts)
- [Qual recurso usar](#qual-recurso-usar)
- [Erros comuns](#erros-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## Conceitos

| Termo | Significado |
|---|---|
| **ChatModel** | A conexão com o modelo |
| **AI Service** | Interface que a biblioteca implementa |
| **Tool** | Método Java que o modelo pode pedir para executar |
| **Agent** | AI Service com objetivo, que pode ser combinado com outros |
| **AgenticScope** | Memória compartilhada entre agentes |

## Configuração

```xml
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-spring-boot4-starter</artifactId>
    <version>1.24.1-beta34</version>
</dependency>
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-ollama-spring-boot4-starter</artifactId>
    <version>1.24.1-beta34</version>
</dependency>
<!-- só para agentes -->
<dependency>
    <groupId>dev.langchain4j</groupId>
    <artifactId>langchain4j-agentic</artifactId>
    <version>1.24.1-beta34</version>
</dependency>
```

```properties
langchain4j.ollama.chat-model.base-url=http://localhost:11434
langchain4j.ollama.chat-model.model-name=qwen3
```

> [!NOTE]
> Os starters de Spring e o módulo de agentes ainda têm versão **beta**: a API pode mudar.

## AI Service: a ideia central

Você declara a interface, e a biblioteca implementa.

```java
@AiService
interface Tutor {
    @SystemMessage("Você é um tutor de Java. Responda em português.")
    String perguntar(@UserMessage String pergunta);
}

@RestController
class TutorController {
    private final Tutor tutor;
    TutorController(Tutor tutor) { this.tutor = tutor; }

    @GetMapping("/tutor")
    String perguntar(@RequestParam String q) { return tutor.perguntar(q); }
}
```

> [!IMPORTANT]
> O starter liga **automaticamente** aos AI Services os beans com `@Tool`. Quando houver services com permissões diferentes, use `wiringMode = EXPLICIT`.

## Saída estruturada

O tipo de retorno define o formato:

```java
enum Categoria { DEFEITO, ENTREGA, DUVIDA }
record Triagem(Categoria categoria, boolean urgente, String resumo) { }

@AiService
interface Classificador {
    @UserMessage("Classifique a mensagem do cliente: {{texto}}")
    Triagem classificar(@V("texto") String texto);
}
```

## Ferramentas

```java
@Component
class PedidoTools {
    private final PedidoService service;
    PedidoTools(PedidoService service) { this.service = service; }

    @Tool("Consulta o status de um pedido")
    String status(@P("Número do pedido") Long numero) {
        return service.status(numero);
    }
}
```

## Memória por usuário

```java
@AiService
interface Atendente {
    @SystemMessage("Você atende os clientes de uma loja.")
    String responder(@MemoryId String usuario, @UserMessage String mensagem);
}

@Configuration
class MemoriaConfig {
    @Bean
    ChatMemoryProvider memoria() {
        return id -> MessageWindowChatMemory.builder().id(id).maxMessages(20).build();
    }
}
```

Use como `@MemoryId` o usuário autenticado, nunca um valor livre da requisição.

## RAG

```java
@Bean
EmbeddingStore<TextSegment> store() { return new InMemoryEmbeddingStore<>(); }

@Bean
EmbeddingModel embeddingModel() {
    return OllamaEmbeddingModel.builder()
            .baseUrl("http://localhost:11434")
            .modelName("nomic-embed-text")
            .build();
}

@Bean
ContentRetriever retriever(EmbeddingStore<TextSegment> store, EmbeddingModel model) {
    return EmbeddingStoreContentRetriever.builder()
            .embeddingStore(store).embeddingModel(model).maxResults(4).build();
}

@Bean
ApplicationRunner carregar(EmbeddingStore<TextSegment> store, EmbeddingModel model) {
    return args -> EmbeddingStoreIngestor.builder()
            .documentSplitter(DocumentSplitters.recursive(500, 50))
            .embeddingStore(store).embeddingModel(model).build()
            .ingest(FileSystemDocumentLoader.loadDocument("docs/regulamento.txt"));
}
```

## Construindo services

O AI Service cuida da conversa com o modelo. O **service** cuida da regra: validar, decidir e salvar.

```java
@Service
class ChamadoService {
    private final Classificador classificador;
    private final ChamadoRepository repository;

    ChamadoService(Classificador classificador, ChamadoRepository repository) {
        this.classificador = classificador;
        this.repository = repository;
    }

    public Chamado abrir(String texto) {
        if (texto == null || texto.isBlank() || texto.length() > 1000) {
            throw new IllegalArgumentException("Texto inválido");
        }
        Triagem t;
        try {
            t = classificador.classificar(texto);
        } catch (RuntimeException e) {          // se o modelo falhar, o chamado não se perde
            t = new Triagem(Categoria.DUVIDA, false, texto);
        }
        return repository.save(new Chamado(t.categoria(), t.urgente(), t.resumo()));
    }
}
```

## Construindo agentes

Use agentes quando a tarefa tem **várias etapas**. Se uma chamada resolve, use um AI Service.

### 1. Sequencial: um depois do outro

```java
public interface Redator {
    @UserMessage("Escreva um rascunho de resposta para: {{reclamacao}}")
    @Agent(outputKey = "resposta", description = "Escreve o rascunho")
    String escrever(@V("reclamacao") String reclamacao);
}

public interface Revisor {
    @UserMessage("Revise o texto, deixando-o educado e curto: {{resposta}}")
    @Agent(outputKey = "resposta", description = "Revisa o texto")
    String revisar(@V("resposta") String resposta);
}

Redator redator = AgenticServices.agentBuilder(Redator.class).chatModel(model).build();
Revisor revisor = AgenticServices.agentBuilder(Revisor.class).chatModel(model).build();

UntypedAgent fluxo = AgenticServices.sequenceBuilder()
        .subAgents(redator, revisor)
        .outputKey("resposta")
        .build();

Object resposta = fluxo.invoke(Map.of("reclamacao", "Meu pedido atrasou"));
```

### 2. Loop: revisar até ficar bom

```java
public interface Avaliador {
    @UserMessage("Dê uma nota de 0.0 a 1.0 para a educação do texto. Só o número: {{resposta}}")
    @Agent(outputKey = "nota", description = "Avalia o texto")
    double avaliar(@V("resposta") String resposta);
}

UntypedAgent loop = AgenticServices.loopBuilder()
        .subAgents(avaliador, revisor)
        .maxIterations(3)                     // sempre limite
        .exitCondition(scope -> scope.readState("nota", 0.0) >= 0.8)
        .build();
```

### 3. Condicional: escolher o especialista

Depois de um agente que grava `categoria`, escolha quem executa:

```java
UntypedAgent especialistas = AgenticServices.conditionalBuilder()
        .subAgents(s -> s.readState("categoria", Categoria.DUVIDA) == Categoria.DEFEITO, suporte)
        .subAgents(s -> s.readState("categoria", Categoria.DUVIDA) == Categoria.ENTREGA, logistica)
        .build();
```

### 4. Supervisor: o modelo decide a ordem

```java
SupervisorAgent supervisor = AgenticServices.supervisorBuilder()
        .chatModel(model)
        .subAgents(suporte, logistica, revisor)
        .build();

String resultado = supervisor.invoke("Cliente diz que o produto chegou quebrado");
```

| Padrão | Previsibilidade | Quando usar |
|---|---|---|
| Sequencial | Alta | Etapas fixas |
| Loop | Média | Melhorar um resultado |
| Condicional | Alta | Roteamento |
| Supervisor | Baixa | Caminho desconhecido |

## Como uma chamada funciona

```mermaid
sequenceDiagram
    Service->>AI Service: classificar(texto)
    AI Service->>Modelo: prompt e formato esperado
    Modelo-->>AI Service: resposta
    AI Service-->>Service: record Triagem
```

## Escrevendo bons prompts

```java
@SystemMessage("""
        Você é o atendente de uma loja de eletrônicos.
        Regras:
        - responda em português, em até 3 frases;
        - não invente prazos nem preços;
        - se não souber, diga que vai encaminhar para uma pessoa.
        """)
String responder(@UserMessage String pergunta);
```

Diga o papel, as regras e o que fazer quando faltar informação. O prompt orienta, mas **não garante**: regras importantes precisam ser conferidas no Java.

## Qual recurso usar

| Necessidade | Recurso |
|---|---|
| Gerar ou classificar texto | AI Service |
| Consultar dados atuais | Ferramenta |
| Responder com base em documentos | RAG |
| Várias etapas | Agentes |

## Erros comuns

| Sintoma | Causa provável |
|---|---|
| Starter não sobe no Boot 4 | Uso do artefato `-spring-boot-starter` (Boot 3) |
| Bean do AI Service não existe | Pacote fora da varredura do Spring |
| Variável `{{x}}` vazia | Falta `@V("x")` |
| Loop caro | Falta `maxIterations` |

## Boas práticas

- [x] Manter permissões dentro das ferramentas
- [x] Preferir fluxos fixos ao supervisor
- [x] Limitar iterações e memória
- [x] Confirmar com uma pessoa ações que apagam ou cobram
- [x] Testar o service com o AI Service simulado (Mockito)

## Referências

- [LangChain4j: documentação](https://docs.langchain4j.dev)
- [LangChain4j para Spring Boot](https://github.com/langchain4j/langchain4j-spring)
- [Agentes (tutorial)](https://github.com/langchain4j/langchain4j/blob/main/docs/docs/tutorials/agents.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />