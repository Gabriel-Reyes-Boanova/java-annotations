<div align="center">

<img width="100%" alt="Clean Code" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Clean%20Code&fontColor=ffffff&fontSize=36" />

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Boas práticas](https://img.shields.io/badge/Boas%20pr%C3%A1ticas-c%C3%B3digo%20limpo-blue?style=for-the-badge)

</div>

# Clean Code

Clean Code (código limpo) é código cuja intenção pode ser compreendida com facilidade e que pode ser alterado com segurança. Não existe uma fórmula única: clareza depende do contexto, da equipe e do problema.

## Sumário

- [Nomes significativos](#nomes-significativos)
- [Métodos coesos](#métodos-coesos)
- [Parâmetros](#parâmetros)
- [Retorno antecipado](#retorno-antecipado)
- [Comentários](#comentários)
- [DRY, KISS e YAGNI](#dry-kiss-e-yagni)
- [Tratamento de erros](#tratamento-de-erros)
- [No Spring](#no-spring)
- [Antes e depois](#antes-e-depois)
- [Code smells](#code-smells)
- [Ferramentas](#ferramentas)

## Nomes significativos

Nomes devem comunicar intenção. Evite abreviações que só fazem sentido para quem escreveu o código.

```java
int d;                         // pouco claro
int diasDeAtraso;              // mais claro

boolean ativo;                 // estado
boolean possuiPermissao;       // pergunta que pode ser respondida com sim/não

List<Pedido> pedidosPagos;
```

| Elemento | Convenção comum | Exemplo |
|---|---|---|
| Classe | Substantivo | `PedidoService` |
| Método | Verbo ou ação | `calcularTotal()` |
| Variável | Nome que represente o dado | `totalPedido` |
| Constante | Maiúsculas com `_` | `LIMITE_MAXIMO` |
| Booleano | Expressão verdadeira/falsa | `estaAtivo` |

## Métodos coesos

Um método deve representar uma tarefa clara. Métodos longos, com muitas decisões e responsabilidades, são mais difíceis de entender e testar.

Em vez de:

```java
void processar(Pedido pedido) {
    // valida dados
    // calcula valores
    // grava no banco
    // envia e-mail
}
```

Separe as etapas quando cada uma possuir uma responsabilidade clara:

```java
void processar(Pedido pedido) {
    validar(pedido);
    calcularTotal(pedido);
    salvar(pedido);
    notificarCliente(pedido);
}
```

A separação não exige que cada chamada seja uma classe ou método público. O objetivo é tornar a intenção e as fronteiras claras.

## Parâmetros

Muitos parâmetros tornam chamadas difíceis de ler. Quando vários valores pertencem ao mesmo conceito, considere agrupá-los em um tipo.

```java
record Endereco(String rua, String cidade, String cep) {}

void cadastrarCliente(String nome, Endereco endereco) {
    // ...
}
```

Evite criar um objeto apenas para esconder uma assinatura ruim: o tipo deve representar um conceito real do domínio.

## Retorno antecipado

Retornos antecipados podem reduzir aninhamentos e deixar as condições de saída evidentes.

```java
// Mais aninhado
if (pedido != null) {
    if (pedido.isPago()) {
        enviar(pedido);
    }
}

// Com retorno antecipado
if (pedido == null || !pedido.isPago()) {
    return;
}

enviar(pedido);
```

Use esse estilo quando melhorar a leitura; não transforme métodos simples em uma sequência confusa de retornos.

## Comentários

Prefira código que explique o que está fazendo por meio de nomes. Comentários são úteis para registrar contexto, decisões ou restrições que não ficam evidentes no código.

```java
// Comentário pouco útil: incrementa o contador
contador++;

// Comentário útil: o serviço externo limita cada requisição a 100 itens
// Por isso, enviamos os registros em lotes.
```

Mantenha comentários atualizados. Um comentário incorreto pode ser pior do que a ausência dele.

## DRY, KISS e YAGNI

| Princípio | Ideia | Aplicação |
|---|---|---|
| DRY | Don't Repeat Yourself | Evitar duplicar a mesma regra de negócio |
| KISS | Keep It Simple | Preferir a solução mais simples que atende ao problema |
| YAGNI | You Aren't Gonna Need It | Não implementar funcionalidades especulativas |

DRY não significa eliminar toda repetição textual. Duas partes parecidas podem representar regras diferentes e mudar por motivos diferentes. Abstrair cedo demais também pode aumentar o acoplamento.

## Tratamento de erros

- Use exceções para situações excepcionais, não como fluxo normal sem necessidade.
- Não capture uma exceção apenas para ignorá-la.
- Informe mensagens úteis, sem expor segredos ou detalhes internos ao usuário.
- Preserve a causa original ao encapsular uma exceção.
- Valide dados nas fronteiras do sistema.

```java
try {
    // operação
} catch (IOException e) {
    throw new IllegalStateException("Não foi possível ler o arquivo", e);
}
```

## No Spring

Uma organização comum em APIs Spring separa responsabilidades por camada:

| Camada | Responsabilidade | Evite |
|---|---|---|
| Controller | HTTP, entrada e resposta | Regras de negócio complexas |
| Service | Casos de uso e regras | Conhecer detalhes desnecessários de HTTP |
| Repository | Persistência e consultas | Decidir regras de negócio |
| DTO | Contrato de entrada/saída | Expor diretamente detalhes internos da entidade |
| Entity | Representar persistência e estado associado | Virar resposta pública da API sem avaliação |

Boas práticas:
- Use injeção por construtor.
- Valide dados de entrada com Bean Validation quando adequado.
- Centralize tratamento de erros com `@RestControllerAdvice`.
- Use `@Transactional` na fronteira apropriada do caso de uso.
- Evite colocar toda a lógica dentro do controller.
- Não crie camadas vazias apenas para seguir um modelo.

## Antes e depois

Antes:

```java
double calc(List<Object[]> itens, int tipoCliente) {
    double total = 0;

    for (Object[] item : itens) {
        total += (double) item[0] * (int) item[1];
    }

    if (tipoCliente == 1) {
        total *= 0.9;
    }

    return total;
}
```

Problemas: nomes pouco claros, estrutura frágil com `Object[]`, índice sem significado, número mágico e tipo de cliente representado por inteiro.

Depois:

```java
import java.util.List;

record Item(double preco, int quantidade) {
    double subtotal() {
        return preco * quantidade;
    }
}

enum TipoCliente {
    COMUM, VIP
}

class CalculadoraPedido {
    private static final double DESCONTO_VIP = 0.10;

    double calcularTotal(List<Item> itens, TipoCliente tipoCliente) {
        double total = itens.stream()
                .mapToDouble(Item::subtotal)
                .sum();

        return tipoCliente == TipoCliente.VIP
                ? total * (1 - DESCONTO_VIP)
                : total;
    }
}
```

O resultado é mais fácil de entender porque os tipos e nomes representam conceitos do domínio.

## Code smells

Code smell (cheiro de código) é um sinal de que pode existir um problema de design. Não é necessariamente um bug.

| Cheiro | Sinal | Possível melhoria |
|---|---|---|
| Método longo | Muitas etapas e decisões | Extrair métodos |
| Muitos parâmetros | Chamada difícil de entender | Agrupar conceitos relacionados |
| Código duplicado | Mesma regra repetida | Extrair regra comum |
| Booleano como parâmetro | `salvar(x, true)` pouco expressivo | Métodos ou tipos mais claros |
| Classe com muitas responsabilidades | Muitos motivos para mudar | Separar responsabilidades |
| Números mágicos | `if (status == 3)` | Constante ou `enum` |
| Código morto | Trecho nunca executado | Remover e confiar no histórico do Git |

## Ferramentas

| Ferramenta | Utilidade |
|---|---|
| IntelliJ IDEA Inspections | Identifica problemas e sugere melhorias |
| Checkstyle | Verifica convenções e estilo |
| Spotless | Automatiza formatação |
| SonarQube / SonarLint | Analisa qualidade e possíveis problemas |
| JUnit | Automatiza testes |
| JaCoCo | Mede cobertura de testes |

Ferramentas ajudam, mas não substituem revisão humana. Um código pode passar por todas as verificações automáticas e ainda ser difícil de manter.

---

<div align="center">
<img width="100%" alt="Rodapé" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />
</div>
