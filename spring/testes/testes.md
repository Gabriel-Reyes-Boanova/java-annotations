<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Testes%20em%20Java%20e%20Spring%20Boot&fontColor=ffffff&fontSize=34" />

# Testes em Java e Spring Boot

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Spring Boot](https://img.shields.io/badge/Spring%20Boot%204-6DB33F?style=for-the-badge&logo=springboot&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que é um teste automatizado](#o-que-é-um-teste-automatizado)
- [Tipos de teste](#tipos-de-teste)
- [Onde criar os testes](#onde-criar-os-testes)
- [Dependências](#dependências)
- [O código que vamos testar](#o-código-que-vamos-testar)
- [Anatomia de um teste](#anatomia-de-um-teste)
- [JUnit](#junit)
- [Mockito](#mockito)
- [MockMvc](#mockmvc)
- [Testcontainers](#testcontainers)
- [Teste da aplicação inteira](#teste-da-aplicação-inteira)
- [Como rodar](#como-rodar)
- [Erros comuns](#erros-comuns)
- [Boas práticas](#boas-práticas)
- [Referências](#referências)

---

## O que é um teste automatizado

É um **código que executa o seu código** e confere se o resultado é o esperado. Em vez de subir a aplicação, abrir o Postman e olhar a resposta a cada mudança, você escreve a verificação uma vez e roda quantas vezes quiser.

| Para que serve | No dia a dia |
|---|---|
| Descobrir quebras cedo | Você muda uma regra e o teste mostra o que mais foi afetado |
| Refatorar com segurança | Reorganiza o código e confirma que o comportamento continua igual |
| Documentar a regra | O nome do teste diz o que o sistema deve fazer |
| Proteger o time | A esteira de CI roda os testes antes de aceitar um *merge* |

> [!NOTE]
> Teste passando não prova que não há erros. Prova que os **casos que você escreveu** funcionam. Por isso os caminhos de erro importam.

---

## Tipos de teste

| Tipo | O que testa | Sobe o Spring? | Ferramentas | Velocidade |
|---|---|---|---|---|
| **Unidade** | Uma classe isolada | Não | JUnit e Mockito | Muito rápido |
| **Web** | Controller: URL, JSON e status | Só a camada web | `@WebMvcTest` e MockMvc | Rápido |
| **Repositório** | Consultas e mapeamento | Só a camada JPA | `@DataJpaTest` e Testcontainers | Médio |
| **Integração** | Tudo junto | Sim, inteiro | `@SpringBootTest` | Mais lento |

```mermaid
flowchart TD
    I["Poucos: integração"] --> W["Alguns: web e repositório"] --> U["Muitos: unidade"]
```

Essa é a **pirâmide de testes**. A base é larga porque testes de unidade são rápidos e apontam o erro com precisão. O topo é pequeno porque testes de integração demoram e, quando falham, há mais lugares para investigar.

**Como escolher:** a regra é um cálculo ou um `if`? Unidade. A dúvida é sobre URL, JSON, validação ou status? Web. A dúvida é sobre SQL ou mapeamento? Repositório. Quer saber se as peças conversam? Integração.

---

## Onde criar os testes

Os testes ficam em `src/test/java`, **espelhando os pacotes** de `src/main/java`.

```text
loja/
├── pom.xml
└── src/
    ├── main/java/br/com/exemplo/loja/
    │   ├── LojaApplication.java
    │   └── produto/
    │       ├── Produto.java
    │       ├── ProdutoRepository.java
    │       ├── ProdutoService.java
    │       └── ProdutoController.java
    └── test/java/br/com/exemplo/loja/
        └── produto/
            ├── ProdutoServiceTest.java        # unidade
            ├── ProdutoControllerTest.java     # web
            ├── ProdutoRepositoryIT.java       # repositório
            └── ProdutoIT.java                 # integração
```

| Regra | Por quê |
|---|---|
| Mesmo pacote da classe testada | O teste enxerga classes e métodos sem modificador (visíveis no pacote) |
| Nome `ClasseTest` | O Maven (`surefire`) reconhece e roda em `mvn test` |
| Nome `ClasseIT` | Teste de integração, rodado pelo `failsafe` em `mvn verify` |
| Arquivos de apoio em `src/test/resources` | Configurações e JSON usados só nos testes |

> [!TIP]
> No IntelliJ, com o cursor no nome da classe, pressione `Alt + Enter` e escolha **Create Test**. A IDE cria o arquivo no lugar certo.

> [!IMPORTANT]
> Os testes do Spring procuram a classe `@SpringBootApplication` subindo pelos pacotes. Se o teste estiver fora de `br.com.exemplo.loja`, aparece o erro `Unable to find a @SpringBootConfiguration`.

---

## Dependências

No `pom.xml`, com Spring Boot 4:

```xml
<!-- JUnit, Mockito, AssertJ e MockMvc -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-webmvc-test</artifactId>
    <scope>test</scope>
</dependency>
<!-- @DataJpaTest -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-data-jpa-test</artifactId>
    <scope>test</scope>
</dependency>
<!-- @ServiceConnection -->
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-testcontainers</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>testcontainers-junit-jupiter</artifactId>
    <scope>test</scope>
</dependency>
<dependency>
    <groupId>org.testcontainers</groupId>
    <artifactId>testcontainers-postgresql</artifactId>
    <scope>test</scope>
</dependency>
```

`<scope>test</scope>` significa que a biblioteca só existe nos testes e **não vai** para o `.jar` de produção.

Para os testes `*IT`, adicione o plugin (com o `spring-boot-starter-parent`, a versão e os objetivos já vêm configurados):

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
</plugin>
```

---

## O código que vamos testar

Um cadastro de produtos, usado em todos os exemplos. A validação precisa do `spring-boot-starter-validation`.

```java
@Entity
public class Produto {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nome;

    protected Produto() { }
    public Produto(String nome) { this.nome = nome; }
    public Produto(Long id, String nome) { this.id = id; this.nome = nome; }

    public Long getId() { return id; }
    public String getNome() { return nome; }
}
```

```java
public interface ProdutoRepository extends JpaRepository<Produto, Long> {
    boolean existsByNome(String nome);
}
```

```java
@Service
public class ProdutoService {
    private final ProdutoRepository repository;

    public ProdutoService(ProdutoRepository repository) { this.repository = repository; }

    public String nome(Long id) {
        return repository.findById(id)
                .map(Produto::getNome)
                .orElseThrow(() -> new ResponseStatusException(HttpStatus.NOT_FOUND));
    }

    public Produto criar(String nome) {
        if (repository.existsByNome(nome)) {
            throw new ResponseStatusException(HttpStatus.CONFLICT);
        }
        return repository.save(new Produto(nome.trim()));
    }
}
```

```java
public record ProdutoRequest(@NotBlank String nome) { }
```

```java
@RestController
@RequestMapping("/produtos")
public class ProdutoController {
    private final ProdutoService service;

    public ProdutoController(ProdutoService service) { this.service = service; }

    @GetMapping("/{id}/nome")
    public String nome(@PathVariable Long id) { return service.nome(id); }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public void criar(@Valid @RequestBody ProdutoRequest request) {
        service.criar(request.nome());
    }
}
```

---

## Anatomia de um teste

Todo teste tem três momentos, chamados de **AAA** (*Arrange, Act, Assert*):

| Momento | Pergunta | Exemplo |
|---|---|---|
| **Preparar** | O que precisa existir? | Criar objetos e definir o que o mock responde |
| **Agir** | O que estou testando? | Chamar **um** método |
| **Verificar** | Deu certo? | Comparar o resultado com o esperado |

```java
@Test
@DisplayName("deve somar os preços do carrinho")
void deveSomarOsPrecos() {
    // preparar
    var precos = List.of(10, 20);

    // agir
    int total = precos.stream().mapToInt(Integer::intValue).sum();

    // verificar
    assertEquals(30, total);
}
```

---

## JUnit

### O que é

É a biblioteca que **encontra, executa e avalia** os testes. Sem ela, você teria que escrever um `main` e conferir a saída no olho.

### Anotações

Anotação é a marcação com `@` que diz ao JUnit como tratar um método ou classe.

| Anotação | O que faz | Quando usar |
|---|---|---|
| `@Test` | Marca um método como teste | Em todo teste simples |
| `@DisplayName` | Dá um nome legível no relatório | Para descrever a regra em português |
| `@BeforeEach` | Roda antes de **cada** teste | Recriar objetos usados em todos |
| `@AfterEach` | Roda depois de cada teste | Limpar arquivos ou dados |
| `@BeforeAll` | Roda uma vez, antes de todos (`static`) | Preparações caras |
| `@AfterAll` | Roda uma vez, no fim (`static`) | Liberar recursos |
| `@ParameterizedTest` | Repete o teste com valores diferentes | Vários casos da mesma regra |
| `@CsvSource` | Fornece linhas de valores | Junto do `@ParameterizedTest` |
| `@ValueSource` | Fornece um valor por execução | Um único parâmetro |
| `@Nested` | Agrupa testes em uma classe interna | Separar por método ou cenário |
| `@Disabled` | Desliga o teste | Temporário, sempre com o motivo |

### Métodos de verificação (*assertions*)

Vêm de `org.junit.jupiter.api.Assertions`. A ordem é sempre **esperado, obtido**.

| Método | Verifica |
|---|---|
| `assertEquals(esperado, obtido)` | Se os valores são iguais |
| `assertNotEquals(a, b)` | Se são diferentes |
| `assertTrue(condicao)` e `assertFalse(condicao)` | Se a condição é verdadeira ou falsa |
| `assertNull(x)` e `assertNotNull(x)` | Se é nulo ou não |
| `assertThrows(Tipo.class, () -> ...)` | Se o código lança a exceção; devolve a exceção |
| `assertDoesNotThrow(() -> ...)` | Se o código não lança nada |
| `assertAll(...)` | Executa várias verificações e mostra todas as falhas |

### Exemplo

```java
class Calculadora {
    int dividir(int a, int b) { return a / b; }
}
```

```java
import org.junit.jupiter.api.*;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
import static org.junit.jupiter.api.Assertions.*;

class CalculadoraTest {

    private Calculadora calc;

    @BeforeEach
    void preparar() {                       // um objeto novo para cada teste
        calc = new Calculadora();
    }

    @Test
    @DisplayName("divide dois números")
    void divide() {
        assertEquals(5, calc.dividir(10, 2));
    }

    @Test
    void falhaAoDividirPorZero() {
        assertThrows(ArithmeticException.class, () -> calc.dividir(1, 0));
    }

    @ParameterizedTest
    @CsvSource({"10,2,5", "9,3,3", "7,2,3"})   // a, b, esperado (divisão inteira)
    void variosCasos(int a, int b, int esperado) {
        assertEquals(esperado, calc.dividir(a, b));
    }
}
```

### Errado e certo

**❌ Errado**

```java
@Test
void teste1() {
    calc.dividir(10, 2);
    System.out.println("ok");       // não verifica nada: passa mesmo com resultado errado
}
```

**✅ Certo**

```java
@Test
void deveDividirDezPorDois() {
    assertEquals(5, calc.dividir(10, 2));
}
```

---

## Mockito

### O que é

O Mockito cria **objetos falsos (mocks)** no lugar das dependências. O `ProdutoService` precisa de um repositório, mas, no teste de unidade, não queremos banco. O mock responde exatamente o que você mandar.

**Para que serve:** testar a regra isolada, simular situações difíceis (banco fora do ar) e confirmar se uma chamada aconteceu.

### Anotações

| Anotação | O que faz |
|---|---|
| `@ExtendWith(MockitoExtension.class)` | Liga o Mockito ao JUnit; sem ela, os `@Mock` ficam nulos |
| `@Mock` | Cria o objeto falso |
| `@InjectMocks` | Cria a classe testada de verdade e entrega os mocks a ela |
| `@Captor` | Cria um capturador de argumentos |
| `@Spy` | Usa um objeto real, permitindo substituir partes (use pouco) |

### Métodos

| Método | Para que serve |
|---|---|
| `when(chamada).thenReturn(valor)` | Define a resposta do mock |
| `when(chamada).thenThrow(excecao)` | Faz o mock lançar um erro |
| `doThrow(excecao).when(mock).metodo()` | O mesmo, para métodos `void` |
| `verify(mock).metodo()` | Confirma que foi chamado uma vez |
| `verify(mock, times(2))` | Confirma a quantidade de chamadas |
| `verify(mock, never())` | Confirma que **não** foi chamado |
| `any()` e `eq(valor)` | Aceita qualquer argumento, ou um específico |
| `captor.capture()` e `captor.getValue()` | Guarda e lê o argumento recebido |

Um mock sem `when` devolve um valor vazio: `null`, `0`, `false`, lista vazia ou `Optional.empty()`.

### Exemplo completo

```java
import org.junit.jupiter.api.*;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.*;
import org.mockito.junit.jupiter.MockitoExtension;
import static org.junit.jupiter.api.Assertions.*;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.*;

@ExtendWith(MockitoExtension.class)
class ProdutoServiceTest {

    @Mock ProdutoRepository repository;          // falso
    @InjectMocks ProdutoService service;         // verdadeiro, usando o falso
    @Captor ArgumentCaptor<Produto> salvo;

    @Test
    void devolveONome() {
        when(repository.findById(1L)).thenReturn(Optional.of(new Produto(1L, "Mouse")));

        assertEquals("Mouse", service.nome(1L));
    }

    @Test
    void produtoInexistenteGera404() {
        when(repository.findById(9L)).thenReturn(Optional.empty());

        var erro = assertThrows(ResponseStatusException.class, () -> service.nome(9L));

        assertEquals(HttpStatus.NOT_FOUND, erro.getStatusCode());
    }

    @Test
    void removeEspacosAntesDeSalvar() {
        service.criar("  Teclado  ");

        verify(repository).save(salvo.capture());               // o que foi salvo?
        assertEquals("Teclado", salvo.getValue().getNome());
    }

    @Test
    void naoSalvaNomeRepetido() {
        when(repository.existsByNome("Mouse")).thenReturn(true);

        assertThrows(ResponseStatusException.class, () -> service.criar("Mouse"));

        verify(repository, never()).save(any());                // garante que nada foi gravado
    }
}
```

> [!NOTE]
> Este exemplo mostra um detalhe da regra: `existsByNome` recebe o nome **antes** do `trim()`. `" Mouse "` passaria pela verificação e seria salvo como `"Mouse"`, duplicado. O certo é fazer o `trim()` no início de `criar`. Escrever testes ajuda a achar esse tipo de falha.

### Errado e certo

**❌ Errado:** simular a própria classe que está sendo testada.

```java
@Mock ProdutoService service;

when(service.nome(1L)).thenReturn("Mouse");
assertEquals("Mouse", service.nome(1L));     // testa o Mockito, não o seu código
```

**✅ Certo:** simular só a **dependência**.

```java
@Mock ProdutoRepository repository;
@InjectMocks ProdutoService service;
```

---

## MockMvc

### O que é

Ferramenta do Spring que **simula requisições HTTP** no controller, sem abrir porta nem subir servidor.

**Para que serve:** conferir URL, verbo, status, JSON e validação. O service é substituído por um mock, porque a regra já foi testada na unidade.

### Anotações

| Anotação | O que faz |
|---|---|
| `@WebMvcTest(ProdutoController.class)` | Sobe só a camada web, com o controller indicado |
| `@Autowired` | Pede ao Spring um objeto pronto, como o `MockMvc` |
| `@MockitoBean` | Coloca um mock **dentro do contexto do Spring** |
| `@WithMockUser` | Simula um usuário logado (Spring Security) |

**`@Mock` ou `@MockitoBean`?** `@Mock` é do Mockito puro, sem Spring. `@MockitoBean` é para quando o Spring está no teste e o controller precisa receber o mock.

### Métodos

| Método | Para que serve |
|---|---|
| `mvc.perform(...)` | Executa a requisição |
| `get`, `post`, `put`, `delete` | Escolhem o verbo e a URL |
| `.contentType(...)` | Informa o formato do corpo enviado |
| `.content("...")` | Corpo da requisição |
| `.andExpect(...)` | Verifica a resposta |
| `status().isOk()`, `isCreated()`, `isBadRequest()`, `isNotFound()` | 200, 201, 400, 404 |
| `content().string("...")` | Compara o corpo como texto |
| `jsonPath("$.nome").value("...")` | Lê um campo de uma resposta JSON |
| `.andDo(print())` | Imprime requisição e resposta, útil para depurar |

### Exemplo

```java
import org.springframework.boot.webmvc.test.autoconfigure.WebMvcTest;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.*;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.*;

@WebMvcTest(ProdutoController.class)
class ProdutoControllerTest {

    @Autowired MockMvc mvc;
    @MockitoBean ProdutoService service;

    @Test
    void responde200ComONome() throws Exception {
        when(service.nome(1L)).thenReturn("Mouse");

        mvc.perform(get("/produtos/1/nome"))
           .andExpect(status().isOk())
           .andExpect(content().string("Mouse"));
    }

    @Test
    void responde400ComNomeVazio() throws Exception {
        mvc.perform(post("/produtos")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"nome\":\"\"}"))
           .andExpect(status().isBadRequest());

        verify(service, never()).criar(any());      // a validação barrou antes
    }
}
```

> [!WARNING]
> Com Spring Security no projeto, o teste pode responder `401` ou `403`. Use `@WithMockUser` no teste e, em `POST`, `PUT` e `DELETE` com CSRF ativo, adicione `.with(csrf())`. No Boot 4, inclua também o `spring-boot-starter-security-test`.

---

## Testcontainers

### O que é

Biblioteca que **sobe um banco real em um contêiner Docker** durante o teste e o descarta no fim.

**Para que serve:** testar com o mesmo banco da produção. Um banco em memória como o H2 aceita ou rejeita SQL de forma diferente do PostgreSQL.

> [!IMPORTANT]
> O Docker precisa estar **rodando**. Sem ele, o teste falha antes de começar.

### Anotações

| Anotação | O que faz |
|---|---|
| `@DataJpaTest` | Sobe só a parte de JPA; cada teste é desfeito (*rollback*) no fim |
| `@Testcontainers` | Faz o JUnit gerenciar os contêineres da classe |
| `@Container` | Marca o contêiner; `static` significa um para a classe toda |
| `@ServiceConnection` | Entrega URL, usuário e senha do contêiner ao Spring |

### Exemplo

```java
import org.springframework.boot.data.jpa.test.autoconfigure.DataJpaTest;
import org.springframework.boot.testcontainers.service.connection.ServiceConnection;
import org.testcontainers.junit.jupiter.Container;
import org.testcontainers.junit.jupiter.Testcontainers;
import org.testcontainers.postgresql.PostgreSQLContainer;

@DataJpaTest(properties = "spring.jpa.hibernate.ddl-auto=create-drop")
@Testcontainers
class ProdutoRepositoryIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17");

    @Autowired ProdutoRepository repository;

    @Test
    void encontraPeloNome() {
        repository.save(new Produto("Mouse"));

        assertTrue(repository.existsByNome("Mouse"));
        assertFalse(repository.existsByNome("Teclado"));
    }
}
```

**O que vale testar:** consultas que você escreveu (`@Query`, métodos derivados), restrições como `unique` e relacionamentos. Não é preciso testar o `save` do Spring Data.

> [!NOTE]
> O `create-drop` cria as tabelas a partir das entidades. Se o projeto usa Flyway ou Liquibase, prefira rodar as migrações no teste.

---

## Teste da aplicação inteira

`@SpringBootTest` sobe **todo o contexto**, sem mocks: requisição, controller, service, repositório e banco.

```java
import org.springframework.boot.webmvc.test.autoconfigure.AutoConfigureMockMvc;

@SpringBootTest(properties = "spring.jpa.hibernate.ddl-auto=create-drop")
@AutoConfigureMockMvc                       // disponibiliza o MockMvc
@Testcontainers
class ProdutoIT {

    @Container
    @ServiceConnection
    static PostgreSQLContainer postgres = new PostgreSQLContainer("postgres:17");

    @Autowired MockMvc mvc;
    @Autowired ProdutoRepository repository;

    @BeforeEach
    void limpar() { repository.deleteAll(); }

    @Test
    void criaUmProduto() throws Exception {
        mvc.perform(post("/produtos")
                .contentType(MediaType.APPLICATION_JSON)
                .content("{\"nome\":\"Mouse\"}"))
           .andExpect(status().isCreated());

        assertTrue(repository.existsByNome("Mouse"));
    }
}
```

Use poucos testes assim, para os fluxos mais importantes: cadastro, login, compra.

---

## Como rodar

| Comando | O que faz |
|---|---|
| `./mvnw test` | Roda os testes `*Test` |
| `./mvnw verify` | Roda também os `*IT` |
| `./mvnw test -Dtest=ProdutoServiceTest` | Só uma classe |
| `./mvnw test -Dtest=ProdutoServiceTest#devolveONome` | Só um método |

No Windows, use `mvnw.cmd`. No IntelliJ, clique no ▶ verde ao lado da classe ou do método.

### Como ler uma falha

```text
expected: <5> but was: <4>
```

1. Veja o **nome do teste** que falhou.
2. Compare o esperado (`expected`) com o obtido (`was`).
3. Abra a **primeira linha do seu código** no *stack trace*.
4. Decida: o erro está no código ou no que o teste esperava?

---

## Erros comuns

| Erro | Causa provável | Solução |
|---|---|---|
| `NullPointerException` no service do teste | Faltou `@ExtendWith(MockitoExtension.class)` | Adicione a anotação |
| `UnnecessaryStubbingException` | Há um `when` que o teste não usa | Remova o `when` que sobrou |
| `NoSuchBeanDefinitionException` no `@WebMvcTest` | O controller depende de um bean não simulado | Declare com `@MockitoBean` |
| `Unable to find a @SpringBootConfiguration` | Teste em pacote errado | Espelhe os pacotes |
| `Could not find a valid Docker environment` | Docker parado | Inicie o Docker |
| `401` ou `403` | Spring Security | `@WithMockUser` e `csrf()` |
| Teste passa sozinho e falha junto com os outros | Estado compartilhado | Limpe os dados e não use variáveis `static` mutáveis |

---

## Boas práticas

- [x] Um comportamento por teste, com nome que diz o esperado.
- [x] Testes independentes: a ordem de execução não pode importar.
- [x] Testar os caminhos de erro, não só o de sucesso.
- [x] Testar o **resultado**, não cada linha interna. Use `verify` quando a chamada for o próprio efeito (salvar, enviar).
- [x] Nunca chamar serviços reais (e-mail, pagamento) nos testes.
- [x] Rodar os testes antes do *commit*.

---

## Referências

- [JUnit: guia do usuário](https://docs.junit.org/current/user-guide/)
- [Mockito](https://site.mockito.org/)
- [Spring Boot: Testing](https://docs.spring.io/spring-boot/reference/testing/index.html)
- [Testcontainers para Java](https://java.testcontainers.org/)

Veja também: [H2](../dependencias/banco-de-dados/h2.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />