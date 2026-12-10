O framework Fork/Join, introduzido no Java 7, é uma implementação do `ExecutorService` projetada para otimizar a execução de tarefas que podem ser quebradas recursivamente em pedaços menores. Ele é a base do paralelismo em muitas APIs modernas do Java, como os Streams Paralelos.
**O que é?**
Ele é projetado para o padrão de algoritmo **Dividir para Conquistar**. A ideia é simples:
1. **Fork (Dividir):** Se uma tarefa é grande demais, ela é dividida em sub-tarefas menores e independentes. Esse processo continua recursivamente até que as sub-tarefas sejam pequenas o suficiente para serem executadas diretamente.
2. **Join (Conquistar/Juntar):** O resultado de cada sub-tarefa é combinado com os outros até que o resultado final da tarefa original seja obtido.
O `ForkJoinPool` é o executor que gerencia as threads de trabalho. Ele usa um algoritmo inteligente chamado **"work-stealing"** (roubo de trabalho), onde threads ociosas podem "roubar" tarefas da fila de outras threads ocupadas, maximizando o uso da CPU.
Existem duas classes principais para definir suas tarefas: `RecursiveAction` e `RecursiveTask`.
---
## RecursiveAction (Tarefas que não retornam valor)
Você usa `RecursiveAction` quando sua tarefa precisa executar uma ação, mas não precisa computar e retornar um valor. O objetivo é apenas processar os dados.
### Exemplo 1: Imprimindo partes de uma String
Neste exemplo, a tarefa é simplesmente imprimir uma string. Se a string for muito grande, a tarefa a divide em duas e cria duas novas "sub-tarefas" para imprimir cada metade. O processo se repete até que os pedaços da string sejam pequenos o suficiente para serem impressos diretamente.
```sql
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.ForkJoinTask;
import java.util.concurrent.RecursiveAction;
public class ForkJoin_1 {
  public static void main(String[] args) {
    final String msg = "Inscreva-se no canal RinaldoDev!";
    ForkJoinPool forkJoinPool = new ForkJoinPool();
    
    ImpressaoDeStrings task = new ImpressaoDeStrings(msg);
    forkJoinPool.invoke(task); // Inicia a execução da tarefa principal
  }
  
  public static class ImpressaoDeStrings extends RecursiveAction {
    private static final int LIMITE = 5; // Limite para executar a ação diretamente
    private String stringParaImprimir;
    
    public ImpressaoDeStrings(String msg) {
      this.stringParaImprimir = msg;
    }
    @Override
    protected void compute() {
      // Caso base: a tarefa é pequena o suficiente
      if (stringParaImprimir.length() < LIMITE) {
        System.out.println(stringParaImprimir);
      } else {
        // Caso recursivo: a tarefa é grande, vamos dividir (fork)
        int meioDaString = stringParaImprimir.length() / 2;
        String parte1 = stringParaImprimir.substring(0, meioDaString);
        String parte2 = stringParaImprimir.substring(meioDaString);
        
        // Cria duas sub-tarefas
        ImpressaoDeStrings task1 = new ImpressaoDeStrings(parte1);
        ImpressaoDeStrings task2 = new ImpressaoDeStrings(parte2);
        
        // Invoca as duas tarefas e espera que elas terminem
        ForkJoinTask.invokeAll(task1, task2);
      }
    }
  }
}
```
**Análise do Código:**
- `extends RecursiveAction`: Indica que esta tarefa não retorna um resultado.
- **Caso Base:** `if (stringParaImprimir.length() < LIMITE)` é a condição de parada. Aqui o trabalho real (imprimir a string) é feito.
- **Caso Recursivo:** Se a string é grande, ela é dividida e duas novas `ImpressaoDeStrings` são criadas.
- `ForkJoinTask.invokeAll(task1, task2)`: Este é um método de conveniência que faz o "fork" (envia as tarefas para execução) e o "join" (espera pela conclusão) das sub-tarefas de uma só vez.
---
## RecursiveTask (Tarefas que retornam um valor)
Você usa `RecursiveTask<V>` quando sua tarefa precisa computar e retornar um valor de tipo `V`. Cada sub-tarefa também retornará um valor, e esses valores serão combinados no passo "Join".
### Exemplo 2: Calculando o tamanho de uma String
Aqui, o objetivo é calcular o tamanho total da string. Cada sub-tarefa calculará o tamanho de sua parte da string. No final, os resultados serão somados.
```sql
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.ForkJoinTask;
import java.util.concurrent.RecursiveTask;
public class ForkJoin_2 {
  public static void main(String[] args) {
    final String msg = "Inscreva-se no canal RinaldoDev!";
    ForkJoinPool forkJoinPool = new ForkJoinPool();
    
    ImpressaoDeStrings task = new ImpressaoDeStrings(msg);
    // invoke() agora retorna o resultado da tarefa
    Integer tamanhoDaString = forkJoinPool.invoke(task);
    System.out.println("Tamanho total: " + tamanhoDaString);
  }
  
  public static class ImpressaoDeStrings extends RecursiveTask<Integer> {
    private static final int LIMITE = 10;
    private String stringParaImprimir;
    
    public ImpressaoDeStrings(String msg) {
      this.stringParaImprimir = msg;
    }
    @Override
    protected Integer compute() {
      // Caso base: retorna o resultado diretamente
      if (stringParaImprimir.length() < LIMITE) {
        return stringParaImprimir.length();
      } else {
        // Caso recursivo: divide a tarefa
        int meioDaString = stringParaImprimir.length() / 2;
        String parte1 = stringParaImprimir.substring(0, meioDaString);
        String parte2 = stringParaImprimir.substring(meioDaString);
        
        ImpressaoDeStrings task1 = new ImpressaoDeStrings(parte1);
        ImpressaoDeStrings task2 = new ImpressaoDeStrings(parte2);
        // Submete as tarefas para execução assíncrona (fork)
        ForkJoinTask<Integer> retornoTask1 = task1.fork();
        ForkJoinTask<Integer> retornoTask2 = task2.fork();
        
        // Espera e pega o resultado das sub-tarefas (join)
        Integer resultado1 = retornoTask1.join();
        Integer resultado2 = retornoTask2.join();
        
        // Combina os resultados
        return resultado1 + resultado2;
      }
    }
  }
}
```
**Análise do Código:**
- `extends RecursiveTask<Integer>`: Indica que a tarefa retorna um `Integer`.
- **Caso Base:** Agora, em vez de uma ação, ele retorna um valor (`return stringParaImprimir.length();`).
- **Caso Recursivo:**
	- `task1.fork()`: Agenda a tarefa para ser executada assincronamente. O código não para aqui, ele continua.
	- `retornoTask1.join()`: **Bloqueia a thread atual** e espera até que a `task1` termine e seu resultado esteja disponível.
	- `return resultado1 + resultado2;`: O passo "Join" onde os resultados das sub-tarefas são combinados.