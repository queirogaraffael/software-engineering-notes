  
# Tipos referência vs. tipos valor
## Classes são tipos referência
  
- Variáveis cujo tipo são classes não devem ser entendidas como caixas, mas sim  
	“tentáculos” (ponteiros) para caixas
  
![[1. Engenharia de Software/attachments/ca6873b6-182d-4f9c-96f4-c9e3bb734978/Attachments/Untitled.png|Untitled.png]]
  
## Valor "null”
  
- Tipos referência aceitam o valor "null", que indica que a variável aponta pra ninguém.
  
```java
Product p1, p2;
p1 = new Product("TV", 900.00, 0);
p2 = null;
```
  
![[1. Engenharia de Software/attachments/32d22e12-cda2-4f81-9b6f-51b875315f57/Attachments/Untitled.png|Untitled.png]]
  
## Tipos primitivos são tipos valor
  
- Em Java, tipos primitivos são tipos valor. Tipos valor são CAIXAS e não ponteiros.
  
![[1. Engenharia de Software/attachments/8048d483-e186-4b24-abc5-b62092aac1e1/Attachments/Untitled.png|Untitled.png]]
  
## Tipos primitivos e inicialização
  
```java
int p;
System.out.println(p); // erro: variável não iniciada
p = 10;
System.out.println(p);
```
## Valores padrão
  
- Quando alocamos (new) qualquer tipo estruturado (classe ou array),  
	são atribuídos valores padrão aos seus elementos  
	• números: 0  
	• boolean: false  
	• char: caractere código 0  
	• objeto: null
  
![[1. Engenharia de Software/attachments/958a9388-4611-4e31-abf1-c5ec643dfcb9/Attachments/Untitled.png|Untitled.png]]
  
## Tipos referência vs. tipos valor
  
|   |   |
|---|---|
|CLASSE|TIPO PRIMITIVO|
|Vantagem: usufrui de todos recursos OO|Vantagem: é mais simples e mais performático|
|Variáveis são ponteiros|Variáveis são caixas|
|Objetos precisam ser instanciados usando new, ou  <br>apontar para um objeto já existente.|Não instancia. Uma vez declarados, estão prontos  <br>para uso.|
|Aceita valor null|Não aceita valor null|
|Y = X;  <br>"Y passa a apontar para onde X aponta”|Y = X;  <br>"Y recebe uma cópia de X”|
|Objetos instanciados no heap|"Objetos" instanciados no stack|
|Objetos não utilizados são desalocados em um  <br>momento próximo pelo garbage collector|"Objetos" são desalocados imediatamente quando  <br>seu escopo de execução é finalizado|
# Desalocação de memória - garbage collector e escopo local
- A "desalocação de memória" refere-se ao processo de liberar a memória que foi alocada anteriormente durante a execução de um programa de computador.
## Garbage collector - heap
- É um processo que automatiza o gerenciamento de memória de um  
	programa em execução
- O garbage collector monitora os objetos alocados dinamicamente  
	pelo programa (no heap), desalocando aqueles que não estão mais  
	sendo utilizados.
## Desalocação por garbage collector
![[1. Engenharia de Software/attachments/c982a314-5f51-4124-8225-9a67e868fbb0/Attachments/Untitled.png|Untitled.png]]
## Desalocação por escopo
  
```java
void method1() {
	int x = 10;
	if (x > 0) {
	int y = 20;
	}
	System.out.println(x);
}
```
  
![[1. Engenharia de Software/attachments/b2468c47-8b71-4201-956f-caa610377067/Attachments/Untitled.png|Untitled.png]]
## Outro exemplo:
![[1. Engenharia de Software/attachments/4d1e0a17-de1d-4a1f-9334-303ee3d180ba/Attachments/Untitled.png|Untitled.png]]
## Resumo
- Objetos alocados dinamicamente, quando não possuem mais  
	referência para eles, serão desalocados pelo garbage collector
- Variáveis locais são desalocadas imediatamente assim que seu escopo  
	local sai de execução
# Vetores - Parte 1
## Checklist
- Revisão do conceito de vetor
- Declaração e instanciação
- Manipulação de vetor de elementos tipo valor (tipo primitivo)
- Manipulação de vetor de elementos tipo referência (classe)
- Acesso aos elementos
- Propriedade length
## Vetores - Arranjo(array)
- Em programação, "vetor" é o nome dado a arranjos unidimensionais
- Arranjo (array) é uma estrutura de dados:  
	• Homogênea (dados do mesmo tipo)  
	• Ordenada (elementos acessados por meio de posições)  
	• Alocada de uma vez só, em um bloco contíguo de memória
- Vantagens:  
	• Acesso imediato aos elementos pela sua posição
- Desvantagens:  
	• Tamanho fixo  
	• Dificuldade para se realizar inserções e deleções
  
![[1. Engenharia de Software/attachments/91f284de-1af9-4d40-9859-13e5f062e028/Attachments/Untitled.png|Untitled.png]]
  
![[1. Engenharia de Software/attachments/a8efa7e1-72c1-4db4-a00b-558fb5cfe862/Attachments/Untitled.png|Untitled.png]]
```java
package application;
import java.util.Locale;
import java.util.Scanner;
public class Program {
		public static void main(String[] args) {
				Locale.setDefault(Locale.US);
				Scanner sc = new Scanner(System.in);
				int n = sc.nextInt();
				double[] vect = new double[n];
				for (int i=0; i<n; i++) {
						vect[i] = sc.nextDouble();
				}
				double sum = 0.0;
				for (int i=0; i<n; i++) {
						sum += vect[i];
				}
				double avg = sum / n;
				System.out.printf("AVERAGE HEIGHT: %.2f%n", avg);
				sc.close();
			}
}
```
## Vetores - Parte 2
  
![[1. Engenharia de Software/attachments/dcda75be-7523-4466-9607-be0718eea310/Attachments/Untitled.png|Untitled.png]]
  
```java
if (vect[i] != null)
```
## Boxing, unboxing e wrapper classes
## Boxing - tipo primitivo para tipo referência
- É o processo de conversão de um objeto tipo valor para um objeto  
	tipo referência compatível
```java
int x = 20;
Object obj = x;
```
![[1. Engenharia de Software/attachments/7ae01196-fb5d-4d20-ba29-90962d2b0b58/Attachments/Untitled.png|Untitled.png]]
## Unboxing - tipo referência para tipo primitivo
- É o processo de conversão de um objeto tipo referência para um  
	objeto tipo valor compatível
```java
int x = 20;
Object obj = x;
int y = (int) obj;
```
![[1. Engenharia de Software/attachments/f0bac583-63e6-4ba8-a3c4-a57e4456b2ab/Attachments/Untitled.png|Untitled.png]]
# Wrapper classes
- São classes equivalentes aos tipos primitivos
- Boxing e unboxing é natural na linguagem
- Uso comum: campos de entidades em sistemas de informação (IMPORTANTE!)  
	• Pois tipos referência (classes) aceitam valor null e usufruem dos recursos OO
![[1. Engenharia de Software/attachments/a4cf4c3d-90ef-46b2-ab3d-86485aa20ef3/Attachments/Untitled.png|Untitled.png]]
# Laço "for each”
- Sintaxe opcional e simplificada para percorrer coleções
```java
for (Tipo apelido : coleção) {
<comando 1>
<comando 2>
}
```
```java
String[] vect = new String[] {"Maria", "Bob", "Alex"};
for (int i=0; i< vect.length; i++) {
		System.out.println(vect[i]);
}
for (String obj : vect) {
		System.out.println(obj);
}
```
# Listas - Parte 1
- Assuntos pendentes:  
	• interfaces  
	• generics  
	• predicados (lambda)
- Tipo List - Declaração, instanciação
- Lista é uma estrutura de dados:  
	• Homogênea (dados do mesmo tipo)  
	• Ordenada (elementos acessados por meio de posições)  
	• Inicia vazia, e seus elementos são alocados sob demanda  
	• Cada elemento ocupa um "nó" (ou nodo) da lista
- Tipo (interface): List
- Classes que implementam: ArrayList, LinkedList, etc.
- Vantagens:  
	• Tamanho variável  
	• Facilidade para se realizar inserções e deleções
- Desvantagens:  
	• Acesso sequencial aos elementos *
  
![[1. Engenharia de Software/attachments/a425ce04-340b-4958-808a-ab944750b84c/Attachments/Untitled.png|Untitled.png]]
# Listas - Parte 2
- Tamanho da lista: size()
- Obter o elemento de uma posição: get(position)
- Inserir elemento na lista: add(obj), add(int, obj)
- Remover elementos da lista: remove(obj), remove(int), removeIf(Predicate)
- Encontrar posição de elemento: indexOf(obj), lastIndexOf(obj)
- Filtrar lista com base em predicado: List<Integer> result = list.stream().filter(x -> x > 4).collect(Collectors.toList());
- Encontrar primeira ocorrência com base em predicado: Integer result = list.stream().filter(x -> x > 4).findFirst().orElse(null);
- Assuntos pendentes:  
	• interfaces  
	• generics  
	• predicados (lambda)
```java
List<String> list = new ArrayList<>();
list.add("Maria");
list.add("Alex");
list.add("Bob");
list.add("Anna");
list.add(2, "Marco");
System.out.println(list.size());
for (String x : list) {
System.out.println(x);
}
System.out.println("---------------------");
list.removeIf(x -> x.charAt(0) == 'M');
for (String x : list) {
System.out.println(x);
}
System.out.println("---------------------");
System.out.println("Index of Bob: " + list.indexOf("Bob"));
System.out.println("Index of Marco: " + list.indexOf("Marco"));
System.out.println("---------------------");
List<String> result = list.stream().filter(x -> x.charAt(0) == 'A').collect(Collectors.toList());
for (String x : result) {
System.out.println(x);
}
System.out.println("---------------------");
String name = list.stream().filter(x -> x.charAt(0) == 'J').findFirst().orElse(null);
System.out.println(name);
```
# Matrizes
- Revisão do conceito de matriz
- Declaração e instanciação
- Acesso aos elementos / como percorrer uma matriz
- Propriedade length
![[1. Engenharia de Software/attachments/a980a624-388d-4311-89b3-1c6a1fc600b5/Attachments/Untitled.png|Untitled.png]]
```java
		int n = sc.nextInt();
		int[][] mat = new int[n][n];
		
		for (int i=0; i<mat.length; i++) {
			for (int j=0; j<mat[i].length; j++) {
				mat[i][j] = sc.nextInt();
			}
		}
```