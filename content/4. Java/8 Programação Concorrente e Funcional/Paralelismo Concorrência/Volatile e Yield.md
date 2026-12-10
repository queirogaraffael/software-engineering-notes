## Exemplo 1
O código a seguir tenta usar uma variável booleana (`preparado`) para sinalizar que uma thread (`t0`) pode prosseguir e imprimir um valor que foi definido pela thread `main`.
```sql
public class Volatile {
  private static int numero = 0;
  private static boolean preparado = false;
  private static class MeuRunnable implements Runnable {
    @Override
    public void run() {
      while (!preparado) { // Fica em um loop ate a condição ser falsa
        // Aqui ele "adormece" a thread atual
        Thread.yield();
      }
      // Ele so chega aqui quando preparado = true
      System.out.println(numero);
    }
  }
  public static void main(String[] args) {
    Thread t0 = new Thread(new MeuRunnable());
    t0.start();
    numero = 42;
    preparado = true;
  }
}
```
Este código pode ou não funcionar como esperado. Existe a chance de a thread `t0` nunca ver a atualização da variável `preparado` e ficar em um loop infinito, ou ver `preparado` como `true` mas ainda ver `numero` como `0`.
---
## yield
O método `**Thread.yield()**` é uma sugestão para o escalonador de threads (scheduler) de que a thread atual está disposta a ceder seu uso do processador para outras threads.
- **O que faz?** Ele pausa a thread atual temporariamente, permitindo que outras threads de prioridade igual ou superior possam ser executadas.
- **Garantias?** Nenhuma. O escalonador pode simplesmente ignorar a sugestão e continuar executando a mesma thread.
- **Uso no Exemplo 1:** Ele é usado dentro do loop `while` para evitar que a thread consuma 100% da CPU enquanto espera ativamente pela mudança da variável `preparado`. Isso dá uma chance para a thread `main` rodar e, eventualmente, alterar a condição.
---
## Exemplo 2
Para expor o problema de forma mais consistente, o exemplo abaixo usa múltiplas threads e uma verificação mais rigorosa. Ele é projetado para falhar caso as threads não vejam os dados corretos no momento certo.
```sql
public class Volatile2 {
  // A solução é usar 'volatile'
  private static volatile int numero = 0;
  private static volatile boolean preparado = false;
  // Sem 'volatile', este código eventualmente lança uma exceção
  // private static int numero = 0;
  // private static boolean preparado = false;
  private static class MeuRunnable implements Runnable {
    @Override
    public void run() {
      while (!preparado) {
        Thread.yield();
      }
      if (numero != 42) {
        throw new IllegalStateException("Inscreva-se no canal!");
      }
    }
  }
  public static void main(String[] args) throws InterruptedException {
    while (true) {
      Thread t0 = new Thread(new MeuRunnable());
      t0.start();
      Thread t1 = new Thread(new MeuRunnable());
      t1.start();
      
      numero = 42;
      preparado = true;
      
      while (t0.getState() != Thread.State.TERMINATED || t1.getState() != Thread.State.TERMINATED) {
        // espera as threads terminarem
      }
      
      // Reseta para a próxima iteração
      numero = 0;
      preparado = false;
    }
  }
}
```
---
## Explicação do Problema
Sem a palavra-chave `volatile`, dois problemas principais podem ocorrer em ambientes com múltiplas threads:
1. Problema de Visibilidade (Cache da CPU) 🧠
    
	Para otimização, cada núcleo de CPU pode manter uma cópia local (cache) das variáveis. A thread main pode atualizar preparado = true em seu próprio cache, mas as outras threads, rodando em outros núcleos, podem nunca ver essa atualização, continuando a ler o valor antigo (false) da memória principal ou de seus próprios caches. O resultado é um loop infinito.
    
2. Reordenação de Instruções 🔄
    
	O compilador Java e a CPU podem reordenar instruções para melhorar o desempenho. No código, as duas linhas numero = 42; e preparado = true; podem ser executadas fora de ordem. O sistema poderia executar preparado = true antes de numero = 42. Uma thread MeuRunnable poderia então ver preparado como true, sair do loop while, mas ler o valor de numero ainda como 0, lançando a IllegalStateException.
    
---
## Solução: `volatile`
A palavra-chave `**volatile**` foi criada para resolver exatamente esses problemas de comunicação entre threads.
Ao declarar uma variável como `volatile`, você estabelece duas garantias fundamentais:
1. **Garantia de Visibilidade:** Todas as leituras e escritas de uma variável `volatile` são feitas diretamente na memória principal, contornando o cache da CPU. Quando uma thread escreve em uma variável `volatile`, a mudança é imediatamente visível para todas as outras threads.
2. **Garantia de Ordenação (**_**Happens-Before**_**)**: `volatile` impede a reordenação de instruções em torno de sua leitura/escrita. Uma escrita em uma variável `volatile` cria uma relação de "acontece-antes" (_happens-before_). Isso garante que todas as operações de escrita que ocorreram _antes_ da escrita na variável `volatile` (como `numero = 42`) serão visíveis para qualquer thread que leia _depois_ essa mesma variável `volatile` (`preparado`).
Ao usar `volatile` em `numero` e `preparado`, garantimos que o `IllegalStateException` nunca será lançado, pois as threads sempre verão os valores corretos e na ordem esperada.