As funções _lambda_ foram introduzidas no Java 8, permitindo que você escreva código de forma mais concisa e funcional. Elas ajudam a reduzir a verbosidade do código, principalmente ao utilizar a API de Streams e interfaces funcionais. A seguir, veremos os principais aspectos da sintaxe das lambdas e suas variações.
---
## Sumário
- [Conceitos Básicos](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a804f9abdda587d75e0b8#conceitos-b%C3%A1sicos)
- [Sintaxe das Lambdas](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a804f9abdda587d75e0b8#sintaxe-das-lambdas)
	- [Uso de Parênteses e Tipos](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a804f9abdda587d75e0b8#uso-de-par%C3%AAnteses-e-tipos)
	- [Lambda com um Único Argumento](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a804f9abdda587d75e0b8#lambda-com-um-%C3%BAnico-argumento)
	- [Lambda Sem Argumentos](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a804f9abdda587d75e0b8#lambda-sem-argumentos)
	- [Expressões Simples vs. Blocos de Código](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a804f9abdda587d75e0b8#express%C3%B5es-simples-vs-blocos-de-c%C3%B3digo)
- [Exemplos Práticos](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a804f9abdda587d75e0b8#exemplos-pr%C3%A1ticos)
- [Considerações Finais](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a804f9abdda587d75e0b8#considera%C3%A7%C3%B5es-finais)
---
## Conceitos Básicos
Uma função lambda é uma forma de representar uma implementação concisa de uma interface funcional (uma interface com apenas um método abstrato). A sintaxe básica é:
```java
(parâmetros) -> expressão
```
ou
```java
(parâmetros) -> { bloco de código }
```
---
## Sintaxe das Lambdas
### Uso de Parênteses e Tipos
- **Parênteses obrigatórios quando há mais de um argumento:**
    
	```java
	(a, b) -> a + b
	```
    
- **Tipos explícitos ou implícitos:**
    
	Você pode declarar os tipos dos parâmetros ou deixar que o compilador os infira.
    
	_Exemplo com tipo explícito:_
    
	```java
	(int n) -> n % 2 == 0
	```
    
	_Exemplo com tipo implícito:_
    
	```java
	n -> n % 2 == 0
	```
    
### Lambda com um Único Argumento
Quando há apenas um argumento, os parênteses podem ser omitidos se não houver ambiguidade.
```java
n -> n % 2 == 0
```
Porém, se você quiser declarar o tipo explicitamente, os parênteses são necessários:
```java
(int n) -> n % 2 == 0
```
### Lambda Sem Argumentos
Para funções sem argumentos, os parênteses vazios são obrigatórios:
```java
() -> System.out.println("Se inscreva no canal!")
```
### Expressões Simples vs. Blocos de Código
- **Expressão simples:**
    
	Quando a lambda contém apenas uma expressão, o resultado dessa expressão é retornado automaticamente (sem necessidade de usar a palavra-chave `return` ou chaves).
    
	```java
	n -> n * 2
	```
    
- **Bloco de código:**
    
	Quando a lambda contém mais de uma expressão ou uma lógica mais complexa, você deve usar chaves e, se necessário, a instrução `return`.
    
	```java
	n -> {
	    System.out.println("Processando: " + n);
	    return n * 2;
	}
	```
    
---
## Exemplos Práticos
### Exemplo 1: Uso com Expressão Simples
Filtrando números pares com lambda usando expressão simples e tipo implícito:
```java
IntStream.range(0, 5)
         .filter(n -> n % 2 == 0)
         .forEach(System.out::println);
```
### Exemplo 2: Uso com Bloco de Código e Chaves
Filtrando números pares e exibindo uma mensagem, utilizando bloco de código:
```java
IntStream.range(0, 5)
         .filter(n -> {
             System.out.println("Se inscreva no canal!");
             return n % 2 == 0;
         })
         .forEach(n -> System.out.println(n));
```
### Exemplo 3: Lambda Sem Argumentos
Criando um `Runnable` com uma lambda sem argumentos:
```java
Runnable runnable = () -> System.out.println("Se inscreva no canal!");
runnable.run();
```
### Exemplo 4: Lambda com Parâmetro com Tipo Explícito
Utilizando tipo explícito em uma função lambda:
```java
IntStream.range(0, 5)
         .filter((int n) -> n % 2 == 0)
         .forEach(System.out::println);
```
### Exemplo 5: Lambda em Operações de Redução
Utilizando lambda para somar valores com _reduce_:
```java
IntStream.range(0, 5)
         .filter((int n) -> n % 2 == 0)
         .reduce((n1, n2) -> n1 + n2)
         .ifPresent(System.out::println);
```
---
## Considerações Finais
- **Clareza e Concisão:** Lambdas ajudam a escrever código mais direto e legível, mas evite usá-las em blocos de código muito longos, pois podem prejudicar a clareza.
- **Inferência de Tipo:** O compilador do Java geralmente consegue inferir os tipos dos parâmetros, o que reduz a verbosidade.
- **Uso de Chaves:** Use chaves quando precisar de múltiplas expressões ou lógica mais complexa, lembrando de utilizar `return` se for necessário retornar um valor.