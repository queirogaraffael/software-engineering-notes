Fazer um programa para ler um conjunto de produtos a partir de um arquivo em formato .csv (suponha que exista pelo menos um produto). Em seguida mostrar o preço médio dos produtos. Depois, mostrar os nomes, em ordem decrescente, dos produtos que possuem preço inferior ao preço médio.
```java
package application;
import java.io.BufferedReader;
import java.io.FileReader;
import java.io.IOException;
import java.util.ArrayList;
import java.util.Comparator;
import java.util.List;
import java.util.Scanner;
import java.util.stream.Collectors;
import entities.Product;
public class Program {
	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in);
		List<Product> produtos = new ArrayList<>();
		System.out.println("Enter full file path: ");
		String path = scanner.next();
		try (BufferedReader bufferedReader = new BufferedReader(new FileReader(path))) {
			String line = bufferedReader.readLine();
			while (line != null) {
				String[] atributos = line.split(",");
				line = bufferedReader.readLine();
				produtos.add(new Product(atributos[0], Double.valueOf(atributos[1])));
			}
			double avarage = produtos.stream().map(p -> p.getPrice()).reduce(0.0, (x, y) -> x + y) / produtos.size();
			System.out.println("Avarage price: " + String.format("%.2f", avarage));
			Comparator<String> comparator = (s1, s2) -> s1.toUpperCase().compareTo(s2.toUpperCase());
			List<String> names = produtos.stream()
					.filter(p -> p.getPrice() < avarage)
					.map(p -> p.getName()).sorted(comparator.reversed())
					.collect(Collectors.toList());
			names.forEach(System.out::println);
		} catch (IOException e) {
			System.out.println("Error: " + e.getMessage());
		} finally {
			scanner.close();
		}
	}
}
```