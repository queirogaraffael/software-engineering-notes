## Problema
- Suponha uma classe Product com os atributos name e price. Podemos implementar a comparação de produtos por meio da implementação da interface Comparable<Product>. Entretanto, desta forma nossa classe não fica fechada para alteração: se o critério de comparação mudar, precisaremos alterar a classe Product. Podemos então usar o default method "sort" da interface List:  
	default void sort(Comparator<? super E> c)
## Comparator
https://docs.oracle.com/javase/10/docs/api/java/util/Comparator.html  
Veja o método sort na interface List:  
https://docs.oracle.com/javase/10/docs/api/java/util/List.html
## Comparator objeto de classe separada
```java
public class Program {
	public static void main(String[] args) {
		List<Product> list = new ArrayList<>();
		list.add(new Product("TV", 900.00));
		list.add(new Product("Notebook", 1200.00));
		list.add(new Product("Tablet", 450.00));
		list.sort(new MyComparator());
		for (Product p : list) {
			System.out.println(p);
		}
	}
}
```
```java
package application;
import java.util.Comparator;
import entities.Product;
public class MyComparator implements Comparator<Product> {
	@Override
	public int compare(Product p1, Product p2) {
		return p1.getName().toUpperCase().compareTo(p2.getName().toUpperCase());
	}
}
```
## Comparator objeto de classe anônima
```java
		Comparator<Product> comp = new Comparator<Product>() {
			@Override
			public int compare(Product p1, Product p2) {
				return p1.getName().toUpperCase().compareTo(p2.getName().toUpperCase());
			}
		};
		list.sort(comp);
```
## Comparator objeto de expressão lambda com chaves
```java
Comparator<Product> comp = (p1, p2) -> {
			return p1.getName().toUpperCase().compareTo(p2.getName().toUpperCase());
		};
		
		list.sort(comp);
```
## Comparator objeto de expressão lambda sem chaves
```java
Comparator<Product> comp = (p1, p2) -> p1.getName().toUpperCase().compareTo(p2.getName().toUpperCase());
list.sort(comp);
```
## Comparator expressão lambda "direto no argumento”
```java
list.sort((p1, p2) -> p1.getName().toUpperCase().compareTo(p2.getName().toUpperCase()));
//não implementa a classe Produto
```