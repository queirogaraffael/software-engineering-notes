O pacote `java.util.concurrent.locks` fornece um framework de `Locks` que são mecanismos mais avançados e flexíveis para controle de concorrência do que a abordagem tradicional com a palavra-chave `synchronized`.
## Pra que serve
Um `Lock` funciona como uma trava ou um cadeado para proteger uma seção do código (chamada de seção crítica). O objetivo é garantir **exclusão mútua**, ou seja, garantir que apenas uma thread possa executar aquela seção de código por vez.
Isso é fundamental para evitar **condições de corrida** (_race conditions_), que ocorrem quando múltiplas threads manipulam um recurso compartilhado (como uma variável) ao mesmo tempo, gerando resultados inconsistentes.
O padrão de uso é sempre:
1. Adquirir a trava com `lock.lock()`.
2. Executar o código da seção crítica dentro de um bloco `try`.
3. **Sempre** liberar a trava com `lock.unlock()` dentro de um bloco `finally`.

> ⚠️ O bloco finally é crucial! Se você não liberar o lock (por exemplo, se uma exceção ocorrer antes do unlock()), a trava ficará presa para sempre e nenhuma outra thread conseguirá adquiri-la, causando um deadlock.
---
## ReentrantLock
O `ReentrantLock` é a implementação mais comum da interface `Lock`. Ele funciona de forma muito parecida com um bloco `synchronized`, mas com mais funcionalidades.
O termo **Reentrante** significa que uma thread que já possui o `lock` pode adquiri-lo novamente sem ficar bloqueada. O `lock` mantém um contador interno; ele só será liberado de fato quando `unlock()` for chamado o mesmo número de vezes que `lock()` foi chamado pela mesma thread.
### Exemplo 1: Incremento seguro
No código abaixo, várias threads tentam incrementar a mesma variável `i`. O `ReentrantLock` garante que a operação `i++` seja atômica, prevenindo que uma thread leia um valor de `i` enquanto outra o está alterando.
```sql
public class ReentrantLock_1 {
  private static int i = -1;
  
  private static Lock lock = new ReentrantLock();
  
  public static void main(String[] args) {
    ExecutorService executor = Executors.newCachedThreadPool();
    
    Runnable r1 = () -> {
      lock.lock(); // Adquire a trava, bloqueia se estiver em uso
      try {
        String name = Thread.currentThread().getName();
        i++;
        System.out.println(name + ": " + i);
      } finally {
        lock.unlock(); // Libera a trava no final
      }
    };
    
    for (int j = 0; j < 6; j++) {
      executor.execute(r1);
    }
    
    executor.shutdown();
  }
}
```
**Análise do Código:**
1. `new ReentrantLock()`: Instancia o lock.
2. `lock.lock()`: A primeira thread a chegar aqui pega o lock e entra na seção crítica. As outras que chegarem depois ficarão bloqueadas, esperando.
3. `i++`: Esta operação agora é segura. O resultado no console será uma sequência limpa de `0` a `5`, sem números repetidos ou pulados.
4. `lock.unlock()`: A thread libera o lock, permitindo que a próxima thread na fila possa adquiri-lo e executar a seção crítica.
---
## Diferença para Synchronized
Apesar de servirem a um propósito similar, `Lock` e `synchronized` possuem diferenças importantes.
|   |   |   |
|---|---|---|
|Característica|`Lock` (ex: ReentrantLock)|`synchronized`|
|**Implementação**|É uma classe/interface do pacote `j.u.c.locks`.|É uma palavra-chave da linguagem Java.|
|**Controle**|**Manual**. Você deve chamar `lock()` e `unlock()`.|**Automático**. O lock é adquirido ao entrar no bloco e liberado ao sair (normalmente ou por exceção).|
|**Flexibilidade**|**Alta**. Oferece métodos como `tryLock()`, `lockInterruptibly()` e fairness.|**Baixa**. Funcionalidade básica de bloqueio.|
|**Tentativa de Lock**|Possui `tryLock()`, que tenta obter o lock e retorna `true`/`false` sem bloquear.|Não possui. A thread sempre bloqueia até conseguir o lock.|
|**Interruptibilidade**|Uma thread esperando por um lock pode ser interrompida (`lockInterruptibly()`).|Uma thread esperando por um `synchronized` não pode ser interrompida.|
|**Justiça (Fairness)**|Pode ser configurado como "justo", para que a thread que espera há mais tempo tenha prioridade.|Não oferece garantia de justiça (pode ser "injusto" por padrão).|
|**Locks de Leitura/Escrita**|Permite implementações avançadas como `ReentrantReadWriteLock`.|Não possui um mecanismo equivalente.|
**Quando usar qual?**
- Use `synchronized` quando a lógica de sincronização for simples e você quiser um código mais limpo e com menos risco de erro (já que o `unlock` é implícito).
- Use `Lock` quando precisar das funcionalidades avançadas: `tryLock`, locks que podem ser interrompidos, política de justiça ou locks de leitura/escrita.
---
## ReentrantReadWriteLock
Esta é uma implementação de lock otimizada para cenários onde um recurso é **lido muito mais vezes do que é modificado/escrito**.
Ele mantém um par de locks:
1. **Read Lock (Trava de Leitura)**: Permite que **múltiplas threads** leiam o recurso ao mesmo tempo. É um lock compartilhado.
2. **Write Lock (Trava de Escrita)**: Permite que **apenas uma thread** modifique o recurso. É um lock exclusivo.
**Regras:**
- Enquanto uma thread tiver o `writeLock`, nenhuma outra thread (nem de leitura, nem de escrita) pode obter qualquer lock.
- Enquanto pelo menos uma thread tiver o `readLock`, uma thread que queira o `writeLock` terá que esperar.
Isso aumenta muito a performance em sistemas com alta demanda de leitura, pois os leitores não bloqueiam uns aos outros.
### Exemplo 2: Leitores e Escritores
```sql
public class ReentrantReadWriteLock_1 {
  private static int i = -1;
  private static ReadWriteLock lock = new ReentrantReadWriteLock();
  
  public static void main(String[] args) {
    ExecutorService executor = Executors.newCachedThreadPool();
    
    // TAREFA DE ESCRITA (exclusiva)
    Runnable writer = () -> {
      Lock writeLock = lock.writeLock();
      writeLock.lock();
      try {
        String name = Thread.currentThread().getName();
        System.out.println(name + " - Escrevendo: " + i);
        i++;
        System.out.println(name + " - Escrito: " + i);
      } finally {
        writeLock.unlock();
      }
    };
    
    // TAREFA DE LEITURA (compartilhada)
    Runnable reader = () -> {
      Lock readLock = lock.readLock();
      readLock.lock();
      try {
        System.out.println("Lendo: " + i);
        // sleep(1000); // Adicionar um sleep aqui evidenciaria que várias leituras ocorrem em paralelo
        System.out.println("Lido: " + i);
      } finally {
        readLock.unlock();
      }
    };
    
    for (int j = 0; j < 6; j++) {
      executor.execute(writer);
      executor.execute(reader);
    }
    
    executor.shutdown();
  }
}
```
**Análise do Código:**
1. A tarefa `writer` obtém o `lock.writeLock()`. Enquanto uma thread estiver executando este bloco, nenhuma outra thread (nem `writer`, nem `reader`) pode entrar em sua seção crítica.
2. A tarefa `reader` obtém o `lock.readLock()`. Várias threads podem obter este lock e executar a leitura simultaneamente, desde que nenhuma thread esteja com o `writeLock`.