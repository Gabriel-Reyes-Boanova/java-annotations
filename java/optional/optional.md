<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&fontColor=ffffff&fontSize=34&text=Optional" />

# Optional

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que é Optional](#o-que-é-optional)
- [Como criar](#como-criar)
- [Criando um método com Optional em Java](#criando-um-método-com-optional-em-java)
- [Métodos](#métodos)
- [Mais métodos](#mais-métodos)
- [Encadeando](#encadeando)
- [Optional no Spring](#optional-no-spring)
- [Exemplo completo](#exemplo-completo)
- [Quando não usar](#quando-não-usar)

## O que é Optional

É uma "caixa" que **pode ou não** ter um valor. Serve para um método avisar, no próprio retorno, que o resultado pode não existir, em vez de devolver `null` sem avisar.

```mermaid
flowchart LR
    B[buscar] --> P{achou?}
    P -->|sim| V["Optional com valor"]
    P -->|não| E["Optional vazio"]
```

## Como criar

```java
Optional.of("a");              // valor não pode ser null
Optional.ofNullable(talvez);   // aceita null
Optional.empty();              // vazio
```

## Criando um método com Optional em Java

O tipo de retorno passa a ser `Optional<T>`, e o método **nunca** devolve `null`.

```java
// antes: quem chama pode esquecer de verificar
Usuario buscar(String email) { return usuarios.get(email); }

// depois: a assinatura avisa que pode não existir
Optional<Usuario> buscar(String email) {
    return Optional.ofNullable(usuarios.get(email));
}
```

Com `stream`, alguns métodos já devolvem `Optional`:

```java
Optional<Usuario> primeiro = lista.stream()
        .filter(u -> u.ativo())
        .findFirst();
```

## Métodos

| Método | O que faz |
|---|---|
| `isPresent()`, `isEmpty()` | Verifica se há valor |
| `ifPresent(acao)` | Executa se houver |
| `ifPresentOrElse(a, b)` | Uma ação para cada caso |
| `map(f)` | Transforma o valor |
| `flatMap(f)` | Transforma quando `f` já devolve `Optional` |
| `filter(p)` | Mantém só se atender |
| `orElse(x)` | Valor padrão, sempre calculado |
| `orElseGet(f)` | Padrão calculado só se precisar |
| `orElseThrow(f)` | Lança exceção se vazio |

## Mais métodos

```java
// ifPresentOrElse: uma ação para cada caso
achado.ifPresentOrElse(
        u -> System.out.println(u.nome()),
        () -> System.out.println("não achei"));

// or: tenta outra fonte, também Optional
Optional<Usuario> r = buscarNoCache(email).or(() -> buscarNoBanco(email));

// flatMap: evita Optional<Optional<T>>
Optional<String> telefone = buscar(email).flatMap(Usuario::telefone);  // telefone() devolve Optional

// stream: descarta os vazios de uma lista
List<Usuario> encontrados = emails.stream()
        .map(this::buscar)
        .flatMap(Optional::stream)
        .toList();
```

| `orElse(x)` | `orElseGet(f)` |
|---|---|
| `x` é calculado **sempre** | `f` só roda se estiver vazio |
| Bom para constantes | Bom para consultas e criação de objetos |

## Encadeando

```java
String cidade = buscarUsuario(id)
        .map(Usuario::endereco)
        .map(Endereco::cidade)
        .filter(c -> !c.isBlank())
        .orElse("Não informada");
```

## Optional no Spring

```mermaid
flowchart LR
    R["Repository devolve Optional"] --> S["Service decide o que fazer se vazio"] --> C["Controller responde 200 ou 404"]
```

### 1. Repository

O `JpaRepository` **já traz** `findById`, que devolve `Optional`. Nos métodos que você declarar, basta usar `Optional` no retorno.

```java
public interface UsuarioRepository extends JpaRepository<Usuario, Long> {

    Optional<Usuario> findByEmail(String email);

    Optional<Usuario> findFirstByNomeOrderByIdDesc(String nome);

    @Query("select u from Usuario u where u.cpf = :cpf")
    Optional<Usuario> buscarPorCpf(@Param("cpf") String cpf);

    boolean existsByEmail(String email);      // só quer saber se existe
}
```

| Retorno | Use quando |
|---|---|
| `Optional<T>` | Zero ou **um** resultado |
| `List<T>` | Vários (vazia se não houver) |
| `boolean existsBy...` | Só importa se existe |

> [!WARNING]
> Se uma consulta com retorno `Optional` achar **mais de um** registro, o Spring lança `IncorrectResultSizeDataAccessException`. Garanta a unicidade no banco ou use `findFirstBy`.

### 2. Exceção própria e service

```java
public class UsuarioNaoEncontradoException extends RuntimeException {
    public UsuarioNaoEncontradoException(Long id) {
        super("Usuário " + id + " não encontrado");
    }
}

public record UsuarioResponse(Long id, String nome, String email) {
    static UsuarioResponse de(Usuario u) {
        return new UsuarioResponse(u.getId(), u.getNome(), u.getEmail());
    }
}

@Service
public class UsuarioService {

    private final UsuarioRepository repository;

    public UsuarioService(UsuarioRepository repository) { this.repository = repository; }

    // obrigatório existir
    public UsuarioResponse buscar(Long id) {
        return repository.findById(id)
                .map(UsuarioResponse::de)
                .orElseThrow(() -> new UsuarioNaoEncontradoException(id));
    }

    // pode não existir: quem chama decide
    public Optional<UsuarioResponse> procurar(String email) {
        return repository.findByEmail(email).map(UsuarioResponse::de);
    }

    // buscar ou criar
    @Transactional
    public Usuario obterOuCriar(String email) {
        return repository.findByEmail(email)
                .orElseGet(() -> repository.save(new Usuario("Novo", email)));
    }

    // atualizar somente se existir
    @Transactional
    public void renomear(Long id, String nome) {
        Usuario usuario = repository.findById(id)
                .orElseThrow(() -> new UsuarioNaoEncontradoException(id));
        usuario.setNome(nome);
    }
}
```

Em `obterOuCriar`, duas requisições ao mesmo tempo podem tentar criar o mesmo e-mail. Tenha uma restrição `unique` na coluna.

### 3. Controller

```java
@RestController
@RequestMapping("/usuarios")
public class UsuarioController {

    private final UsuarioService service;

    public UsuarioController(UsuarioService service) { this.service = service; }

    @GetMapping("/{id}")
    public UsuarioResponse buscar(@PathVariable Long id) {
        return service.buscar(id);
    }

    @GetMapping
    public ResponseEntity<UsuarioResponse> procurar(@RequestParam String email) {
        return ResponseEntity.of(service.procurar(email));   // 200 ou 404
    }
}

@RestControllerAdvice
class ErrosHandler {
    @ExceptionHandler(UsuarioNaoEncontradoException.class)
    ProblemDetail naoEncontrado(UsuarioNaoEncontradoException e) {
        return ProblemDetail.forStatusAndDetail(HttpStatus.NOT_FOUND, e.getMessage());
    }
}
```

A entidade `Usuario` precisa do construtor `(nome, email)`, dos getters e de `setNome`.

### Parâmetro opcional na requisição

```java
@GetMapping("/busca")
List<String> buscar(@RequestParam Optional<String> nome) {
    return nome.map(service::porNome).orElseGet(service::todos);
}
```

É uma conveniência que o Spring MVC aceita. Fora disso, evite `Optional` como parâmetro.

## Exemplo completo

Salve como `Busca.java` e rode com `java Busca.java`.

```java
import java.util.*;

public class Busca {
    static final Map<Integer, String> NOMES = Map.of(1, "Ana");

    static Optional<String> buscar(int id) {
        return Optional.ofNullable(NOMES.get(id));
    }

    public static void main(String[] args) {
        System.out.println(buscar(1).map(String::toUpperCase).orElse("?"));
        System.out.println(buscar(2).map(String::toUpperCase).orElse("?"));
        buscar(1).ifPresent(n -> System.out.println("Achei " + n));
    }
}
```

Saída:

```text
ANA
?
Achei Ana
```

## Quando não usar

| Evite | Prefira |
|---|---|
| `Optional` em campo ou parâmetro | Sobrecarga ou validação |
| `Optional<List<T>>` | Lista vazia |
| `get()` sem verificar | `orElseThrow` |

Veja também: [Collections](../collections/collections.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />