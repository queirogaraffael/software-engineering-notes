### **Tópico 1: Fundamentos de** `**Thread**` **e** `**Runnable**`
O objetivo aqui é solidificar a criação e o gerenciamento básico de threads. Baseado nos arquivos `Threads_1.java` e `MeuRunnable.java`.
- **Exercício 1.1:** Crie uma classe que implementa `Runnable` e que, ao ser executada, imprime os números de 1 a 10, fazendo uma pausa de 100 milissegundos entre cada número.
- **Exercício 1.2:** Em seu método `main`, crie e inicie 5 threads usando a classe do exercício anterior. Observe como a saída dos números se mistura.
- **Exercício 1.3:** Modifique o `main` para que, após iniciar as 5 threads, ele espere que todas terminem sua execução antes de imprimir a mensagem "Fim do programa". (Dica: use o método `join()`).
- **Exercício 1.4:** Refaça o Exercício 1.1 usando uma expressão lambda em vez de criar uma classe separada para o `Runnable`.
---
### **Tópico 2: Sincronização e Locks**
O foco é evitar condições de corrida e garantir a integridade de dados compartilhados. Baseado em `Synchronized_1.java`, `Synchronized_2.java`, `ReentrantLock_1.java` e `SincronizarColecoes.java`.
- **Exercício 2.1 (Condição de Corrida):** Crie uma classe `Contador` com um método `incrementar()` que aumenta em 1 uma variável de instância (ex: `int contador`). Crie 10 threads que chamam o método `incrementar()` 1.000 vezes cada uma. Ao final, imprima o valor final do contador. O resultado será 10.000?
- **Exercício 2.2 (Synchronized):** Modifique a classe `Contador` do exercício anterior usando um bloco `synchronized` para garantir que o resultado final seja sempre 10.000.
- **Exercício 2.3 (ReentrantLock):** Resolva o mesmo problema do Exercício 2.1, mas desta vez utilizando `ReentrantLock` em vez de `synchronized`. Garanta que o `unlock()` seja sempre chamado, mesmo que ocorra uma exceção (use um bloco `try-finally`).
- **Exercício 2.4 (Deadlock):** Crie um cenário clássico de deadlock com duas threads e dois recursos (locks). A Thread A tenta obter o `lock1` e depois o `lock2`, enquanto a Thread B tenta obter o `lock2` e depois o `lock1`. Observe o programa "travar".
---
### **Tópico 3:** `**Executor Framework**` **e** `**Future**`
Vamos abstrair o gerenciamento manual de threads e trabalhar com tarefas que retornam valores. Baseado em `Executors_SingleThread_Callable.java`, `Executors_MultiThread.java` e `Executors_Scheduled.java`.
- **Exercício 3.1 (Callable e Future):** Crie uma tarefa (`Callable<Integer>`) que calcula o fatorial de um número aleatório (entre 5 e 15). Submeta essa tarefa a um `ExecutorService` de thread única e imprima o resultado obtido do objeto `Future`.
- **Exercício 3.2 (InvokeAll):** Crie uma lista com 10 tarefas `Callable` (pode ser a mesma do exercício anterior). Use o método `invokeAll` de um `ExecutorService` com um pool de 4 threads. Itere sobre a lista de `Future`s retornada e some todos os resultados.
- **Exercício 3.3 (Agendamento):** Use um `ScheduledExecutorService` para criar uma tarefa que imprime a hora atual a cada 5 segundos, mas com um atraso inicial de 2 segundos.
- **Exercício 3.4 (ScheduleWithFixedDelay vs AtFixedRate):** Crie uma tarefa que leva 3 segundos para executar. Agende-a usando `scheduleAtFixedRate` com um período de 2 segundos. Depois, troque para `scheduleWithFixedDelay` com o mesmo período. Observe e explique a diferença no comportamento da execução.
---
### **Tópico 4: Sincronizadores (**`**Semaphore**`**,** `**CountDownLatch**`**,** `**CyclicBarrier**`**)**
O objetivo é coordenar a execução entre múltiplas threads. Baseado em `Semaphore_1.java`, `CountDownLatch_1.java` e `CyclicBarrier_1.java`.
- **Exercício 4.1 (Semaphore):** Simule um estacionamento com apenas 3 vagas. Crie um `Semaphore` inicializado com 3 permissões. Crie 10 threads (carros) que tentam "estacionar" (adquirir um `permit`). Ao conseguir, a thread deve simular um tempo estacionada (usando `Thread.sleep()`) e depois "sair" (liberando o `permit`).
- **Exercício 4.2 (CountDownLatch):** Simule o início de uma corrida. A thread `main` deve ser a "largada". Crie 5 threads (corredores) que, ao serem iniciadas, devem esperar por um sinal para começar a correr. A thread `main`, após iniciar todas as 5 threads, deve fazer uma contagem regressiva de 3 segundos e então liberar todos os corredores de uma vez. Use um `CountDownLatch` inicializado em 1.
- **Exercício 4.3 (CyclicBarrier):** Simule uma equipe de 4 desenvolvedores que precisam sincronizar em um ponto antes de começar a próxima fase de um projeto (ex: "Fase de Codificação", "Fase de Testes"). Cada desenvolvedor é uma thread. Use um `CyclicBarrier` para que todas as 4 threads esperem umas pelas outras. Quando a barreira for quebrada, uma ação (passada no construtor da barreira) deve imprimir "Todos prontos, iniciando a próxima fase!".
---
### **Tópico 5: Produtor-Consumidor e Coleções Concorrentes**
Vamos implementar um dos padrões mais clássicos de concorrência. Baseado em `ProdutorConsumidor_3.java`, `SynchronousQueue_1.java` e `ColecoesParaConcorrencia.java`.
- **Exercício 5.1 (BlockingQueue):** Implemente o padrão Produtor-Consumidor usando uma `LinkedBlockingQueue` com capacidade para 5 itens.
	- Crie uma thread **Produtor** que adiciona um número inteiro aleatório na fila a cada 1 segundo.
	- Crie uma thread **Consumidor** que remove um item da fila a cada 2 segundos e o imprime.
	- Observe o comportamento quando a fila enche e quando ela esvazia.
- **Exercício 5.2 (SynchronousQueue):** Modifique o exercício anterior para usar uma `SynchronousQueue`. O que acontece agora? Explique o comportamento observado, destacando que o produtor só consegue inserir um item se o consumidor estiver pronto para retirá-lo.
---
### **Tópico 6: Programação Assíncrona com** `**CompletableFuture**`
Aqui, a ideia é compor operações assíncronas de forma fluida e não-bloqueante. Baseado em `CompletableFuture_1.java`.
- **Exercício 6.1 (Cadeia de Operações):** Crie um `CompletableFuture` que:
	1. `supplyAsync`: Simula a busca de um "ID de usuário" (retorna um `int` após 1 segundo).
	2. `thenApply`: Recebe o ID e simula a busca do "nome do usuário" (retorna uma `String` após 1 segundo).
	3. `thenApply`: Recebe o nome e o transforma em maiúsculas.
	4. thenAccept: Recebe o nome em maiúsculas e o imprime no console.
        
		A thread main não deve esperar ativamente (sem Thread.sleep() no main se possível, use join() no final).
        
- **Exercício 6.2 (Combinando Futures):** Crie dois `CompletableFuture`s que rodam em paralelo: um busca a "cotação do Dólar" e o outro a "cotação do Euro" (ambos simulam uma chamada de API de 2 segundos). Use `thenCombine` para, quando ambos terminarem, calcular e imprimir a diferença entre os valores.
---
### **Tópico 7: Paralelismo com Fork/Join e Streams Paralelos**
O foco é em otimizar tarefas computacionalmente intensivas dividindo-as em subtarefas. Baseado em `ForkJoin_2.java` e `StreamParalelo_1.java`.
- **Exercício 7.1 (Fork/Join):** Crie uma `RecursiveTask<Long>` que calcula a soma de todos os números em um array/lista grande (ex: 10 milhões de inteiros). Se o array for menor que um limite (ex: 1.000), a soma é feita diretamente. Caso contrário, o array é dividido em dois, duas novas subtarefas são criadas (`fork`), e os resultados são combinados (`join`).
- **Exercício 7.2 (Streams Paralelos):** Resolva o mesmo problema do exercício anterior, mas desta vez utilizando `parallelStream().sum()`. Compare a simplicidade do código.
- **Exercício 7.3 (Análise de Performance):** Crie uma lista com 20 milhões de números. Faça uma operação complexa em cada um (ex: `Math.log(Math.sqrt(numero))`). Meça o tempo de execução usando um stream sequencial e depois com um `parallelStream`. Compare os resultados.