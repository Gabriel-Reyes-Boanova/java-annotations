# Threads em Java

![Java](https://img.shields.io/badge/Java-17%2B-orange?logo=openjdk&logoColor=white)
![Pacote](https://img.shields.io/badge/java.util.concurrent-Executors%20%7C%20Future-blue)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica **o que são threads**, **quando usar**, **como criar e controlar** e quais são os **tipos de thread**, com foco nas *platform threads* (as threads tradicionais). As **virtual threads** (Java 21) têm guia próprio e aqui aparecem só em menções breves.

## Sumário

- [O que é uma thread](#o-que-é-uma-thread)
- [Quando usar threads (e quando não usar)](#quando-usar-threads-e-quando-não-usar)
- [Criando e iniciando threads](#criando-e-iniciando-threads)
- [Ciclo de vida e estados](#ciclo-de-vida-e-estados)
- [Métodos da classe Thread](#métodos-da-classe-thread)
- [wait, notify e notifyAll](#wait-notify-e-notifyall)
- [Tipos de thread](#tipos-de-thread)
- [Problemas de concorrência](#problemas-de-concorrência)
- [Sincronização](#sincronização)
- [Coordenação entre threads](#coordenação-entre-threads)
- [Executors e pools de threads](#executors-e-pools-de-threads)
- [CompletableFuture](#completablefuture)
- [Threads no Spring](#threads-no-spring)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Diagnóstico](#diagnóstico)
- [Referências](#referências)

---

## O que é uma thread

Uma **thread** (linha de execução) é uma sequência de instruções que o programa executa **de forma independente** das outras. Todo programa Java tem pelo menos uma: a thread **`main`**, que executa o método `main`. Com mais threads, o mesmo programa pode fazer **várias coisas ao mesmo tempo**: atender várias requisições, baixar arquivos enquanto a tela responde, processar itens de uma lista em paralelo.

### Processo x thread

| | Processo | Thread |
|---|---|---|
| O que é | Um programa em execução (a JVM inteira) | Uma linha de execução **dentro** do processo |
| Memória | Própria, isolada dos outros processos | **Compartilha** a memória (o *heap*) com as outras threads do mesmo processo |
| Pilha de chamadas | Uma por thread | Cada thread tem a **sua** pilha |
| Custo de criação | Alto | Menor, mas ainda relevante |
| Comunicação | Difícil (rede, arquivos, filas) | Simples, **e por isso perigosa**: basta acessar o mesmo objeto |

```mermaid
flowchart TB
    subgraph JVM["Processo: a JVM"]
        H[("Heap: objetos<br/>compartilhados")]
        subgraph T1["Thread main"]
            S1["Pilha própria"]
        end
        subgraph T2["Thread 2"]
            S2["Pilha própria"]
        end
        subgraph T3["Thread 3"]
            S3["Pilha própria"]
        end
    end
    S1 --> H
    S2 --> H
    S3 --> H
```

A memória compartilhada é a **vantagem** (as threads trocam dados facilmente) e o **risco** (duas threads alterando o mesmo objeto ao mesmo tempo causam bugs sutis). A maior parte deste guia trata de usar threads **com segurança**.

### Concorrência x paralelismo

| Conceito | Significado | Exemplo |
|---|---|---|
| **Concorrência** | Várias tarefas **em andamento** ao mesmo tempo, alternando entre si | Um cozinheiro que alterna entre três panelas |
| **Paralelismo** | Várias tarefas **executando no mesmo instante**, em núcleos diferentes | Três cozinheiros, cada um com a sua panela |

Quem decide qual thread roda e quando é o **escalonador** (*scheduler*) do sistema operacional. Com 1 núcleo, as threads se **revezam** em fatias de tempo; com vários núcleos, algumas rodam de fato em paralelo. O programador **não controla** a ordem: ela pode mudar a cada execução.

```java
int nucleos = Runtime.getRuntime().availableProcessors();     // quantos núcleos a JVM enxerga
```

### A thread `main`

```java
Thread atual = Thread.currentThread();
atual.getName();       // "main"
atual.threadId();      // 1
atual.isDaemon();      // false
atual.getPriority();   // 5
atual.getState();      // RUNNABLE
System.out.println(atual);    // Thread[#1,main,5,main]   (id, nome, prioridade, grupo)
```

---

## Quando usar threads (e quando não usar)

### O tipo de trabalho decide

| Tipo de tarefa | Característica | Threads ajudam? |
|---|---|---|
| **Limitada por E/S** (*I/O-bound*) | Passa a maior parte do tempo **esperando**: rede, banco de dados, disco, APIs externas | **Muito**: enquanto uma espera, outra trabalha |
| **Limitada por CPU** (*CPU-bound*) | Passa o tempo **calculando**: processamento de imagens, criptografia, algoritmos pesados | **Até o número de núcleos**; passar disso não acelera |

Um teste com 8 tarefas que simulam chamadas de rede de 500 ms cada:

| Estratégia | Tempo total |
|---|---|
| Uma tarefa após a outra (sequencial) | ~4.000 ms |
| Pool com 4 threads | ~1.000 ms |
| Pool com 8 threads | ~500 ms |

Como as tarefas **esperam** (`sleep` simula a espera), as threads se sobrepõem e o tempo cai quase proporcionalmente ao número de threads.

Com tarefas de **CPU** o resultado é outro. Em um teste com 4 tarefas pesadas em uma máquina de **1 núcleo**, rodar em sequência ou em um pool de 4 threads levou o mesmo tempo (~1.150 ms): as threads só se revezam no único núcleo. Em um computador com 4 núcleos, o pool terminaria perto de **4 vezes mais rápido**.

> [!NOTE]
> O ambiente onde os exemplos deste guia foram testados tinha **1 núcleo**. Por isso, alguns resultados (como o ganho em tarefas de CPU) são diferentes do que você verá em um computador com vários núcleos. Quando isso importa, o guia avisa.

### Situações típicas para usar threads

| Situação | Exemplo |
|---|---|
| **Várias chamadas independentes** de E/S | Consultar 3 fornecedores ao mesmo tempo (veja o [exemplo completo](#exemplo-completo-explicado)) |
| **Não travar a interface ou a requisição** | Enviar um e-mail depois de responder ao usuário |
| **Processar uma lista grande** em partes | Dividir milhares de itens entre os núcleos |
| **Tarefas agendadas ou periódicas** | Limpar cache a cada 10 minutos |
| **Servidores** | Cada requisição HTTP é atendida por uma thread |
| **Esperar um evento** sem ocupar a thread principal | Fila de mensagens, *polling* |

### Quando NÃO usar

| Situação | Motivo |
|---|---|
| A tarefa é **rápida e simples** | O custo de criar e coordenar threads supera o ganho |
| As etapas **dependem uma da outra** | Não há o que fazer em paralelo |
| Há **muito estado compartilhado** e mutável | Cada acesso exige sincronização, e o código vira fonte de bugs |
| Pode usar uma **ferramenta pronta** | `parallelStream`, `@Async` do Spring, filas de mensagens ou o próprio servidor web já gerenciam as threads |

> [!TIP]
> Regra prática: **quase nunca crie `Thread` diretamente em código de aplicação.** Use `ExecutorService`, `CompletableFuture` ou as anotações do Spring (veja as seções abaixo). Conhecer `Thread` é essencial para entender o que acontece por baixo, mas gerenciar threads "na mão" costuma gerar vazamentos e bugs.

### Threads já existem na sua aplicação Spring

Em uma API Spring Boot, você usa threads **sem criá-las**:

| Onde | Quem cria a thread |
|---|---|
| Cada requisição HTTP | Pool do **Tomcat** (`server.tomcat.threads.max`, 200 por padrão) |
| Métodos `@Async` | Executor do Spring (`task-1`, `task-2`...) |
| Métodos `@Scheduled` | Agendador do Spring (1 thread por padrão) |
| `parallelStream()` | `ForkJoinPool` comum da JVM |

Por isso, **todo bean singleton** (`@Service`, `@Component`) é acessado por várias threads ao mesmo tempo, e precisa ser seguro para isso (veja [Threads no Spring](#threads-no-spring)).

---

## Criando e iniciando threads

### 1. Com `Runnable` (a forma recomendada)

`Runnable` é uma interface com um único método, `run()`, que descreve **o que fazer**. A `Thread` descreve **onde executar**.

```java
Runnable tarefa = () -> System.out.println("Olá de " + Thread.currentThread().getName());

Thread t = new Thread(tarefa);
t.start();
```

```java
Thread t = new Thread(() -> {
    System.out.println("Processando em " + Thread.currentThread().getName());
}, "processador");                           // o segundo argumento é o nome da thread
t.start();
```

### 2. Estendendo `Thread`

```java
class MinhaThread extends Thread {
    @Override
    public void run() {
        System.out.println("Executando em " + getName());
    }
}

new MinhaThread().start();
```

### 3. Com `Callable` (tarefa que devolve resultado)

`Runnable.run()` não devolve valor nem lança exceções verificadas. O `Callable<V>` faz as duas coisas, mas precisa de um `ExecutorService` (veja [Executors](#executors-e-pools-de-threads)):

```java
Callable<Integer> soma = () -> 40 + 2;
Future<Integer> resultado = executor.submit(soma);
resultado.get();      // 42
```

### 4. Com o construtor `Thread.ofPlatform()` (Java 21)

```java
Thread t = Thread.ofPlatform()
        .name("worker-", 1)          // worker-1, worker-2...
        .daemon(false)
        .start(() -> System.out.println("Executando em " + Thread.currentThread().getName()));
```

Útil para configurar nome, daemon e prioridade de forma fluida.

### `start()` x `run()`

O erro mais comum de quem começa. **`start()` cria uma nova thread** e executa o `run()` nela. **`run()` chamado direto é só uma chamada de método comum**, na thread atual:

```java
Thread t = new Thread(() -> System.out.println("rodando em: " + Thread.currentThread().getName()), "minha-thread");

t.run();       // rodando em: main            (NÃO criou thread nenhuma)
t.start();     // rodando em: minha-thread    (thread nova)
```

| | `start()` | `run()` |
|---|---|---|
| Cria uma thread nova | **Sim** | Não |
| Executa em | A nova thread | A thread que chamou |
| Pode ser chamado mais de uma vez | **Não** (`IllegalThreadStateException`) | Sim, como qualquer método |

```java
t.start();
t.start();     // IllegalThreadStateException: uma thread só pode ser iniciada uma vez
```

### Qual forma usar

| Forma | Quando |
|---|---|
| `Runnable` com `Thread` | Aprendizado e casos simples; tarefa sem retorno |
| `extends Thread` | Raro; só se precisar mudar o comportamento da própria thread |
| `Callable` + `ExecutorService` | Tarefa com **resultado** ou exceção |
| `ExecutorService` com `Runnable` | **Padrão para código de aplicação** |
| `CompletableFuture` | Encadear etapas assíncronas |

> [!TIP]
> Prefira `Runnable` a `extends Thread`: separa **a tarefa** da **thread**, permite reaproveitar a mesma tarefa em pools e deixa a classe livre para herdar de outra.

---

## Ciclo de vida e estados

Uma thread passa por seis estados, definidos em `Thread.State`. Você os consulta com `getState()`.

```mermaid
stateDiagram-v2
    [*] --> NEW : new Thread()
    NEW --> RUNNABLE : start()
    RUNNABLE --> BLOCKED : espera um lock (synchronized)
    BLOCKED --> RUNNABLE : conseguiu o lock
    RUNNABLE --> WAITING : wait, join ou park
    WAITING --> RUNNABLE : notify, fim da outra thread ou interrupt
    RUNNABLE --> TIMED_WAITING : sleep, wait ou join com tempo
    TIMED_WAITING --> RUNNABLE : tempo acabou ou interrupt
    RUNNABLE --> TERMINATED : run termina ou lança exceção
    TERMINATED --> [*]
```

| Estado | Significado | Como chega nele |
|---|---|---|
| `NEW` | Criada, **ainda não iniciada** | `new Thread(...)` |
| `RUNNABLE` | Executando, ou pronta para executar quando o escalonador permitir | `start()` |
| `BLOCKED` | Esperando para **entrar em um bloco `synchronized`** que outra thread ocupa | Disputa por um lock |
| `WAITING` | Esperando **sem limite de tempo** que outra thread aja | `wait()`, `join()` sem tempo |
| `TIMED_WAITING` | Esperando **por um tempo máximo** | `sleep(ms)`, `wait(ms)`, `join(ms)` |
| `TERMINATED` | Terminou (normalmente ou por exceção) | Fim do `run()` |

Os estados observados em teste:

```java
Thread t = new Thread(() -> dormir(500));
t.getState();                // NEW
t.start();
t.getState();                // TIMED_WAITING  (está no sleep)

// uma thread dentro de LOCK.wait()           -> WAITING
// uma thread dentro de outraThread.join()    -> WAITING
// uma thread esperando entrar em synchronized(LOCK) ocupado -> BLOCKED
// depois que o run() acaba                   -> TERMINATED
```

> [!NOTE]
> `isAlive()` é `true` entre o `start()` e o fim do `run()` (estados `RUNNABLE`, `BLOCKED`, `WAITING` e `TIMED_WAITING`). Antes do `start()` e depois do fim, é `false`.

---

## Métodos da classe Thread

### Visão geral

| Categoria | Método | O que faz |
|---|---|---|
| **Iniciar** | `start()` | Cria a thread e executa o `run()` nela |
| | `run()` | O código da tarefa (não chame direto) |
| **Controle** | `Thread.sleep(ms)` | Pausa a thread atual por um tempo |
| | `join()` / `join(ms)` | Espera outra thread terminar |
| | `interrupt()` | Pede (educadamente) que a thread pare |
| | `Thread.yield()` | Sugere ceder a vez (raramente útil) |
| **Consulta** | `Thread.currentThread()` | A thread que está executando este código |
| | `getName()` / `threadId()` | Nome e identificador |
| | `getState()` / `isAlive()` | Estado atual / está viva? |
| | `isInterrupted()` / `Thread.interrupted()` | O sinal de interrupção está ligado? |
| | `isDaemon()` / `getPriority()` | Daemon? Prioridade? |
| **Configuração** | `setName(...)` | Muda o nome (antes de `start()`, de preferência) |
| | `setDaemon(true)` | Torna daemon (**só antes** do `start()`) |
| | `setPriority(1..10)` | Dica de prioridade ao escalonador |
| | `setUncaughtExceptionHandler(...)` | Trata exceções que escapam do `run()` |

### `Thread.sleep`: pausar

```java
Thread.sleep(1000);                              // 1 segundo
Thread.sleep(Duration.ofMillis(500));            // Java 19+
```

- Pausa **a thread que o chama** (nunca outra).
- É um método **estático**: `t.sleep(...)` também pausa a thread atual, não `t`.
- **Não solta** os locks que a thread detém.
- Lança `InterruptedException` se a thread for interrompida durante a pausa.

### `join`: esperar outra thread

```java
Thread a = new Thread(() -> { dormir(200); ordem.add("A terminou"); });
a.start();
ordem.add("antes do join");
a.join();                       // a thread atual espera 'a' terminar
ordem.add("depois do join");
// ordem: [antes do join, A terminou, depois do join]
```

| Chamada | Comportamento |
|---|---|
| `join()` | Espera **indefinidamente** |
| `join(long ms)` | Espera no máximo `ms`; depois segue, mesmo que a outra siga viva |
| `join(Duration)` | Igual, em `Duration`; devolve `true` se a thread terminou (Java 19+) |

```java
Thread longa = new Thread(() -> dormir(5000));
longa.start();
longa.join(100);
longa.isAlive();        // true: passaram 100 ms e ela continua rodando
```

### `interrupt`: pedir para parar

Java **não permite matar uma thread à força** (`Thread.stop()` foi descontinuado e, nas versões recentes, lança `UnsupportedOperationException`). O mecanismo é **cooperativo**: `interrupt()` apenas liga um **sinal** na thread, e é a própria thread que decide parar.

| Situação da thread alvo | O que o `interrupt()` causa |
|---|---|
| Dentro de `sleep`, `wait` ou `join` | A chamada lança `InterruptedException` e o sinal é **desligado** |
| Executando código comum | O sinal fica ligado; ela precisa **consultá-lo** com `isInterrupted()` |

```java
// 1) Thread bloqueada em sleep: recebe InterruptedException
Thread dormindo = new Thread(() -> {
    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        // e.getMessage(): "sleep interrupted"
        // o sinal foi desligado ao lançar a exceção: isInterrupted() == false
        Thread.currentThread().interrupt();      // restaura o sinal (veja a regra abaixo)
    }
});
dormindo.start();
dormindo.interrupt();

// 2) Thread em laço: precisa checar o sinal
Thread trabalhador = new Thread(() -> {
    while (!Thread.currentThread().isInterrupted()) {
        // trabalho...
    }
    System.out.println("encerrou ao ser interrompida");
});
trabalhador.start();
trabalhador.interrupt();
```

`isInterrupted()` apenas **lê** o sinal. O método estático `Thread.interrupted()` **lê e desliga**:

```java
Thread.currentThread().interrupt();
Thread.interrupted();      // true  (e desliga o sinal)
Thread.interrupted();      // false
```

> [!IMPORTANT]
> **Regra de ouro ao capturar `InterruptedException`**: não a engula. Ou **propague** (`throws InterruptedException`), ou **restaure o sinal** com `Thread.currentThread().interrupt()` e saia da tarefa. Engolir a exceção (`catch (InterruptedException e) { }`) impede que pools e frameworks encerrem a thread.

### Nome, ID e prioridade

```java
Thread t = new Thread(() -> {}, "importador");
t.getName();                 // "importador"      (sem nome: "Thread-0", "Thread-1"...)
t.threadId();                // identificador numérico único
t.getPriority();             // 5 (NORM_PRIORITY)
t.setPriority(Thread.MAX_PRIORITY);        // 10
t.setPriority(11);           // IllegalArgumentException
```

| Constante | Valor |
|---|---|
| `Thread.MIN_PRIORITY` | 1 |
| `Thread.NORM_PRIORITY` | 5 (padrão) |
| `Thread.MAX_PRIORITY` | 10 |

> [!NOTE]
> A prioridade é só uma **dica** ao sistema operacional, que pode ignorá-la. **Não use prioridade para garantir ordem ou correção.** Dar **nomes significativos** às threads é muito mais útil: eles aparecem nos logs e nos *thread dumps*.

### Exceções que escapam da thread

Uma exceção não tratada em `run()` **mata só aquela thread** (as outras seguem) e, por padrão, só imprime o erro. Para tratá-la:

```java
Thread t = new Thread(() -> { throw new IllegalStateException("falha na thread"); }, "com-erro");
t.setUncaughtExceptionHandler((thread, ex) ->
        System.out.println(thread.getName() + " falhou: " + ex));    // com-erro falhou: java.lang.IllegalStateException: falha na thread
t.start();
```

Existe também o tratamento global: `Thread.setDefaultUncaughtExceptionHandler(...)`.

---

## wait, notify e notifyAll

São métodos da classe **`Object`** (não de `Thread`) e permitem que uma thread **espere uma condição** e outra a **avise** quando ela acontecer.

| Método | O que faz |
|---|---|
| `wait()` | A thread **solta o lock** do objeto e espera ser notificada |
| `notify()` | Acorda **uma** thread que espera naquele objeto |
| `notifyAll()` | Acorda **todas** as que esperam naquele objeto |

Regras:

1. Só podem ser chamados **dentro de `synchronized`** sobre o mesmo objeto. Fora, lançam `IllegalMonitorStateException`.
2. Use `wait()` sempre dentro de um **`while`** que reteste a condição (a thread pode acordar sem a condição ser verdadeira).
3. Quem muda a condição deve **notificar**.

```java
Object monitor = new Object();
boolean[] pronto = {false};

Thread esperador = new Thread(() -> {
    synchronized (monitor) {
        while (!pronto[0]) {                       // while, nunca if
            try { monitor.wait(); }                // solta o lock e espera
            catch (InterruptedException e) { return; }
        }
        System.out.println("esperador seguiu");
    }
});
esperador.start();

Thread.sleep(100);
synchronized (monitor) {
    pronto[0] = true;                              // muda a condição
    monitor.notifyAll();                           // avisa quem espera
}
// saída: "esperador seguiu"
```

| | `sleep()` | `wait()` |
|---|---|---|
| Classe | `Thread` (estático) | `Object` (instância) |
| Solta o lock | **Não** | **Sim** |
| Acorda por | Fim do tempo ou `interrupt` | `notify`, `notifyAll`, fim do tempo ou `interrupt` |
| Precisa de `synchronized` | Não | **Sim** |

> [!TIP]
> No código moderno, `wait`/`notify` costumam ser substituídos por estruturas prontas, como `BlockingQueue`, `CountDownLatch` e `Condition` (veja [Coordenação entre threads](#coordenação-entre-threads)).

---

## Tipos de thread

### 1. Thread de usuário x thread daemon

| | Thread de usuário (padrão) | Thread **daemon** |
|---|---|---|
| Mantém a JVM viva | **Sim**: a JVM só encerra quando todas terminam | **Não**: a JVM encerra mesmo que ainda esteja rodando |
| Quando usar | Trabalho que **precisa terminar** | Serviços de apoio: monitoramento, limpeza, *heartbeat* |
| Ao encerrar | Termina o `run()` normalmente | É **interrompida abruptamente**; `finally` e liberação de recursos podem não ocorrer |

```java
Thread monitor = new Thread(() -> { while (true) { verificarSaude(); dormir(5000); } });
monitor.setDaemon(true);       // ANTES do start()
monitor.start();
```

- `setDaemon` **depois** do `start()` lança `IllegalThreadStateException`.
- Uma thread **herda** o status daemon da thread que a criou: filha de daemon é daemon.
- Nunca use daemon para gravar dados ou fazer algo que precise ser concluído.

### 2. Platform threads x virtual threads

| | Platform thread | Virtual thread (Java 21) |
|---|---|---|
| Relação com o SO | **1 para 1**: cada thread Java é uma thread do sistema operacional | Muitas virtuais rodam sobre poucas threads do SO |
| Custo | Alto: pilha própria (da ordem de 1 MB) e criação cara | Muito baixo |
| Quantidade prática | Centenas ou poucos milhares | Centenas de milhares |
| Quem agenda | Sistema operacional | A JVM |

Tudo o que este guia mostra (`Thread`, `ExecutorService`, `synchronized`...) vale para **platform threads**, que são o padrão: `new Thread(...)` cria uma. As **virtual threads** têm guia próprio.

### 3. Papéis que uma thread pode ter

| Tipo | Descrição | Exemplo |
|---|---|---|
| **Thread principal** | A que executa o `main` | `main` |
| **Thread de trabalho** (*worker*) | Pertence a um pool e executa tarefas repetidamente | `pool-1-thread-1` |
| **Thread de servidor** | Atende uma requisição ou conexão | Threads do Tomcat |
| **Thread agendada** | Executa tarefas em horários ou intervalos | `ScheduledExecutorService`, `@Scheduled` |
| **Thread do `ForkJoinPool`** | Divide tarefas grandes em pedaços (usada por `parallelStream`) | `ForkJoinPool.commonPool-worker-1` |
| **Threads internas da JVM** | Coleta de lixo, compilação JIT, finalização | Não são suas |

### 4. Prioridade

Veja [Nome, ID e prioridade](#nome-id-e-prioridade): é uma dica, de 1 a 10, que o sistema operacional pode ignorar.

---

## Problemas de concorrência

Os bugs de threads têm algo em comum: **dependem da sorte**. O programa funciona 999 vezes e falha na milésima, e some quando você tenta depurar.

| Problema | O que é |
|---|---|
| **Condição de corrida** (*race condition*) | O resultado depende da **ordem** em que as threads executam |
| **Problema de visibilidade** | Uma thread **não enxerga** a alteração feita por outra |
| **Deadlock** (impasse) | Duas ou mais threads **esperam uma pela outra para sempre** |
| **Starvation** (inanição) | Uma thread nunca consegue recursos porque as outras a ultrapassam |
| **Livelock** | As threads reagem uma à outra sem progredir (como duas pessoas que se desviam no mesmo sentido) |

### Condição de corrida

Uma operação como `contador++` parece uma só, mas são **três passos**: ler, somar, gravar. Duas threads podem ler o mesmo valor e uma sobrescreve a outra: uma **atualização perdida**.

```java
static int contador = 0;

Runnable inc = () -> { for (int i = 0; i < 1_000_000; i++) contador++; };
Thread a = new Thread(inc), b = new Thread(inc);
a.start(); b.start(); a.join(); b.join();
System.out.println(contador);      // esperado 2000000; em computadores com vários núcleos, costuma ser MENOR e muda a cada execução
```

> [!NOTE]
> No ambiente de teste, com **um único núcleo**, esse exemplo simples não perdeu atualizações (as threads quase nunca são interrompidas no meio da operação). Em computadores com vários núcleos, o problema aparece com facilidade. O exemplo abaixo mostra a mesma classe de bug de forma **determinística**.

**Verificar e depois agir** (*check-then-act*): o bug mais comum em código real.

```java
static int saldo = 100;

Runnable saque = () -> {
    if (saldo >= 80) {              // 1) verifica
        dormir(50);                 //    (outra thread pode agir aqui)
        saldo -= 80;                // 2) age
    }
};
Thread a = new Thread(saque), b = new Thread(saque);
a.start(); b.start(); a.join(); b.join();
System.out.println(saldo);          // -60 !  As duas passaram na verificação antes de qualquer uma sacar
```

Correção: tornar "verificar e agir" **uma operação indivisível**:

```java
Object lock = new Object();
Runnable saqueSeguro = () -> {
    synchronized (lock) {
        if (saldo >= 80) {
            dormir(50);
            saldo -= 80;
        }
    }
};
// com saldo inicial 100, o saldo final é 20: só um saque acontece
```

### Visibilidade

Sem coordenação, uma thread pode **nunca enxergar** a mudança feita por outra, porque o valor fica em cache do processador ou o compilador otimiza a leitura:

```java
class Flag { boolean ok = false; }          // sem volatile
Flag f = new Flag();

Thread leitor = new Thread(() -> { while (!f.ok) { } });       // espera o valor mudar
leitor.start();
Thread.sleep(300);
f.ok = true;                                // a mudança pode nunca ser vista pelo leitor
```

No teste, o leitor **continuou preso no laço** mais de 1,5 s depois da mudança. Com `volatile boolean ok`, a mudança é vista imediatamente (veja a próxima seção).

### Deadlock

```java
Object A = new Object(), B = new Object();

Thread t1 = new Thread(() -> { synchronized (A) { dormir(200); synchronized (B) { ... } } }, "T1");
Thread t2 = new Thread(() -> { synchronized (B) { dormir(200); synchronized (A) { ... } } }, "T2");
t1.start(); t2.start();
```

```mermaid
flowchart LR
    T1["T1: tem A"] -->|"quer B"| T2["T2: tem B"]
    T2 -->|"quer A"| T1
```

T1 segura `A` e quer `B`; T2 segura `B` e quer `A`. Nenhuma avança, e ambas ficam em `BLOCKED` para sempre. A JVM consegue **detectar** o impasse:

```java
ThreadMXBean mx = ManagementFactory.getThreadMXBean();
long[] ids = mx.findDeadlockedThreads();      // null se não houver deadlock
// resultado no teste: T1 (BLOCKED) esperando T2, T2 (BLOCKED) esperando T1
```

**Como evitar**: sempre obter os locks **na mesma ordem**. Se T1 e T2 pegarem primeiro `C` e depois `D`, não há impasse:

```java
// as duas threads: synchronized (C) { synchronized (D) { ... } }
// resultado: T1 pega C e D, depois T2 pega C e D, sem travar
```

| Prevenção de deadlock | Como |
|---|---|
| Ordem fixa de locks | Todos adquirem na mesma sequência |
| Locks com tempo limite | `lock.tryLock(1, TimeUnit.SECONDS)` |
| Menos locks | Prefira estruturas `java.util.concurrent` |
| Seções críticas curtas | Não chame código externo segurando um lock |

---

## Sincronização

A sincronização garante duas coisas: **exclusão mútua** (só uma thread de cada vez na seção crítica) e **visibilidade** (o que uma thread escreveu é visto pelas outras).

### `synchronized`

Usa o **lock intrínseco** (monitor) de um objeto. Só uma thread por vez entra em blocos sincronizados no mesmo objeto.

```java
// método de instância: usa o lock de this
public synchronized void incrementar() { contador++; }

// método estático: usa o lock da classe
public static synchronized void incrementarGlobal() { total++; }

// bloco: usa o lock do objeto indicado (permite seção crítica menor)
public void atualizar() {
    // ... trabalho que não precisa de lock ...
    synchronized (lock) {
        contador++;
    }
}
```

Dois milhões de incrementos por duas threads, com `synchronized`, resultam sempre em **2.000.000**.

| Tipo | Lock usado |
|---|---|
| `synchronized` em método de instância | `this` |
| `synchronized` em método `static` | O objeto `Class` |
| `synchronized (obj) { ... }` | `obj` |

> [!WARNING]
> Prefira um objeto de lock **privado** (`private final Object lock = new Object();`) a `synchronized (this)`: código externo também pode sincronizar em `this` e interferir.

### `volatile`

Garante **visibilidade**: leituras e escritas vão direto à memória principal, e a mudança é vista por todas as threads. **Não garante atomicidade**.

```java
private volatile boolean rodando = true;

public void parar() { rodando = false; }          // visto pela outra thread

public void run() { while (rodando) { ... } }     // sai do laço ao ver false
```

| Serve para | Não serve para |
|---|---|
| Flags de parada e de estado (`volatile boolean`) | `contador++` (continua sendo ler, somar e gravar) |
| Publicar um valor que só **uma** thread escreve | Verificar e agir |

### Classes atômicas (`java.util.concurrent.atomic`)

Operações **atômicas** (indivisíveis) sem usar lock explícito:

```java
AtomicInteger contador = new AtomicInteger();
contador.incrementAndGet();               // ++ atômico
contador.addAndGet(5);
contador.compareAndSet(7, 10);            // só troca se o valor atual for 7
contador.get();
```

| Classe | Uso |
|---|---|
| `AtomicInteger`, `AtomicLong` | Contadores |
| `AtomicBoolean` | Flags com troca atômica |
| `AtomicReference<T>` | Referência com troca atômica |
| `LongAdder` | Contador de **muita concorrência** (mais rápido que `AtomicLong` quando muitas threads incrementam) |

Todos os quatro (`synchronized`, `AtomicInteger`, `ReentrantLock` e `LongAdder`) produziram **2.000.000** no teste de dois milhões de incrementos.

### `ReentrantLock` e a interface `Lock`

Um lock **explícito**, com mais recursos que o `synchronized`:

```java
private final ReentrantLock lock = new ReentrantLock();

public void atualizar() {
    lock.lock();
    try {
        contador++;
    } finally {
        lock.unlock();            // SEMPRE no finally
    }
}
```

| Recurso | Exemplo |
|---|---|
| Tentar sem bloquear | `lock.tryLock()` |
| Tentar com tempo limite | `lock.tryLock(1, TimeUnit.SECONDS)` |
| Aceitar interrupção enquanto espera | `lock.lockInterruptibly()` |
| Ordem justa (primeiro a chegar, primeiro a entrar) | `new ReentrantLock(true)` |
| Várias condições de espera | `lock.newCondition()` |
| Leitura compartilhada, escrita exclusiva | `ReentrantReadWriteLock` |

> [!WARNING]
> Com `Lock`, **esquecer o `unlock()` deixa o lock preso para sempre**. Use sempre o padrão `lock()` seguido de `try { ... } finally { unlock(); }`.

### Coleções seguras para threads

As coleções comuns (`ArrayList`, `HashMap`, `HashSet`) **não são thread-safe**. Compartilhá-las entre threads sem proteção pode perder dados, lançar exceções ou corromper a estrutura.

| Em vez de | Use |
|---|---|
| `HashMap` | **`ConcurrentHashMap`** |
| `ArrayList` (muita leitura, pouca escrita) | `CopyOnWriteArrayList` |
| `ArrayList` / `LinkedList` como fila | `ConcurrentLinkedQueue`, **`BlockingQueue`** (`ArrayBlockingQueue`, `LinkedBlockingQueue`) |
| `TreeMap` | `ConcurrentSkipListMap` |
| `HashSet` | `ConcurrentHashMap.newKeySet()` |

```java
Map<String, Integer> placar = new ConcurrentHashMap<>();
placar.merge("ana", 1, Integer::sum);       // atômico: 100 mil merges em cada uma de duas threads somaram 200.000, certo
```

> [!NOTE]
> `Collections.synchronizedList(...)` e `synchronizedMap(...)` também são seguros para operações isoladas, mas **percorrer** uma delas exige sincronizar manualmente. As coleções do `java.util.concurrent` costumam ser a melhor escolha.

### `ThreadLocal`: um valor por thread

Cada thread enxerga **a sua própria cópia** do valor, sem compartilhamento:

```java
ThreadLocal<String> usuario = ThreadLocal.withInitial(() -> "anônimo");

usuario.set("ana");                         // na thread main

new Thread(() -> {
    usuario.get();                          // "anônimo": a nova thread NÃO vê o valor da main
    usuario.set("bia");                     // só vale para esta thread
}).start();

usuario.get();                              // "ana": a main continua com o seu
```

Usos típicos: contexto da requisição, usuário logado, transação (o Spring usa `ThreadLocal` para isso). **Chame `remove()` ao terminar**, especialmente em threads de pool, que são reaproveitadas e carregariam o valor para a próxima tarefa.

### Qual ferramenta escolher

| Necessidade | Ferramenta |
|---|---|
| Proteger um bloco de código | `synchronized` ou `ReentrantLock` |
| Flag visível entre threads | `volatile` |
| Contador | `AtomicInteger` / `LongAdder` |
| Mapa compartilhado | `ConcurrentHashMap` |
| Passar dados entre threads | `BlockingQueue` |
| Evitar todo problema | **Dados imutáveis** (`record`, `final`, `List.of`) |

> [!TIP]
> A melhor sincronização é **não precisar dela**. Objetos **imutáveis** (que nunca mudam depois de criados) e métodos **sem estado** são seguros por natureza.

---

## Coordenação entre threads

### Produtor e consumidor com `BlockingQueue`

Uma fila que **bloqueia** o produtor quando está cheia e o consumidor quando está vazia. É a forma mais simples e segura de passar trabalho entre threads:

```java
BlockingQueue<Integer> fila = new ArrayBlockingQueue<>(2);     // capacidade 2

Thread produtor = new Thread(() -> {
    try {
        for (int i = 1; i <= 5; i++) {
            fila.put(i);                       // bloqueia se a fila estiver cheia
        }
        fila.put(-1);                          // sinal de fim
    } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
});

Thread consumidor = new Thread(() -> {
    try {
        int v;
        while ((v = fila.take()) != -1) {      // bloqueia se a fila estiver vazia
            System.out.println("consumiu " + v);
            dormir(50);
        }
    } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
});

produtor.start();
consumidor.start();
// consumiu 1, 2, 3, 4, 5 (na ordem)
```

| Método | Se não houver espaço ou item |
|---|---|
| `put(x)` / `take()` | **Bloqueia** até haver |
| `offer(x)` / `poll()` | Devolve `false` / `null` na hora |
| `offer(x, tempo, unidade)` / `poll(tempo, unidade)` | Espera até o tempo limite |
| `add(x)` | Lança `IllegalStateException` se cheia |

### Sincronizadores

| Classe | Para que serve | Exemplo |
|---|---|---|
| **`CountDownLatch`** | Uma ou mais threads **esperam** até que um contador chegue a zero (uso único) | Esperar 3 serviços ficarem prontos |
| **`Semaphore`** | Limita **quantas threads** usam um recurso ao mesmo tempo | No máximo 2 conexões simultâneas |
| **`CyclicBarrier`** | Várias threads esperam **umas pelas outras** em um ponto (reutilizável) | Etapas de um cálculo em fases |

```java
// CountDownLatch: espera 3 tarefas terminarem
CountDownLatch latch = new CountDownLatch(3);
for (int i = 0; i < 3; i++) {
    new Thread(() -> { dormir(100); latch.countDown(); }).start();
}
latch.await();                       // segue quando o contador chega a 0

// Semaphore: no máximo 2 threads ao mesmo tempo
Semaphore sem = new Semaphore(2);
Runnable tarefa = () -> {
    try {
        sem.acquire();
        try { dormir(100); }         // usa o recurso limitado
        finally { sem.release(); }
    } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
};
// com 6 threads executando 'tarefa', no máximo 2 estiveram dentro ao mesmo tempo
```

---

## Executors e pools de threads

Criar uma `Thread` para cada tarefa tem custos e riscos: cada platform thread ocupa memória (pilha própria) e tempo de criação, e **nada impede** de criar milhares até derrubar o programa. A solução é o **pool de threads**: um grupo fixo de threads que são **reaproveitadas** para executar muitas tarefas.

```mermaid
flowchart LR
    A["Tarefas submetidas"] --> B["Fila de tarefas"]
    B --> C["Thread 1"]
    B --> D["Thread 2"]
    B --> E["Thread 3"]
    C --> F["Resultados<br/>(Future)"]
    D --> F
    E --> F
```

A interface central é `ExecutorService`:

```java
ExecutorService pool = Executors.newFixedThreadPool(3);

List<Future<String>> futuros = new ArrayList<>();
for (int i = 1; i <= 6; i++) {
    int n = i;
    futuros.add(pool.submit(() -> "tarefa " + n + " em " + Thread.currentThread().getName()));
}
for (Future<String> f : futuros) {
    System.out.println(f.get());
}
pool.shutdown();
```

```text
tarefa 1 em pool-1-thread-1
tarefa 2 em pool-1-thread-2
tarefa 3 em pool-1-thread-3
tarefa 4 em pool-1-thread-2
tarefa 5 em pool-1-thread-3
tarefa 6 em pool-1-thread-1
```

Seis tarefas, **três threads** que se reaproveitam (a atribuição exata das tarefas pode variar).

### Tipos de pool (`Executors`)

| Fábrica | Comportamento | Quando usar |
|---|---|---|
| `newFixedThreadPool(n)` | **n** threads fixas; o excesso espera em fila | O mais comum; carga previsível |
| `newCachedThreadPool()` | Cria threads **conforme a demanda** e as descarta depois de ociosas | Muitas tarefas curtas; **cuidado: sem limite** |
| `newSingleThreadExecutor()` | **1** thread; tarefas executam **em ordem** | Garantir sequência |
| `newScheduledThreadPool(n)` | Executa tarefas com **atraso** ou **periodicamente** | Tarefas agendadas |

Comportamento observado com 6 tarefas de 300 ms submetidas a cada pool:

| Pool | Threads criadas | Ativas | Na fila |
|---|---|---|---|
| `newFixedThreadPool(2)` | 2 | 2 | 4 |
| `newCachedThreadPool()` | **6** | 6 | 0 |

> [!WARNING]
> O `newCachedThreadPool` pode criar threads **sem limite**, e as filas do `newFixedThreadPool` também **não têm limite de tamanho**. Em sistemas sob carga, prefira um `ThreadPoolExecutor` com limites explícitos (veja abaixo).

### Principais métodos do `ExecutorService`

| Método | O que faz |
|---|---|
| `execute(Runnable)` | Executa sem retorno |
| `submit(Runnable)` / `submit(Callable<T>)` | Executa e devolve um `Future` |
| `invokeAll(tarefas)` | Executa **todas** e espera; devolve a lista de `Future` **na ordem** das tarefas |
| `invokeAll(tarefas, tempo, unidade)` | Igual, mas **cancela** as que passarem do prazo |
| `invokeAny(tarefas)` | Devolve o resultado da **primeira** que terminar com sucesso |
| `shutdown()` | Para de aceitar tarefas; **deixa terminar** as já aceitas |
| `shutdownNow()` | Tenta **interromper** as em andamento e devolve as que estavam na fila |
| `awaitTermination(tempo, unidade)` | Espera o pool encerrar |
| `isShutdown()` / `isTerminated()` | Estado do pool |
| `close()` (Java 19+) | `shutdown` e espera terminar; permite `try-with-resources` |

```java
try (ExecutorService pool = Executors.newFixedThreadPool(2)) {      // fecha sozinho ao sair do bloco
    pool.submit(() -> dormir(100));
    pool.submit(() -> dormir(100));
}                                                                    // close() espera as tarefas terminarem
```

> [!IMPORTANT]
> **Sempre encerre o pool** (`shutdown()` ou `try-with-resources`). As threads de um pool são de usuário: se o pool ficar aberto, a JVM **não termina**. Depois do `shutdown`, `submit` lança `RejectedExecutionException`.

### `Future`: o resultado de uma tarefa

| Método | O que faz |
|---|---|
| `get()` | **Bloqueia** até o resultado; lança `ExecutionException` se a tarefa falhou |
| `get(tempo, unidade)` | Espera até o limite; lança `TimeoutException` |
| `isDone()` | Terminou (com sucesso, erro ou cancelamento)? |
| `cancel(true)` | Tenta cancelar (e interromper a thread, com `true`) |
| `isCancelled()` | Foi cancelada? |

```java
Future<Integer> soma = pool.submit(() -> { dormir(300); return 40 + 2; });
soma.isDone();        // false (logo após submeter)
soma.get();           // 42   (a thread atual espera)
soma.isDone();        // true

Future<Integer> lenta = pool.submit(() -> { dormir(3000); return 1; });
lenta.get(200, TimeUnit.MILLISECONDS);     // TimeoutException
lenta.cancel(true);                        // true; get() agora lança CancellationException
```

### `submit` x `execute` e as exceções

| | `execute(Runnable)` | `submit(...)` |
|---|---|---|
| Exceção na tarefa | **Escapa** para a thread, que imprime o erro e é substituída | **Fica guardada** no `Future` |
| Como descobrir o erro | Pelo log ou pelo `UncaughtExceptionHandler` | `future.get()` lança `ExecutionException` |

```java
Future<String> f = pool.submit(() -> { throw new IllegalStateException("boom"); });
try {
    f.get();
} catch (ExecutionException e) {
    e.getCause();      // IllegalStateException: boom  (a causa real)
}
```

> [!WARNING]
> Se você usa `submit` e **nunca chama `get()`**, uma exceção na tarefa **desaparece em silêncio**. Sempre consuma o `Future` ou trate os erros dentro da própria tarefa.

### `ThreadPoolExecutor`: controle total

As fábricas de `Executors` são atalhos para o `ThreadPoolExecutor`. Criá-lo diretamente permite **limitar** tudo:

```java
ThreadPoolExecutor pool = new ThreadPoolExecutor(
        2,                                   // corePoolSize: threads mantidas sempre
        4,                                   // maximumPoolSize: máximo, se a fila encher
        60, TimeUnit.SECONDS,                // keepAlive: tempo antes de descartar threads extras
        new ArrayBlockingQueue<>(100),       // fila LIMITADA
        new ThreadPoolExecutor.CallerRunsPolicy());   // o que fazer quando tudo está cheio
```

| Parâmetro | Função |
|---|---|
| `corePoolSize` | Threads sempre disponíveis |
| `maximumPoolSize` | Máximo de threads (só criadas quando a **fila enche**) |
| `keepAliveTime` | Tempo que threads além do núcleo esperam antes de morrer |
| `workQueue` | Onde as tarefas esperam |
| `RejectedExecutionHandler` | Política quando **pool e fila estão cheios** |

A ordem de decisão ao chegar uma tarefa: **(1)** se há menos threads que o `core`, cria uma; **(2)** senão, tenta pôr na **fila**; **(3)** se a fila está cheia, cria thread até o `maximum`; **(4)** se ainda assim não cabe, **rejeita**.

| Política de rejeição | O que faz | Resultado no teste (pool de 1 thread, fila de 1) |
|---|---|---|
| `AbortPolicy` (padrão) | Lança `RejectedExecutionException` | A 3ª tarefa foi rejeitada |
| `CallerRunsPolicy` | A **thread que submeteu** executa a tarefa (freia o produtor) | Parte das tarefas rodou em `main` |
| `DiscardPolicy` | Descarta em silêncio | De 4 tarefas, só 2 executaram |
| `DiscardOldestPolicy` | Descarta a mais antiga da fila | |

### Quantas threads usar

| Tipo de tarefa | Tamanho sugerido do pool |
|---|---|
| **CPU-bound** | Cerca do número de núcleos (`availableProcessors()`), no máximo núcleos + 1 |
| **I/O-bound** | Maior: aproximadamente `núcleos × (1 + tempo de espera ÷ tempo de cálculo)` |

São pontos de partida: o número certo se descobre **medindo**.

### Tarefas agendadas

```java
ScheduledExecutorService sch = Executors.newScheduledThreadPool(1);

sch.schedule(() -> System.out.println("uma vez"), 300, TimeUnit.MILLISECONDS);                 // depois de 300 ms
ScheduledFuture<?> repetida = sch.scheduleAtFixedRate(                                        // a cada 200 ms
        () -> System.out.println("tick"), 100, 200, TimeUnit.MILLISECONDS);                   // 1º tick aos 100 ms

// ... depois:
repetida.cancel(false);
sch.shutdown();
// no teste: ticks aos ~100, 300, 500 e 700 ms; a execução única aos ~300 ms
```

| Método | Quando executa |
|---|---|
| `schedule(tarefa, atraso, unidade)` | **Uma vez**, após o atraso |
| `scheduleAtFixedRate(tarefa, inicial, período, unidade)` | A cada **período**, contado do **início** de cada execução |
| `scheduleWithFixedDelay(tarefa, inicial, intervalo, unidade)` | **Depois** de cada execução terminar, espera o intervalo |

---

## CompletableFuture

Permite **encadear etapas assíncronas** sem bloquear, combinar resultados e tratar erros, sem gerenciar threads manualmente.

```java
CompletableFuture<Integer> cf = CompletableFuture
        .supplyAsync(() -> { dormir(100); return 10; })      // roda em outra thread
        .thenApply(x -> x * 2);                              // transforma o resultado
cf.get();      // 20
```

| Método | O que faz |
|---|---|
| `supplyAsync(Supplier)` | Executa e **produz** um valor, em outra thread |
| `runAsync(Runnable)` | Executa sem valor |
| `thenApply(f)` | Transforma o resultado |
| `thenAccept(c)` / `thenRun(r)` | Consome o resultado / executa algo depois |
| `thenCompose(f)` | Encadeia outra etapa assíncrona (como `flatMap`) |
| `thenCombine(outro, f)` | Combina **dois** resultados independentes |
| `allOf(...)` / `anyOf(...)` | Espera **todos** / **o primeiro** |
| `exceptionally(f)` | Valor alternativo em caso de erro |
| `handle((valor, erro) -> ...)` | Trata sucesso e erro no mesmo lugar |
| `get()` / `join()` | Espera o resultado |

### Combinar resultados em paralelo

```java
CompletableFuture<String> nome = CompletableFuture.supplyAsync(() -> { dormir(200); return "Ana"; });
CompletableFuture<String> id   = CompletableFuture.supplyAsync(() -> { dormir(200); return "15"; });

nome.thenCombine(id, (n, i) -> n + "-" + i).get();      // "Ana-15" em ~200 ms (e não 400): rodaram juntas
```

```java
List<CompletableFuture<Integer>> lista = IntStream.rangeClosed(1, 4)
        .mapToObj(i -> CompletableFuture.supplyAsync(() -> { dormir(100); return i * i; }))
        .toList();

CompletableFuture.allOf(lista.toArray(new CompletableFuture[0])).join();   // espera todas
lista.stream().map(CompletableFuture::join).toList();                      // [1, 4, 9, 16]
```

### Tratando erros

```java
CompletableFuture<Integer> falha = CompletableFuture.supplyAsync(() -> { throw new IllegalStateException("falhou"); });

falha.exceptionally(e -> -1).get();                   // -1
falha.handle((v, e) -> e == null ? "ok" : "erro: " + e.getCause().getMessage()).get();   // "erro: falhou"
```

`join()` e `get()` diferem na exceção que lançam:

| Método | Exceção em caso de falha |
|---|---|
| `get()` | `ExecutionException` (verificada), com a causa original |
| `join()` | `CompletionException` (não verificada), com a causa original |

### Em qual thread roda?

Sem informar um executor, as etapas assíncronas usam o **`ForkJoinPool` comum** da JVM, compartilhado por toda a aplicação (e por `parallelStream`). Em computadores com vários núcleos, as threads se chamam `ForkJoinPool.commonPool-worker-1`... (no ambiente de teste, de 1 núcleo, o Java criou uma thread nova por tarefa).

Para tarefas **bloqueantes** (E/S), passe seu **próprio executor**, para não esgotar o pool comum:

```java
ExecutorService meuPool = Executors.newFixedThreadPool(8);
CompletableFuture.supplyAsync(() -> consultarApi(), meuPool);     // roda em meuPool
```

---

## Threads no Spring

### Cada requisição é uma thread

O servidor embutido (Tomcat) atende cada requisição em uma thread de um pool. Isso tem consequências diretas:

| Fato | Consequência |
|---|---|
| Beans são **singletons** compartilhados entre todas as threads | Devem ser **sem estado mutável** (*stateless*) ou thread-safe |
| O pool tem limite (`server.tomcat.threads.max`, padrão 200) | Requisições lentas esgotam as threads e a API para de responder |

```java
@Service
public class ContadorService {

    private int acessos = 0;                       // ERRADO: estado mutável em um singleton
    public void registrar() { acessos++; }         // condição de corrida
}
```

```java
@Service
public class ContadorService {

    private final AtomicInteger acessos = new AtomicInteger();     // seguro
    public void registrar() { acessos.incrementAndGet(); }
}
```

Também evite `StringBuilder`, `SimpleDateFormat` (use `DateTimeFormatter`, que é thread-safe) e coleções comuns como **campos** de beans.

### `@Async`: executar em outra thread

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "emailExecutor")
    public Executor emailExecutor() {
        ThreadPoolTaskExecutor ex = new ThreadPoolTaskExecutor();
        ex.setCorePoolSize(4);
        ex.setMaxPoolSize(8);
        ex.setQueueCapacity(100);
        ex.setThreadNamePrefix("email-");
        ex.setRejectedExecutionHandler(new ThreadPoolExecutor.CallerRunsPolicy());
        ex.setWaitForTasksToCompleteOnShutdown(true);
        ex.setAwaitTerminationSeconds(30);
        return ex;
    }
}
```

```java
@Service
public class EmailService {

    @Async("emailExecutor")
    public CompletableFuture<Void> enviarBoasVindas(String email) {
        // roda em uma thread "email-1", "email-2"...
        return CompletableFuture.completedFuture(null);
    }
}
```

| Regra do `@Async` | Detalhe |
|---|---|
| Precisa de `@EnableAsync` | Sem ela, a anotação é ignorada |
| Funciona por **proxy** | Chamar de **dentro da mesma classe** não funciona (mesma armadilha do `@Cacheable`) |
| Retorno | `void`, `Future` ou `CompletableFuture` |
| Exceção em método `void` | Não chega a quem chamou: configure um `AsyncUncaughtExceptionHandler` |
| Executor | Por padrão, o `applicationTaskExecutor` do Boot (`spring.task.execution.pool.*`); é melhor nomear um executor próprio |

### `@Scheduled`: tarefas agendadas

```java
@Configuration
@EnableScheduling
public class AgendaConfig { }

@Component
public class LimpezaJob {

    @Scheduled(fixedRate = 600_000)                  // a cada 10 minutos
    public void limparCache() { ... }

    @Scheduled(cron = "0 0 3 * * *")                 // todo dia às 3h
    public void relatorioNoturno() { ... }
}
```

Por padrão, o agendador usa **uma única thread**: uma tarefa longa **atrasa as outras**. Aumente com `spring.task.scheduling.pool.size`.

### O contexto não viaja entre threads

Muita coisa no Spring é guardada em **`ThreadLocal`**. Ao passar o trabalho para **outra thread**, esse contexto **se perde**:

| O que está ligado à thread | O que acontece na thread nova |
|---|---|
| **Transação** (`@Transactional`) | A thread nova **não participa** da transação |
| **`SecurityContext`** (usuário logado) | Vazio; use os executores `DelegatingSecurityContext*` do Spring Security |
| **Requisição atual** (`RequestContextHolder`) | Indisponível |
| **MDC de log** (ids de correlação) | Não é copiado automaticamente |

> [!WARNING]
> Um método `@Async` que usa o usuário logado ou depende da transação do chamador **vai se comportar diferente**. Passe os dados necessários como **parâmetros**, em vez de depender do contexto implícito.

### Resumo

| Preciso de... | No Spring |
|---|---|
| Responder rápido e fazer algo depois | `@Async` com executor próprio |
| Rodar a cada X tempo | `@Scheduled` |
| Várias chamadas externas em paralelo | `CompletableFuture` ou `ExecutorService` |
| Controlar o número de requisições simultâneas | `server.tomcat.threads.max` e limites de pool |

---

## Exemplo completo explicado

Consultar o preço de um produto em **três fornecedores ao mesmo tempo**, com **prazo máximo** de 1 segundo, escolhendo o melhor preço entre os que responderam.

```java
import java.util.*;
import java.util.concurrent.*;

public class ConsultaFornecedores {

    record Cotacao(String fornecedor, double preco, String thread) { }

    static Cotacao consultar(String fornecedor, long latenciaMs, double preco) throws InterruptedException {
        Thread.sleep(latenciaMs);                                   // simula uma chamada de rede
        return new Cotacao(fornecedor, preco, Thread.currentThread().getName());
    }

    public static void main(String[] args) throws Exception {
        List<Callable<Cotacao>> tarefas = List.of(
                () -> consultar("Alfa", 400, 120.00),
                () -> consultar("Beta", 800, 99.90),
                () -> consultar("Gama", 3000, 80.00));              // fornecedor lento

        long inicio = System.nanoTime();
        List<Cotacao> respostas = new ArrayList<>();

        try (ExecutorService pool = Executors.newFixedThreadPool(3)) {
            List<Future<Cotacao>> futuros = pool.invokeAll(tarefas, 1, TimeUnit.SECONDS);   // prazo total de 1 s

            for (int i = 0; i < futuros.size(); i++) {
                Future<Cotacao> f = futuros.get(i);
                if (f.isCancelled()) {
                    System.out.println("Tarefa " + (i + 1) + ": cancelada por exceder o prazo");
                } else {
                    Cotacao c = f.get();
                    respostas.add(c);
                    System.out.println("Tarefa " + (i + 1) + ": " + c);
                }
            }
        }

        long ms = (System.nanoTime() - inicio) / 1_000_000;
        Cotacao melhor = respostas.stream().min(Comparator.comparingDouble(Cotacao::preco)).orElseThrow();
        System.out.println("Melhor preço entre as respostas: " + melhor.fornecedor() + " (R$ " + melhor.preco() + ")");
        System.out.println("Tempo total: ~" + Math.round(ms / 100.0) * 100 + " ms (sequencial levaria ~4200 ms)");
    }
}
```

Saída:

```text
Tarefa 1: Cotacao[fornecedor=Alfa, preco=120.0, thread=pool-1-thread-1]
Tarefa 2: Cotacao[fornecedor=Beta, preco=99.9, thread=pool-1-thread-2]
Tarefa 3: cancelada por exceder o prazo
Melhor preço entre as respostas: Beta (R$ 99.9)
Tempo total: ~1000 ms (sequencial levaria ~4200 ms)
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `List<Callable<Cotacao>>` | Cada consulta é uma tarefa que **devolve um resultado** |
| `Executors.newFixedThreadPool(3)` | Três threads de trabalho: uma por fornecedor, **rodando juntas** |
| `try (ExecutorService pool = ...)` | `close()` ao sair do bloco: espera as tarefas e encerra as threads |
| `invokeAll(tarefas, 1, SECONDS)` | Submete todas, **espera até 1 segundo** e **cancela** as que não terminaram |
| `f.isCancelled()` | A consulta do fornecedor Gama (3 s) estourou o prazo e foi cancelada |
| `Thread.sleep` dentro da tarefa | É interrompido pelo cancelamento: o `sleep` lança `InterruptedException` e a tarefa termina |
| `thread=pool-1-thread-1` | Cada consulta rodou em uma thread diferente do pool |
| Tempo total ~1000 ms | O prazo, e não a soma das latências (400 + 800 + 3000 = 4.200 ms em sequência) |
| `respostas.stream().min(...)` | Só as respostas recebidas entram na comparação |

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| O código "roda em outra thread" mas não roda | Chamou `run()` em vez de `start()` | `start()` |
| `IllegalThreadStateException` | `start()` chamado duas vezes, ou `setDaemon` depois do `start` | Uma instância de `Thread` inicia uma vez; configure antes |
| A JVM não termina | Pool de threads sem `shutdown()`, ou thread de usuário em laço | `shutdown()` / `try-with-resources`; daemon para serviços de apoio |
| Exceção "some" | `submit` sem `get()`; ou `catch (InterruptedException e) { }` vazio | Consumir o `Future`; restaurar o sinal de interrupção |
| Resultado diferente a cada execução | Condição de corrida | Sincronizar, usar atômicos ou estruturas concorrentes |
| `contador++` perde incrementos | Operação não atômica | `AtomicInteger` ou `synchronized` |
| Verificar e agir quebra a regra | *Check-then-act* sem lock | Bloco `synchronized` ou operação atômica (`computeIfAbsent`, `merge`) |
| Thread não enxerga a mudança de uma variável | Falta de `volatile` ou de sincronização | `volatile` para flags |
| Programa trava para sempre | Deadlock | Mesma ordem de locks, `tryLock` com tempo |
| `IllegalMonitorStateException` | `wait`/`notify` fora de `synchronized` | Chamar dentro de `synchronized(obj)` |
| `wait()` acorda cedo | Despertar espúrio | `wait()` dentro de `while (!condicao)` |
| `ConcurrentModificationException` | Alterar uma coleção enquanto outra thread a percorre | Coleções concorrentes ou cópia |
| Dados corrompidos em `HashMap`/`ArrayList` compartilhados | Coleções não thread-safe | `ConcurrentHashMap`, `CopyOnWriteArrayList` |
| Tarefas esperando para sempre | Fila de pool sem limite, ou tarefas esperando outras do **mesmo** pool | Fila limitada; pools separados |
| `OutOfMemoryError: unable to create native thread` | Threads demais (`new Thread` em laço, `cachedThreadPool`) | Pool limitado |
| Valor de `ThreadLocal` "vaza" para outra tarefa | Thread de pool reaproveitada | `remove()` no `finally` |
| Usuário logado "some" no `@Async` | `SecurityContext` fica em `ThreadLocal` | Passar como parâmetro ou usar executor com contexto |
| Estado em campo de `@Service` | Bean singleton compartilhado | Sem estado mutável, ou tipos thread-safe |
| `@Async` não funciona | Falta `@EnableAsync`, ou chamada pela própria classe | Habilitar e chamar de outro bean |
| `Thread.stop()` | Descontinuado; hoje lança `UnsupportedOperationException` | `interrupt()` e checagem cooperativa |
| Depender de prioridade ou ordem | O escalonador decide | Coordenar com `join`, latches ou filas |

---

## Boas práticas

- [x] Preferir `ExecutorService` e `CompletableFuture` a criar `Thread` manualmente
- [x] **Sempre encerrar** pools (`shutdown()` ou `try-with-resources`)
- [x] Usar pools **limitados** (fila com tamanho máximo e política de rejeição)
- [x] Dar **nomes** às threads (`ThreadFactory`, `Thread.ofPlatform().name(...)`) para facilitar logs e diagnóstico
- [x] Tratar `InterruptedException`: propagar ou restaurar o sinal com `Thread.currentThread().interrupt()`
- [x] Parar threads de forma **cooperativa** (`interrupt()` e `volatile boolean`)
- [x] Preferir **imutabilidade** e métodos sem estado
- [x] Usar `AtomicInteger`/`LongAdder` para contadores e `ConcurrentHashMap` para mapas compartilhados
- [x] Proteger "verificar e agir" com sincronização ou operações atômicas
- [x] Manter seções `synchronized` **curtas**, sem chamar código externo ou E/S dentro delas
- [x] Adquirir múltiplos locks **sempre na mesma ordem**
- [x] Usar `try { ... } finally { lock.unlock(); }` com `Lock`
- [x] Usar `get(tempo, unidade)` e `invokeAll` com prazo para não esperar para sempre
- [x] Consumir o `Future` (ou tratar erros dentro da tarefa) para não perder exceções
- [x] Dimensionar o pool pelo tipo de tarefa e **medir**
- [x] Nunca guardar estado mutável em beans singleton do Spring
- [x] Chamar `ThreadLocal.remove()` ao terminar em threads de pool
- [x] Usar `@Async` com executor próprio e passar dados por parâmetro
- [x] Testar código concorrente várias vezes: bugs de thread aparecem às vezes

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
@Service
public class PedidoService {

    private int processados = 0;                              // estado mutável em singleton
    private final Map<Long, Pedido> cache = new HashMap<>();  // coleção não thread-safe compartilhada

    public void processar(List<Pedido> pedidos) {
        for (Pedido p : pedidos) {
            new Thread(() -> {                                // uma thread por tarefa, sem limite
                try {
                    Thread.sleep(100);
                } catch (InterruptedException e) { }          // engole a interrupção
                processados++;                                // condição de corrida
                cache.put(p.getId(), p);                      // HashMap compartilhado
            }).start();                                       // ninguém espera nem trata erros
        }
    }

    public void aguardar() throws Exception {
        Thread.sleep(5000);                                   // "espera" adivinhando o tempo
    }
}
```

</details>

---

## Diagnóstico

| Ferramenta | Para que serve |
|---|---|
| **Thread dump** (`jcmd <pid> Thread.print` ou `jstack <pid>`) | Foto de todas as threads, estados e pilhas; aponta deadlocks e threads travadas |
| **VisualVM** / **Java Mission Control** | Observar threads, CPU e bloqueios em tempo real |
| **`ThreadMXBean`** (`ManagementFactory.getThreadMXBean()`) | Detectar deadlocks por código (`findDeadlockedThreads()`) |
| **Nomes de threads nos logs** | Saber **qual** thread executou o quê (`%t` / `%thread` no padrão de log) |
| **Actuator** (`/actuator/metrics`) | Métricas como `jvm.threads.live` e de pools do Tomcat |

```bash
jcmd <pid> Thread.print        # lista as threads, com estados e pilhas
```

Em um thread dump, procure threads em `BLOCKED` ou `WAITING` por muito tempo, a seção de **deadlock** (a JVM a imprime quando detecta) e muitas threads esperando no mesmo ponto.

## Referências

- [Javadoc: `java.lang.Thread`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html)
- [Javadoc: `java.util.concurrent` (pacote)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/package-summary.html)
- [Javadoc: `ExecutorService`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ExecutorService.html)
- [Javadoc: `ThreadPoolExecutor`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- [Javadoc: `CompletableFuture`](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/CompletableFuture.html)
- [Dev.java: Concorrência](https://dev.java/learn/concurrency/)
- [Tutorial Oracle: Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/)
- [Spring Framework: Task Execution and Scheduling](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Spring Boot: Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Guia deste repositório: Cache com Redis (o mesmo problema de proxy do `@Async`)](cache-redis.md)
