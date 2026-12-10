O `CountDownLatch` é uma ferramenta de sincronização que permite que uma ou mais threads esperem até que um conjunto de operações, executadas por outras threads, seja concluído.
## Pra que serve
Imagine que você tem uma tarefa principal que só pode começar depois que várias outras tarefas de inicialização (como carregar configurações, conectar ao banco de dados, aquecer o cache) forem concluídas. O `CountDownLatch` serve exatamente para coordenar isso.
Ele funciona como uma porteira ou uma trava de contagem regressiva. Você o inicializa com um número (o "count"). A thread principal chama o método `await()` e fica bloqueada. As outras threads, ao terminarem suas tarefas, chamam o método `countDown()`, decrementando a contagem. Quando a contagem chega a zero, a porteira se abre e a thread principal que estava em `await()` é liberada para continuar sua execução.
**Principais Métodos:**
- `CountDownLatch(int count)`: Construtor que define a contagem inicial.
- `await()`: Faz com que a thread atual espere até que a contagem chegue a zero.
- `countDown()`: Decrementa a contagem do latch.
---
## Um await
Este é o cenário mais comum: uma única thread principal espera por várias threads "trabalhadoras".
No exemplo abaixo, a thread `main` vai esperar até que o `Runnable r1` seja executado 3 vezes.
### Exemplo 1:
```sql
public class CountDownLatch_1 {
  private static volatile int i = 0;
  private static CountDownLatch latch = new CountDownLatch(3);
  
  public static void main(String[] args) {
    ScheduledExecutorService executor = 
        Executors.newScheduledThreadPool(3);
    
    // Tarefa que será executada 3 vezes
    Runnable r1 = () -> {
      int j = new Random().nextInt(1000);
      int x = i * j;
      System.out.println(i + " x " + j + " = " + x);
      latch.countDown(); // Decrementa a contagem a cada execução
    };
    
    // Agenda a tarefa para rodar a cada 1 segundo
    executor.scheduleAtFixedRate(r1, 0, 1, TimeUnit.SECONDS);
    
    while (true) {
      await(); // A thread main bloqueia aqui até a contagem chegar a zero
      System.out.println("--- Contagem chegou a zero, recomeçando ---");
      i = new Random().nextInt(100);
      latch = new CountDownLatch(3); // "Reinicia" o latch (ver seção "Não é reutilizável")
    }
  }
  // Método helper para tratar a exceção
  private static void await() {
    try {
      latch.await();
    } catch (InterruptedException e) {
      e.printStackTrace();
    }
  }
}
```
**Análise do Código:**
1. `new CountDownLatch(3)`: Inicializamos a trava com uma contagem de 3.
2. `executor.scheduleAtFixedRate(r1, ...)`: Agendamos a tarefa `r1` para ser executada repetidamente. Como o `ThreadPool` tem 3 threads, as 3 primeiras execuções de `r1` podem ocorrer quase em paralelo.
3. `latch.countDown()`: Dentro de `r1`, cada vez que uma tarefa termina, ela "avisa" o latch, decrementando a contagem.
4. `await()`: A thread `main` fica bloqueada nesta linha. Ela só continuará quando `countDown()` for chamado 3 vezes.
5. Após o `await()` ser liberado, o laço `while(true)` continua, um novo número `i` é gerado e um **novo** `CountDownLatch` é criado para reiniciar o ciclo.
---
## Vários await
É possível que várias threads fiquem esperando no mesmo `latch`. Quando a contagem chegar a zero, **todas as threads** que chamaram `await()` serão liberadas simultaneamente.
Isso é útil para criar um "ponto de partida" sincronizado, onde várias threads esperam por um sinal para começarem suas tarefas ao mesmo tempo.
### Exemplo 2:
No código abaixo, as tarefas `r2`, `r3` e `r4` ficarão esperando pelo mesmo `latch`.
```sql
public class CountDownLatch_2 {
  private static volatile int i = 0;
  private static CountDownLatch latch = new CountDownLatch(3);
  
  public static void main(String[] args) {
    ScheduledExecutorService executor = 
        Executors.newScheduledThreadPool(4);
    
    // Tarefa que decrementa o latch
    Runnable r1 = () -> {
      int j = new Random().nextInt(1000);
      int x = i * j;
      System.out.println(i + " x " + j + " = " + x);
      latch.countDown();
    };
    // Tarefas que esperam pelo latch
    Runnable r2 = () -> {
      await();
      i = new Random().nextInt(100);
    };
    Runnable r3 = () -> {
      await();
      latch = new CountDownLatch(3); // Tentativa perigosa de resetar
    };
    Runnable r4 = () -> {
      await();
      System.out.println("Terminou! "
          + "Vamos começar de novo! ");
    };
    
    executor.scheduleAtFixedRate(r1, 0, 1, TimeUnit.SECONDS);
    executor.scheduleWithFixedDelay(r2, 0, 1, TimeUnit.SECONDS);
    executor.scheduleWithFixedDelay(r3, 0, 1, TimeUnit.SECONDS);
    executor.scheduleWithFixedDelay(r4, 0, 1, TimeUnit.SECONDS);
  }
  private static void await() {
    try {
      latch.await();
    } catch (InterruptedException e) {
      e.printStackTrace();
    }
  }
}
```
**Análise do Código:**
1. `r1` continua sendo a tarefa que decrementa a contagem.
2. `r2`, `r3` e `r4` são agendadas e, na sua primeira execução, todas chamarão `await()` e ficarão bloqueadas.
3. Depois que `r1` for executado 3 vezes, o `latch` chegará a zero.
4. Nesse momento, as threads executando `r2`, `r3` e `r4` serão liberadas **todas ao mesmo tempo** para continuar suas execuções.
---
## Não é reutilizável

> ⚠️ Importante: Um CountDownLatch não pode ser resetado. Uma vez que sua contagem chega a zero, ele se torna inútil. Qualquer chamada subsequente a await() retornará imediatamente.
Para "reutilizar" o mecanismo de contagem, você precisa criar uma **nova instância** de `CountDownLatch`, como visto nos exemplos.
```sql
latch = new CountDownLatch(3);
```
No entanto, fazer isso em um ambiente com múltiplas threads é **extremamente perigoso e propenso a** `**race conditions**` **(condições de corrida)**.
Veja o `Runnable r3` no **Exemplo 2**:
```sql
Runnable r3 = () -> {
  await();
  latch = new CountDownLatch(3); // Tentativa perigosa de resetar
};
```
Imagine o seguinte cenário:
1. O `latch` original chega a zero.
2. `r2`, `r3` e `r4` são liberadas.
3. A thread `r3` cria uma nova instância `new CountDownLatch(3)` e a atribui à variável estática `latch`.
4. Ao mesmo tempo, a thread `r2` agenda sua próxima execução. Quando ela rodar, ela vai chamar `await()` no **novo** `latch`.
5. Porém, a thread `r4` pode ter sido um pouco mais lenta. Quando ela for agendar sua próxima execução, ela pode pegar a referência do `latch` **antigo** (que já está em zero) ou do **novo** `latch`. O comportamento se torna imprevisível.

> Conclusão: A reatribuição da variável latch não é uma operação atômica em relação às outras threads que a utilizam. Para sincronizações cíclicas, onde você precisa repetir a espera várias vezes, a ferramenta correta a ser usada é o CyclicBarrier.