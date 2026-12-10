# Discussão inicial sobre exceções
## Exceções
- Uma exceção é qualquer condição de erro ou comportamento inesperado encontrado por um programa em execução
- Em Java, uma exceção é um objeto herdado da classe:  
	• java.lang.Exception - o compilador obriga a tratar ou propagar  
	• java.lang.RuntimeException - o compilador não obriga a tratar ou propagar
- Quando lançada, uma exceção é propagada na pilha de chamadas de métodos em execução, até que seja capturada (tratada) ou o programa seja encerrado.
## Hierarquia de exceções do Java
https://docs.oracle.com/javase/10/docs/api/java/lang/package-tree.html
![[1. Engenharia de Software/attachments/308e1fe0-ba71-42b8-97e4-f2b46866b40f/Attachments/Untitled.png|Untitled.png]]
## Por que exceções?
- O modelo de tratamento de exceções permite que erros sejam tratados de forma consistente e flexível, usando boas práticas.
- Vantagens:  
	• Delega a lógica do erro para a classe responsável por conhecer as regras que  
	podem ocasionar o erro  
	• Trata de forma organizada (inclusive hierárquica) exceções de tipos diferentes  
	• A exceção pode carregar dados quaisquer
  
```java
try {
    // Código que pode gerar exceções
    int resultado = dividir(10, 0);
    System.out.println("Resultado: " + resultado);
} // pode ter varios catchs, cada um para uma exceção diferente
catch (ArithmeticException e) {
    // Tratamento específico para divisão por zero
    System.out.println("Erro: Divisão por zero");
} // geralmente usada para fechar banco de dados
finally {
    // Código que será executado sempre, independentemente de exceções
    System.out.println("Bloco finally executado");
}
// Método que lança uma exceção
public static int dividir(int numerador, int denominador) {
    if (denominador == 0) {
        throw new ArithmeticException("Divisão por zero");
    }
    return numerador / denominador;
}
```
## Estrutura try-catch
- Bloco try  
	• Contém o código que representa a execução normal do trecho de código que pode acarretar em uma exceção
- Bloco catch  
	• Contém o código a ser executado caso uma exceção ocorra  
	• Deve ser especificado o tipo da exceção a ser tratada (upcasting é permitido)
```java
try {
}
catch (ExceptionType e) {
}
catch (ExceptionType e) {
}
catch (ExceptionType e) {
}
```
![[1. Engenharia de Software/attachments/f1356f73-a2c7-40b2-a60f-8e0cf54c1bc1/Attachments/Untitled.png|Untitled.png]]
# Bloco finally
- É um bloco que contém código a ser executado independentemente de ter  
	ocorrido ou não uma exceção.
- Exemplo clássico: fechar um arquivo, conexão de banco de dados, ou outro recurso específico ao final do processamento.
```java
try {
}
catch (ExceptionType e) {
}
finally {
}
```
```java
package application;
import java.io.File;
import java.io.IOException;
import java.util.Scanner;
public class Program {
	public static void main(String[] args) {
		File file = new File("C:\\temp\\in.txt");
		Scanner sc = null;
		try {
			sc = new Scanner(file);
			while (sc.hasNextLine()) {
				System.out.println(sc.nextLine());
			}
		} catch (IOException e) {
			System.out.println("Error opening file: " + e.getMessage());
		} finally {
			if (sc != null) {
				sc.close();
			}
		}
	}
}
```
# Criando exceções personalizadas
![[1. Engenharia de Software/attachments/f60df267-a9ff-4b0c-9b28-33b7f959cc82/Attachments/Untitled.png|Untitled.png]]
```java
	public Reservation(Integer roomNumber, Date checkIn, Date checkOut) {
		if (!checkOut.after(checkIn)) {
			throw new DomainException("Check-out date must be after check-in date");
		}
		this.roomNumber = roomNumber;
		this.checkIn = checkIn;
		this.checkOut = checkOut;
	}
```
```java
	public void updateDates(Date checkIn, Date checkOut) {
		Date now = new Date();
		if (checkIn.before(now) || checkOut.before(now)) {
			throw new DomainException("Reservation dates for update must be future dates");
		}
		if (!checkOut.after(checkIn)) {
			throw new DomainException("Check-out date must be after check-in date");
		}
		this.checkIn = checkIn;
		this.checkOut = checkOut;
	}
```
```java
package model.exceptions;
public class DomainException extends RuntimeException {
	private static final long serialVersionUID = 1L;
	public DomainException(String msg) {
		super(msg);
	}
}
```
![[1. Engenharia de Software/attachments/630c2eb9-f01c-4837-bd95-2467101d8e2b/Attachments/Untitled.png|Untitled.png]]
# Resumo da aula
- Cláusula throws: propaga a exceção ao invés de trata-la
- Cláusula throw: lança a exceção / "corta" o método
- Exception: compilador obriga a tratar ou propagar
- RuntimeException: compilador não obriga
- O modelo de tratamento de exceções permite que erros sejam tratados de forma consistente e  
	flexível, usando boas práticas
	- Lógica delegada
	- Construtores podem ter tratamento de exceções
	- Possibilidade de auxílio do compilador (Exception)
	- Código mais simples. Não há aninhamento de condicionais: a qualquer momento que uma exceção for disparada, a execução é interrompida e cai no bloco catch correspondente.
	- É possível capturar inclusive outras exceções de sistema
# Throws
```java
public class ExemploThrows {
    // Método que lança uma exceção do tipo Exception
    public static void exemploMetodo() throws Exception {
        System.out.println("Método exemploMetodo() foi chamado.");
        
        // Lançando uma exceção (simulando uma situação de erro)
        throw new Exception("Isso é uma exceção de exemplo."); // precisa do throws Exception la em cima
    }
    public static void main(String[] args) {
        try {
            // Chamando o método que lança uma exceção
            exemploMetodo();
        } catch (Exception e) {
            // Lidando com a exceção aqui
            System.out.println("Exceção capturada: " + e.getMessage());
        }
    }
}
```
  
Nesta linha, declaramos um método chamado `exemploMetodo`. O `throws Exception` indica que esse método pode lançar uma exceção do tipo `Exception`. Isso significa que quem chama esse método precisa estar preparado para lidar com essa exceção.  
Você lança pra super classe