Este documento apresenta conceitos e exemplos básicos sobre threads em Java, abordando desde a obtenção da thread atual até a criação e gerenciamento de múltiplas threads. O conteúdo está organizado conforme a seguinte ementa:
- **Thread atual**
- **Nova Thread Start/Run**
- **Runnable como Lambda**
- **Start múltiplas vezes**
- **Várias threads**
---
## 1. Thread Atual
Em Java, cada aplicação possui uma thread principal (a _thread atual_) que é iniciada pelo método `main()`. É possível obter informações sobre essa thread utilizando o método `Thread.currentThread()`.
### Exemplo
```java
public class Threads_1 {
  public static void main(String[] args) {
    // Obtém a thread atual
    Thread t = Thread.currentThread();
    System.out.println("Thread atual: " + t.getName());
  }
}
```
_Explicação:_
Neste exemplo, o método `Thread.currentThread()` retorna a thread que está executando o código (geralmente a thread principal). Em seguida, é exibido o nome dessa thread.
---
## 2. Nova Thread: Diferença entre Start() e Run()
Para executar uma tarefa em paralelo, podemos criar uma nova thread. Note que:
- O método `run()` contém o código que será executado pela thread, mas se chamado diretamente, ele roda na mesma thread atual.
- O método `start()` inicia uma nova thread que, ao ser criada, executará o método `run()`.
### Exemplo
```java
public class MeuRunnable implements Runnable {
  @Override
  public void run() {
    String nome = Thread.currentThread().getName();
    System.out.println("Executando na thread: " + nome);
  }
}
```
```java
public class Threads_1 {
  public static void main(String[] args) {
    // Criando o objeto Runnable
    MeuRunnable meuRunnable = new MeuRunnable();
    // Criando uma nova thread que executará o run() de MeuRunnable
    Thread t1 = new Thread(meuRunnable);
    // Chamando o método start() para iniciar a thread t1
    t1.start();
    // Se t1.run() for chamado aqui, o método será executado na thread atual (não gerando uma nova thread)
    // t1.run();
  }
}
```
_Explicação:_
Utilizando `t1.start()`, o método `run()` é executado em uma nova thread. Caso você utilize `t1.run()`, o método será executado na thread que chamou `run()`, sem criar uma nova thread.
---
## 3. Runnable como Lambda
A partir do Java 8, é possível utilizar expressões lambda para simplificar a criação de objetos que implementem interfaces funcionais, como a interface `Runnable`.
### Exemplo
```java
public class Threads_1 {
  public static void main(String[] args) {
    // Criando uma nova thread utilizando lambda para definir o comportamento do run()
    Thread t2 = new Thread(() -> System.out.println("Executando na thread: " + Thread.currentThread().getName()));
    // Inicia a thread t2
    t2.start();
  }
}
```
_Explicação:_
O código utiliza uma expressão lambda para fornecer a implementação do método `run()`. Essa abordagem reduz a necessidade de criar uma classe à parte para implementar `Runnable`.
---
## 4. Start Múltiplas Vezes
Uma regra importante em Java é que uma _mesma instância_ de `Thread` não pode ter seu método `start()` invocado mais de uma vez. Tentativas de iniciar uma thread que já foi iniciada gerarão uma exceção `IllegalThreadStateException`.
### Observação
```java
Thread t = new Thread(meuRunnable);
t.start();
// t.start(); // Não faça: isto resultará em uma exceção!
```
_Explicação:_
Cada instância de `Thread` pode ser iniciada apenas uma vez. Se for necessário executar a mesma tarefa várias vezes, crie novas instâncias de `Thread` (pode-se reutilizar o mesmo objeto `Runnable`, se desejar).
---
## 5. Várias Threads
Você pode criar e iniciar múltiplas threads para executar tarefas em paralelo. É possível utilizar o mesmo objeto `Runnable` em threads diferentes ou criar objetos `Runnable` distintos.
### Exemplo Completo
```java
public class MeuRunnable implements Runnable {
    @Override
    public void run() {
        String nome = Thread.currentThread().getName();
        System.out.println("Executando na thread: " + nome);
    }
}
public class Threads_1 {
  public static void main(String[] args) {
    // Exibe a thread atual (geralmente "main")
    Thread t = Thread.currentThread();
    System.out.println("Thread atual: " + t.getName());
    // Criação de objeto Runnable
    MeuRunnable meuRunnable = new MeuRunnable();
    // Criação de diferentes threads utilizando o mesmo objeto Runnable e uma lambda
    Thread t1 = new Thread(meuRunnable); // Nova thread que executará o run() de MeuRunnable
    Thread t2 = new Thread(() -> System.out.println("Executando na thread: " + Thread.currentThread().getName())); // Runnable utilizando lambda
    Thread t3 = new Thread(meuRunnable); // Outra thread utilizando o mesmo Runnable
    // Inicia as threads
    t1.start();
    t2.start();
    t3.start();
  }
}
```
_Explicação:_
Neste exemplo, a thread principal é exibida e, em seguida, três threads são iniciadas:
- `t1` e `t3` utilizam a implementação definida em `MeuRunnable`;
- `t2` utiliza uma expressão lambda para executar a mesma tarefa, ou seja, imprimir o nome da thread que está executando.
Lembre-se: **não tente iniciar a mesma instância de** `**Thread**` **mais de uma vez.**
---
## Conclusão
Este documento cobriu os principais aspectos do paralelismo e concorrência em Java, conforme indicado na ementa:
- **Thread atual:** Como identificar e trabalhar com a thread que está executando o código.
- **Nova Thread Start/Run:** Diferenças entre `start()` e `run()`, e a importância de iniciar uma nova thread.
- **Runnable como Lambda:** Utilização de expressões lambda para simplificar a criação de tarefas assíncronas.
- **Start múltiplas vezes:** A restrição de que uma mesma instância de `Thread` não pode ser iniciada mais de uma vez.
- **Várias threads:** Criação e execução de múltiplas threads para paralelizar tarefas.