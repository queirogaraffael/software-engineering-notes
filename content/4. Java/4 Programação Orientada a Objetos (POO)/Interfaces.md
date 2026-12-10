Interface é um tipo que define um conjunto de operações que uma classe deve implementar.
A interface estabelece um contrato que a classe deve cumprir.
```java
interface Shape {
	double area();
	double perimeter();
}
\#não precisa colocar o public nos métodos
```
Pra quê interfaces?
- Para criar sistemas com baixo acoplamento e flexíveis.
# Exercicio 1
![[1. Engenharia de Software/attachments/633574d8-8886-4b6f-b199-19980d63d866/Attachments/Untitled.png|Untitled.png]]
# Inversão de controle, Injeção de dependência
- Acoplamento forte
- A classe RentalService conhece a dependência concreta
- Se a classe concreta mudar, é preciso mudar a classe RentalService
![[1. Engenharia de Software/attachments/3e8d11f0-5593-40bd-8b7f-169bedcbef36/Attachments/Untitled.png|Untitled.png]]
```java
class RentalService {
		(...)
		private BrazilTaxService taxService;
```
- Acoplamento fraco
- A classe RentalService não conhece a ==dependência concreta==
- ==Se a classe concreta mudar, a classe RentalService não muda nada==
```java
class RentalService {
(...)
private TaxService taxService;
```
## Injeção de dependência por meio de construtor
![[1. Engenharia de Software/attachments/d7b397df-3cc2-4830-9555-ed43c1707d1d/Attachments/Untitled.png|Untitled.png]]
## Inversão de controle
- Inversão de controle  
	Padrão de desenvolvimento que consiste em retirar da classe a responsabilidade de instanciar suas dependências.
- Injeção de dependência
    
	É uma forma de realizar a inversão de controle: um componente externo  
	instancia a dependência, que é então injetada no objeto "pai". Pode ser  
	implementada de várias formas:
    
	- Construtor
	- Classe de instanciação (builder / factory)
	- Container / framework
## Exercicio 2
## Service layer design
![[1. Engenharia de Software/attachments/c89de82f-bde9-47e3-b70b-15f0e913b416/Attachments/Untitled.png|Untitled.png]]
# Herdar vs. cumprir contrato
## Aspectos em comum entre herança e interfaces
- Relação é-um
- Generalização/especialização
- Polimorfismo
![[1. Engenharia de Software/attachments/bd0a8fa6-c6b7-4b65-a336-53b94a2c1ee5/Attachments/Untitled.png|Untitled.png]]
## Diferença fundamental
- Herança => reuso
- Interface => contrato a ser cumprido
### E se eu precisar implementar Shape como interface, porém também quiser  
definir uma estrutura comum reutilizável para todas figuras?
![[1. Engenharia de Software/attachments/d487da9e-a04a-4607-989c-8d37466c5220/Attachments/Untitled.png|Untitled.png]]
```java
AbstractShape s1 = new Circle(Color.BLACK, 2.0);
AbstractShape s2 = new Rectangle(Color.WHITE, 3.0, 4.0);
//Você pode instanciar do tipo AbstractShape MAS NÃO PODE instanciar 
//um objeto AbstractShape
```
# Herança múltipla e o problema do diamante
![[1. Engenharia de Software/attachments/00aedba0-8adf-4de5-a19f-d8e89438be22/Attachments/Untitled.png|Untitled.png]]
## Porém, uma classe pode implementar mais de uma interface
![[1. Engenharia de Software/attachments/d651a720-4930-4710-84e4-1843ba5dcdea/Attachments/Untitled.png|Untitled.png]]
```java
package devices;
public class ComboDevice extends Device implements Scanner, Printer {
	public ComboDevice(String serialNumber) {
		super(serialNumber);
	}
	@Override
	public void print(String doc) {
		System.out.println("Combo printing: " + doc);
	}
	@Override
	public String scan() {
		return "Combo scan result";
	}
	@Override
	public void processDoc(String doc) {
		System.out.println("Combo processing: " + doc);
	}
}
```
![[1. Engenharia de Software/attachments/3bbf3f3e-f6b4-46f4-9971-f460098b5a12/Attachments/Untitled.png|Untitled.png]]
# Interface Comparable
![[1. Engenharia de Software/attachments/6abc89cc-3b22-4bbf-8cdb-5e509c76ece4/Attachments/Untitled.png|Untitled.png]]
```java
public interface Comparable<T> {
	int compareTo (T o);
}
```
```java
System.out.println("maria".compareTo("alex"));
System.out.println("alex".compareTo("maria"));
System.out.println("maria".compareTo("maria"));
Output:
12
-12
0
```
![[1. Engenharia de Software/attachments/5ab1c693-8158-4d66-9feb-37256f9a9813/Attachments/Untitled.png|Untitled.png]]
```java
Collections.sort(list);
///////////////
@Override
public int compareTo(Employee other) {
	return name.compareTo(other.getName());
}
```
# Default methods(defender methods)
- A partir do Java 8, interfaces podem conter métodos concretos.
- A intenção básica é prover implementação padrão para métodos, de modo a evitar:  
	• 1) repetição de implementação em toda classe que implemente a interface  
	• 2) a necessidade de se criar classes abstratas para prover reuso da implementação
- Outras vantagens:  
	• Manter a retrocompatibilidade com sistemas existentes  
	• Permitir que "interfaces funcionais" (que devem conter apenas um método)  
	possam prover outras operações padrão reutilizáveis
```java
package services;
import java.security.InvalidParameterException;
public interface InterestService {
	double getInterestRate();
	default double payment(double amount, int months) {
		if (months < 1) {
			throw new InvalidParameterException("Months must be greater than zero");
		}
		return amount * Math.pow(1.0 + getInterestRate() / 100.0, months);
	}
}
```
```java
package services;
public class BrazilInterestService implements InterestService {
	private double interestRate;
	public BrazilInterestService(double interestRate) {
		this.interestRate = interestRate;
	}
	@Override
	public double getInterestRate() {
		return interestRate;
	}
}
```
```java
package services;
public class UsaInterestService implements InterestService {
	private double interestRate;
	public UsaInterestService(double interestRate) {
		this.interestRate = interestRate;
	}
	@Override
	public double getInterestRate() {
		return interestRate;
	}
}
```
![[1. Engenharia de Software/attachments/2de86930-5485-47e9-a013-3601a15d3784/Attachments/Untitled.png|Untitled.png]]
# Considerações importantes
- Sim: agora as interfaces podem prover reuso
- Sim: agora temos uma forma de herança múltipla  
	• Mas o compilador reclama se houver mais de um método com a mesma assinatura, obrigando a sobrescreve-lo
- Interfaces ainda são bem diferentes de classes abstratas. Interfaces  
	não possuem recursos tais como construtores e atributos.