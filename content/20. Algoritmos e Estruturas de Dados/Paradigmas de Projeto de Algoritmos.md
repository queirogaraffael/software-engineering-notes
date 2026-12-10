## **1. Introdução**
Paradigmas de projeto de algoritmos são estratégias utilizadas para resolver problemas computacionais de maneira eficiente e organizada. Cada paradigma apresenta uma abordagem diferente para estruturar a solução de um problema.
A escolha do paradigma depende das características do problema, da complexidade envolvida e dos recursos disponíveis.
## **2. Recursão**
A recursão é uma técnica em que uma função chama a si mesma para resolver um problema menor, até atingir uma condição de parada chamada **caso base**.
**Características:**
- Uma função chama a si mesma.
- O problema é dividido em instâncias menores.
- Precisa de um caso base para evitar chamadas infinitas.
- Utiliza a pilha de chamadas (Call Stack).
**Exemplo:** Cálculo do fatorial de um número.
```
public static int fatorial(int n) {
    if (n <= 1) {
        return 1;
    }
    return n * fatorial(n - 1);
}
```
Exemplo: `5! = 5 × 4 × 3 × 2 × 1 = 120`.
## **3. Dividir para Conquistar (Divide and Conquer)**
Consiste em dividir um problema maior em subproblemas menores, resolver cada um deles e combinar os resultados para obter a solução final.
**Etapas:**
1. Dividir: separar o problema em partes menores.
2. Conquistar: resolver os subproblemas, geralmente de forma recursiva.
3. Combinar: juntar os resultados para construir a solução final.
**Exemplos:**
- Merge Sort.
- Quick Sort.
- Busca Binária.
**Exemplo prático:** Na Busca Binária, o vetor é dividido pela metade a cada iteração, descartando a parte que não pode conter o elemento procurado.
## **4. Algoritmos Gulosos (Greedy)**
São algoritmos que tomam a melhor decisão possível em cada etapa, considerando o benefício imediato, sem necessariamente analisar todas as possibilidades futuras.
A ideia é escolher a melhor opção local esperando alcançar uma solução global ótima.
**Características:**
- Tomam decisões localmente ótimas.
- Não costumam voltar atrás nas decisões.
- Geralmente apresentam boa eficiência.
- Nem sempre garantem a solução ótima.
**Exemplos:**
- Problema da seleção de atividades.
- Algoritmo de Kruskal.
- Algoritmo de Prim.
- Algoritmo de Dijkstra (com pesos não negativos).
**Exemplo prático:** Para selecionar atividades, escolher primeiro aquela que termina mais cedo, permitindo aproveitar o maior número possível de atividades.
## **5. Programação Dinâmica (Dynamic Programming)**
É uma técnica utilizada para resolver problemas que possuem subproblemas sobrepostos, armazenando resultados já calculados para evitar repetir operações.
Em vez de resolver o mesmo subproblema várias vezes, o algoritmo reutiliza os resultados armazenados.
**Características:**
- Evita cálculos repetidos.
- Armazena resultados intermediários.
- Pode utilizar memória adicional.
- É útil quando existem subproblemas sobrepostos e estrutura de subestrutura ótima.
**Duas abordagens principais:**
- **Memoization (Top-Down):** utiliza recursão e armazena os resultados já calculados.
- **Tabulation (Bottom-Up):** resolve os menores subproblemas primeiro, armazenando os resultados em uma tabela.
**Exemplo:** Sequência de Fibonacci.
```
public static int fibonacci(int n) {
    int[] dp = new int[n + 1];
    dp[0] = 0;
    dp[1] = 1;
    for (int i = 2; i <= n; i++) {
        dp[i] = dp[i - 1] + dp[i - 2];
    }
    return dp[n];
}
```
**Aplicações:**
- Problema da mochila (Knapsack).
- Sequência de Fibonacci.
- Maior subsequência comum (LCS).
- Problema de caminhos mínimos em determinados cenários.
## **6. Backtracking (Retrocesso)**
É uma técnica que explora diferentes possibilidades para encontrar uma solução. Quando percebe que determinado caminho não levará a uma solução válida, o algoritmo retorna e tenta outra possibilidade.
Funciona como uma busca por tentativa e erro organizada.
**Características:**
- Explora diferentes combinações.
- Constrói soluções passo a passo.
- Desfaz decisões quando encontra um caminho inválido.
- Pode reduzir o espaço de busca utilizando podas.
**Exemplos:**
- Problema das N-Rainhas.
- Sudoku.
- Labirintos.
- Geração de combinações e permutações.
**Exemplo prático:** Em um Sudoku, o algoritmo tenta colocar um número em uma posição. Se a escolha gerar uma contradição, ele remove o número e tenta outra possibilidade.
## **7. Busca em Grafos: BFS e DFS**
Grafos são estruturas compostas por vértices (nós) e arestas (conexões). São utilizados para representar redes, caminhos, relacionamentos e diversas outras estruturas.
Existem dois algoritmos fundamentais para percorrer grafos:
### **7.1 BFS (Breadth-First Search)**
Também conhecida como busca em largura.
Explora os vértices por níveis, visitando primeiro os vizinhos mais próximos antes de avançar para os níveis seguintes.
**Características:**
- Utiliza uma fila (Queue).
- Explora os nós por distância.
- Encontra o menor caminho em número de arestas em grafos não ponderados.
- Pode ser utilizada para encontrar componentes conexos.
### **7.2 DFS (Depth-First Search)**
Também conhecida como busca em profundidade.
Explora um caminho até onde for possível antes de voltar e explorar outros caminhos.
**Características:**
- Utiliza uma pilha (Stack) ou recursão.
- Explora profundamente cada caminho.
- Pode ser utilizada para detectar ciclos.
- É útil em ordenação topológica e identificação de componentes.
**Comparação:**
|Característica|BFS|DFS|
|---|---|---|
|Estratégia|Por níveis|Por profundidade|
|Estrutura|Fila|Pilha|
|Menor caminho (não ponderado)|Sim|Não garante|
|Recursão|Não é necessária|Comum|
|Complexidade|O(V + E)|O(V + E)|
Onde:
- V = número de vértices.
- E = número de arestas.
## **8. Two Pointers e Sliding Window**
São técnicas utilizadas principalmente para resolver problemas envolvendo arrays e strings, reduzindo a quantidade de operações necessárias.
### **8.1 Two Pointers (Dois Ponteiros)**
Consiste em utilizar dois índices para percorrer uma estrutura de dados, geralmente seguindo direções ou condições diferentes.
**Características:**
- Utiliza dois ponteiros (índices).
- Evita percorrer repetidamente os mesmos elementos.
- Pode reduzir a complexidade de O(n²) para O(n).
- É muito utilizada em vetores ordenados.
**Exemplos:**
- Encontrar dois números cuja soma seja igual a um valor específico.
- Verificar se uma palavra é um palíndromo.
- Remover elementos duplicados de um vetor ordenado.
### **8.2 Sliding Window (Janela Deslizante)**
Consiste em manter uma janela de elementos dentro de uma estrutura, deslocando seus limites conforme necessário.
É especialmente útil para problemas que envolvem sequências contínuas de elementos.
**Características:**
- Mantém uma janela sobre o array ou string.
- Atualiza os elementos da janela sem recalcular tudo.
- Pode utilizar uma janela de tamanho fixo ou variável.
- Frequentemente reduz a complexidade de O(n²) para O(n).
**Exemplos:**
- Encontrar a maior soma de uma sequência de tamanho K.
- Encontrar a menor substring que contém determinados caracteres.
- Identificar a maior sequência sem caracteres repetidos.
## **9. Ramificar e Limitar (Branch and Bound)**
É uma técnica utilizada para resolver problemas de otimização, explorando diferentes possibilidades e eliminando caminhos que não podem produzir uma solução melhor do que a melhor solução encontrada até aquele momento.
Combina duas ideias:
- **Branch (Ramificar):** dividir o problema em diferentes possibilidades ou alternativas.
- **Bound (Limitar):** calcular limites para determinar se vale a pena continuar explorando determinado caminho.
**Características:**
- Explora diferentes soluções possíveis.
- Utiliza limites para eliminar caminhos desnecessários.
- Busca encontrar uma solução ótima.
- Pode reduzir significativamente o espaço de busca, dependendo do problema.
**Exemplos:**
- Problema da mochila (Knapsack).
- Problema do caixeiro-viajante (TSP).
- Problemas de escalonamento e otimização.
**Exemplo prático:** Imagine que um entregador precisa visitar várias cidades percorrendo a menor distância possível. O algoritmo explora diferentes rotas, mas descarta aquelas cujo custo estimado já é maior que o da melhor rota encontrada.
## **10. Quadro comparativo geral**
|Paradigma|Ideia principal|Exemplo|
|---|---|---|
|Recursão|Função chama a si mesma|Fatorial|
|Dividir para Conquistar|Divide, resolve e combina|Merge Sort|
|Guloso|Melhor decisão local|Kruskal|
|Programação Dinâmica|Armazena resultados anteriores|Fibonacci|
|Backtracking|Tenta, verifica e retrocede|Sudoku|
|BFS|Busca por níveis|Menor caminho não ponderado|
|DFS|Busca por profundidade|Detecção de ciclos|
|Two Pointers|Dois índices trabalhando juntos|Soma de dois números|
|Sliding Window|Janela que se desloca|Maior soma de K elementos|
|Branch and Bound|Ramifica e elimina possibilidades|Caixeiro-viajante|
## **11. Pontos importantes para revisão**
- **Recursão:** sempre precisa de um caso base.
- **Dividir para Conquistar:** divide o problema em subproblemas independentes, resolve e combina.
- **Guloso:** escolhe a melhor opção local, mas nem sempre encontra o ótimo global.
- **Programação Dinâmica:** evita cálculos repetidos armazenando resultados.
- **Backtracking:** retorna quando uma escolha não funciona.
- **BFS:** utiliza fila e explora por níveis.
- **DFS:** utiliza pilha ou recursão e explora em profundidade.
- **Two Pointers:** utiliza dois índices para otimizar percursos.
- **Sliding Window:** mantém uma janela de elementos e atualiza seus limites.
- **Branch and Bound:** utiliza limites para descartar possibilidades que não podem melhorar a solução.
**Dica de estudo:** procure identificar qual é a estratégia utilizada em cada problema antes de começar a programar. Entender a lógica do paradigma é mais importante do que memorizar o código de um algoritmo específico.