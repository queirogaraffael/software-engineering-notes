- Representa um conjunto de elementos (similar ao da Álgebra)  
	• Não admite repetições  
	• Elementos não possuem posição  
	• Acesso, inserção e remoção de elementos são rápidos  
	• Oferece operações eficientes de conjunto: interseção, união, diferença.  
	• Principais implementações:
	- HashSet - mais rápido (operações O(1) em tabela hash) e não ordenado
	- TreeSet - mais lento (operações O(log(n)) em árvore rubro-negra) e ordenado pelo  
		compareTo do objeto (ou Comparator)
	- LinkedHashSet - velocidade intermediária e elementos na ordem em que são adicionados
        
          
        
## Alguns métodos importantes
- add(obj), remove(obj), contains(obj)  
	• Baseado em equals e hashCode  
	• Se equals e hashCode não existir, é usada comparação de ponteiros
- clear()  
	• size()  
	• removeIf(predicate)
- addAll(other) - união: adiciona no conjunto os elementos do outro conjunto, sem repetição  
	• retainAll(other) - interseção: remove do conjunto os elementos não contitos em other  
	• removeAll(other) - diferença: remove do conjunto os elementos contidos em other
### Exemplo 1
```java
package application;
import java.util.HashSet;
import java.util.Set;
import Entities.Product;
public class Program {
	public static void main(String[] args) {
		Set<String> set = new HashSet<>();
		set.add("TV");
		set.add("Notebook");
		set.add("Tablet");
		System.out.println(set.contains("Notebook"));
		for (String p : set) {
			System.out.println(p);
		}
	}
}
```
### Exemplo 2
```java
package application;
import java.util.Arrays;
import java.util.Set;
import java.util.TreeSet;
public class Program {
	public static void main(String[] args) {
		Set<Integer> a = new TreeSet<>(Arrays.asList(0, 2, 4, 5, 6, 8, 10));
		Set<Integer> b = new TreeSet<>(Arrays.asList(5, 6, 7, 8, 9, 10));
//union
		Set<Integer> c = new TreeSet<>(a);
		c.addAll(b);
		System.out.println(c);
//intersection
		Set<Integer> d = new TreeSet<>(a);
		d.retainAll(b);
		System.out.println(d);
//difference
		Set<Integer> e = new TreeSet<>(a);
		e.removeAll(b);
		System.out.println(e);
	}
}
```
## Como Set testa igualdade?
- Se hashCode e equals estiverem implementados:  
	• Primeiro hashCode. Se der igual, usa equals para confirmar.  
	• Lembre-se: String, Integer, Double, etc. já possuem equals e hashCode
- Se hashCode e equals NÃO estiverem implementados:  
	• Compara as referências (ponteiros) dos objetos.
```java
package application;
import java.util.HashSet;
import java.util.Set;
import Entities.Product;
public class Program {
	public static void main(String[] args) {
		Set<Product> set = new HashSet<>();
		set.add(new Product("TV", 900.0));
		set.add(new Product("Notebook", 1200.0));
		set.add(new Product("Tablet", 400.0));
		Product prod = new Product("Notebook", 1200.0);
		System.out.println(set.contains(prod));
	}
}
```
- Se na classe Product o HashCode e o Equals estiverem implementadas para fazer a comparação a partir do nome ou do preço, vai estar contido.
## Como TreeSet compara os elementos?
```java
package entities;
public class Product implements Comparable<Product> {
	private String name;
	private Double price;
	public Product(String name, Double price) {
		this.name = name;
		this.price = price;
	}
// (... get / set / hashCode / equals)
	@Override
	public String toString() {
		return "Product [name=" + name + ", price=" + price + "]";
	}
	@Override
	public int compareTo(Product other) {
		return name.toUpperCase().compareTo(other.getName().toUpperCase());
	}
}
```