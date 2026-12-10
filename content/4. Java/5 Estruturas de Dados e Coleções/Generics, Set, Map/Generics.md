- Generics permitem que classes, interfaces e métodos possam ser parametrizados por tipo. Seus benefícios são:  
	• Reuso  
	• Type safety  
	• Performance
- Uso comum: coleções
```java
List<String> list = new ArrayList<>();
list.add("Maria");
String name = list.get(0);
```
- O conceito de coleção em Java refere-se a estruturas de dados que permitem armazenar e organizar grupos de elementos. As coleções fornecem uma maneira mais flexível e dinâmica de manipular conjuntos de dados do que arrays, que têm tamanho fixo.
- Em Java, uma coleção é um objeto que agrupa e armazena elementos de dados. As ==coleções== fornecem uma maneira conveniente de manipular grupos de objetos, permitindo a adição, remoção e manipulação eficiente dos elementos contidos nelas. As coleções são parte fundamental do framework de coleções em Java, que faz parte do ==pacote== `java.util`.
## Exemplo de classe genérica
![[1. Engenharia de Software/attachments/b0dbe464-827c-4de7-abf9-a6c94b0ca353/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/be33d26c-1ade-45c7-ae3a-ab06ad992054/Attachments/Untitled.png|Untitled.png]]
Imagina se você quer adicionar Strings, se você fosse não usasse uma classe genérica, você teria que criar outra classe para receber Strings. Você diz qual vai ser o tipo no programa principal.
```java
package application;
import java.util.Scanner;
import services.PrintService;
public class Program {
	public static void main(String[] args) {
		Scanner sc = new Scanner(System.in);
		PrintService<Integer> ps = new PrintService<>(); # aqui você diz qual vai ser o tipo -> Integer, nesse caso
		
		System.out.print("How many values? ");
		int n = sc.nextInt();
		
		for (int i = 0; i < n; i++) {
			Integer value = sc.nextInt();
			ps.addValue(value);
		}
		ps.print();
		Integer x = ps.first();
		System.out.println("First: " + x);
		
		sc.close();
	}
}
```
```java
package services;
import java.util.ArrayList;
import java.util.List;
public class PrintService<T> {
	private List<T> list = new ArrayList<>();
	public void addValue(T value) {
		list.add(value);
	}
	public T first() {
		if (list.isEmpty()) {
			throw new IllegalStateException("List is empty");
		}
		return list.get(0);
	}
	public void print() {
		System.out.print("[");
		if (!list.isEmpty()) {
			System.out.print(list.get(0));
		}
		for (int i = 1; i < list.size(); i++) {
			System.out.print(", " + list.get(i));
		}
		System.out.println("]");
	}
}
```
## Genéricos delimitados
![[1. Engenharia de Software/attachments/ea6915f7-139b-4a8c-b376-1cab17a96b95/Attachments/Untitled.png|Untitled.png]]
### Programa principal
```java
package application;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.List;
import java.util.Locale;
import entities.Product;
import services.CalculationService;
public class Program {
	public static void main(String[] args) {
		Locale.setDefault(Locale.US);
		
		List<Product> list = new ArrayList<>();
		String path = "C:\\temp\\in.txt";
		try (BufferedReader br = new BufferedReader(new FileReader(path))) {
			String line = br.readLine();
			while (line != null) {
				String[] fields = line.split(",");
				list.add(new Product(fields[0], Double.parseDouble(fields[1])));
				line = br.readLine();
			}
			
			Product x = CalculationService.max(list);
			System.out.println("Most expensive:");
			System.out.println(x);
		} catch (IOException e) {
			System.out.println("Error: " + e.getMessage());
		} 
	}
}
```
### Class Product
```java
package entities;
public class Product implements Comparable<Product> {
	private String name;
	private Double price;
	
	public Product(String name, Double price) {
		this.name = name;
		this.price = price;
	}
	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public Double getPrice() {
		return price;
	}
	public void setPrice(Double price) {
		this.price = price;
	}
	@Override
	public String toString() {
		return name + ", " + String.format("%.2f", price);
	}
	@Override
	public int compareTo(Product other) {
		return price.compareTo(other.getPrice());
	}
}
```
### CalculationService
```java
package services;
import java.util.List;
public class CalculationService {
	public static <T extends Comparable<T>> T max(List<T> list) {
		if (list.isEmpty()) {
			throw new IllegalStateException("List can't be empty");
		} 
		T max = list.get(0);
		for (T item : list) {
			if (item.compareTo(max) > 0) {
				max = item;
			}
		}
		return max;
	}
}

// >0, ==0, <0
```