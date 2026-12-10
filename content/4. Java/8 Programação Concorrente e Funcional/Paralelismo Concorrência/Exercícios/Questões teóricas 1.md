Aqui estão 20 questões que abrangem os conceitos apresentados nos documentos sobre paralelismo/concorrência, sincronização, coleções concorrentes e classes atômicas em Java. Utilize-as para revisar e praticar os tópicos estudados:
1. **Thread Atual:**
	- O que faz o método `Thread.currentThread()` e como ele pode ser utilizado no contexto de uma aplicação Java?
2. **start() vs run():**
	- Qual a diferença entre chamar o método `start()` e `run()` de uma thread? Por que chamar `run()` diretamente pode ser problemático para a execução concorrente?
3. **Implementação de Runnable:**
	- Ao implementar a interface `Runnable`, qual é a principal vantagem de utilizar expressões lambda em vez de criar classes anônimas ou classes separadas?
4. **Criação de Múltiplas Threads:**
	- Explique como você pode executar várias threads simultaneamente e quais cuidados devem ser tomados ao reutilizar objetos `Runnable` em múltiplas threads.
5. **Sincronização de Métodos:**
	- Quando você declara um método com a palavra-chave `synchronized`, qual objeto é utilizado como lock? Como isso afeta a execução concorrente do método?
6. **Sincronização de Bloco de Código:**
	- Quais são as vantagens de sincronizar apenas um bloco de código (usando `synchronized (this)` ou outros objetos lock) em vez de sincronizar um método inteiro?
7. **Locks Dedicados:**
	- Explique o conceito de locks dedicados. Como a utilização de objetos lock (por exemplo, `lock1`, `lock2`) pode melhorar a performance do código concorrente?
8. **Métodos Estáticos Sincronizados:**
	- Qual é a diferença entre sincronizar um método estático e um método de instância? Que lock é utilizado em cada caso?
9. **Problemas de Deadlock e Starvation:**
	- Quais são os possíveis riscos associados ao uso excessivo ou ineficiente do `synchronized`? Como deadlocks e starvation podem ocorrer?
10. **Uso de Blocos Sincronizados em Operações Intensivas:**
	- Por que é recomendado sincronizar apenas as operações críticas (como atualizações de variáveis compartilhadas) e realizar cálculos pesados fora do bloco sincronizado?
11. **Sincronizando Coleções Comuns:**
	- Como o método `Collections.synchronizedList()` transforma uma coleção não thread-safe em uma versão sincronizada? Quais cuidados adicionais podem ser necessários durante a iteração sobre essa coleção?
12. **Coleções para Concorrência:**
	- Diferencie o uso de coleções sincronizadas via `Collections.synchronizedXXX` e as coleções concorrentes (como `CopyOnWriteArrayList` ou `ConcurrentHashMap`). Em quais cenários cada uma delas é mais indicada?
13. **CopyOnWriteArrayList:**
	- Qual o principal mecanismo de funcionamento do `CopyOnWriteArrayList` e quando essa implementação pode apresentar desvantagens em termos de performance?
14. **ConcurrentHashMap:**
	- Explique como o `ConcurrentHashMap` gerencia o acesso concorrente sem a necessidade de sincronização global. Quais são as vantagens dessa abordagem?
15. **Bloqueio em Filas Concorrentes:**
	- Qual a diferença entre `LinkedBlockingQueue` e `LinkedBlockingDeque`? Em que situações o uso de uma deque (fila de duas pontas) pode ser vantajoso?
16. **Classes Atômicas – Introdução:**
	- O que são classes atômicas no pacote `java.util.concurrent.atomic` e por que elas são úteis em aplicações multithread?
17. **AtomicInteger:**
	- Como a classe `AtomicInteger` facilita a operação de incrementos concorrentes sem utilizar `synchronized`? Dê um exemplo prático de uso.
18. **AtomicBoolean:**
	- De que forma o método `compareAndExchange` (ou similar) do `AtomicBoolean` pode ser utilizado para atualizar flags de maneira segura entre threads?
19. **AtomicReference:**
	- Explique o funcionamento do método `getAndSet` da classe `AtomicReference`. Por que essa operação é considerada atômica?
20. **Comparando Abordagens de Concurrência:**
	- Compare brevemente as vantagens e limitações do uso de `synchronized` versus classes atômicas e coleções para concorrência em termos de performance e simplicidade na implementação.
Estas questões cobrem desde conceitos básicos de threads até aspectos avançados de sincronização e manipulação de coleções concorrentes, oferecendo uma excelente base para treinar e aprofundar seu entendimento sobre paralelismo e concorrência em Java. Boa prática nos seus estudos!