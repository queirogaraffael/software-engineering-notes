O método **collect** é uma operação terminal das Streams que permite transformar uma sequência de elementos em um objeto mutável (como uma lista, conjunto, mapa etc.) ou em um resultado agregado. Ele é especialmente útil para construir coleções a partir dos elementos de uma Stream e pode ser customizado com um _supplier_, _accumulator_ e _combiner_. Além disso, a API do Java 8 fornece uma série de _Collectors_ prontos, facilitando operações comuns como junção, sumarização, particionamento e agrupamento.
---
## Sumário
- [Conceitos Básicos](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#conceitos-b%C3%A1sicos)
	- [Fornecedor, Acumulador e Combinador](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#fornecedor-acumulador-e-combinador)
- [Coletores Padrão (Collectors)](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#coletores-padr%C3%A3o-collectors)
	- [toList, toSet e toCollection](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#tolist-toset-e-tocollection)
	- [joining](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#joining)
	- [averaging, summing e summarizing](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#averaging-summing-e-summarizing)
	- [counting, max/minBy](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#counting-maxminby)
	- [groupingBy, partitioningBy e toMap](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#groupingby-partitioningby-e-tomap)
- [Exemplos Práticos](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#exemplos-pr%C3%A1ticos)
- [Considerações Finais](https://www.notion.so/raffaelqueiroga/Collect-1ca4a077442a8078bf8ccf03e2ec8bd9#considera%C3%A7%C3%B5es-finais)
---
## Conceitos Básicos
O **collect** transforma uma Stream em um objeto mutável (ou outro resultado agregado) e é definido por três componentes principais:
- **Fornecedor (Supplier):** Cria a estrutura mutável (ex.: `new ArrayList<>()`).
- **Acumulador (Accumulator):** Adiciona um elemento à estrutura.
- **Combinador (Combiner):** Mescla duas estruturas parciais, essencial em streams paralelas.
### Fornecedor, Acumulador e Combinador
Exemplo utilizando _collect_ com os três componentes:
```java
public class Java8_Streams_Collect1 {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);
        // Fornecedor - Acumulação - Combinação
        List<Integer> collect = list.stream()
            .collect(
                () -> new ArrayList<>(),            // Fornecedor
                (l, e) -> l.add(e),                 // Acumulador
                (l1, l2) -> l1.addAll(l2)            // Combiner
            );
        System.out.println("Original: " + list);
        System.out.println("Coletado: " + collect);
    }
}
```
O mesmo conceito pode ser aplicado para criar conjuntos (_Set_):
```java
public class Java8_Streams_Collect1 {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);
        // Utilizando HashSet para evitar duplicatas
        Set<Integer> collect = list.stream()
            .collect(
                () -> new HashSet<>(),
                (l, e) -> l.add(e),
                (l1, l2) -> l1.addAll(l2)
            );
        System.out.println("Original: " + list);
        System.out.println("Coletado (Set): " + collect);
    }
}
```
Também é possível converter os elementos para outro tipo, por exemplo, de `Integer` para `String`:
```java
public class Java8_Streams_Collect1 {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);
        Set<String> collect = list.stream()
            .collect(
                () -> new HashSet<>(),
                (l, e) -> l.add(e.toString()),
                (l1, l2) -> l1.addAll(l2)
            );
        System.out.println("Original: " + list);
        System.out.println("Coletado (Set de String): " + collect);
    }
}
```
---
## Coletores Padrão (Collectors)
A classe `Collectors` do Java 8 oferece uma série de métodos utilitários para operações comuns com _collect_. A seguir, veja os principais:
### toList, toSet e toCollection
- **toList:** Coleta os elementos em uma `List`.
    
	```java
	List<Integer> pares = list.stream()
	    .filter(n -> n % 2 == 0)
	    .collect(Collectors.toList());
	System.out.println("Pares (List): " + pares);
	```
    
- **toCollection:** Permite especificar o tipo da coleção desejada.
    
	```java
	// Exemplo com LinkedList
	List<Integer> paresLinked = list.stream()
	    .filter(n -> n % 2 == 0)
	    .collect(Collectors.toCollection(() -> new LinkedList<>()));
	System.out.println("Pares (LinkedList): " + paresLinked);
	```
    
- **toSet:** Para coletar em um conjunto.
    
	```java
	// Exemplo com TreeSet para ordenar
	Set<Integer> paresTree = list.stream()
	    .filter(n -> n % 2 == 0)
	    .collect(Collectors.toCollection(() -> new TreeSet<>()));
	System.out.println("Pares (TreeSet): " + paresTree);
	```
    
### joining
Concatena os elementos de uma Stream (geralmente de strings) em uma única `String`.
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);
String join = list.stream()
    .map(n -> n.toString())
    .collect(Collectors.joining());
System.out.println("Join: " + join);
```
Você também pode especificar um delimitador, prefixo e sufixo:
```java
String joinCustom = list.stream()
    .map(n -> n.toString())
    .collect(Collectors.joining(", ", "[", "]"));
System.out.println("Join Custom: " + joinCustom);
```
### averaging, summing e summarizing
Estes _Collectors_ permitem realizar operações estatísticas em Streams numéricas:
- **averagingInt:** Calcula a média.
    
	```java
	Double media = list.stream()
	    .collect(Collectors.averagingInt(n -> n.intValue()));
	System.out.println("Média: " + media);
	```
    
- **summingInt:** Soma os valores.
    
	```java
	Integer soma = list.stream()
	    .collect(Collectors.summingInt(n -> n.intValue()));
	System.out.println("Soma: " + soma);
	```
    
- **summarizingInt:** Retorna um objeto `IntSummaryStatistics` com estatísticas como média, soma, máximo, mínimo e contagem.
    
	```java
	IntSummaryStatistics stats = list.stream()
	    .collect(Collectors.summarizingInt(n -> n.intValue()));
	System.out.println("Estatísticas:");
	System.out.println("Média: " + stats.getAverage());
	System.out.println("Contagem: " + stats.getCount());
	System.out.println("Máximo: " + stats.getMax());
	System.out.println("Mínimo: " + stats.getMin());
	System.out.println("Soma: " + stats.getSum());
	```
    
### counting, max/minBy
- **counting:** Conta os elementos da Stream.
    
	```java
	Long count = list.stream()
	    .collect(Collectors.counting());
	System.out.println("Contagem: " + count);
	```
    
- **minBy / maxBy:** Determina o menor ou maior elemento com base em um comparador.
    
	```java
	list.stream()
	    .collect(Collectors.minBy(Comparator.naturalOrder()))
	    .ifPresent(min -> System.out.println("Menor elemento: " + min));
	```
    
### groupingBy, partitioningBy e toMap
Estes coletores permitem agrupar ou particionar os dados da Stream:
- **groupingBy:** Agrupa os elementos com base em uma função classificadora.
    
	```java
	Map<Integer, List<Integer>> grupos = list.stream()
	    .collect(Collectors.groupingBy(n -> n % 3));
	System.out.println("Grupos (mod 3): " + grupos);
	```
    
- **partitioningBy:** Particiona os elementos em dois grupos (true/false) com base em uma condição.
    
	```java
	Map<Boolean, List<Integer>> particionados = list.stream()
	    .collect(Collectors.partitioningBy(n -> n % 2 == 0));
	System.out.println("Partição (pares e ímpares): " + particionados);
	```
    
- **toMap:** Transforma a Stream em um mapa, onde você define as funções para chave e valor.
    
	```java
	Map<Integer, String> mapa = list.stream()
	    .collect(Collectors.toMap(
	        n -> n,              // chave: o próprio número
	        n -> "Valor " + n    // valor: uma string associada
	    ));
	System.out.println("Mapa: " + mapa);
	```
    
---
## Exemplos Práticos
### Exemplo Completo de Uso de Collect com Fornecedor, Acumulador e Combiner
```java
public class Java8_Streams_Collect1 {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);
        // Exemplo com ArrayList
        List<Integer> coletados = list.stream()
            .collect(
                ArrayList::new,
                (l, e) -> l.add(e),
                ArrayList::addAll
            );
        System.out.println("Coletados (ArrayList): " + coletados);
    }
}
```
### Coletando com Coletores Prontos
```java
public class Java8_Streams_Collect2 {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);
        // toList: Filtra os números pares
        List<Integer> pares = list.stream()
            .filter(n -> n % 2 == 0)
            .collect(Collectors.toList());
        System.out.println("Pares (List): " + pares);
        // joining: Concatena os números em uma string
        String join = list.stream()
            .map(n -> n.toString())
            .collect(Collectors.joining(", "));
        System.out.println("Join: " + join);
        // summarizing: Estatísticas dos números
        IntSummaryStatistics stats = list.stream()
            .collect(Collectors.summarizingInt(n -> n));
        System.out.println("Estatísticas: " + stats);
    }
}
```
### Agrupando e Particionando Dados
```java
public class Java8_Streams_Collect3 {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6);
        // groupingBy: Agrupa os números pelo resto da divisão por 3
        Map<Integer, List<Integer>> grupos = list.stream()
            .collect(Collectors.groupingBy(n -> n % 3));
        System.out.println("Grupos (mod 3): " + grupos);
        // partitioningBy: Separa números pares e ímpares
        Map<Boolean, List<Integer>> particionados = list.stream()
            .collect(Collectors.partitioningBy(n -> n % 2 == 0));
        System.out.println("Partição (pares/ímpares): " + particionados);
    }
}
```
---
## Considerações Finais
- **Flexibilidade:** O método `collect` permite criar coleções mutáveis a partir de Streams de maneira muito flexível, seja utilizando os três componentes (supplier, accumulator e combiner) ou os coletores prontos da classe `Collectors`.
- **Escolha do Collector:** Utilize os coletores prontos (_toList, toSet, joining, averaging, etc._) para operações comuns, pois eles simplificam o código e garantem eficiência.
- **Operações de Agrupamento e Particionamento:** São extremamente úteis para organizar e manipular dados de forma funcional, transformando dados brutos em estruturas mais úteis para análise.