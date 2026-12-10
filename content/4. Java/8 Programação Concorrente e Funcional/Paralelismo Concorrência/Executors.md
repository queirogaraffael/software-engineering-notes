O **Executor Framework**, introduzido no Java 5, abstrai o gerenciamento de threads. Em vez de criar threads manualmente (`new Thread(runnable).start()`), você submete tarefas a um serviço (o `ExecutorService`), que gerencia um _pool_ de threads para executá-las de forma eficiente.
---
## SingleThread Executor
Um `ExecutorService` de thread única, criado com `Executors.newSingleThreadExecutor()`, usa uma única thread de trabalho para executar todas as tarefas. Isso garante que as tarefas sejam executadas sequencialmente, na ordem em que foram submetidas.
### `execute` vs `submit` (`Runnable` vs `Callable`)
- `**Runnable**`: Uma tarefa que não retorna valor. Seu método é `void run()`.
- `**Callable**`: Uma tarefa que **retorna um valor** e pode lançar uma exceção. Seu método é `T call() throws Exception`.
- `**execute(Runnable)**`: Submete uma tarefa "dispare e esqueça". Você não tem controle sobre ela após a submissão.
- `**submit(Runnable ou Callable)**`: Submete uma tarefa e retorna um objeto do tipo `**Future**`, que é uma promessa de um resultado futuro.
### Métodos Principais
- `**shutdown()**`: Inicia um desligamento suave. O executor para de aceitar novas tarefas, mas permite que as tarefas já submetidas terminem sua execução.
- `**isDone()**`: Método do `Future`. Retorna `true` se a tarefa já foi concluída.
- `**awaitTermination(timeout)**`: Bloqueia a execução até que todas as tarefas sejam concluídas após um `shutdown`, ou até que o tempo limite (`timeout`) seja atingido.
- `**get()**`: Método do `Future`. Espera (bloqueia a thread atual) até que a tarefa seja concluída e então retorna seu resultado.
- `**get() com timeout**`: Versão do `get()` que espera por um tempo máximo especificado. Se o tempo estourar antes de a tarefa terminar, lança uma `TimeoutException`.
### Código de Exemplo (SingleThread)
```sql
// Usando Callable para obter um retorno
public class Executors_SingleThread_Callable {
  public static void main(String[] args) throws Exception {
    ExecutorService executor = null;
    try {
      executor = Executors.newSingleThreadExecutor();
      
      // Tarefa que retorna uma String
      Callable<String> tarefa = () -> {
        Thread.sleep(1000); // Simula um trabalho demorado
        return Thread.currentThread().getName() + ": Tarefa concluída!";
      };
      Future<String> future = executor.submit(tarefa);
      
      System.out.println("A tarefa já terminou? " + future.isDone()); // Saída: false
      
      // Bloqueia e espera o resultado por no máximo 2 segundos
      String resultado = future.get(2, TimeUnit.SECONDS); 
      System.out.println("Resultado: " + resultado);
      System.out.println("A tarefa já terminou? " + future.isDone()); // Saída: true
    } finally {
      if (executor != null) {
        executor.shutdown();
      }
    }
  }
}
```
---
## MultiThread Executors
Esses executores usam um pool com várias threads para executar tarefas simultaneamente, aumentando o desempenho em sistemas com múltiplos núcleos.
### Tipos de Pools
- `**newCachedThreadPool()**`: Cria um pool de threads flexível. Ele reutiliza threads existentes e cria novas conforme a necessidade. Threads que ficam ociosas por 60 segundos são removidas. Ideal para um grande número de tarefas curtas.
- `**newFixedThreadPool(int n)**`: Cria um pool com um **número fixo** de threads. Se todas as threads estiverem ocupadas, as novas tarefas esperam em uma fila. Ideal para limitar o número de threads concorrentes e controlar o uso de recursos.
### `invokeAll` vs `invokeAny`
- `**invokeAll(Collection<Callable>)**`: Executa uma coleção de tarefas, espera que **todas** terminem, e retorna uma lista de `Future` com os resultados de cada uma.
- `**invokeAny(Collection<Callable>)**`: Executa uma coleção de tarefas, mas retorna o resultado da **primeira que terminar com sucesso**. As outras tarefas são canceladas.
### Código de Exemplo (MultiThread)
```sql
public class Executors_MultiThread {
  public static void main(String[] args) throws InterruptedException, ExecutionException {
    // ExecutorService executor = Executors.newFixedThreadPool(3);
    ExecutorService executor = Executors.newCachedThreadPool();
    try {
      List<Callable<String>> listaDeTarefas = new ArrayList<>();
      for (int i = 0; i < 5; i++) {
        final int num = i;
        listaDeTarefas.add(() -> "Tarefa " + num + " executada por: " + Thread.currentThread().getName());
      }
      
      // Exemplo com invokeAll: espera todas terminarem
      System.out.println("--- Usando invokeAll ---");
      List<Future<String>> futures = executor.invokeAll(listaDeTarefas);
      for (Future<String> future : futures) {
        System.out.println(future.get());
      }
      // Exemplo com invokeAny: pega o primeiro resultado
      System.out.println("\n--- Usando invokeAny ---");
      String primeiroResultado = executor.invokeAny(listaDeTarefas);
      System.out.println("Primeiro resultado: " + primeiroResultado);
    } finally {
      executor.shutdown();
    }
  }
}
```
---
## Scheduled Executors
Um `ScheduledExecutorService`, criado com `Executors.newScheduledThreadPool()`, é especializado em agendar a execução de tarefas para o futuro, seja uma única vez ou de forma periódica.
### Métodos de Agendamento
- `**scheduleAtFixedRate(task, initialDelay, period, unit)**`: Agenda uma tarefa para ser executada repetidamente. A próxima execução é agendada `period` tempo após o **início** da execução anterior. Se uma tarefa demorar mais que o período, a próxima começará imediatamente após o término da anterior.
- `**scheduleWithFixedDelay(task, initialDelay, delay, unit)**`: Também agenda uma tarefa repetidamente, mas o `delay` é contado a partir do **término** da execução anterior. Ou seja, sempre haverá um intervalo fixo entre o fim de uma tarefa e o início da próxima.
### Código de Exemplo (Scheduled)
```sql
public class Executors_Scheduled {
  public static void main(String[] args) throws InterruptedException {
    ScheduledExecutorService executor = Executors.newScheduledThreadPool(1);
    // Tarefa que simula 2 segundos de trabalho
    Runnable tarefa = () -> {
      try {
        System.out.println("Iniciando tarefa às: " + LocalTime.now());
        Thread.sleep(2000);
        System.out.println("Tarefa finalizada.");
      } catch (InterruptedException e) {}
    };
    // scheduleWithFixedDelay: Espera 1 segundo APÓS a tarefa de 2s terminar.
    // Execuções em ~t=0s, t=3s, t=6s...
    System.out.println("Agendando com FixedDelay. Próxima em ~3s.");
    executor.scheduleWithFixedDelay(tarefa, 0, 1, TimeUnit.SECONDS);
    // scheduleAtFixedRate: Tenta executar a cada 1 segundo. Como a tarefa leva 2s,
    // a próxima começará imediatamente após a anterior terminar.
    // Execuções em ~t=0s, t=2s, t=4s...
    // System.out.println("Agendando com FixedRate. Próxima em ~2s.");
    // executor.scheduleAtFixedRate(tarefa, 0, 1, TimeUnit.SECONDS);
    
    // Deixa o executor rodar por 10 segundos para ver o resultado
    Thread.sleep(10000);
    executor.shutdownNow();
  }
}
```