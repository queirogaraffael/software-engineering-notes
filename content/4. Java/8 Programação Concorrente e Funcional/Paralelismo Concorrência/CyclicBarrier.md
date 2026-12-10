`CyclicBarrier` é uma poderosa ferramenta de sincronização do pacote `java.util.concurrent`.
## Pra que serve?
Um `CyclicBarrier` serve como um **ponto de encontro** para um grupo de threads. Imagine um grupo de amigos que combina de se encontrar na porta do cinema: ninguém entra até que o último amigo chegue. A barreira funciona da mesma forma: ela bloqueia um conjunto de threads em um determinado ponto do código até que todas as threads desse conjunto tenham alcançado esse ponto.
No exemplo abaixo, três threads realizam um cálculo. Nenhuma delas imprimirá a mensagem "Terminei o processamento." até que todas as três tenham chamado o método `await()`.
```sql
public class CyclicBarrier_1 {
  // (432*3) + (3^14) + (45*127/12) = ?
  public static void main(String[] args) {
    CyclicBarrier cyclicBarrier = new CyclicBarrier(3);
    
    ExecutorService executor = Executors.newFixedThreadPool(3);
    
    Runnable r1 = () -> {
      System.out.println(432d*3d);
      await(cyclicBarrier);
      System.out.println("Terminei o processamento.");
    };
    Runnable r2 = () -> {
      System.out.println(Math.pow(3d, 14d));
      await(cyclicBarrier);
      System.out.println("Terminei o processamento.");
    };
    Runnable r3 = () -> {
      System.out.println(45d*127d/12d);
      await(cyclicBarrier);
      System.out.println("Terminei o processamento.");
    };
    
    executor.submit(r1);
    executor.submit(r2);
    executor.submit(r3);
    
    executor.shutdown();
  }
  private static void await(CyclicBarrier cyclicBarrier) {
    try {
      cyclicBarrier.await();
    } catch (InterruptedException | BrokenBarrierException e) {
      Thread.currentThread().interrupt();
      e.printStackTrace();
    }
  }
}
```
---
## Número de participantes
Ao criar a barreira, você **obrigatoriamente** define o número de threads (ou "participantes") que precisam chegar para que ela se quebre.
```sql
// Esta barreira só será liberada quando 3 threads chamarem o método await().
CyclicBarrier cyclicBarrier = new CyclicBarrier(3);
```
Cada chamada ao método `await()` decrementa um contador interno. A thread que faz a chamada fica bloqueada. Quando a última thread chama `await()`, o contador chega a zero, e todas as threads que estavam esperando são liberadas para continuar sua execução.
---
## Ação final (Barrier Action)
Uma funcionalidade muito útil do `CyclicBarrier` é a capacidade de executar uma **ação final**. Você pode passar um `Runnable` no construtor, que será executado pela **última thread** que chegar à barreira, um instante antes de liberar as outras.
Isso é perfeito para consolidar resultados ou preparar dados para a próxima etapa do processamento, como no exemplo abaixo, que soma os resultados parciais.
```sql
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.LinkedBlockingQueue;
public class CyclicBarrier_2 {
  private static BlockingQueue<Double> resultados = 
      new LinkedBlockingQueue<>();
  
  // (432*3) + (3^14) + (45*127/12) = ?
  public static void main(String[] args) {
    Runnable finalizacao = () -> {
      System.out.println("Somando tudo.");
      double resultadoFinal = 0;
      resultadoFinal += resultados.poll();
      resultadoFinal += resultados.poll();
      resultadoFinal += resultados.poll();
      System.out.println("Processamento finalizado. "
          + "Resultado final: " + resultadoFinal 
          + ". Inscreva-se no canal!");
    };
    CyclicBarrier cyclicBarrier = new CyclicBarrier(3, finalizacao);
    
    ExecutorService executor = Executors.newFixedThreadPool(3);
    
    Runnable r1 = () -> {
      resultados.add(432d*3d);
      await(cyclicBarrier);
    };
    Runnable r2 = () -> {
      resultados.add(Math.pow(3d, 14d));
      await(cyclicBarrier);
    };
    Runnable r3 = () -> {
      resultados.add(45d*127d/12d);
      await(cyclicBarrier);
    };
    
    executor.submit(r1);
    executor.submit(r2);
    executor.submit(r3);
    
    executor.shutdown();
  }
private static void await(CyclicBarrier cyclicBarrier) {
    try {
        cyclicBarrier.await();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        e.printStackTrace();
    } catch (BrokenBarrierException e) {
        e.printStackTrace();
    }
}
}
```
---
## Cíclico: A grande vantagem
O que torna o `CyclicBarrier` especial é que ele é **reutilizável (cíclico)**. Após todas as threads serem liberadas, a barreira se reinicia automaticamente. As mesmas threads podem usá-la novamente para um novo ponto de sincronização.
Isso a diferencia fundamentalmente do `CountDownLatch`, que só pode ser usado uma vez.
O exemplo abaixo demonstra essa natureza. As threads são definidas para rodar em um loop infinito (`while (true)`). A cada iteração, elas produzem um resultado, sincronizam na barreira, a ação final (`sumarizacao`) é executada, e então as threads são liberadas para começar o próximo ciclo.
```sql
import java.util.concurrent.BlockingQueue;
import java.util.concurrent.BrokenBarrierException;
import java.util.concurrent.CyclicBarrier;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.LinkedBlockingQueue;
public class CyclicBarrier_3 {
  private static BlockingQueue<Double> resultados = 
      new LinkedBlockingQueue<>();
  
  private static ExecutorService executor;
  private static Runnable r1;
  private static Runnable r2;
  private static Runnable r3;
  private static double resultadoFinal = 0;
  
  // (432*3) + (3^14) + (45*127/12) = ?
  public static void main(String[] args) {
    Runnable sumarizacao = () -> {
      System.out.println("Somando tudo.");
      resultadoFinal += resultados.poll();
      resultadoFinal += resultados.poll();
      resultadoFinal += resultados.poll();
      System.out.println("Processamento finalizado. "
          + "Resultado final: " + resultadoFinal 
          + ". Inscreva-se no canal!");
      System.out.println("------------");
//      restart();
    };
    CyclicBarrier cyclicBarrier = new CyclicBarrier(3, sumarizacao);
    
    executor = Executors.newFixedThreadPool(3);
    r1 = () -> {
      while (true) {
        resultados.add(432d*3d);
        await(cyclicBarrier);
        sleep();
      }
    };
    r2 = () -> {
      while (true) {
        resultados.add(Math.pow(3d, 14d));
        await(cyclicBarrier);
        sleep();
      }
    };
    r3 = () -> {
      while (true) {
        resultados.add(45d*127d/12d);
        await(cyclicBarrier);
        sleep();
      }
    };
    
    restart();
//    executor.shutdown();
  }
private static void await(CyclicBarrier cyclicBarrier) {
    try {
        cyclicBarrier.await();
    } catch (InterruptedException e) {
        Thread.currentThread().interrupt();
        e.printStackTrace();
    } catch (BrokenBarrierException e) {
        e.printStackTrace();
    }
}
  
  private static void restart() {
    sleep();
    executor.submit(r1);
    executor.submit(r2);
    executor.submit(r3);
  }
  private static void sleep() {
    try {
      Thread.sleep(1000);
    } catch (InterruptedException e) {
      e.printStackTrace();
    }
  }
}
```