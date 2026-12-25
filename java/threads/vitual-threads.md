# Virtual Threads em Java

![Java](https://img.shields.io/badge/Java-21%2B-orange?logo=openjdk&logoColor=white)
![JEP](https://img.shields.io/badge/JEP-444-blue)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2%2B%20%7C%204.x-6DB33F?logo=springboot&logoColor=white)
![Status](https://img.shields.io/badge/status-estudo-blue)

> Este guia explica as **virtual threads** (threads virtuais): o que são, quando usar, como criar, como se comportam e como ligá-las no Spring Boot, com vários exemplos. Ele pressupõe os conceitos do guia [Threads em Java](threads.md) (`Thread`, `ExecutorService`, `Future`, `synchronized`), que aqui são chamadas de **platform threads** (as threads tradicionais, de 1 para 1 com o sistema operacional).

## Sumário

- [O que são virtual threads](#o-que-são-virtual-threads)
- [O problema que elas resolvem](#o-problema-que-elas-resolvem)
- [Como funcionam por dentro](#como-funcionam-por-dentro)
- [Quando usar (e quando não usar)](#quando-usar-e-quando-não-usar)
- [Criando virtual threads](#criando-virtual-threads)
- [Como elas se comportam](#como-elas-se-comportam)
- [Exemplos práticos](#exemplos-práticos)
- [Executors: uma thread por tarefa, sem pool](#executors-uma-thread-por-tarefa-sem-pool)
- [Limitando a concorrência](#limitando-a-concorrência)
- [Pinning (fixação)](#pinning-fixação)
- [ThreadLocal e ScopedValue](#threadlocal-e-scopedvalue)
- [Structured Concurrency](#structured-concurrency)
- [Virtual threads no Spring Boot](#virtual-threads-no-spring-boot)
- [Migrando de pools para virtual threads](#migrando-de-pools-para-virtual-threads)
- [Exemplo completo explicado](#exemplo-completo-explicado)
- [Armadilhas comuns](#armadilhas-comuns)
- [Boas práticas](#boas-práticas)
- [Diagnóstico](#diagnóstico)
- [Referências](#referências)

---

## O que são virtual threads

**Virtual threads** são threads **leves**, criadas e agendadas pela **JVM**, e não pelo sistema operacional. Chegaram como recurso definitivo no **Java 21** (JEP 444). São instâncias da mesma classe `java.lang.Thread` e usam a mesma API (`start`, `join`, `sleep`, `interrupt`...), mas custam tão pouco que o programa pode ter **centenas de milhares** delas ao mesmo tempo.

```java
Thread t = Thread.ofVirtual().start(() -> System.out.println("Olá de uma virtual thread"));
t.join();
```

A ideia central: você escreve código **bloqueante e simples** (uma thread por tarefa, uma linha após a outra) e a JVM cuida para que **esperar não desperdice recursos**.

### O que elas são e o que não são

| São | Não são |
|---|---|
| Uma forma barata de ter **muitas tarefas esperando** (rede, banco, disco) ao mesmo tempo | Uma forma de fazer **cada tarefa** rodar mais rápido |
| Compatíveis com o código bloqueante que você já tem | Uma biblioteca nova ou um estilo de programação diferente (como o reativo) |
| Descartáveis: **uma por tarefa**, sem reaproveitar | Algo que se coloque em um *pool* |
| Úteis para **throughput** (quantidade de tarefas por segundo) | Uma solução para tarefas **limitadas por CPU** |

> [!IMPORTANT]
> Uma tarefa que leva 200 ms continua levando 200 ms em uma virtual thread. O ganho está em **quantas tarefas** o programa consegue manter em andamento ao mesmo tempo.

### Platform threads x virtual threads

| | Platform thread (tradicional) | Virtual thread |
|---|---|---|
| Relação com o SO | **1 para 1**: cada thread Java é uma thread do sistema | Muitas virtuais rodam sobre poucas threads do sistema |
| Quem agenda | Sistema operacional | A JVM |
| Pilha de chamadas | Bloco reservado, da ordem de 1 MB | Guardada no *heap*, cresce conforme o uso |
| Custo de memória | Alto | Baixo (cerca de **1,4 a 1,5 KB** por thread parada, no teste) |
| Custo de criação | Alto | Muito baixo |
| Quantidade prática | Centenas a poucos milhares | **Centenas de milhares** |
| Reaproveitar em pool | **Sim** (é o padrão) | **Não** (crie uma por tarefa) |
| Daemon | Configurável | **Sempre daemon** |
| Prioridade | 1 a 10 | Fixa em 5 (ignora `setPriority`) |

---

## O problema que elas resolvem

O modelo mais simples para um servidor é **uma thread por requisição**: o código é linear, fácil de ler, de depurar e de ler em *stack traces*. Só que cada platform thread é cara, então os servidores usam um **pool limitado** (200 threads, por padrão, no Tomcat).

Quando a requisição passa quase todo o tempo **esperando** (uma chamada ao banco, a uma API), a thread fica **parada, ocupada e inútil**. O número de threads vira o teto de concorrência:

```mermaid
flowchart LR
    A["Requisição"] --> B["Thread do pool<br/>(1 MB, cara)"]
    B --> C["Espera o banco<br/>200 ms parada"]
    C --> D["Responde"]
```

A relação entre concorrência, vazão e latência é a **Lei de Little**:

```text
requisições simultâneas = requisições por segundo x tempo de cada requisição
```

| Pool de threads | Tempo de cada requisição | Máximo de requisições por segundo |
|---|---|---|
| 200 threads | 200 ms | 1.000 |
| 200 threads | 1 s | **200** |
| 200 threads | 5 s (API externa lenta) | **40** |

A alternativa clássica foi a **programação assíncrona/reativa** (callbacks, `CompletableFuture`, WebFlux): ela libera a thread enquanto espera, mas **muda o estilo do código**, dificulta a depuração e "contamina" toda a aplicação.

As virtual threads devolvem o melhor dos dois mundos: **código síncrono e simples** com a **escala** do código assíncrono.

---

## Como funcionam por dentro

Existem dois tipos de thread trabalhando juntos:

| Papel | O que é |
|---|---|
| **Virtual thread** | A tarefa, leve, criada aos milhares |
| **Carrier thread** (*carregadora*) | Uma platform thread que **carrega** a virtual enquanto ela executa código. Há poucas: por padrão, **uma por núcleo** |

O agendador das virtual threads é um `ForkJoinPool` com as *carrier threads*. O ciclo é:

```mermaid
sequenceDiagram
    participant V as Virtual thread
    participant C as Carrier thread
    participant IO as Operação bloqueante
    V->>C: Montada (mount): executa código
    V->>IO: Thread.sleep, leitura de rede, lock...
    V-->>C: Desmontada (unmount): a pilha vai para o heap
    Note over C: Carrier livre para rodar outra virtual
    IO-->>V: Operação terminou
    V->>C: Montada de novo (pode ser outra carrier)
```

1. A virtual thread é **montada** (*mounted*) em uma carrier e executa código normalmente.
2. Ao chamar uma operação **bloqueante** (`sleep`, E/S de rede, `Lock`, `BlockingQueue`...), a JVM **desmonta** a virtual thread: a pilha dela é copiada para o *heap* e a carrier fica **livre** para rodar outra virtual.
3. Quando a espera acaba, a virtual é agendada de novo e **continua de onde parou**, possivelmente em outra carrier.

É assim que 100 mil virtual threads "dormindo" ocupam quase nada: elas **não** estão presas a nenhuma thread do sistema enquanto esperam.

```java
Thread.ofVirtual().start(() -> System.out.println(Thread.currentThread()));
// VirtualThread[#22]/runnable@ForkJoinPool-1-worker-1
//  └ a virtual thread │ └ está rodando │ └ montada na carrier "ForkJoinPool-1-worker-1"
```

### Ajustes do agendador

| Propriedade do sistema | Padrão | Significado |
|---|---|---|
| `jdk.virtualThreadScheduler.parallelism` | Número de núcleos | Quantas carrier threads rodam código ao mesmo tempo |
| `jdk.virtualThreadScheduler.maxPoolSize` | 256 | Máximo de carriers (inclui as criadas para compensar bloqueios) |

Raramente é preciso mexer neles.

> [!WARNING]
> As virtual threads **não sofrem preempção por tempo**: uma virtual thread só cede a carrier quando **bloqueia**. Um laço de cálculo longo, sem nenhuma chamada bloqueante, **ocupa a carrier até terminar**. Por isso elas servem para E/S, e não para CPU.

---

## Quando usar (e quando não usar)

### Use virtual threads quando

| Situação | Por quê |
|---|---|
| Muitas tarefas **esperando E/S** ao mesmo tempo | É exatamente o caso para o qual foram criadas |
| **Servidor** no estilo "uma thread por requisição" | Remove o teto de concorrência do pool |
| Várias chamadas **bloqueantes independentes** (banco, APIs) em paralelo | Barato disparar uma thread para cada |
| Quer escalar **sem** reescrever o código em estilo reativo | O código continua síncrono |
| Tarefas curtas e numerosas | Criar uma thread por tarefa deixou de ser problema |

### Não use (ou não espere ganho) quando

| Situação | Motivo |
|---|---|
| Tarefas **limitadas por CPU** (cálculos, compressão, criptografia) | Não há espera a aproveitar; o limite são os núcleos. Use um pool com tamanho próximo ao número de núcleos |
| Poucas tarefas concorrentes (dezenas) | Platform threads já resolvem; não há ganho relevante |
| Código que bloqueia por muito tempo dentro de `synchronized` (Java 21 a 23) | Causa [pinning](#pinning-fixação) |
| Você precisa de **prioridades** ou de *thread groups* | Virtual threads ignoram prioridade |
| Programação já reativa funcionando bem | Não há necessidade de trocar |

### O que os testes mostraram

Testes em Java 21 (e em Java 25, com resultados equivalentes), em uma máquina de **1 núcleo**:

| Cenário | Resultado |
|---|---|
| 1.000 tarefas virtuais, cada uma dormindo 1 s | **~1.020 ms** no total |
| 10.000 tarefas virtuais, cada uma dormindo 1 s | **~1.090 ms** |
| 100.000 tarefas virtuais, cada uma dormindo 1 s | **~1.700 ms** |
| 2.000 tarefas de 100 ms, **pool fixo de 200** platform threads | ~1.070 ms |
| 2.000 tarefas de 100 ms, **virtuais** | **~110 ms** |
| 2.000 tarefas de 100 ms, `newCachedThreadPool` (2.000 threads do SO) | ~300 ms |
| Criar e executar 100.000 virtuais triviais | ~80 ms |
| Criar e executar 10.000 platform triviais | ~390 ms |

Duas leituras honestas:

- O ganho contra um **pool limitado** é enorme (10 vezes), porque o pool vira o gargalo.
- Platform threads ainda aguentam **alguns milhares** (nesse teste, 5.000 threads dormindo 1 s terminaram em ~1,6 s). A vantagem das virtuais cresce com a **escala** (dezenas e centenas de milhares), com o consumo de memória e com a simplicidade de **não precisar dimensionar pool**.

> [!NOTE]
> Os tempos variam com o computador e com a versão do Java. O que importa é a **ordem de grandeza** e a **forma da curva**: com virtual threads, o tempo total acompanha o da tarefa mais lenta, e não o número de tarefas.

---

## Criando virtual threads

### 1. `Thread.ofVirtual()` (o construtor)

```java
Thread t = Thread.ofVirtual().start(() -> System.out.println("rodando"));    // cria e inicia
t.join();

Thread nao = Thread.ofVirtual().unstarted(() -> {});                          // cria sem iniciar
nao.start();

Thread nomeada = Thread.ofVirtual().name("pedido-", 1).start(() -> {});       // pedido-1, pedido-2...
```

| Método do construtor | O que faz |
|---|---|
| `name("x")` ou `name("x-", n)` | Dá nome (fixo, ou com contador a partir de `n`) |
| `start(tarefa)` | Cria **e inicia** |
| `unstarted(tarefa)` | Cria **sem iniciar** |
| `factory()` | Devolve um `ThreadFactory` que cria virtual threads |
| `uncaughtExceptionHandler(h)` | Define o tratador de exceções não capturadas |
| `inheritInheritableThreadLocals(false)` | Não copia os `InheritableThreadLocal` do criador |

### 2. `Thread.startVirtualThread`

O atalho mais curto:

```java
Thread t = Thread.startVirtualThread(() -> System.out.println("atalho"));
```

### 3. `Executors.newVirtualThreadPerTaskExecutor()` (o mais usado)

Um executor que cria **uma virtual thread nova para cada tarefa**:

```java
try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    Future<String> f = executor.submit(() -> "resultado");
    System.out.println(f.get());
}                                    // close(): espera todas as tarefas terminarem
```

### 4. `ThreadFactory` de virtual threads

```java
ThreadFactory fabrica = Thread.ofVirtual().name("w-", 0).factory();

Thread a = fabrica.newThread(() -> {});     // nome: w-0
Thread b = fabrica.newThread(() -> {});     // nome: w-1
// ambas são virtuais: a.isVirtual() == true
```

Útil para frameworks que pedem um `ThreadFactory` (por exemplo, para configurar um servidor).

### Qual forma usar

| Forma | Quando |
|---|---|
| `Executors.newVirtualThreadPerTaskExecutor()` | **Padrão** para código de aplicação: gerencia a vida das tarefas e permite `Future` e `try-with-resources` |
| `Thread.ofVirtual().start(...)` | Uma ou poucas threads soltas, com nome |
| `Thread.startVirtualThread(...)` | Testes rápidos e exemplos |
| `ThreadFactory` | Integração com bibliotecas e frameworks |

---

## Como elas se comportam

Como são `Thread`, quase tudo funciona **igual**: `start`, `join`, `sleep`, `interrupt`, `getState`, `isAlive`, `Thread.currentThread()`. As diferenças, verificadas em teste:

```java
Thread.ofVirtual().start(() -> {
    Thread t = Thread.currentThread();
    t.isVirtual();                    // true
    t.isDaemon();                     // true
    t.getPriority();                  // 5
    t.getName();                      // ""  (vazio por padrão!)
    t.getThreadGroup().getName();     // "VirtualThreads"
});
```

| Característica | Comportamento |
|---|---|
| `isVirtual()` | `true` (método novo, para distinguir) |
| **Daemon** | **Sempre**: `setDaemon(false)` lança `IllegalArgumentException: 'false' not legal for virtual threads` |
| **Prioridade** | Sempre 5: `setPriority(10)` é aceito, mas ignorado (`getPriority()` continua 5) |
| **Nome** | **Vazio** por padrão (dê nomes com `name(...)`, para os logs) |
| **Grupo** | Um grupo fixo, `VirtualThreads` |
| `toString()` | `VirtualThread[#22]/runnable@ForkJoinPool-1-worker-1` |
| `Thread.getAllStackTraces()` | **Não lista** as virtual threads (criar 1.000 delas não mudou a contagem) |
| `interrupt()` | Funciona: um `sleep` interrompido lança `InterruptedException` (com mensagem `null`) |
| `UncaughtExceptionHandler` | Funciona, como nas platform threads |
| `ThreadLocal` | **Funciona**, com um valor por virtual thread (veja [ThreadLocal](#threadlocal-e-scopedvalue)) |
| `InheritableThreadLocal` | Funciona: a virtual herda o valor de quem a criou |
| `Thread.sleep` | Não ocupa a carrier: é barato |

> [!WARNING]
> **Virtual threads são sempre daemon**: se o `main` terminar sem esperar por elas, a JVM encerra e **as tarefas são abandonadas**. No teste, uma virtual thread que dormia 500 ms **nunca imprimiu** o resultado, porque o `main` acabou antes. Use `join()` ou `try-with-resources` no executor:
>
> ```java
> Thread t = Thread.ofVirtual().start(tarefa);
> t.join();                 // sem isto, o programa pode terminar antes da tarefa
> ```

---

## Exemplos práticos

Todos testados em Java 21 (e conferidos em Java 25). Os tempos são aproximados. Nos exemplos, `dormir(ms)` é um método auxiliar que só chama `Thread.sleep` tratando a `InterruptedException`:

```java
static void dormir(long ms) {
    try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
}
```

### Exemplo 1: a primeira virtual thread

```java
Thread t = Thread.ofVirtual().unstarted(() -> {
    Thread atual = Thread.currentThread();
    System.out.println("virtual=" + atual.isVirtual() + " daemon=" + atual.isDaemon()
            + " prioridade=" + atual.getPriority() + " nome=[" + atual.getName() + "]");
});

System.out.println(t.getState());     // NEW
t.start();
t.join();
System.out.println(t.getState());     // TERMINATED
```

```text
NEW
virtual=true daemon=true prioridade=5 nome=[]
TERMINATED
```

### Exemplo 2: virtual threads com nome

```java
Thread t = Thread.ofVirtual().name("pedido-", 1).start(() ->
        System.out.println("nome: " + Thread.currentThread().getName()));
t.join();
// nome: pedido-1
```

### Exemplo 3: 10.000 tarefas que esperam 1 segundo

```java
long inicio = System.nanoTime();
AtomicInteger concluidas = new AtomicInteger();

try (ExecutorService executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 10_000; i++) {
        executor.submit(() -> {
            Thread.sleep(1000);                       // simula uma espera de E/S
            concluidas.incrementAndGet();
            return null;
        });
    }
}   // close() espera todas

System.out.println(concluidas.get() + " tarefas em " + (System.nanoTime() - inicio) / 1_000_000 + " ms");
// 10000 tarefas em ~1090 ms
```

Com 10 mil tarefas de 1 segundo, o tempo total foi de **cerca de 1 segundo**: todas esperaram **ao mesmo tempo**. Com 100 mil, foi cerca de 1,7 s. Um pool fixo de 200 platform threads levaria `10.000 / 200 x 1 s = 50 s`.

### Exemplo 4: comparando as três estratégias

O mesmo trabalho (2.000 tarefas de 100 ms) em três executores:

```java
// A) pool fixo de 200 platform threads
try (ExecutorService ex = Executors.newFixedThreadPool(200)) {
    for (int i = 0; i < 2000; i++) ex.submit(() -> dormir(100));
}                                                          // ~1070 ms (2000 / 200 x 100 ms)

// B) virtual threads
try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 2000; i++) ex.submit(() -> dormir(100));
}                                                          // ~110 ms

// C) cached pool de platform threads (2000 threads do sistema)
try (ExecutorService ex = Executors.newCachedThreadPool()) {
    for (int i = 0; i < 2000; i++) ex.submit(() -> dormir(100));
}                                                          // ~300 ms, mas com 2000 threads do SO
```

| Executor | Tempo | Observação |
|---|---|---|
| Pool fixo (200) | ~1.070 ms | O tamanho do pool limita a concorrência |
| **Virtual por tarefa** | **~110 ms** | Todas esperam juntas, com custo mínimo |
| `newCachedThreadPool` | ~300 ms | Também paraleliza, mas com milhares de threads do SO (caro e arriscado) |

### Exemplo 5: resultados com `Future`, `invokeAll` e `invokeAny`

Os métodos de `ExecutorService` funcionam igual:

```java
try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {

    Future<Integer> soma = ex.submit(() -> { Thread.sleep(100); return 40 + 2; });
    System.out.println(soma.get());                              // 42

    List<Callable<Integer>> tarefas = List.of(
            () -> { Thread.sleep(150); return 1; },
            () -> { Thread.sleep(50);  return 2; },
            () -> { Thread.sleep(100); return 3; });

    List<Future<Integer>> resultados = ex.invokeAll(tarefas);   // espera todas (~150 ms, a mais lenta)
    // os Futures vêm na ordem da lista: seus get() dão 1, 2 e 3

    int maisRapida = ex.invokeAny(tarefas);                     // 2 (a primeira que termina)

    Future<String> erro = ex.submit(() -> falhar());
    erro.get();      // ExecutionException, causa: IllegalStateException: boom
}

static String falhar() {
    throw new IllegalStateException("boom");
}
```

### Exemplo 6: `CompletableFuture` com executor virtual

Sem informar o executor, o `CompletableFuture` usa o `ForkJoinPool` comum (platform threads). Passe um executor virtual para tarefas bloqueantes:

```java
try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {

    CompletableFuture<String> nome = CompletableFuture.supplyAsync(() -> { dormir(200); return "Ana"; }, ex);
    CompletableFuture<String> id   = CompletableFuture.supplyAsync(() -> { dormir(200); return "15"; }, ex);

    nome.thenCombine(id, (n, i) -> n + "-" + i).get();      // "Ana-15" em ~200 ms (e não 400)

    CompletableFuture.supplyAsync(() -> "virtual=" + Thread.currentThread().isVirtual(), ex).get();
    // "virtual=true"
}
```

### Exemplo 7: chamadas HTTP bloqueantes em massa

Um servidor local que demora 200 ms para responder e um cliente que dispara muitas requisições, **cada uma em sua virtual thread**, usando o `HttpClient` de forma **síncrona** (`send`, que bloqueia):

```java
HttpServer servidor = HttpServer.create(new InetSocketAddress("127.0.0.1", 0), 0);
servidor.createContext("/lento", troca -> {
    dormir(200);                                              // simula processamento
    byte[] corpo = "ok".getBytes();
    troca.sendResponseHeaders(200, corpo.length);
    troca.getResponseBody().write(corpo);
    troca.close();
});
servidor.setExecutor(Executors.newVirtualThreadPerTaskExecutor());   // o servidor também usa virtuais
servidor.start();
int porta = servidor.getAddress().getPort();

HttpClient cliente = HttpClient.newHttpClient();
AtomicInteger ok = new AtomicInteger();

try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1000; i++) {
        ex.submit(() -> {
            var resposta = cliente.send(
                    HttpRequest.newBuilder(URI.create("http://127.0.0.1:" + porta + "/lento")).build(),
                    HttpResponse.BodyHandlers.ofString());      // bloqueia só a virtual thread
            if (resposta.statusCode() == 200) ok.incrementAndGet();
            return null;
        });
    }
}
```

| Requisições simultâneas (servidor de 200 ms) | Resultado no teste |
|---|---|
| 200 | 200 ok, ~600 ms |
| 1.000 | 1.000 ok, ~1.600 a 1.850 ms |

Mil requisições **bloqueantes** simultâneas, sem pool de mil threads e sem código reativo. (O tempo acima de 200 ms vem do custo de processar as conexões em uma máquina de 1 núcleo.)

### Exemplo 8: produtor e consumidor

A `BlockingQueue` funciona normalmente: `put` e `take` bloqueiam **a virtual thread**, e não a carrier.

```java
BlockingQueue<Integer> fila = new ArrayBlockingQueue<>(10);
AtomicInteger soma = new AtomicInteger();

Thread produtor = Thread.ofVirtual().start(() -> {
    try {
        for (int i = 1; i <= 1000; i++) fila.put(i);
        fila.put(-1);                                   // sinal de fim
    } catch (InterruptedException e) { }
});

Thread consumidor = Thread.ofVirtual().start(() -> {
    try {
        int x;
        while ((x = fila.take()) != -1) soma.addAndGet(x);
    } catch (InterruptedException e) { }
});

produtor.join();
consumidor.join();
System.out.println(soma.get());      // 500500
```

### Exemplo 9: limitando com `Semaphore`

100 tarefas, mas no máximo **10 ao mesmo tempo** (por exemplo, para não sobrecarregar um serviço):

```java
Semaphore limite = new Semaphore(10);
AtomicInteger simultaneas = new AtomicInteger(), maximo = new AtomicInteger();

try (ExecutorService ex = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 100; i++) {
        ex.submit(() -> {
            limite.acquire();
            try {
                maximo.accumulateAndGet(simultaneas.incrementAndGet(), Math::max);
                Thread.sleep(100);
                simultaneas.decrementAndGet();
            } finally {
                limite.release();
            }
            return null;
        });
    }
}
System.out.println(maximo.get());       // 10
// tempo total: ~1000 ms (100 tarefas / 10 por vez x 100 ms)
```

### Exemplo 10: interrupção e tratamento de erro

```java
Thread dormindo = Thread.ofVirtual().start(() -> {
    try {
        Thread.sleep(5000);
    } catch (InterruptedException e) {
        System.out.println("interrompida");              // a mensagem da exceção é null
    }
});
Thread.sleep(100);
dormindo.interrupt();
dormindo.join();

Thread comErro = Thread.ofVirtual()
        .name("com-erro")
        .uncaughtExceptionHandler((t, e) -> System.out.println(t.getName() + " -> " + e))
        .start(() -> { throw new IllegalStateException("falha"); });
comErro.join();
// com-erro -> java.lang.IllegalStateException: falha
```

### Exemplo 11: `ThreadLocal`

```java
ThreadLocal<String> contexto = ThreadLocal.withInitial(() -> "padrao");
contexto.set("main");

Thread t = Thread.ofVirtual().start(() -> {
    System.out.println(contexto.get());        // padrao  (a virtual NÃO vê o valor da main)
    contexto.set("virtual");
    System.out.println(contexto.get());        // virtual
});
t.join();
System.out.println(contexto.get());            // main    (o set da virtual não afetou a main)
```

---

## Executors: uma thread por tarefa, sem pool

Com platform threads, o **pool** existe porque criar threads é caro: você cria poucas e as reaproveita. Com virtual threads o raciocínio **se inverte**: criar é barato, então você cria **uma por tarefa** e a descarta.

| | Platform threads | Virtual threads |
|---|---|---|
| Estratégia | Pool com tamanho fixo, tarefas esperam na fila | Uma thread nova por tarefa |
| Executor | `newFixedThreadPool(n)` | `newVirtualThreadPerTaskExecutor()` |
| Limite de concorrência | O tamanho do pool (implícito) | **Nenhum** (explícito, com `Semaphore`; veja abaixo) |
| Fila de tarefas | Sim | **Não existe** |

> [!WARNING]
> **Não faça pool de virtual threads.** Criar um `newFixedThreadPool(n, Thread.ofVirtual().factory())` reaproveita threads que não precisam ser reaproveitadas e recria o **mesmo teto de concorrência** que as virtuais existem para remover.

O `newVirtualThreadPerTaskExecutor()` **não tem limite** de threads nem fila: se você submeter 10 milhões de tarefas, ele tenta rodar as 10 milhões. A proteção dos recursos precisa ser feita de outra forma (próxima seção).

---

## Limitando a concorrência

Em um pool de 200 threads, o limite de 200 operações simultâneas era **efeito colateral**. Sem o pool, o limite **desaparece**, e é preciso decidir de propósito **quanto** pode rodar ao mesmo tempo. O que protege seus recursos:

| Recurso | Como limitar |
|---|---|
| Um **serviço externo** com limite de chamadas | `Semaphore` (veja o exemplo 9) |
| O **banco de dados** | O **pool de conexões** (HikariCP): quem passar do limite espera por uma conexão |
| Memória | Limite de tarefas em andamento (`Semaphore`) ou processamento em lotes |
| Taxa por segundo | Biblioteca de *rate limiting* |

```java
private static final Semaphore API_EXTERNA = new Semaphore(50);

static <T> T chamarApi(Callable<T> chamada) throws Exception {
    API_EXTERNA.acquire();                 // a virtual thread espera aqui, sem custo
    try {
        return chamada.call();
    } finally {
        API_EXTERNA.release();             // SEMPRE no finally
    }
}
```

> [!TIP]
> Esperar em um `Semaphore` com milhares de virtual threads é **barato**: elas ficam desmontadas e não ocupam carriers. Por isso o `Semaphore` é o substituto natural do "limite do pool".

---

## Pinning (fixação)

**Pinning** acontece quando uma virtual thread **não consegue desmontar** da carrier ao bloquear. Ela fica **presa** à platform thread, que **também fica parada**. Se isso ocorrer em muitas threads, as carriers se esgotam e o programa deixa de escalar.

```mermaid
flowchart LR
    A["Virtual thread bloqueia"] --> B{"Está fixada (pinned)?"}
    B -->|"Não"| C["Desmonta: a carrier<br/>roda outra virtual"]
    B -->|"Sim"| D["Continua montada: a<br/>carrier fica parada"]
```

### Quando acontece

| Situação | Java 21 a 23 | Java 24 em diante |
|---|---|---|
| Bloquear dentro de `synchronized` (método ou bloco) | **Pinning** | **Resolvido** (JEP 491) |
| `Object.wait()` dentro de `synchronized` | **Pinning** | **Resolvido** |
| Chamada a código **nativo** (JNI) ou *foreign function* no meio da pilha | Pinning | Pinning |

Operações de arquivo também bloqueiam a carrier (o JDK compensa criando carriers extras temporariamente, mas vale ter atenção em E/S de arquivo pesada).

### O efeito, medido

Quatro tarefas, cada uma com **seu próprio lock** (não há disputa) e um `sleep(300)` **dentro** do lock, com **uma única carrier** (`-Djdk.virtualThreadScheduler.parallelism=1 -Djdk.virtualThreadScheduler.maxPoolSize=1`):

```java
// synchronized
() -> { Object lock = new Object(); synchronized (lock) { dormir(300); } }

// ReentrantLock
() -> { ReentrantLock lock = new ReentrantLock(); lock.lock(); try { dormir(300); } finally { lock.unlock(); } }
```

| Variante | Java 21 | Java 25 |
|---|---|---|
| `sleep(300)` dentro de `synchronized` | **~1.217 ms** (tudo em fila) | ~338 ms |
| `sleep(300)` dentro de `ReentrantLock` | ~301 ms | ~301 ms |
| `sleep(300)` sem lock | ~301 ms | ~300 ms |

No Java 21, as quatro tarefas **fixaram** a única carrier e rodaram **uma após a outra** (4 x 300 ms). Com `ReentrantLock` (ou no Java 25), as quatro esperaram **juntas** (~300 ms). Mesmo com o `maxPoolSize` padrão (256), o resultado no Java 21 foi o mesmo (~1.218 ms): o JDK **não** cria carriers extras para compensar um `sleep` fixado em `synchronized`.

### Como detectar

| Versão | Como |
|---|---|
| **Java 21 a 23** | `-Djdk.tracePinnedThreads=short` (ou `full`) imprime uma linha quando uma virtual thread bloqueia fixada |
| **Todas** | Evento do **JFR** `jdk.VirtualThreadPinned` |
| **Java 24+** | A propriedade `jdk.tracePinnedThreads` foi **removida**; use o JFR (que continua registrando os casos restantes, como código nativo) |

Saída observada no Java 21:

```text
VirtualThread[#13]/runnable@ForkJoinPool-1-worker-1 reason:MONITOR
    Vt2.lambda$main$0(Vt2.java:18) <== monitors:1
```

`reason:MONITOR` indica fixação por `synchronized`, e a linha seguinte aponta o código.

### Como corrigir

| Solução | Quando |
|---|---|
| Trocar `synchronized` por **`ReentrantLock`** nos trechos que **bloqueiam** | Código seu, Java 21 a 23 |
| **Atualizar o Java** para 24 ou superior | A solução definitiva para `synchronized` |
| Atualizar as bibliotecas (drivers JDBC, clientes HTTP) | Muitas já removeram o `synchronized` em trechos bloqueantes |
| Manter as seções `synchronized` **curtas e sem E/S** | Sempre (`synchronized` em trechos curtos, sem bloquear, é inofensivo) |

```java
// Java 21 a 23: evitar bloquear dentro de synchronized
public synchronized String buscar(int id) {
    return http.get("/clientes/" + id);        // E/S bloqueante dentro do monitor: fixa a carrier
}

// melhor
private final ReentrantLock lock = new ReentrantLock();

public String buscar(int id) {
    lock.lock();
    try {
        return http.get("/clientes/" + id);    // a virtual desmonta enquanto espera
    } finally {
        lock.unlock();
    }
}
```

> [!NOTE]
> Fixação **curta** não é problema. O risco é fixar por **muito tempo** (E/S lenta dentro de `synchronized`) em **muitas** virtual threads ao mesmo tempo.

---

## ThreadLocal e ScopedValue

### `ThreadLocal` funciona, mas pense duas vezes

Cada virtual thread tem seu próprio valor de `ThreadLocal` (veja o exemplo 11). Mas há duas mudanças de mentalidade:

| Antes (platform threads em pool) | Agora (virtual threads) |
|---|---|
| Threads vivem muito e são **reaproveitadas** | Uma virtual thread vive **uma tarefa** |
| `ThreadLocal` como **cache** (um `SimpleDateFormat`, um *buffer* por thread) compensa | Não compensa: o cache **nunca é reaproveitado** e é recriado a cada tarefa |
| Poucas cópias do valor | **Uma cópia por virtual thread**: com 1 milhão de threads, 1 milhão de cópias |

Para guardar **contexto** (usuário logado, id de correlação), `ThreadLocal` continua funcionando, mas existe uma alternativa melhor.

### `ScopedValue`: contexto imutável e com escopo

`ScopedValue` guarda um valor **imutável** que vale apenas **durante a execução** de um trecho de código e é visível para quem é chamado a partir dele. É **definitivo** no Java 25 (era *preview* nos Java 21 a 24).

```java
static final ScopedValue<String> USUARIO = ScopedValue.newInstance();

USUARIO.isBound();                         // false (fora de qualquer escopo)

ScopedValue.where(USUARIO, "ana").run(() -> {
    System.out.println(USUARIO.get());     // ana
});

String resultado = ScopedValue.where(USUARIO, "bia")
        .call(() -> "call devolve valor com " + USUARIO.get());
// "call devolve valor com bia"

USUARIO.get();                             // NoSuchElementException (fora do escopo)
USUARIO.orElse("anonimo");                 // "anonimo"

ScopedValue.where(USUARIO, "externo").run(() ->
        ScopedValue.where(USUARIO, "interno").run(() ->
                System.out.println(USUARIO.get())));       // interno (escopos aninhados)
```

| | `ThreadLocal` | `ScopedValue` |
|---|---|---|
| Mutável | Sim (`set`) | **Não** (imutável) |
| Duração | Até remover ou a thread acabar (risco de vazamento) | **Só dentro do escopo** |
| Custo com milhões de virtual threads | Cópia por thread | Baixo |
| Herança para subtarefas | `InheritableThreadLocal` (copia) | Automática nos escopos de [Structured Concurrency](#structured-concurrency) |

> [!NOTE]
> Uma `Thread.ofVirtual().start(...)` **comum** não herda o `ScopedValue` (no teste, `USUARIO.isBound()` deu `false` dentro dela). A herança acontece nas subtarefas criadas por um `StructuredTaskScope`.

---

## Structured Concurrency

**Structured Concurrency** (concorrência estruturada) trata um grupo de subtarefas como **uma unidade**: elas nascem e terminam **dentro de um bloco**, e se uma falha, as outras são **canceladas**. Resolve problemas como tarefas "esquecidas" rodando depois que o método já devolveu o resultado.

> [!WARNING]
> **Esta API ainda está em *preview*.** No momento desta escrita (dezembro de 2026) ela exige `--enable-preview`, e o JEP 543 prevê torná-la **definitiva no JDK 28** (março de 2027). **A API mudou bastante entre as versões**: no Java 21 era `new StructuredTaskScope.ShutdownOnFailure()`, e a partir do Java 25 é `StructuredTaskScope.open()` com *Joiners*. **Não copie tutoriais antigos**, e confira o Javadoc da sua versão. Os exemplos abaixo foram testados no **Java 25**.

```bash
javac --enable-preview --release 25 Programa.java
java --enable-preview Programa
```

### Duas tarefas em paralelo

```java
try (var scope = StructuredTaskScope.open()) {
    Subtask<String> usuario = scope.fork(() -> buscarUsuario());      // 200 ms
    Subtask<Integer> pedidos = scope.fork(() -> buscarPedidos());     // 300 ms

    scope.join();                                                     // espera as duas

    return new Resposta(usuario.get(), pedidos.get());                // Resposta[usuario=Ana, pedidos=7]
}
// tempo: ~300 ms (e não 500). Cada fork roda em uma virtual thread.
```

### Se uma falha, as outras são canceladas

```java
long inicio = System.nanoTime();
try (var scope = StructuredTaskScope.open()) {
    scope.fork(() -> { Thread.sleep(5000); return "lenta"; });                      // será cancelada
    scope.fork(() -> { Thread.sleep(100); throw new IllegalStateException("fornecedor caiu"); });
    scope.join();
} catch (StructuredTaskScope.FailedException e) {
    System.out.println(e.getCause());      // java.lang.IllegalStateException: fornecedor caiu
}
// a tarefa lenta foi interrompida, e o bloco terminou em ~100 ms (e não 5 s)
```

### Outras políticas (*Joiners*)

| *Joiner* (Java 25) | Comportamento | Resultado do teste |
|---|---|---|
| `open()` (padrão) | Espera **todas**; falha se qualquer uma falhar | Resultados lidos em cada `Subtask` |
| `Joiner.anySuccessfulResultOrThrow()` | Devolve o **primeiro sucesso** e cancela as outras | `"Beta"` em ~100 ms (as outras levavam 400 e 900 ms) |
| `Joiner.allSuccessfulOrThrow()` | Todas precisam dar certo; `join()` devolve os `Subtask` | `[1, 4, 9, 16]` |
| `Joiner.awaitAllSuccessfulOrThrow()` com prazo | Espera todas, com **tempo limite** | `TimeoutException` após ~300 ms |

```java
// o primeiro que responder
try (var scope = StructuredTaskScope.open(Joiner.<String>anySuccessfulResultOrThrow())) {
    scope.fork(() -> { Thread.sleep(400); return "Alfa"; });
    scope.fork(() -> { Thread.sleep(100); return "Beta"; });
    scope.fork(() -> { Thread.sleep(900); return "Gama"; });
    String vencedor = scope.join();                      // "Beta"
}

// com prazo de 300 ms
try (var scope = StructuredTaskScope.open(
        Joiner.<String>awaitAllSuccessfulOrThrow(),
        cfg -> cfg.withTimeout(Duration.ofMillis(300)))) {
    scope.fork(() -> { Thread.sleep(2000); return "lenta"; });
    scope.join();                                        // lança StructuredTaskScope.TimeoutException
}
```

### Herança do `ScopedValue` e regras

```java
ScopedValue.where(USUARIO, "ana").run(() -> {
    try (var scope = StructuredTaskScope.open()) {
        Subtask<String> s = scope.fork(() -> "subtask enxerga: " + USUARIO.get());
        scope.join();
        System.out.println(s.get());           // subtask enxerga: ana
    }
});
```

| Regra | Detalhe |
|---|---|
| `fork` depois de `join` | `IllegalStateException: Already joined or scope is closed` |
| Todo `fork` precisa ocorrer **antes** do `join()` | O escopo tem uma fase de criação e uma de espera |
| Cada `fork` cria uma **virtual thread** | Verificado: `Thread.currentThread().isVirtual()` dá `true` dentro dele |
| Fechar o escopo (`try-with-resources`) | Cancela as subtarefas que ainda estiverem rodando |

---

## Virtual threads no Spring Boot

A partir do **Spring Boot 3.2** (com **Java 21 ou superior**), uma única propriedade liga as virtual threads:

```yaml
spring:
  threads:
    virtual:
      enabled: true
```

```properties
spring.threads.virtual.enabled=true
```

### O que muda com a propriedade ligada

| Componente | Comportamento |
|---|---|
| **Servidor web** (Tomcat e Jetty) | Cada requisição passa a ser atendida em uma **virtual thread** |
| **Executor de tarefas** (`applicationTaskExecutor`, usado por `@Async`) | Vira um `SimpleAsyncTaskExecutor` que usa virtual threads. As propriedades `spring.task.execution.pool.*` **deixam de valer** |
| **Agendador** (`@Scheduled`) | Vira um `SimpleAsyncTaskScheduler` que usa virtual threads. As propriedades de pool **são ignoradas** |
| `SimpleAsyncTaskExecutorBuilder`, `SimpleAsyncTaskSchedulerBuilder` | Passam a criar executores com virtual threads |

Se você definir **seu próprio** `Executor` ou `ThreadPoolTaskExecutor` como bean, ele continua usando **platform threads**: a propriedade só troca os executores auto-configurados.

### Seu código não muda

```java
@RestController
public class PedidoController {

    private final PedidoService service;
    private final RestClient estoque;

    @GetMapping("/pedidos/{id}")
    public PedidoResponse buscar(@PathVariable Long id) {
        Pedido pedido = service.buscar(id);                              // JPA: bloqueia a virtual thread, não a carrier
        boolean emEstoque = estoque.get().uri("/itens/{i}", pedido.itemId())
                .retrieve().body(Boolean.class);                         // HTTP bloqueante: idem
        return PedidoResponse.from(pedido, emEstoque);
    }
}
```

Para conferir que está funcionando, registre a thread atual:

```java
log.info("Thread: {}", Thread.currentThread());
// exemplo ilustrativo: VirtualThread[#47,tomcat-handler-3]/runnable@ForkJoinPool-1-worker-2
```

### Um executor virtual próprio

```java
@Configuration
@EnableAsync
public class AsyncConfig {

    @Bean(name = "relatorioExecutor")
    public AsyncTaskExecutor relatorioExecutor() {
        SimpleAsyncTaskExecutor executor = new SimpleAsyncTaskExecutor("relatorio-");
        executor.setVirtualThreads(true);
        executor.setConcurrencyLimit(20);            // no máximo 20 tarefas ao mesmo tempo
        return executor;
    }
}

@Service
public class RelatorioService {

    @Async("relatorioExecutor")
    public CompletableFuture<Relatorio> gerar(Long id) { ... }
}
```

O `SimpleAsyncTaskExecutor` cria **uma thread por tarefa** (não é pool) e oferece `setConcurrencyLimit` para limitar a concorrência, o equivalente de um `Semaphore`.

### O que muda na prática ao ligar

| Ponto | O que considerar |
|---|---|
| **Pool do Tomcat** (`server.tomcat.threads.max`) | Deixa de ser o limite prático de concorrência |
| **Pool de conexões do banco** (HikariCP, `maximum-pool-size`, 10 por padrão) | **Vira o gargalo**: com milhares de requisições simultâneas, quase todas esperarão uma conexão. Dimensione-o conscientemente |
| **Limites de serviços externos** | Sem o teto do pool, você pode **sobrecarregar** o que está atrás: use `Semaphore`, `setConcurrencyLimit` ou *rate limiting* |
| **Pinning** (Java 21 a 23) | Drivers e bibliotecas com `synchronized` em trechos de E/S podem limitar a escala; com Java 24 ou superior o problema some |
| **Tarefas de CPU** | Um *endpoint* com cálculo pesado não ganha nada e ocupa carriers; isole-o em um pool de platform threads |
| **Beans singleton** | Continuam precisando ser **thread-safe**: com mais concorrência, bugs de corrida aparecem **mais** |
| **`ThreadLocal`** (usuário logado, MDC de logs) | Continua funcionando (um valor por virtual thread) |
| **Nome da thread nos logs** | Virtual threads **não têm nome** por padrão; o Tomcat atribui nomes, mas confira o padrão de log |
| **WebFlux** | Não precisa mudar. Virtual threads são alternativa ao modelo reativo, não um complemento obrigatório |

> [!WARNING]
> Ligar `spring.threads.virtual.enabled=true` e esquecer o **pool de conexões** é o erro mais comum. A aplicação aceita milhares de requisições, todas disputam 10 conexões, e a latência explode (e, depois do tempo limite de 30 s do Hikari por padrão, começam os erros). **Meça antes e depois.**

---

## Migrando de pools para virtual threads

| Antes | Depois | Observação |
|---|---|---|
| `Executors.newFixedThreadPool(n)` para tarefas **bloqueantes** | `Executors.newVirtualThreadPerTaskExecutor()` | Mantenha um `Semaphore` se o limite era importante |
| `Executors.newCachedThreadPool()` | `Executors.newVirtualThreadPerTaskExecutor()` | Equivalente, sem o custo das threads do SO |
| `new Thread(tarefa).start()` | `Thread.ofVirtual().start(tarefa)` | |
| Pool para tarefas de **CPU** | **Mantenha** o pool (tamanho ~ núcleos) | Virtual threads não ajudam |
| `ThreadPoolTaskExecutor` no Spring | `SimpleAsyncTaskExecutor` com `setVirtualThreads(true)` | Ou ligue `spring.threads.virtual.enabled` |
| `synchronized` envolvendo E/S (Java 21 a 23) | `ReentrantLock` | Ou atualize para Java 24+ |
| `ThreadLocal` como cache de objetos caros | Instância por tarefa, ou objeto thread-safe compartilhado | O cache por thread deixa de compensar |
| `CompletableFuture.supplyAsync(tarefa)` bloqueante | Passe um executor virtual | Evita ocupar o `ForkJoinPool` comum |

Roteiro seguro:

1. **Meça** a situação atual (vazão, latência, uso de threads e de conexões).
2. Troque os executores de tarefas **bloqueantes** por virtuais e mantenha os de CPU.
3. Revise `synchronized` com E/S e `ThreadLocal` pesados.
4. Coloque **limites explícitos** (`Semaphore`, pool de conexões) onde o pool antigo limitava.
5. Teste com carga e compare. Observe *thread dumps* e o evento `jdk.VirtualThreadPinned`.

---

## Exemplo completo explicado

Processar **300 pedidos**. Para cada um, três consultas bloqueantes **em paralelo**: dados do cliente (banco, 100 ms), estoque (API externa, 150 ms) e frete (API externa, 200 ms). As APIs externas aceitam no máximo **50 chamadas simultâneas**.

```java
import java.util.*;
import java.util.concurrent.*;
import java.util.concurrent.atomic.*;

public class ProcessadorPedidos {

    record Resumo(int pedidoId, String cliente, boolean emEstoque, double frete) { }

    // Limita quantas chamadas simultâneas as APIs externas recebem
    private static final Semaphore API_EXTERNA = new Semaphore(50);
    private static final AtomicInteger EM_ANDAMENTO = new AtomicInteger();
    private static final AtomicInteger PICO = new AtomicInteger();

    static void dormir(long ms) {
        try { Thread.sleep(ms); } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
    }

    static <T> T chamarApiExterna(long latenciaMs, T resultado) throws InterruptedException {
        API_EXTERNA.acquire();
        try {
            PICO.accumulateAndGet(EM_ANDAMENTO.incrementAndGet(), Math::max);
            dormir(latenciaMs);                       // simula a chamada de rede
            return resultado;
        } finally {
            EM_ANDAMENTO.decrementAndGet();
            API_EXTERNA.release();
        }
    }

    static String buscarCliente(int id)   { dormir(100); return "cliente-" + id; }                    // banco de dados
    static boolean verificarEstoque(int id) throws InterruptedException { return chamarApiExterna(150, id % 10 != 0); }
    static double calcularFrete(int id)   throws InterruptedException { return chamarApiExterna(200, 10.0 + id % 5); }

    static Resumo processar(int id, ExecutorService ex) throws Exception {
        Future<String> cliente = ex.submit(() -> buscarCliente(id));
        Future<Boolean> estoque = ex.submit(() -> verificarEstoque(id));
        Future<Double> frete = ex.submit(() -> calcularFrete(id));
        return new Resumo(id, cliente.get(), estoque.get(), frete.get());
    }

    public static void main(String[] args) throws Exception {
        int total = 300;
        List<Resumo> resultados = Collections.synchronizedList(new ArrayList<>());
        long inicio = System.nanoTime();

        // Dois executores: um para os pedidos e outro para as chamadas de cada pedido.
        // No try-with-resources, o fechamento acontece na ordem inversa: "pedidos" fecha primeiro
        // (esperando todos terminarem) e só então "chamadas".
        try (ExecutorService chamadas = Executors.newVirtualThreadPerTaskExecutor();
             ExecutorService pedidos = Executors.newVirtualThreadPerTaskExecutor()) {

            for (int id = 1; id <= total; id++) {
                int pedido = id;
                pedidos.submit(() -> {
                    try { resultados.add(processar(pedido, chamadas)); }
                    catch (Exception e) { System.out.println("Falha no pedido " + pedido + ": " + e); }
                });
            }
        }

        long ms = (System.nanoTime() - inicio) / 1_000_000;
        resultados.sort(Comparator.comparingInt(Resumo::pedidoId));
        resultados.stream().limit(3).forEach(System.out::println);
        System.out.println("Pedidos processados: " + resultados.size() + " de " + total);
        System.out.println("Sem estoque: " + resultados.stream().filter(r -> !r.emEstoque()).count());
        System.out.println("Pico de chamadas simultâneas às APIs externas: " + PICO.get() + " (limite 50)");
        System.out.println("Tempo total: ~" + Math.round(ms / 100.0) * 100 + " ms (um pedido por vez levaria ~" + (total * 450 / 1000) + " s)");
    }
}
```

Saída (idêntica em Java 21 e Java 25):

```text
Resumo[pedidoId=1, cliente=cliente-1, emEstoque=true, frete=11.0]
Resumo[pedidoId=2, cliente=cliente-2, emEstoque=true, frete=12.0]
Resumo[pedidoId=3, cliente=cliente-3, emEstoque=true, frete=13.0]
Pedidos processados: 300 de 300
Sem estoque: 30
Pico de chamadas simultâneas às APIs externas: 50 (limite 50)
Tempo total: ~2300 ms (um pedido por vez levaria ~135 s)
```

### Explicação

| Trecho | O que acontece |
|---|---|
| `newVirtualThreadPerTaskExecutor()` | Uma virtual thread por tarefa: 300 pedidos e 900 consultas sem pool nem fila |
| `ExecutorService pedidos` e `ExecutorService chamadas` | Dois executores: o dos pedidos dispara as 3 chamadas de cada um no outro |
| `processar(...)` com 3 `submit` | As 3 consultas de um pedido rodam **ao mesmo tempo**: ele leva ~200 ms (a mais lenta), e não 450 |
| `Future.get()` | Bloqueia a **virtual thread** do pedido (barato), esperando as 3 respostas |
| `Semaphore(50)` | **Limite explícito** de 50 chamadas simultâneas às APIs externas, que o pool deixou de impor |
| `PICO` | Prova que nunca passaram de 50 ao mesmo tempo (o `Semaphore` funcionou) |
| `try-with-resources` com dois executores | Fecha na ordem **inversa**: `pedidos` espera todos os pedidos terminarem e só então `chamadas` fecha |
| Tempo total ~2.300 ms | Limitado pelo `Semaphore`: 300 pedidos x (150 + 200 ms) de "permissão" ÷ 50 ≈ 2,1 s |
| 135 s sequencial | 300 pedidos x 450 ms, um por vez |

> [!IMPORTANT]
> **Por que dois executores?** Na primeira versão deste exemplo, havia um só executor, e as tarefas dos pedidos submetiam as chamadas **ao mesmo executor** de dentro dele. O `close()` do `try-with-resources` chama `shutdown()` assim que o laço termina de submeter, e todas as submissões internas feitas **depois disso** foram rejeitadas: `RejectedExecutionException`, e **apenas 42 dos 300 pedidos** foram processados. Submeter tarefas de dentro de tarefas ao executor que está sendo fechado é um erro clássico; use um executor separado para as subtarefas, ou [Structured Concurrency](#structured-concurrency).

---

## Armadilhas comuns

| Problema | Causa | Solução |
|---|---|---|
| O programa termina e a tarefa nunca roda até o fim | Virtual threads são **daemon**: o `main` não espera por elas | `join()` ou `try-with-resources` no executor |
| `IllegalArgumentException: 'false' not legal for virtual threads` | `setDaemon(false)` em virtual thread | Não é possível: remova a chamada |
| `setPriority` "não faz nada" | Prioridade fixa em 5 | Não use prioridade |
| Fazer um pool de virtual threads | Reaproveitar o que não precisa ser reaproveitado, recriando o limite | `newVirtualThreadPerTaskExecutor()` |
| Banco ou API caem sob carga | Sem o teto do pool, a concorrência explodiu | `Semaphore`, `setConcurrencyLimit`, rate limiting |
| Latência alta no Spring após ligar `virtual.enabled` | O pool de conexões (Hikari) virou o gargalo | Dimensionar o pool; medir |
| Nenhum ganho em tarefas de cálculo | São limitadas por CPU, não por espera | Pool de platform threads com ~núcleos |
| Um laço de CPU trava outras tarefas | Sem preempção: a virtual thread só cede ao bloquear | Mover CPU para um pool próprio |
| Escala ruim e threads "paradas" (Java 21 a 23) | **Pinning** em `synchronized` com E/S | `ReentrantLock` ou Java 24+ |
| `RejectedExecutionException` ao submeter de dentro de uma tarefa | O executor já está em `shutdown` (`close()` do `try-with-resources`) | Executor separado para as subtarefas |
| `ThreadLocal` como cache não ajuda | Cada virtual thread vive uma tarefa | Objeto por tarefa ou thread-safe compartilhado |
| Memória cresce com milhões de threads | Uma cópia de `ThreadLocal` por thread | `ScopedValue` ou menos estado por thread |
| Threads não aparecem em `Thread.getAllStackTraces()` | Virtual threads não são listadas ali | `jcmd <pid> Thread.dump_to_file` |
| Logs sem identificação da thread | Nome vazio por padrão | `Thread.ofVirtual().name("pedido-", 1)` |
| `parallelStream()` bloqueante continua limitado | Usa o `ForkJoinPool` comum (platform threads) | Executor virtual explícito |
| Tutorial de `StructuredTaskScope` não compila | A API mudou do Java 21 para o 25 | Usar o Javadoc da sua versão; é *preview* |
| `IllegalStateException: Already joined or scope is closed` | `fork` depois do `join` em um `StructuredTaskScope` | Todo `fork` antes do `join` |
| Achar que a tarefa ficou mais rápida | Virtual threads melhoram a **vazão**, não a latência de cada tarefa | Medir throughput, não o tempo de uma tarefa |

---

## Boas práticas

- [x] Usar virtual threads para tarefas **bloqueantes** (E/S) e mantê-las **curtas e numerosas**
- [x] Criar **uma virtual thread por tarefa**; nunca um pool delas
- [x] Usar `Executors.newVirtualThreadPerTaskExecutor()` em `try-with-resources`
- [x] Esperar as tarefas (`join()`, `close()`, `Future.get()`): são daemon
- [x] Colocar **limites explícitos** com `Semaphore` onde o pool antigo limitava
- [x] Dimensionar o **pool de conexões** do banco ao ligar virtual threads no Spring
- [x] Manter tarefas de **CPU** em um pool de platform threads com tamanho próximo ao de núcleos
- [x] Evitar E/S bloqueante dentro de `synchronized` no Java 21 a 23 (`ReentrantLock`), ou usar Java 24+
- [x] Dar **nomes** às virtual threads (`name("pedido-", 1)`) para facilitar logs
- [x] Evitar `ThreadLocal` pesado; preferir `ScopedValue` (Java 25) para contexto
- [x] Usar um executor **separado** para subtarefas criadas de dentro de tarefas
- [x] Medir **antes e depois** (vazão, latência, conexões, memória)
- [x] Manter os beans **thread-safe**: mais concorrência expõe mais bugs de corrida
- [x] Tratar `InterruptedException` (propagar ou restaurar o sinal)
- [x] Considerar `StructuredTaskScope` para grupos de subtarefas (sabendo que é *preview*)
- [x] Não reescrever código reativo que já funciona só por modismo

<details>
<summary>Exemplo do que <b>não</b> fazer</summary>

```java
// 1) Pool de virtual threads: recria o teto de concorrência
ExecutorService ex = Executors.newFixedThreadPool(200, Thread.ofVirtual().factory());

// 2) Sem esperar: o main termina e as virtuais (daemon) são abandonadas
for (Pedido p : pedidos) {
    Thread.startVirtualThread(() -> enviar(p));
}

// 3) Concorrência sem nenhum limite sobre um recurso frágil
try (var executor = Executors.newVirtualThreadPerTaskExecutor()) {
    for (int i = 0; i < 1_000_000; i++) {
        executor.submit(() -> banco.consultar());         // 1 milhão de consultas simultâneas
    }
}

// 4) CPU em virtual threads: nenhum ganho
executor.submit(() -> calcularHashPesado(arquivo));

// 5) E/S bloqueante dentro de synchronized (Java 21 a 23): fixa a carrier
public synchronized String buscar() { return http.get(url); }

// 6) ThreadLocal como cache: nunca é reaproveitado
ThreadLocal<SimpleDateFormat> formato = ThreadLocal.withInitial(() -> new SimpleDateFormat("dd/MM/yyyy"));
```

</details>

---

## Diagnóstico

| Ferramenta | Para que serve |
|---|---|
| **Thread dump em arquivo**: `jcmd <pid> Thread.dump_to_file -format=text arquivo.txt` | Lista **também as virtual threads** (o `jstack` tradicional não as mostra) |
| `jcmd <pid> Thread.dump_to_file -format=json arquivo.json` | O mesmo, em JSON, para ferramentas |
| `-Djdk.tracePinnedThreads=short` (Java 21 a 23) | Imprime quando uma virtual thread bloqueia fixada |
| **JFR** (*Java Flight Recorder*) | Eventos `jdk.VirtualThreadPinned`, `jdk.VirtualThreadStart`, `jdk.VirtualThreadEnd` |
| Nome nos logs | `Thread.currentThread()` mostra `VirtualThread[#id,nome]/runnable@carrier` |

O dump de um programa com três virtual threads nomeadas `pedido-1` a `pedido-3`, dormindo, contém linhas como:

```text
#16 "pedido-1" virtual TIMED_WAITING 2026-12-21T01:21:01.139889718Z
    at java.base/java.lang.VirtualThread.parkNanos(VirtualThread.java:780)
    at java.base/java.lang.VirtualThread.sleepNanos(VirtualThread.java:971)
    at java.base/java.lang.Thread.sleepNanos(Thread.java:507)
```

```bash
jcmd <pid> Thread.dump_to_file -format=text /tmp/dump.txt
grep -A5 "virtual" /tmp/dump.txt
```

Ao investigar lentidão, procure muitas virtual threads esperando no **mesmo ponto** (por exemplo, aguardando uma conexão do pool ou um `Semaphore`), que indica o recurso que virou gargalo.

## Referências

- [JEP 444: Virtual Threads](https://openjdk.org/jeps/444)
- [JEP 491: Synchronize Virtual Threads without Pinning (Java 24)](https://openjdk.org/jeps/491)
- [JEP 506: Scoped Values (definitivo no Java 25)](https://openjdk.org/jeps/506)
- [JEP 505: Structured Concurrency, quinta prévia (Java 25)](https://openjdk.org/jeps/505)
- [Dev.java: Virtual Threads](https://dev.java/learn/new-features/virtual-threads/)
- [Documentação do Java 21: Virtual Threads](https://docs.oracle.com/en/java/javase/21/core/virtual-threads.html)
- [Spring Boot: Task Execution and Scheduling](https://docs.spring.io/spring-boot/reference/features/task-execution-and-scheduling.html)
- [Spring Framework: `SimpleAsyncTaskExecutor`](https://docs.spring.io/spring-framework/reference/integration/scheduling.html)
- [Guia deste repositório: Threads em Java](threads.md)
- [Guia deste repositório: Cache com Redis (o mesmo problema de proxy do `@Async`)](cache-redis.md)
