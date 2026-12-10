  
# Herança - é uma associação entre classes (e não entre objetos)
  
- É um tipo de associação que permite que uma classe herde todos dados e  
	comportamentos de outra.
- Definições importantes  
	• Vantagens  
	• Reuso
- Polimorfismo  
	• Sintaxe  
	• class A extends B
  
# Upcasting e downcasting - converter uma referência para outra
  
- Casting é tipo uma conversão para outro tipo.
- Só pode haver downcasting se tiver havido um upcasting.
- Upcasting você faz uma refrerência a uma instância.
- Upcasting não perde informação. Downcasting se não feito direito perde informação.
- No upcasting só pode acessar metodos das superclasse.
- Antes de realizar downcasting, é recomendável verificar se a conversão é segura usando o operador `instanceof`
- O upcasting e downcasting em Java estão relacionados à hierarquia de classes e são usados para lidar com polimorfismo e herança
- Às vezes, é necessário realizar operações específicas da classe derivada que não estão presentes na classe base. - downcasting
- Upcasting, que é a conversão de uma referência de uma classe filha para uma referência de uma classe pai, não perde informações. No entanto, a referência resultante só pode acessar membros da classe pai, mesmo que aponte para um objeto da classe filha.
  
  
### **Exemplo Básico de Polimorfismo:**
  
```java
class Animal {
    void fazerSom() {
        System.out.println("Som genérico de animal");
    }
}
class Dog extends Animal {
    @Override
    void fazerSom() {
        System.out.println("Latido");
    }
}
class Cat extends Animal {
    @Override
    void fazerSom() {
        System.out.println("Miado");
    }
}
public class ExemploPolimorfismo {
    public static void main(String[] args) {
        Animal animal1 = new Dog();
        Animal animal2 = new Cat();
        animal1.fazerSom(); // Resultado: Latido
        animal2.fazerSom(); // Resultado: Miado
    }
}
```
  
Neste exemplo, `animal1` e `animal2` são instâncias da classe base `Animal`, mas apontam para objetos das classes derivadas `Dog` e `Cat`. O método `fazerSom()` é chamado de maneira polimórfica, resultando na execução dos métodos específicos de `Dog` e `Cat`.
  
### **Polimorfismo com Listas de Objetos:**
  
```java
import java.util.ArrayList;
import java.util.List;
class Shape {
    void draw() {
        System.out.println("Desenhando uma forma");
    }
}
class Circle extends Shape {
    @Override
    void draw() {
        System.out.println("Desenhando um círculo");
    }
}
class Square extends Shape {
    @Override
    void draw() {
        System.out.println("Desenhando um quadrado");
    }
}
public class ExemploListaPolimorfica {
    public static void main(String[] args) {
        List<Shape> formas = new ArrayList<>();
        formas.add(new Circle());
        formas.add(new Square());
        for (Shape forma : formas) {
            forma.draw(); // Chamada polimórfica do método draw()
        }
    }
}
```
  
No entanto, downcasting, que é a conversão de uma referência de uma  
classe pai de volta para uma referência de uma classe filha, pode  
envolver riscos de perda de informações se não for feita corretamente.  
Antes de realizar downcasting, é comum verificar se a conversão é segura  
usando o operador `instanceof`.
  
```java
Animal animal = new Dog();
// Downcasting com verificação
if (animal instanceof Dog) {
    Dog meuCachorro = (Dog) animal;
    meuCachorro.latir(); // Chama o método específico da classe Dog
}
```
  
- Upcasting  
	• Casting da subclasse para superclasse  
	• Uso comum: polimorfismo
- Downcasting  
	• Casting da superclasse para subclasse  
	• Palavra instanceof  
	• Uso comum: métodos que recebem parâmetros genéricos (ex: Equals)
  
# Sobreposição, palavra super,  
anotação @Override
  
### Sobreposição ou sobrescrita
  
- É a implementação de um método de uma superclasse na subclasse
- É fortemente recomendável usar a anotação @Override em um método sobrescrito  
	• Facilita a leitura e compreensão do código  
	• Avisamos ao compilador (boa prática)
  
## Palavra super
  
![[1. Engenharia de Software/attachments/9ef9eade-28df-477c-b1f3-568066257922/Attachments/Untitled.png|Untitled.png]]
### Recordando: usando super em construtores
  
```java
public class BusinessAccount extends Account {
	private double loanLimit;
	public BusinessAccount(Integer number, String holder, Double balance, double loanLimit) {
		super(number, holder, balance);
		this.loanLimit = loanLimit;
}
(...)
```
  
## Classes e métodos final
  
- Palavra chave: final
- Classe: evita que a classe seja herdada  
	public final class SavingsAccount {
- Método: evita que o método sob seja sobreposto
  
![[1. Engenharia de Software/attachments/3fd0ab45-0535-472c-ae95-ba2189dbeaff/Attachments/Untitled.png|Untitled.png]]
  
![[1. Engenharia de Software/attachments/5f3db3c5-f489-409b-a0f7-993c75e07162/Attachments/Untitled.png|Untitled.png]]
  
## Introdução ao polimorfismo
  
### Pilares da OOP
  
- Encapsulamento
- Herança
- Polimorfismo
  
Em Programação Orientada a Objetos, polimorfismo é recurso que permite que variáveis de um mesmo tipo mais genérico possam apontar para objetos de tipos específicos diferentes, tendo assim comportamentos diferentes conforme cada tipo específico.
  
![[1. Engenharia de Software/attachments/70fbb782-aa8f-47d5-94a6-ecc16b89e137/Attachments/Untitled.png|Untitled.png]]
# Classes abstratas
  
- São classes que não podem ser instanciadas.
- É uma forma de garantir herança total: somente subclasses não abstratas podem ser instanciadas, mas nunca a superclasse abstrata.
  
```java
public abstract class Account {
(...)
```
  
![[1. Engenharia de Software/attachments/3c8c465a-9f83-40aa-b5b9-2e21d72c9783/Attachments/Untitled.png|Untitled.png]]
  
  
# Métodos abstratos
  
- São métodos que não possuem implementação.
- Métodos precisam ser abstratos quando a classe é genérica demais para conter sua implementação.
- Se uma classe possuir pelo menos um método  
	abstrato, então esta classe também é abstrata.
  
```java
public abstract double area();
```
  
![[1. Engenharia de Software/attachments/377cb956-f0a6-4c61-a1a7-b7275757bd61/Attachments/Untitled.png|Untitled.png]]
  
- Nas subclasses você sobrescreve.