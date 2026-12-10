Além das ferramentas de sincronização de baixo nível (como Locks e Semaphores), o Java oferece abstrações de alto nível para lidar com agendamento de tarefas, computações assíncronas e paralelismo de forma mais simples e declarativa.
---
## TimerTask
O `Timer` e `TimerTask` são ferramentas mais antigas (presentes desde o Java 1.3) usadas para agendar tarefas para execução em uma data futura ou para execuções periódicas.
- `**Timer**`: Uma única thread que agenda e executa as tarefas.
- `**TimerTask**`: A tarefa a ser executada.
Apesar de funcionais, hoje em dia são consideradas obsoletas e é **fortemente recomendado usar** `**ScheduledExecutorService**` em seu lugar, pois este é mais flexível, robusto e gerencia melhor os recursos (usando um pool de threads em vez de uma única).
---
## CompletableFuture
Introduzido no Java 8, o `CompletableFuture<T>` é uma evolução poderosa da interface `Future<T>`. Ele representa o resultado de uma computação assíncrona, mas com a grande vantagem: a capacidade de encadear e combinar múltiplas tarefas de forma declarativa e não-bloqueante, sendo um pilar da programação reativa em Java.
**Pra que serve:**
- Executar uma tarefa longa em uma thread separada sem bloquear a thread principal.
- Definir o que fazer com o resultado dessa tarefa (transformá-lo, consumi-lo) ou como tratar um erro, tudo isso de forma assíncrona.
- Orquestrar pipelines complexos de tarefas onde uma depende do resultado da outra.
### Exemplo: Pipeline Assíncrono
O código abaixo demonstra como iniciar uma tarefa, processar seu resultado e, finalmente, consumi-lo, tudo sem bloquear a thread `main`.
```sql
import java.util.concurrent.CompletableFuture;
public class CompletableFuture_1 {
  public static void main(String[] args) {
    // 1. Inicia o processamento assíncrono.
    CompletableFuture<String> future = processe();
    
    // 2. Encadeia uma transformação.
    CompletableFuture<String> thenApply = 
        future.thenApply(s -> s + " Curta o vídeo!");
    
    // 3. Encadeia uma ação final (consumidor).
    CompletableFuture<Void> thenAccept = 
        thenApply.thenAccept(s -> System.out.println("Resultado final: " + s));
    
    // 4. Esta linha executa IMEDIATAMENTE.
    System.out.println("Apoie o canal pelo PicPay ou Apoia.SE!");
    
    // 5. Mantém a thread main viva para ver o resultado.
    sleep();
    sleep();
  }
  private static CompletableFuture<String> processe() {
    return CompletableFuture.supplyAsync(() -> {
      System.out.println("Iniciando processamento na thread: " + Thread.currentThread().getName());
      sleep();
      return "Inscreva-se no canal!";
    });
  }
  
  private static final void sleep() {
    try {
      Thread.sleep(2000);
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
      e.printStackTrace();
    }
  }
}
```
Análise do Fluxo:
A thread main dispara a tarefa com supplyAsync e imediatamente continua seu trabalho, registrando as ações thenApply e thenAccept e imprimindo a mensagem "Apoie o canal...". Somente quando a tarefa assíncrona (o sleep e o retorno da String) termina em outra thread, as ações encadeadas são disparadas, transformando e por fim imprimindo o resultado final.
---
## Streams Paralelos
Streams Paralelos são uma das formas mais simples de aproveitar o poder dos processadores multi-core para acelerar o processamento de coleções de dados. Com uma única chamada de método, é possível transformar um processamento sequencial em um paralelo.
**Pra que serve:**
- Acelerar operações em grandes volumes de dados.
- Simplificar a implementação de paralelismo para tarefas de processamento de dados (map/filter/reduce).
### Exemplo: Processamento de Dados em Massa
O código abaixo realiza uma série de operações matemáticas pesadas em um range de quase 10 milhões de números. Usar um stream paralelo aqui pode trazer um ganho de performance significativo.
```sql
import java.time.Duration;
import java.time.Instant;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.stream.IntStream;
public class StreamParalelo_1 {
  public static void main(String[] args) {
    Instant inicio = Instant.now();
    // O resultado final deve ser armazenado em uma coleção thread-safe
    Map<Double, Double> mapa = new ConcurrentHashMap<>();
    IntStream.range(1, 10_000_000)
        .parallel() // A "mágica" acontece aqui!
        .mapToDouble(numero -> Math.pow(numero, 5)) 
        .filter(numero -> numero % 2 == 0)
        .forEach(numero -> mapa.put(numero, Math.pow(numero, 5)));
    Instant fim = Instant.now();
    System.out.println("Tempo de processamento: " + Duration.between(inicio, fim));
  }
}
```
Análise do Código:
Ao chamar .parallel(), a JVM divide o stream de números em vários pedaços, processando cada um em uma thread separada. As operações mapToDouble, filter e forEach ocorrem concorrentemente.

> Cuidado com a Thread-Safety!
> 
> Como a operação terminal (`forEach`) é executada por várias threads, qualquer recurso compartilhado que ela modifique (como o `mapa`) **deve ser thread-safe**. Por isso o uso do `ConcurrentHashMap` é essencial.