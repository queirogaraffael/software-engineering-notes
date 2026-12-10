As _Method References_ (referências a métodos) são uma forma concisa de expressar lambdas que executam apenas a chamada de um método. Elas melhoram a legibilidade do código, evitando a repetição de parâmetros e facilitando a reutilização de métodos já existentes.
---
## Sumário
- [Conceitos Básicos](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a809f8d47dbb27949a474#conceitos-b%C3%A1sicos)
- [Tipos de Method Reference](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a809f8d47dbb27949a474#tipos-de-method-reference)
	- [Métodos Estáticos](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a809f8d47dbb27949a474#m%C3%A9todos-est%C3%A1ticos)
	- [Construtores](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a809f8d47dbb27949a474#construtores)
	- [Referência a Métodos de Várias Instâncias](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a809f8d47dbb27949a474#refer%C3%AAncia-a-m%C3%A9todos-de-v%C3%A1rias-inst%C3%A2ncias)
	- [Referência a Métodos de Uma Única Instância](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a809f8d47dbb27949a474#refer%C3%AAncia-a-m%C3%A9todos-de-uma-%C3%BAnica-inst%C3%A2ncia)
- [Exemplos Práticos](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a809f8d47dbb27949a474#exemplos-pr%C3%A1ticos)
- [Considerações Finais](https://www.notion.so/raffaelqueiroga/Method-Reference-1cc4a077442a809f8d47dbb27949a474#considera%C3%A7%C3%B5es-finais)
---
## Conceitos Básicos
Uma _Method Reference_ é uma forma abreviada de expressar uma lambda que apenas invoca um método. Ela pode ser usada para métodos estáticos, de instância e de construtores. A sintaxe básica é:
```java
// Referência a método estático
Classe::metodoEstatico
// Referência a método de instância de um objeto específico
objeto::metodo
// Referência a método de instância de um tipo arbitrário
Classe::metodoDeInstancia
// Referência a um construtor
Classe::new
```
---
## Tipos de Method Reference
### Métodos Estáticos
Para chamar um método estático de forma concisa, use a referência ao método da seguinte forma:
```java
list.stream()
    .map(Java8_MethodReference::multipliquePorDois)
    .forEach(System.out::println);
```
**Exemplo de método estático:**
```java
private static Integer multipliquePorDois(Integer i) {
    return i * 2;
}
```
### Construtores
É possível referenciar o construtor de uma classe para criar novas instâncias de forma simplificada:
```java
list.stream()
    .map(BigDecimal::new)
    .forEach(System.out::println);
```
Nesse exemplo, para cada elemento da lista, o construtor de `BigDecimal` é invocado.
### Referência a Métodos de Várias Instâncias
Quando cada elemento da Stream precisa chamar um método de instância, você pode referenciar o método diretamente. Por exemplo, converter um `Integer` em `Double`:
```java
list.stream()
    .map(Integer::doubleValue)
    .forEach(System.out::println);
```
Aqui, o método `doubleValue` é chamado em cada instância de `Integer`.
### Referência a Métodos de Uma Única Instância
Em alguns casos, você pode querer utilizar um método de uma instância única. Por exemplo, utilizando um objeto `BigDecimal` para multiplicar outros objetos:
```java
BigDecimal dois = new BigDecimal(2);
list.stream()
    .map(BigDecimal::new)
    .map(dois::multiply)
    .forEach(System.out::println);
```
Nesse caso, o método `multiply` do objeto `dois` é aplicado a cada `BigDecimal` criado a partir dos elementos da lista.
---
## Exemplos Práticos
### Exemplo 1: Comparação entre Lambda e Method Reference
**Sem Method Reference:**
```java
list.stream()
    .forEach(n -> System.out.println(n));
```
**Com Method Reference:**
```java
list.stream()
    .forEach(System.out::println);
```
### Exemplo 2: Utilizando Métodos Estáticos
```java
list.stream()
    .map(n -> multipliquePorDois(n)) // lambda
    .forEach(System.out::println);
list.stream()
    .map(Java8_MethodReference::multipliquePorDois) // method reference
    .forEach(System.out::println);
```
### Exemplo 3: Referência a Construtores
```java
list.stream()
    .map(n -> new BigDecimal(n)) // lambda
    .forEach(System.out::println);
list.stream()
    .map(BigDecimal::new) // method reference
    .forEach(System.out::println);
```
### Exemplo 4: Referência a Métodos de Uma Única Instância
```java
BigDecimal dois = new BigDecimal(2);
list.stream()
    .map(BigDecimal::new)
    .map(b -> dois.multiply(b)) // lambda
    .forEach(System.out::println);
list.stream()
    .map(BigDecimal::new)
    .map(dois::multiply) // method reference
    .forEach(System.out::println);
```
---
## Considerações Finais
- **Clareza:** _Method References_ deixam o código mais legível ao eliminar a necessidade de declarar parâmetros desnecessários.
- **Concisão:** Ao usar referências, o código se torna mais conciso e expressa claramente a intenção de chamar um método.
- **Flexibilidade:** Você pode referenciar métodos estáticos, de instância (tanto de objetos específicos quanto de tipos arbitrários) e construtores, permitindo uma ampla gama de aplicações em APIs de Streams e outros contextos.