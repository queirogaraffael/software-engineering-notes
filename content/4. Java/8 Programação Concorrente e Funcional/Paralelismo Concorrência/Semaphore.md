O `Semaphore` (Semáforo) é um objeto que mantém uma contagem de "permissões" (`permits`). Ele é usado para controlar o número de threads que podem acessar um recurso limitado ou executar uma seção crítica de código simultaneamente.
## Pra que serve
Imagine um estacionamento com um número limitado de vagas. O `Semaphore` funciona como a cancela de entrada e o painel que mostra o número de vagas livres.
- Você inicializa o semáforo com o número total de vagas (permissões).
- Quando um carro (thread) quer entrar, ele tenta "adquirir" (`acquire`) uma vaga.
- Se houver vagas, a cancela abre e o carro entra. O número de vagas livres é decrementado.
- Se não houver vagas, o carro fica esperando na fila até que outro carro saia.
- Quando um carro sai (thread termina seu trabalho), ele "libera" (`release`) a vaga, que pode então ser usada por outro carro que estava esperando.
Isso é útil para limitar o acesso a recursos caros, como conexões com o banco de dados, ou para evitar que muitas threads sobrecarreguem o sistema.
**Principais Métodos:**
- `Semaphore(int permits)`: Construtor que define o número inicial de permissões.
- `acquire()`: Adquire uma permissão, bloqueando a thread se nenhuma estiver disponível.
- `release()`: Libera uma permissão, devolvendo-a ao semáforo.
- `tryAcquire()`: Tenta adquirir uma permissão, mas não bloqueia (ou bloqueia por um tempo limitado).
---
## Acquire
O método `acquire()` é a forma mais comum de usar um semáforo. Ele é **bloqueante**:
- Se uma permissão estiver disponível, a thread a pega e continua a execução imediatamente.
- Se nenhuma permissão estiver disponível, a thread é "estacionada" pelo sistema operacional (fica em estado de `WAITING`) e não consome CPU até que outra thread libere uma permissão.
### Exemplo 1: Limitando inscrições simultâneas
Neste código, criamos um semáforo com 3 permissões. Isso significa que, embora possamos ter 500 usuários tentando se inscrever, apenas 3 poderão realizar a operação (o `sleep` no nosso caso) ao mesmo tempo.
```sql
public class Semaphore_1 {
  // Apenas 3 threads poderão executar a seção crítica ao mesmo tempo
  private static final Semaphore SEMAFORO = new Semaphore(3);
  
  public static void main(String[] args) {
    ExecutorService executor = Executors.newCachedThreadPool();
    Runnable r1 = () -> {
      String name = Thread.currentThread().getName();
      int usuario = new Random().nextInt(10000);
      
      acquire(); // Bloqueia aqui se não houver permissão
      try {
        System.out.println("Usuário " + usuario
            + " se inscreveu no canal usando a thread " + name + "\n");
        sleep(); // Simula o trabalho sendo feito
      } finally {
        SEMAFORO.release(); // Libera a permissão
      }
    };
    
    for (int i = 0; i < 500; i++) {
      executor.execute(r1);
    }
    
    executor.shutdown();
  }
  // Método helper para chamar acquire() tratando a exceção
  private static void acquire() {
    try {
      SEMAFORO.acquire();
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
      e.printStackTrace();
    }
  }
  // Apenas simula um tempo de processamento
  private static void sleep() {
    try {
      int tempoEspera = new Random().nextInt(6);
      tempoEspera++;
      Thread.sleep(1000 * tempoEspera);
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
      e.printStackTrace();
    }
  }
}
```
**Análise do Código:**
1. `new Semaphore(3)`: Define o limite de 3 execuções simultâneas.
2. `acquire()`: Antes de executar a lógica principal, a thread deve obter uma permissão. Se todas as 3 estiverem em uso, ela ficará bloqueada.
3. `SEMAFORO.release()`: Após terminar o trabalho, é **essencial** liberar a permissão.

> ⚠️ Boa Prática: A chamada a release() deve estar dentro de um bloco finally para garantir que a permissão seja liberada mesmo que ocorra uma exceção no bloco try. O código do exemplo foi adaptado para incluir essa prática.
---
## TryAcquire
E se uma thread não puder esperar indefinidamente? O método `tryAcquire()` oferece uma alternativa **não-bloqueante** ou com **tempo de espera limitado**.
- `tryAcquire()`: Tenta obter uma permissão e retorna `true` se conseguiu e `false` imediatamente se não conseguiu.
- `tryAcquire(long timeout, TimeUnit unit)`: Tenta obter uma permissão e espera pelo tempo definido. Retorna `true` se conseguiu e `false` se o tempo estourou.
Isso dá à thread a chance de fazer outra coisa ou tentar novamente mais tarde, em vez de ficar parada.
### Exemplo 2: Tentando adquirir com timeout
Neste exemplo, cada thread tenta obter uma permissão por no máximo 1 segundo. Se não conseguir, ela entra em um laço e tenta novamente. Usamos um `AtomicInteger` para contar quantas threads estão ativamente nesse laço de espera.
```sql
public class Semaphore_2 {
  private static final Semaphore SEMAFORO = new Semaphore(100);
  private static final AtomicInteger QTD_ESPERANDO = new AtomicInteger(0);
  
  public static void main(String[] args) {
    ScheduledExecutorService executor = Executors.newScheduledThreadPool(501);
    Runnable r1 = () -> {
      String name = Thread.currentThread().getName();
      int usuario = new Random().nextInt(10000);
      
      boolean conseguiu = false;
      QTD_ESPERANDO.incrementAndGet(); // Incrementa contador de espera
      while (!conseguiu) {
        conseguiu = tryAcquire(); // Tenta obter permissão com timeout
      }
      QTD_ESPERANDO.decrementAndGet(); // Saiu da espera, decrementa
      
      try {
        System.out.println("Usuário " + usuario
            + " se inscreveu no canal usando a thread " + name + "\n");
        sleep();
      } finally {
        SEMAFORO.release();
      }
    };
        
    for (int i = 0; i < 500; i++) {
      executor.execute(r1);
    }
    //...
  }
  // Tenta adquirir por 1 segundo
  private static boolean tryAcquire() {
    try {
      return SEMAFORO.tryAcquire(1, TimeUnit.SECONDS);
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
      e.printStackTrace();
      return false;
    }
  }
  // ... (método sleep) ...
}
```
**Análise do Código:**
1. `SEMAFORO.tryAcquire(1, TimeUnit.SECONDS)`: A thread tenta obter a permissão. Se não conseguir em 1 segundo, o método retorna `false` e a thread não fica bloqueada.
2. `while (!conseguiu)`: Este laço faz com que a thread continue tentando até conseguir a permissão. Isso é uma forma de "espera ativa" (_busy-waiting_).
3. `QTD_ESPERANDO`: Este contador nos dá uma visão de quantas threads estão presas nesse laço `while`, competindo ativamente por uma permissão.

> A abordagem com tryAcquire em um laço oferece mais flexibilidade (a thread poderia, por exemplo, registrar um log ou desistir após X tentativas), mas pode consumir mais CPU do que o acquire() simples, já que a thread está em execução no laço em vez de estar suspensa pelo sistema.