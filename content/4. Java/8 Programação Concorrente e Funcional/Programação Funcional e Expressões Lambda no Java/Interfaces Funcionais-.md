As **interfaces funcionais** são interfaces que possuem exatamente um método abstrato, o que permite que sejam implementadas por meio de expressões lambda ou _method references_. O Java 8 introduziu várias interfaces funcionais prontas no pacote `java.util.function`, que facilitam a programação funcional e promovem um código mais conciso e legível.
---
## Supplier
A interface **Supplier** é usada para fornecer (ou “suprir”) valores sem receber nenhum argumento. Ela possui um único método:
```java
@FunctionalInterface
public interface Supplier<T> {
    T get();
}
```
**Exemplo:**  
Utilizando _Supplier_ para gerar números aleatórios:
```java
Stream.generate(() -> new Random().nextInt())
      .limit(5)
      .forEach(System.out::println);
```
---
## Consumer e BiConsumer
**Consumer** representa uma operação que aceita um argumento e não retorna resultado. Seu método único é:
```java
@FunctionalInterface
public interface Consumer<T> {
    void accept(T t);
}
```
**Exemplo:**  
Imprimindo elementos de uma lista:
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
list.stream()
    .forEach(System.out::println);
```
Já o **BiConsumer** recebe dois argumentos e também não retorna resultado, sendo útil quando se precisa operar com dois valores ao mesmo tempo.
---
## Predicate e BiPredicate
A interface **Predicate** é utilizada para representar funções que avaliam uma condição (retornando `true` ou `false`). Seu método é:
```java
@FunctionalInterface
public interface Predicate<T> {
    boolean test(T t);
}
```
**Exemplo:**  
Filtrando números pares:
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
list.stream()
    .filter(e -> e % 2 == 0)
    .forEach(System.out::println);
```
O **BiPredicate** funciona de maneira similar, mas recebe dois argumentos.
**Exemplo de Uso Prático (remoção de elementos):**
Imagine uma lista de produtos onde queremos remover aqueles com preço menor que 100:
```java
List<Product> products = new ArrayList<>();
products.add(new Product("Tv", 900.00));
products.add(new Product("Mouse", 50.00));
products.add(new Product("Tablet", 350.50));
products.add(new Product("HD Case", 80.90));
double min = 100.0;
// Usando expressão lambda inline:
products.removeIf(p -> p.getPrice() < min);
```
Também é possível usar _method references_ para implementar a lógica do _Predicate_.
---
## Function e BiFunction
A interface **Function** mapeia um valor de entrada para um valor de saída. Seu método é:
```java
@FunctionalInterface
public interface Function<T, R> {
    R apply(T t);
}
```
**Exemplo:**  
Transformando o nome de um produto para caixa alta:
```java
List<Product> products = // ... lista de produtos;
List<String> names = products.stream()
    .map(p -> p.getName().toUpperCase())
    .collect(Collectors.toList());
```
O **BiFunction** recebe dois argumentos e retorna um valor.
---
## UnaryOperator e BinaryOperator
Essas interfaces são especializações da **Function** e **BiFunction** para os casos em que o parâmetro de entrada e o resultado são do mesmo tipo.
- **UnaryOperator**: Recebe um argumento e retorna um valor do mesmo tipo.
- **BinaryOperator**: Recebe dois argumentos do mesmo tipo e retorna um resultado desse tipo, sendo muito utilizado em operações de _reduce_.
**Exemplo com BinaryOperator:**  
Somando elementos de uma lista:
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
Integer soma = list.stream()
                   .reduce((e1, e2) -> e1 + e2)
                   .orElse(0);
System.out.println(soma);
```
---
## Exemplos Práticos
### 1. Uso combinado de Supplier, Consumer, Predicate, Function e BinaryOperator
```java
public class Java8_Builtin_Functional_Interfaces {
    public static void main(String[] args) {
        // Supplier: gera números aleatórios
        Stream.generate(() -> new Random().nextInt())
              .limit(5)
              .forEach(e -> System.out.println("Random: " + e));
        // Consumer e Predicate: filtra e exibe números pares
        List<Integer> list = Arrays.asList(1, 2, 3, 4, 5);
        list.stream()
            .filter(e -> e % 2 == 0)           // Predicate
            .forEach(System.out::println);     // Consumer
        // Function: converte Integer para Double
        list.stream()
            .map(e -> e.doubleValue())         // Function
            .forEach(System.out::println);
        // BinaryOperator: soma dos elementos
        list.stream()
            .reduce((e1, e2) -> e1 + e2)        // BinaryOperator
            .ifPresent(sum -> System.out.println("Soma: " + sum));
    }
}
```
### 2. Exemplos com _method references_ e expressões lambda
**Predicate com remoção de elementos:**
- **Implementação via Lambda inline:**
    
	```java
	double min = 100.0;
	products.removeIf(p -> p.getPrice() < min);
	```
    
- **Implementação via** _**method reference**_ **(método estático):**
    
	```java
	// Na classe Product:
	public static boolean staticProductPredicate(Product p) {
	    return p.getPrice() >= 100.0;
	}
	// Removendo com method reference:
	products.removeIf(Product::staticProductPredicate);
	```
    
**Function para converter nomes para caixa alta:**
- **Lambda inline:**
    
	```java
	List<String> names = products.stream()
	    .map(p -> p.getName().toUpperCase())
	    .collect(Collectors.toList());
	```
    
- **Method reference com método estático:**
    
	```java
	// Na classe Product:
	public static String staticUpperCaseName(Product p) {
	    return p.getName().toUpperCase();
	}
	// Usando method reference:
	List<String> names = products.stream()
	    .map(Product::staticUpperCaseName)
	    .collect(Collectors.toList());
	```
    
**Consumer para atualizar preços:**
- **Lambda inline:**
    
	```java
	double factor = 1.1;
	products.forEach(p -> p.setPrice(p.getPrice() * factor));
	```
    
- **Method reference com método não estático:**
    
	```java
	// Na classe Product:
	public void nonStaticPriceUpdate() {
	    this.price = this.price * 1.1;
	}
	// Usando method reference:
	products.forEach(Product::nonStaticPriceUpdate);
	```
    
---
## Considerações Finais
- **Interfaces Funcionais:** São essenciais para a programação funcional no Java. Elas permitem que você escreva código mais conciso e expressivo usando lambdas e _method references_.
- **Uso Prático:** Combine essas interfaces para manipular dados de coleções e streams – desde gerar valores (_Supplier_), operar sobre elementos (_Consumer_), filtrar (_Predicate_), transformar (_Function_) até acumular (_BinaryOperator_).
- **Flexibilidade:** Explore as diferentes variações (como _BiConsumer_, _BiPredicate_ e _BiFunction_) conforme as necessidades do seu projeto.
---
Este documento cobre os conceitos principais e exemplos práticos de interfaces funcionais no Java 8. Com essa base, você poderá aplicar esses conceitos em diversos cenários, promovendo um código mais limpo e aderente ao paradigma funcional. Bons estudos e boa prática!