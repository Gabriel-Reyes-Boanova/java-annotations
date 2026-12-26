<div align="center">

<img width="100%" alt="Arquitetura de projetos Spring" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Arquitetura%20de%20projetos%20Spring&fontColor=ffffff&fontSize=29" />

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-arquitetura-6db33f?style=for-the-badge&logo=springboot&logoColor=white)

</div>

# Arquitetura de projetos Spring

Arquitetura de software é a forma como organizamos os componentes de uma aplicação, suas responsabilidades e suas dependências. Em projetos Spring, a escolha deve considerar o tamanho do sistema, a complexidade das regras e a facilidade de manutenção.

## Sumário

- [O que a arquitetura resolve](#o-que-a-arquitetura-resolve)
- [Arquitetura em camadas](#arquitetura-em-camadas)
- [Arquitetura por funcionalidade](#arquitetura-por-funcionalidade)
- [Arquitetura hexagonal](#arquitetura-hexagonal)
- [Comparação](#comparação)
- [Fluxo de uma requisição](#fluxo-de-uma-requisição)
- [Exemplo de organização](#exemplo-de-organização)
- [Dependências e regras](#dependências-e-regras)
- [Qual escolher?](#qual-escolher)
- [Erros comuns](#erros-comuns)

## O que a arquitetura resolve

Uma boa arquitetura ajuda a responder:
- Onde fica cada regra de negócio?
- Qual componente conversa com o banco?
- Como trocar uma integração externa?
- Como testar uma funcionalidade sem subir toda a aplicação?
- Como evitar que alterações em uma parte quebrem várias outras?

Arquitetura não é quantidade de pastas. É organização de responsabilidades e dependências.

## Arquitetura em camadas

É um dos formatos mais comuns em aplicações CRUD e projetos Spring.

```text
com.exemplo.loja
├── controller
├── service
├── repository
├── entity
├── dto
└── config
```

Responsabilidades:
- **Controller:** recebe requisições HTTP e devolve respostas.
- **Service:** coordena casos de uso e regras de negócio.
- **Repository:** abstrai o acesso a dados.
- **Entity:** representa objetos mapeados para persistência.
- **DTO:** transporta dados entre fronteiras da aplicação.
- **Config:** reúne configurações e definições de beans quando necessário.

Vantagem: simples de entender e começar. Limitação: em projetos grandes, cada pasta pode acumular arquivos de muitas funcionalidades diferentes.

## Arquitetura por funcionalidade

Também chamada de *package by feature*. Em vez de agrupar tudo pelo tipo técnico, os arquivos são organizados pela funcionalidade ou domínio.

```text
com.exemplo.loja
├── pedido
│   ├── PedidoController
│   ├── PedidoService
│   ├── PedidoRepository
│   └── dto
├── produto
│   ├── ProdutoController
│   ├── ProdutoService
│   ├── ProdutoRepository
│   └── dto
└── usuario
    ├── UsuarioController
    ├── UsuarioService
    ├── UsuarioRepository
    └── dto
```

Vantagens:
- Arquivos relacionados ficam próximos.
- Uma funcionalidade pode ser localizada com facilidade.
- Ajuda a reduzir a dispersão em sistemas maiores.

Essa organização pode ser combinada com camadas dentro de cada funcionalidade.

## Arquitetura hexagonal

Também conhecida como Ports and Adapters (portas e adaptadores). A ideia central é manter as regras de negócio independentes de detalhes externos, como banco de dados, HTTP ou serviços de terceiros.

- **Domínio/aplicação:** contém regras e casos de uso.
- **Portas:** interfaces que definem como o núcleo recebe chamadas ou utiliza recursos externos.
- **Adaptadores:** implementações que conectam o núcleo a tecnologias externas.

Exemplo de porta de saída:

```java
public interface PedidoGateway {
    void salvar(Pedido pedido);
}
```

Caso de uso que depende da abstração:

```java
public class CriarPedido {
    private final PedidoGateway gateway;

    public CriarPedido(PedidoGateway gateway) {
        this.gateway = gateway;
    }

    public void executar(Pedido pedido) {
        // regras de criação e validação
        gateway.salvar(pedido);
    }
}
```

Adaptador de persistência:

```java
@Repository
class PedidoGatewayJpa implements PedidoGateway {
    private final PedidoJpaRepository repository;

    PedidoGatewayJpa(PedidoJpaRepository repository) {
        this.repository = repository;
    }

    @Override
    public void salvar(Pedido pedido) {
        repository.save(PedidoEntity.de(pedido));
    }
}
```

`PedidoEntity.de(pedido)` representa uma conversão de domínio para entidade de persistência que precisaria ser implementada no projeto.

A dependência aponta para a abstração (`PedidoGateway`), não para a tecnologia concreta de persistência.

## Comparação

| Arquitetura | Organização principal | Quando pode fazer sentido |
|---|---|---|
| Em camadas | Tipo técnico | CRUD, aplicações pequenas e médias |
| Por funcionalidade | Domínio ou recurso | Sistemas com várias funcionalidades |
| Hexagonal | Núcleo e fronteiras | Regras importantes e integrações que precisam ser isoladas |

Não são opções mutuamente exclusivas. É possível organizar por funcionalidade e, dentro de cada funcionalidade, aplicar princípios hexagonais.

## Fluxo de uma requisição

Em uma API organizada em camadas, um fluxo típico de criação pode ser:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant CT as Controller
    participant S as Service
    participant R as Repository
    participant DB as Banco de dados

    C->>CT: POST /pedidos (DTO)
    CT->>S: criar(dto)
    S->>R: save(entidade)
    R->>DB: INSERT
    DB-->>R: registro persistido
    R-->>S: entidade salva
    S-->>CT: resultado
    CT-->>C: 201 Created
```

| Camada | Pode fazer | Não deve concentrar |
|---|---|---|
| Controller | Validar formato da entrada e definir resposta HTTP | Regras de negócio complexas |
| Service | Executar caso de uso e coordenar regras | Detalhes de protocolo HTTP |
| Repository | Consultar e persistir dados | Decisões de negócio |
| Domínio | Proteger invariantes e regras centrais | Dependências de framework sem necessidade |

## Exemplo de organização

Uma estrutura por funcionalidade pode ficar assim:

```text
src/main/java/com/exemplo/loja/
├── pedido/
│   ├── PedidoController.java
│   ├── CriarPedidoService.java
│   ├── PedidoRepository.java
│   └── dto/
├── produto/
│   ├── ProdutoController.java
│   ├── ProdutoService.java
│   ├── ProdutoRepository.java
│   └── dto/
└── config/
```

Uma organização hexagonal poderia separar as fronteiras:

```text
pedido/
├── dominio/
│   └── Pedido.java
├── aplicacao/
│   ├── CriarPedido.java
│   └── PedidoGateway.java
└── adaptadores/
    ├── entrada/
    │   └── PedidoController.java
    └── saida/
        └── PedidoGatewayJpa.java
```

Os nomes e pacotes podem variar. O importante é que as dependências respeitem a direção escolhida.

## Dependências e regras

Em uma arquitetura hexagonal, o domínio não deve importar classes de controller, JPA ou clientes HTTP. As implementações concretas ficam nas bordas.

```mermaid
flowchart LR
    WEB[Adaptador Web] --> IN((Porta de entrada))
    IN --> APP[Aplicação / Domínio]
    APP --> OUT((Porta de saída))
    OUT --> DB[Adaptador de banco]
```

Isso permite testar um caso de uso com uma implementação em memória da porta:

```java
class PedidoGatewayEmMemoria implements PedidoGateway {
    private final List<Pedido> pedidos = new ArrayList<>();

    public void salvar(Pedido pedido) {
        pedidos.add(pedido);
    }
}
```

O teste não precisa iniciar um banco real para verificar a regra do caso de uso.

## Qual escolher?

Para começar um projeto acadêmico ou uma API CRUD, camadas ou organização por funcionalidade costumam ser suficientes. À medida que regras e integrações crescem, pode fazer sentido introduzir portas e adaptadores em partes específicas.

Pergunte:
1. O projeto tem poucas funcionalidades ou muitas?
2. As regras de negócio são simples ou complexas?
3. Existem integrações externas que mudam com frequência?
4. Preciso testar regras sem banco ou servidor?
5. O custo de mais abstrações compensa?

## Erros comuns

- Criar interfaces para todas as classes sem necessidade.
- Colocar regras de negócio no controller.
- Fazer o service virar uma classe gigante.
- Expor entidades JPA diretamente sem avaliar o contrato da API.
- Confundir arquitetura hexagonal com uma estrutura fixa de pastas.
- Criar conversões e abstrações que não resolvem um problema real.
- Permitir que o domínio dependa de detalhes de infraestrutura em uma arquitetura que deveria evitar isso.

---

<div align="center">
<img width="100%" alt="Rodapé" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />
</div>
