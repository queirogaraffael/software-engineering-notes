`SynchronousQueue` e `Exchanger` são duas ferramentas de sincronização especializadas do pacote `java.util.concurrent`. Ambas são projetadas para facilitar a transferência de dados entre threads de uma forma segura e bloqueante.
## Pra que serve
Ambos servem para criar um **ponto de encontro** (um "rendezvous") entre threads para que elas possam passar informações uma para a outra.
- `**SynchronousQueue**`: Funciona como uma **entrega de mão em mão (one-way)**. Uma thread "produtora" quer entregar um objeto para uma thread "consumidora". A produtora fica bloqueada até que a consumidora chegue para receber o item. É uma fila com capacidade zero.
	- _Analogia_: Uma passagem de bastão em uma corrida de revezamento. O corredor que entrega o bastão deve esperar até que o próximo corredor esteja pronto para pegá-lo.
- `**Exchanger**`: Funciona como uma **troca de objetos (two-way)**. Duas threads se encontram em um ponto e trocam informações. Ambas as threads chegam com um objeto e saem com o objeto que a outra trouxe.
	- _Analogia_: Dois espiões se encontrando em uma ponte para trocar maletas. Ambos precisam chegar ao ponto de encontro para que a troca aconteça, e cada um sai com a maleta do outro.
---
## SynchronousQueue
Uma `SynchronousQueue` é uma implementação de `BlockingQueue` com uma característica fundamental: **sua capacidade é zero**.
Isso significa que ela não armazena elementos. Uma operação `put()` (inserir) só será concluída quando outra thread estiver pronta para fazer uma operação `take()` (remover), e vice-versa. A transferência do item é feita diretamente da thread produtora para a consumidora, sem que o item seja armazenado na fila.
### Exemplo 1: Produtor e Consumidor
No código abaixo, a `thread r1` (produtora) não consegue simplesmente "colocar" a string na fila e seguir em frente. Ela ficará bloqueada no `put()` até que a `thread r2` (consumidora) chame o `take()`. Nesse momento, a entrega acontece e ambas as threads são liberadas.
```sql
public class SynchronousQueue_1 {
  private static final SynchronousQueue<String> FILA = 
      new SynchronousQueue<>();
  public static void main(String[] args) {
    ExecutorService executor = Executors.newCachedThreadPool();
    // Produtor
    Runnable r1 = () -> {
      put();
      System.out.println("Escreveu na fila!");
    };
    // Consumidor
    Runnable r2 = () -> {
      String msg = take();
      System.out.println("Pegou da fila! " + msg);
    };
    executor.execute(r1);
    executor.execute(r2);
    executor.shutdown();
  }
  private static String take() {
    try {
      // Bloqueia até que um put() seja chamado por outra thread
      return FILA.take();
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
      e.printStackTrace();
      return "Exceção!";
    }
  }
  private static void put() {
    try {
      // Bloqueia até que um take() seja chamado por outra thread
      FILA.put("Inscreva-se");
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
      e.printStackTrace();
    }
  }
}
```
**Análise do Código:**
1. A ordem de execução não importa. Se `r1` executar primeiro, ela chamará `put()` e ficará bloqueada. Se `r2` executar primeiro, ela chamará `take()` e ficará bloqueada.
2. Quando a segunda thread chegar ao seu respectivo método (`put` ou `take`), o "encontro" acontece.
3. O objeto `"Inscreva-se"` é passado de `r1` para `r2`.
4. Imediatamente após a transferência, ambas as threads são desbloqueadas e imprimem suas mensagens no console.

> SynchronousQueue também oferece os métodos offer() e poll() com timeout, que permitem tentar a operação por um tempo determinado em vez de bloquear indefinidamente.
---
## Exchanger
O `Exchanger` é uma ferramenta de sincronização que permite que duas threads troquem objetos em um ponto de encontro. É uma das formas mais simples de implementar uma comunicação de via dupla entre duas threads.
O método principal é o `exchange(V x)`, onde `V` é o tipo do objeto. Quando uma thread chama `exchange()`, ela passa seu objeto e fica bloqueada, esperando a outra thread. Quando a segunda thread também chama `exchange()`, a troca é efetuada e o método retorna o objeto que a _outra_ thread passou.
### Exemplo 2: Trocando mensagens
No exemplo, a `thread r1` quer entregar a mensagem `"Toma isso!"` e a `thread r2` quer entregar `"Obrigado!"`. Elas se encontrarão no `exchange()` para fazer a troca.
```sql
public class Exchanger_1 {
  private static final Exchanger<String> EXCHANGER = new Exchanger<>();
  public static void main(String[] args) {
    ExecutorService executor = Executors.newCachedThreadPool();
    Runnable r1 = () -> {
      String name = Thread.currentThread().getName();
      String msg = "Toma isso!";
      System.out.println(name + " diz: " + msg);
      
      // Entrega 'msg' e espera para receber a da outra thread
      String retorno = exchange(msg); 
      
      System.out.println(name + " recebeu: " + retorno);
    };
    Runnable r2 = () -> {
      String name = Thread.currentThread().getName();
      String msg = "Obrigado!";
      System.out.println(name + " diz: " + msg);
      
      // Entrega 'msg' e espera para receber a da outra thread
      String retorno = exchange(msg);
      System.out.println(name + " recebeu: " + retorno);
    };
    executor.execute(r1);
    executor.execute(r2);
    executor.shutdown();
  }
  private static String exchange(String msg) {
    try {
      // Bloqueia aqui até a outra thread chegar no exchange() dela
      return EXCHANGER.exchange(msg);
    } catch (InterruptedException e) {
      Thread.currentThread().interrupt();
      e.printStackTrace();
      return "Exceção";
    }
  }
}
```
**Análise do Código:**
1. A `thread r1` chama `exchange("Toma isso!")` e para, esperando.
2. A `thread r2` chama `exchange("Obrigado!")`.
3. Neste momento, o `Exchanger` realiza a troca:
	- A chamada de `exchange()` na `thread r1` retorna a string `"Obrigado!"`.
	- A chamada de `exchange()` na `thread r2` retorna a string `"Toma isso!"`.
4. Com a troca concluída, ambas as threads são desbloqueadas e continuam sua execução, imprimindo a mensagem que receberam.