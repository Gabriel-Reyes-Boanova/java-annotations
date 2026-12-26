<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=140&section=header&text=POO%20em%20Java&fontColor=ffffff&fontSize=34" />

# POO em Java

![Java 21](https://img.shields.io/badge/Java%2021-orange?style=for-the-badge&logo=openjdk&logoColor=white) ![Guia de estudo](https://img.shields.io/badge/Guia%20de%20estudo-blue?style=for-the-badge&logo=readthedocs&logoColor=white)

## Sumário

- [O que é POO](#o-que-é-poo)
- [Classe, objeto, atributo e método](#classe-objeto-atributo-e-método)
- [Onde criar as classes](#onde-criar-as-classes)
- [Construtores](#construtores)
- [Modificadores de acesso](#modificadores-de-acesso)
- [Encapsulamento](#encapsulamento)
- [Herança](#herança)
- [Composição](#composição)
- [Polimorfismo](#polimorfismo)
- [Abstração: interface e classe abstrata](#abstração-interface-e-classe-abstrata)
- [Sobrecarga e sobrescrita](#sobrecarga-e-sobrescrita)
- [Referências, equals e hashCode](#referências-equals-e-hashcode)
- [static e final](#static-e-final)
- [Records, enums e classes seladas](#records-enums-e-classes-seladas)
- [Como modelar um problema](#como-modelar-um-problema)
- [Exemplo completo](#exemplo-completo)
- [Erros comuns](#erros-comuns)

---

## O que é POO

Programação Orientada a Objetos é uma forma de organizar o código em **objetos**, que juntam **dados** (o que a coisa sabe) e **comportamento** (o que a coisa faz).

| Paradigma | Organiza o código em |
|---|---|
| Procedural | Sequência de passos e funções |
| Orientado a objetos | Objetos com dados e comportamento |
| Funcional | Funções que evitam alterar estado, como nas [lambdas](../java-intermediario/lambdas.md) |

**Para que serve:** em um sistema pequeno, variáveis e funções soltas resolvem. Quando o sistema cresce, a mesma regra passa a ser usada em várias telas, e é preciso saber onde ela mora. A POO dá um dono para cada regra.

**No dia a dia:** em uma API Spring você verá entidades (`Pedido`), services (`PedidoService`), controllers e DTOs. Todos são classes, mas com papéis diferentes.

---

## Classe, objeto, atributo e método

| Termo | O que é | Exemplo |
|---|---|---|
| **Classe** | O molde | `Conta` |
| **Objeto** (instância) | Um exemplar criado do molde | A conta da Ana |
| **Atributo** | Dado que o objeto guarda | `saldo` |
| **Método** | Ação que o objeto executa | `depositar` |
| **Construtor** | Método que prepara o objeto | `new Conta("Ana")` |
| `this` | O próprio objeto | `this.dono = dono` |

```java
class Conta {
    private final String dono;      // atributo
    private double saldo;           // atributo

    Conta(String dono) {            // construtor
        this.dono = dono;           // this.dono é o atributo; dono é o parâmetro
    }

    void depositar(double valor) {  // método
        saldo += valor;
    }

    double saldo() { return saldo; }
}

Conta ana = new Conta("Ana");
Conta bruno = new Conta("Bruno");
ana.depositar(100);                 // só o saldo da Ana muda
```

**❌ Errado:** dados soltos, que podem ser misturados.

```java
String nome1 = "Ana";    double saldo1 = 100;
String nome2 = "Bruno";  double saldo2 = 50;
```

**✅ Certo:** cada objeto carrega os próprios dados.

```java
var ana = new Conta("Ana");
var bruno = new Conta("Bruno");
```

> [!NOTE]
> Os exemplos de dinheiro usam `double` para ficarem curtos. Em sistemas reais, use `BigDecimal`, porque `double` acumula erros de arredondamento.

---

## Onde criar as classes

Cada classe `public` fica em um arquivo com o **mesmo nome**, dentro de um pacote.

```text
src/main/java/br/com/exemplo/loja/
├── LojaApplication.java
├── pedido/
│   ├── Pedido.java
│   ├── ItemPedido.java
│   ├── StatusPedido.java
│   └── PedidoService.java
└── cliente/
    ├── Cliente.java
    └── ClienteService.java
```

| Nome | Padrão | Exemplo |
|---|---|---|
| Classe | Substantivo, `PascalCase` | `ItemPedido` |
| Método | Verbo, `camelCase` | `calcularTotal` |
| Atributo | `camelCase` | `dataCriacao` |
| Constante | `MAIUSCULAS_COM_SUBLINHADO` | `MAX_ITENS` |
| Pacote | minúsculas | `br.com.exemplo.loja.pedido` |

Separar pacotes por assunto (`pedido`, `cliente`) ajuda a achar o que muda junto.

---

## Construtores

**O que é:** o método executado no `new`. Tem o nome da classe e não tem tipo de retorno.

**Para que serve:** fazer o objeto nascer **válido**. `this(...)` chama outro construtor da mesma classe.

**❌ Errado**

```java
class Livro { String titulo; int paginas; }

var livro = new Livro();            // sem título e com 0 páginas
```

**✅ Certo**

```java
class Livro {
    private final String titulo;
    private final int paginas;

    Livro(String titulo) { this(titulo, 1); }

    Livro(String titulo, int paginas) {
        if (titulo == null || titulo.isBlank()) throw new IllegalArgumentException("Título");
        if (paginas <= 0) throw new IllegalArgumentException("Páginas");
        this.titulo = titulo;
        this.paginas = paginas;
    }
}
```

Se você não escrever nenhum construtor, o Java cria um sem argumentos. Ao escrever um com argumentos, esse automático deixa de existir. Entidades JPA precisam de um sem argumentos, que pode ser `protected`.

---

## Modificadores de acesso

Definem **quem enxerga** cada classe, atributo ou método.

| Modificador | A própria classe | Mesmo pacote | Subclasses | Todos |
|---|---|---|---|---|
| `private` | ✅ | ❌ | ❌ | ❌ |
| sem modificador | ✅ | ✅ | só no mesmo pacote | ❌ |
| `protected` | ✅ | ✅ | ✅ | ❌ |
| `public` | ✅ | ✅ | ✅ | ✅ |

**Regra prática:** comece com `private` e abra só quando alguém de fora precisar. É fácil liberar depois, e difícil esconder o que o sistema inteiro já usa.

---

## Encapsulamento

**O que é:** esconder os dados e permitir mudanças apenas por métodos que conferem as regras.

**Para que serve:** impedir que o objeto fique em estado impossível e manter a regra em um só lugar.

**Como identificar o problema:** o mesmo `if` sobre os dados de um objeto aparece em várias classes.

**❌ Errado**

```java
class Conta { double saldo; }

if (conta.saldo >= valor) conta.saldo -= valor;   // tela de saque
conta.saldo -= valor;                             // tela de PIX esqueceu o if
```

**✅ Certo**

```java
class Conta {
    private double saldo;

    void sacar(double valor) {
        if (valor <= 0) throw new IllegalArgumentException("Valor inválido");
        if (valor > saldo) throw new IllegalStateException("Saldo insuficiente");
        saldo -= valor;
    }
}
```

Agora saque e PIX chamam `sacar`, e nenhum dos dois consegue pular a regra.

### Getters e setters

| Método | Quando criar |
|---|---|
| Getter | Quando alguém precisa **ler** o dado |
| Setter | Raramente, quando qualquer troca é permitida ou ele valida |
| Método de ação (`pagar`, `cancelar`) | Quando há regra |

`private` com setter para tudo não é encapsulamento: `setSaldo(-500)` continua possível.

---

## Herança

**O que é:** uma classe (filha) recebe atributos e métodos de outra (mãe) com `extends`.

**Para que serve:** reaproveitar o que é comum entre tipos que têm relação **"é um"**.

| Palavra | Significado |
|---|---|
| `extends` | Herda de uma classe (só uma) |
| `super(...)` | Chama o construtor da mãe |
| `super.metodo()` | Chama a versão da mãe |
| `@Override` | Avisa que o método substitui o herdado |

```java
class Funcionario {
    private final String nome;
    protected final double salarioBase;

    Funcionario(String nome, double salarioBase) {
        this.nome = nome;
        this.salarioBase = salarioBase;
    }

    double salario() { return salarioBase; }
}

class Gerente extends Funcionario {
    Gerente(String nome, double salarioBase) { super(nome, salarioBase); }

    @Override
    double salario() { return salarioBase * 1.20; }
}
```

**❌ Errado:** herdar só para aproveitar código.

```java
class Pilha<T> extends ArrayList<T> { }

pilha.add(0, item);                 // coloca no fundo: não é mais uma pilha
```

**✅ Certo:** usar composição (próxima seção).

**Cuidado:** uma mudança na mãe afeta todas as filhas. Evite hierarquias com vários níveis.

---

## Composição

**O que é:** um objeto **tem** outro como atributo e usa o que ele oferece.

**Para que serve:** reaproveitar sem herdar o que não faz sentido, e permitir trocar a peça.

```java
class Pilha<T> {
    private final Deque<T> itens = new ArrayDeque<>();   // TEM uma coleção

    void empilhar(T item) { itens.push(item); }
    T desempilhar()       { return itens.pop(); }
}
```

| Pergunta | Resposta | Use |
|---|---|---|
| Gerente **é um** funcionário? | Sim | Herança |
| Carro **tem um** motor? | Sim | Composição |
| Pilha **é uma** lista com tudo que ela faz? | Não | Composição |

Na dúvida, prefira composição.

---

## Polimorfismo

**O que é:** a mesma chamada executa códigos diferentes conforme o objeto.

**Para que serve:** quem chama não precisa perguntar o tipo, e um tipo novo entra como uma classe nova.

**Como identificar o problema:** o mesmo `switch` por tipo repetido em vários métodos.

**❌ Errado**

```java
double preco(String tipo) {
    return switch (tipo) { case "PAC" -> 20; case "SEDEX" -> 35; default -> 0; };
}
int prazo(String tipo) {
    return switch (tipo) { case "PAC" -> 8; case "SEDEX" -> 2; default -> 0; };
}
```

Um tipo novo esquecido em um `switch` cai no `default`: frete grátis por engano.

**✅ Certo**

```java
interface Entrega { double preco(); int prazo(); }

record Pac() implements Entrega {
    public double preco() { return 20; }
    public int prazo()    { return 8; }
}

record Sedex() implements Entrega {
    public double preco() { return 35; }
    public int prazo()    { return 2; }
}

double total(double produtos, Entrega entrega) {
    return produtos + entrega.preco();   // serve para qualquer entrega
}
```

---

## Abstração: interface e classe abstrata

**O que é abstração:** mostrar **o que** um objeto faz e esconder **como**.

| | Interface | Classe abstrata |
|---|---|---|
| Representa | Uma capacidade ou contrato | Uma base comum |
| Palavra | `implements` | `extends` |
| Atributos de objeto | Não | Sim |
| Construtor | Não | Sim |
| Quantas | Várias | Só uma |

```java
interface Notificador {                       // contrato
    void enviar(String mensagem);
}

abstract class Relatorio {                    // base com fluxo comum
    final void gerar() {
        System.out.println("=== " + titulo() + " ===");
        System.out.println(corpo());
    }
    abstract String titulo();                 // cada filha preenche
    abstract String corpo();
}
```

**❌ Errado**

```java
class PedidoService {
    private final EmailGmail email = new EmailGmail();   // preso ao Gmail
}
```

**✅ Certo**

```java
class PedidoService {
    private final Notificador notificador;               // aceita e-mail, SMS ou um falso
    PedidoService(Notificador notificador) { this.notificador = notificador; }
}
```

Não crie interface para tudo: ela ajuda quando há troca, teste ou mais de uma implementação.

---

## Sobrecarga e sobrescrita

| | Sobrecarga (*overloading*) | Sobrescrita (*overriding*) |
|---|---|---|
| Onde | Em geral, na mesma classe | Na subclasse |
| Parâmetros | Diferentes | Iguais |
| Escolha do método | Na compilação | Na execução |

Salve como `Sobre.java` e rode com `java Sobre.java`.

```java
public class Sobre {
    static class Animal { String som() { return "..."; } }

    static class Cao extends Animal {
        @Override String som() { return "Au"; }          // sobrescrita
    }

    static String tipo(Animal a) { return "animal"; }    // sobrecarga
    static String tipo(Cao c)    { return "cao"; }

    public static void main(String[] args) {
        Animal a = new Cao();
        System.out.println(a.som());
        System.out.println(tipo(a));
    }
}
```

```text
Au
animal
```

`som()` segue o **objeto** (`Cao`). `tipo(a)` segue o **tipo da variável** (`Animal`). É uma pegadinha comum de prova.

---

## Referências, equals e hashCode

Uma variável de objeto guarda uma **referência**, não o objeto.

```java
var a = new StringBuilder("oi");
var b = a;                  // mesma referência
b.append("!");
System.out.println(a);      // oi!
```

| Comparação | Verifica |
|---|---|
| `a == b` | Se é o **mesmo** objeto |
| `a.equals(b)` | Se têm o **mesmo conteúdo**, quando a classe implementa |

**❌ Errado**

```java
if (emailDigitado == emailSalvo) { }     // compara referências
```

**✅ Certo**

```java
if (emailDigitado.equals(emailSalvo)) { }
```

Se sobrescrever `equals`, sobrescreva também `hashCode`. `HashSet` e `HashMap` usam os dois, e sem isso aceitam "duplicados".

```java
class Aluno {
    private final String matricula;
    Aluno(String matricula) { this.matricula = matricula; }

    @Override
    public boolean equals(Object o) {
        return o instanceof Aluno outro && matricula.equals(outro.matricula);
    }

    @Override
    public int hashCode() { return matricula.hashCode(); }
}
```

---

## static e final

| Palavra | Em atributo | Em método | Em classe |
|---|---|---|---|
| `static` | Um só, da classe | Chamado sem objeto | Só em classe interna |
| `final` | Não pode ser reatribuído | Não pode ser sobrescrito | Não pode ser herdada |

**❌ Errado**

```java
class Pedido {
    static double total;                 // um só para TODOS os pedidos
}
```

**✅ Certo**

```java
class Pedido {
    static final int MAX_ITENS = 50;     // constante da classe
    private double total;                // um por pedido
    private final List<String> itens = new ArrayList<>();

    List<String> itens() { return List.copyOf(itens); }   // cópia protegida
}
```

`final` em uma lista impede trocar a lista, mas não impede `add`.

---

## Records, enums e classes seladas

### record

Classe curta para dados imutáveis. Gera construtor, acessores, `equals`, `hashCode` e `toString`. Uso comum: DTOs.

```java
record Endereco(String rua, String cidade) { }

var e = new Endereco("Rua A", "Porto Alegre");
System.out.println(e.cidade());          // o acessor não tem "get"
```

### enum

Lista fixa de valores, que também pode ter atributos e métodos.

**❌ Errado**

```java
String status = "PGAO";                  // erro de digitação passa
```

**✅ Certo**

```java
enum Plano {
    BASICO(29.90), PRO(59.90);

    private final double preco;
    Plano(double preco) { this.preco = preco; }

    double anual() { return preco * 12 * 0.9; }   // 10% de desconto
}
```

### sealed

Limita quem pode implementar, e o `switch` confere se todos os casos foram tratados.

```java
sealed interface Forma permits Circulo, Quadrado { }
record Circulo(double raio) implements Forma { }
record Quadrado(double lado) implements Forma { }

double area(Forma f) {
    return switch (f) {
        case Circulo c  -> Math.PI * c.raio() * c.raio();
        case Quadrado q -> q.lado() * q.lado();
    };
}
```

---

## Como modelar um problema

Texto: *"O cliente faz um pedido com produtos. O pedido calcula o total e pode ser cancelado."*

| No texto | Vira | Exemplo |
|---|---|---|
| Substantivos | Classes | `Cliente`, `Pedido`, `Produto` |
| Características | Atributos | `nome`, `preco` |
| Verbos | Métodos | `calcularTotal`, `cancelar` |

Depois pergunte: **quem tem as informações para fazer isso?** O total depende dos itens, que estão no pedido; então `calcularTotal` fica em `Pedido`.

---

## Exemplo completo

Salve como `Pagamentos.java` e rode com `java Pagamentos.java`.

```java
import java.util.List;

public class Pagamentos {
    interface Pagamento { String pagar(double valor); }       // abstração

    static abstract class Base implements Pagamento {         // código comum
        public String pagar(double valor) {
            return nome() + ": " + (valor + taxa(valor));
        }
        abstract String nome();
        double taxa(double valor) { return 0; }
    }

    static class Pix extends Base {                           // herança
        String nome() { return "Pix"; }
    }

    static class Cartao extends Base {
        String nome() { return "Cartao"; }
        @Override double taxa(double valor) { return valor * 0.05; }
    }

    public static void main(String[] args) {
        List<Pagamento> formas = List.of(new Pix(), new Cartao());
        formas.forEach(f -> System.out.println(f.pagar(100)));   // polimorfismo
    }
}
```

```text
Pix: 100.0
Cartao: 105.0
```

```mermaid
classDiagram
    class Pagamento {
        <<interface>>
        +pagar(valor)
    }
    class Base {
        <<abstract>>
        +pagar(valor)
        #taxa(valor)
    }
    Pagamento <|.. Base
    Base <|-- Pix
    Base <|-- Cartao
```

---

## Erros comuns

| Erro | Consequência | Solução |
|---|---|---|
| Atributos `public` | Qualquer um quebra a regra | `private` e métodos |
| Setter para tudo | Estado inválido | Métodos com intenção |
| Herança só para reaproveitar | Métodos que não fazem sentido | Composição |
| `==` em objetos | Comparação falha | `equals` |
| `static` em dado de um objeto | Todos compartilham o valor | Atributo comum |
| Classe que faz tudo | Difícil de mudar e testar | Dividir por assunto |

Veja também: [Associação, agregação e composição](relacionamentos.md)

Próximo: [Collections](../collections/collections.md)

<img width="100%" alt="" src="https://capsule-render.vercel.app/api?type=waving&color=0:0d1117,100:6db33f&height=90&section=footer" />