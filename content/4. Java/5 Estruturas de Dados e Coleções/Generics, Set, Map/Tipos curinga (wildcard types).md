## Generics são invariantes
List<Object> não é o supertipo de qualquer tipo de lista:
- List<Object> myObjs = new ArrayList<Object>();
- List<Integer> myNumbers = new ArrayList<Integer>();
- myObjs = myNumbers; // erro de compilação
O supertipo de qualquer tipo de lista é List<?>. Este é um tipo curinga:
- List<?> myObjs = new ArrayList<Object>();
- List<Integer> myNumbers = new ArrayList<Integer>();
- myObjs = myNumbers;
## Com tipos curinga podemos fazer métodos que recebem um genérico de "qualquer tipo":
```java
package application;
import java.util.Arrays;
import java.util.List;
public class Program {
	public static void main(String[] args) {
		List<Integer> myInts = Arrays.asList(5, 2, 10);
		printList(myInts);
	}
	public static void printList(List<?> list) {
		for (Object obj : list) {
			System.out.println(obj);
		}
	}
}
```
## Porém não é possível adicionar dados a uma coleção de tipo curinga
```java
package application;
import java.util.ArrayList;
import java.util.List;
public class Program {
	public static void main(String[] args) {
		List<?> list = new ArrayList<Integer>();
		list.add(3); // erro de compilação
	}
}
//O compilador não sabe qual é o tipo específico do qual a lista foi instanciada.
```
# Curingas delimitados (bounded wildcards)
### Problema 1
![[1. Engenharia de Software/attachments/39d597f5-f9ea-4710-8911-28ed7c2fa84c/Attachments/Untitled.png|Untitled.png]]
- 1 caso - impróprio pois myCircles(Circle) não é um subtipo de Shape.
- 2 caso - o compilador vai reclamar que (Shape s : list) nem todo elemento de list é do tipo Shape.
```java
import entities.Shape;
public class Program {
	public static void main(String[] args) {
		
		List<Shape> myShapes = new ArrayList<>();
		myShapes.add(new Rectangle(3.0, 2.0));
		myShapes.add(new Circle(2.0));
		
		List<Circle> myCircles = new ArrayList<>();
		myCircles.add(new Circle(2.0));
		myCircles.add(new Circle(3.0));
		
		System.out.println("Total area: " + totalArea(myCircles));
	}
	
	public static double totalArea(List<? extends Shape> list) {
		double sum = 0.0;
		for (Shape s : list) {
			sum += s.area();
		}
		return sum;
	}
}
```
### Java wrapper types (próximos exemplos)
![[1. Engenharia de Software/attachments/bacf35b3-695d-472b-b732-632b24c84952/Attachments/Untitled.png|Untitled.png]]
### Princípio get/put - covariância
```java
List<Integer> intList = new ArrayList<Integer>();
intList.add(10);
intList.add(5);
List<? extends Number> list = intList;   //number para baixo
Number x = list.get(0);
list.add(20); // erro de compilacao
//get - OK
//put - ERROR
```
### Princípio get/put - contravariância
```java
List<Object> myObjs = new ArrayList<Object>();
myObjs.add("Maria");
myObjs.add("Alex");
List<? super Number> myNums = myObjs; //number para cima --- ajuda na recuperação do dado
myNums.add(10);
myNums.add(3.14);
Number x = myNums.get(0); // erro de compilacao
//get - ERROR
//put - OK
```
```java
package application;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;
public class Program {
	public static void main(String[] args) {
		List<Integer> myInts = Arrays.asList(1, 2, 3, 4);
		List<Double> myDoubles = Arrays.asList(3.14, 6.28);
		List<Object> myObjs = new ArrayList<Object>();
		copy(myInts, myObjs);
		printList(myObjs);
		copy(myDoubles, myObjs);
		printList(myObjs);
	}
	public static void copy(List<? extends Number> source, List<? super Number> destiny) {
		for (Number number : source) {
			destiny.add(number);
		}
	}
	public static void printList(List<?> list) {
		for (Object obj : list) {
			System.out.print(obj + " ");
		}
		System.out.println();
	}
}
```