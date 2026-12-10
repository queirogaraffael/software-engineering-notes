# Classe
  
- É um tipo estruturado que pode conter (membros):  
	• Atributos (dados / campos)  
	• Métodos (funções / operações)
- A classe também pode prover muitos outros recursos, tais como:  
	• Construtores  
	• Sobrecarga  
	• Encapsulamento  
	• Herança  
	• Polimorfismo
- Exemplos:  
	• Entidades: Produto, Cliente, Triangulo  
	• Serviços: ProdutoService, ClienteService, EmailService, StorageService  
	• Controladores: ProdutoController, ClienteController  
	• Utilitários: Calculadora, Compactador  
	• Outros (views, repositórios, gerenciadores, etc.)
  
```java
package entities;
public class Triangle {
	public double a;
	public double b;
	public double c;
}
Triangle x, y;
x = new Triangle();
y = new Triangle();
```
  
# Instanciação
  
![[1. Engenharia de Software/attachments/89670540-f2ad-4f81-801f-40785599e316/Attachments/Untitled.png|Untitled.png]]
  
- Classe: é a definição do tipo
- Objetos: são instâncias da classe
  
# Criando um método para obtermos os benefícios de reaproveitamento e delegação
  
![[1. Engenharia de Software/attachments/253ecb19-0c00-44cd-864f-e1349bc88d05/Attachments/Untitled.png|Untitled.png]]
  
- Parâmetros do método.
  
![[1. Engenharia de Software/attachments/619dc196-dbfa-49b2-9c5f-7827cca1cad9/Attachments/Untitled.png|Untitled.png]]
  
# Object e toString
  
- Toda classe em Java é uma subclasse da classe Object
- Object possui os seguintes métodos:  
	• getClass- retorna o tipo do objeto  
	• equals - compara se o objeto é igual a outro  
	• hashCode - retorna um código hash do objeto  
	• toString - converte o objeto para string
  
```java
public String toString() {
return name
+ ", $ "
+ String.format("%.2f", price)
+ ", "
+ quantity
+ " units, Total: $ "
+ String.format("%.2f", totalValueInStock());
}
```
  
# Membros estáticos
  
membros = atributos e métodos
  
![[1. Engenharia de Software/attachments/3c30b4f4-7790-47ec-81ce-9973764ca5f3/Attachments/Untitled.png|Untitled.png]]
  
```java
public static final double PI = 3.14159;
```
  
### Instanciação e chamando os metodos
  
```java
Calculator calc = new Calculator();
double radius = sc.nextDouble();
double c = calc.circumference(radius);
```