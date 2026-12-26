<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=Associa%C3%A7%C3%A3o%2C%20agrega%C3%A7%C3%A3o%20e%20composi%C3%A7%C3%A3o&fontColor=ffffff&fontSize=34" />

# Associação, agregação e composição

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que são relacionamentos](#o-que-são-relacionamentos)
- [Associação](#associação)
- [Agregação](#agregação)
- [Composição](#composição)
- [Como decidir](#como-decidir)
- [Visualizando](#visualizando)
- [Cardinalidade](#cardinalidade)
- [A classe do meio](#a-classe-do-meio)
- [Relação com o JPA](#relação-com-o-jpa)
- [Exemplo completo](#exemplo-completo)
- [Erros comuns](#erros-comuns)

---

## O que são relacionamentos

Objetos raramente trabalham sozinhos: um pedido tem itens, um time tem jogadores, um professor orienta alunos. **Associação, agregação e composição** são três formas de descrever essas ligações.

| Relação | Ideia | A parte vive sem o todo? | Exemplo |
|---|---|---|---|
| Associação | Um usa ou conhece o outro | Sim | Professor e aluno |
| Agregação | Um reúne outros | Sim | Time e jogadores |
| Composição | Um é dono das partes | Não | Pedido e itens |

**Para que serve:** decidir **quem cria**, **quem altera** e **o que acontece quando um deles é apagado**. Errar isso no banco pode apagar dados que deveriam continuar existindo.

**No dia a dia:** aparece ao modelar entidades JPA, desenhar diagramas de classes e definir rotas como `/pedidos/{id}/itens`.

Associação é o conceito geral. Agregação e composição são tipos especiais de "todo e parte".

## Associação

**O que é:** um objeto usa ou conhece outro, sem ser dono dele.

```java
record Aluno(String nome) { }

class Professor {
    String orientar(Aluno aluno) {          // recebe, usa e não guarda
        return "Orientando " + aluno.nome();
    }
}
```

Também pode ser um atributo, como um `Pedido` que conhece o seu `Cliente`. Apagar o pedido não apaga o cliente.

**❌ Errado**

```java
class Pedido {
    private final Cliente cliente = new Cliente("Ana");   // o pedido inventa o cliente
}
```

**✅ Certo**

```java
class Pedido {
    private final Cliente cliente;
    Pedido(Cliente cliente) { this.cliente = cliente; }   // o cliente já existe
}
```

## Agregação

**O que é:** um "todo" reúne partes que foram criadas fora e continuam existindo sem ele.

**No dia a dia:** turma e alunos, playlist e músicas, time e jogadores.

**❌ Errado**

```java
class Turma {
    void matricular(String nome) { alunos.add(new Aluno(nome)); }  // cada turma cria um aluno novo
}
```

A mesma pessoa em duas turmas vira dois objetos diferentes.

**✅ Certo**

```java
class Turma {
    private final List<Aluno> alunos = new ArrayList<>();
    void matricular(Aluno aluno) { alunos.add(aluno); }   // recebe o aluno pronto
    void remover(Aluno aluno) { alunos.remove(aluno); }   // o aluno continua existindo
}
```

## Composição

**O que é:** o todo cria e controla as partes, que não fazem sentido sozinhas.

**No dia a dia:** pedido e itens, nota fiscal e linhas, formulário e campos.

**❌ Errado**

```java
class Pedido {
    final List<Item> itens = new ArrayList<>();
}

pedido.itens.clear();                        // qualquer um esvazia o pedido
```

**✅ Certo**

```java
class Pedido {
    record Item(String nome, int quantidade) { }
    private final List<Item> itens = new ArrayList<>();

    void adicionar(String nome, int quantidade) {
        if (quantidade <= 0) throw new IllegalArgumentException("Quantidade");
        itens.add(new Item(nome, quantidade));          // o pedido cria o item
    }

    List<Item> itens() { return List.copyOf(itens); }   // cópia: ninguém altera por fora
}
```

## Como decidir

Em Java, agregação e composição parecem iguais, pois ambas são um atributo. A diferença está em quem cria a parte e quanto tempo ela vive.

```mermaid
flowchart TD
    A{Um objeto contém o outro?} -->|Não, só usa| B[Associação]
    A -->|Sim| C{A parte existe sozinha?}
    C -->|Sim| D[Agregação]
    C -->|Não| E[Composição]
```

A resposta depende do sistema. Um `Endereco` pode ser parte exclusiva de um cliente em um projeto e um cadastro compartilhado em outro.

## Visualizando

```mermaid
classDiagram
    Professor --> Aluno : associação
    Turma o-- Aluno : agregação
    Pedido *-- Item : composição
```

A seta indica quem conhece quem, o losango vazio indica agregação e o losango cheio, composição.

## Cardinalidade

É **quantos** objetos participam de cada lado.

| Relação | Exemplo | Em Java |
|---|---|---|
| 1 para 1 | Usuário e perfil | Um atributo |
| 1 para N | Cliente e pedidos | Uma `List` de um lado |
| N para N | Aluno e disciplina | Listas, ou uma classe do meio |

## A classe do meio

Quando a relação tem **dados próprios**, ela vira uma classe. A nota não é do aluno nem da disciplina: é do aluno naquela disciplina.

**❌ Errado**

```java
record Aluno(String nome, double nota) { }   // só cabe uma nota para todas as disciplinas
```

**✅ Certo**

```java
record Aluno(String nome) { }
record Disciplina(String nome) { }
record Matricula(Aluno aluno, Disciplina disciplina, double nota) { }
```

## Relação com o JPA

| POO | JPA |
|---|---|
| 1 para N | `@OneToMany` e `@ManyToOne` |
| N para N | `@ManyToMany` ou entidade do meio |
| Composição | `cascade = CascadeType.ALL, orphanRemoval = true` |

| Opção | O que faz |
|---|---|
| `mappedBy` | Indica que o outro lado guarda a chave estrangeira |
| `cascade` | Repete no filho as operações feitas no pai |
| `orphanRemoval` | Apaga do banco o item retirado da lista |

```java
@Entity
class Pedido {
    @Id @GeneratedValue Long id;

    @OneToMany(mappedBy = "pedido", cascade = CascadeType.ALL, orphanRemoval = true)
    private List<ItemPedido> itens = new ArrayList<>();

    void adicionar(ItemPedido item) {
        itens.add(item);
        item.definirPedido(this);              // atualiza os dois lados
    }
}

@Entity
class ItemPedido {
    @Id @GeneratedValue Long id;

    @ManyToOne(fetch = FetchType.LAZY)
    private Pedido pedido;

    void definirPedido(Pedido pedido) { this.pedido = pedido; }
}
```

> [!WARNING]
> Não use `CascadeType.ALL` em associações. Em `ItemPedido` para `Produto`, apagar um item poderia tentar apagar o produto do catálogo.

## Exemplo completo

Salve como `Relacoes.java` e rode com `java Relacoes.java`.

```java
import java.util.ArrayList;
import java.util.List;

public class Relacoes {
    record Aluno(String nome) { }

    static class Professor {                       // associação
        String orientar(Aluno aluno) { return "Orientando " + aluno.nome(); }
    }

    static class Turma {                           // agregação
        private final List<Aluno> alunos = new ArrayList<>();
        void matricular(Aluno aluno) { alunos.add(aluno); }
        int total() { return alunos.size(); }
    }

    static class Pedido {                          // composição
        record Item(String nome, int quantidade) { }
        private final List<Item> itens = new ArrayList<>();
        void adicionar(String nome, int quantidade) { itens.add(new Item(nome, quantidade)); }
        List<Item> itens() { return List.copyOf(itens); }
    }

    public static void main(String[] args) {
        var ana = new Aluno("Ana");
        System.out.println(new Professor().orientar(ana));

        var turma = new Turma();
        turma.matricular(ana);
        System.out.println(turma.total());

        var pedido = new Pedido();
        pedido.adicionar("Suco", 2);
        System.out.println(pedido.itens().size());
    }
}
```

```text
Orientando Ana
1
1
```

## Erros comuns

| Erro | Consequência | Solução |
|---|---|---|
| Devolver a lista interna | Alteração sem regra | `List.copyOf` |
| Atualizar um lado só no JPA | Chave estrangeira nula | Método que liga os dois |
| `cascade` em tudo | Dados apagados sem querer | Usar só em composição |
| `@ManyToMany` com dados extras | Não há onde guardar | Entidade do meio |

Voltar: [POO](poo.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />