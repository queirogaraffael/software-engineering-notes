### Operadores aritméticos
|   |   |
|---|---|
|+|adição|
|-|subtração|
|*|multiplicação|
|/|divisão|
|%|resto da divisão(”mod”)|
  
### Declaração de variáveis
```java
<tipo> <nome> = <valor inicial>;
```
- Valor inicial é opcional
  
![[1. Engenharia de Software/attachments/727b1049-7712-41ed-b9d1-992db4215dec/Attachments/Untitled.png|Untitled.png]]
### Nomes de variáveis
1. Não pode começar com dígito: use uma letra ou _
2. Não pode ter espaço em branco
3. Não usar acentos ou til
4. Sugestão: use o padrão "camel case"
  
```java
int _5minutos;
int salario;
int salarioDoFuncionario;
```
### Saida de dados
```java
System.out.print("Bom dia!");
System.out.println("Bom dia!"); /*com quebra de linha*/
```
  
### Saida de dados com ponto flutuante
  
```java
double x = 10.35784;
System.out.println(x);
System.out.printf("%.2f%n", x);
System.out.printf("%.4f%n", x);
```
  
- %n = quebra de linha (independente de plataforma)
  

> ATENÇÃO:

> Para considerar o separador de decimais como ponto, ANTES da declaração do Scanner, faça:  
> Locale.setDefault([Locale.US](http://locale.us/));
  
![[1. Engenharia de Software/attachments/5784bced-7845-445d-b8a1-242fcf6163c3/Attachments/Untitled.png|Untitled.png]]
### Para concatenar vários elementos em um  
mesmo comando de escrita
  
![[1. Engenharia de Software/attachments/8f198243-043f-41d9-8f24-d5ff1978daf5/Attachments/Untitled.png|Untitled.png]]
  
```java
String nome = "Maria";
int idade = 31;
double renda = 4000.0;
System.out.printf("%s tem %d anos e ganha R$ %.2f reais%n", nome, idade, renda);
```
![[1. Engenharia de Software/attachments/10415796-a9ba-4860-b074-12f875e88110/Attachments/Untitled.png|Untitled.png]]
### Outros
  
![[1. Engenharia de Software/attachments/c9a71fb7-27c6-45ed-8444-efecb3689fd7/Attachments/Untitled.png|Untitled.png]]
  
![[1. Engenharia de Software/attachments/26d6b505-ffe0-4a70-b933-77821a3618b3/Attachments/Untitled.png|Untitled.png]]
  
### Casting
  
- É a conversão explícita de um tipo para outro.
- É necessário quando o compilador não é capaz de “adivinhar” que o  
	resultado de uma expressão deve ser de outro tipo.
  
```java
int a, b;
double resultado;
a = 5;
b = 2;
resultado = (double) a / b;
System.out.println(resultado);
```
  
### Scanner - entrada de dados
  
```java
Scanner sc = new Scanner(System.in);
//import java.util.Scanner;
//faça sc.close() quando não precisar mais do objeto sc
```
  
### Para ler uma palavra(texto sem espaços)
  
```java
x = sc.next();
```
  
- Scanner  
	• next()  
	• nextInt()  
	• nextDouble()  
	• next().charAt(0)
  
### Quebra de linha pendente
  
![[1. Engenharia de Software/attachments/ba013992-fdc4-4a95-b993-3d095165d975/Attachments/Untitled.png|Untitled.png]]
  
```java
x = sc.nextInt();
sc.nextLine();
s1 = sc.nextLine();
s2 = sc.nextLine();
s3 = sc.nextLine();
```
  
![[1. Engenharia de Software/attachments/7c0307e7-0047-459c-8d0a-a2e4c6a3e11a/Attachments/Untitled.png|Untitled.png]]
### Funções matemáticas
  
- Java.lang.Math
  
![[1. Engenharia de Software/attachments/4ff73913-f926-473e-ab47-b610449a8f47/Attachments/Untitled.png|Untitled.png]]