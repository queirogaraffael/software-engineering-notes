Fazer um programa para ler os dados (nome, email e salário) de funcionários a partir de um arquivo em formato .csv. Em seguida mostrar, em ordem alfabética, o email dos funcionários cujo salário seja superior a um dado valor fornecido pelo usuário. Mostrar também a soma dos salários dos funcionários cujo nome começa com a letra 'M'.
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
import entities.Employee;
public class Program {
	public static void main(String[] args) {
		Scanner scanner = new Scanner(System.in);
		System.out.println("Enter full file path: ");
		String path = scanner.next();
		System.out.println("Enter salary: ");
		Double enteredSalary = scanner.nextDouble();
		List<Employee> employees = new ArrayList<>();
		try (BufferedReader br = new BufferedReader(new FileReader(path))) {
			String line = br.readLine();
			while (line != null) {
				String[] datas = line.split(",");
				String name = datas[0];
				String email = datas[1];
				Double salary = Double.valueOf(datas[2]);
				employees.add(new Employee(name, email, salary));
				line = br.readLine();
			}
			System.out.printf("Email of people whose salary is more than %.2f: \n", enteredSalary);
			Comparator<String> comparator = (s1, s2) -> s1.toUpperCase().compareTo(s2.toUpperCase());
			List<String> emails = employees.stream().filter(p -> p.getSalary() > enteredSalary).map(p -> p.getEmail())
					.sorted(comparator).collect(Collectors.toList());
			emails.forEach(System.out::println);
			double sum = employees.stream().filter(p -> p.getName().startsWith("M")).map(p -> p.getSalary()).reduce(0.0,
					(x, y) -> x + y);
			System.out.printf("Sum of salary of people whose name starts with 'M': %.2f", sum);
		} catch (IOException e) {
			System.out.println("Error: " + e.getMessage());
		} finally {
			scanner.close();
		}
	}
}
```