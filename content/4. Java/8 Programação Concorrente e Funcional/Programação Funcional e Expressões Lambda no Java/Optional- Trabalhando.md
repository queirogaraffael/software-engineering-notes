O **Optional** é uma classe introdutória no Java 8 que facilita o tratamento de valores nulos, promovendo um estilo de programação mais funcional e seguro. Ele permite que você evite o famoso _NullPointerException_ e torne seu código mais legível e expressivo.
---
## Criando Optional
### of
O método `Optional.of(T value)` cria um Optional não vazio a partir de um valor não nulo.
**Atenção:** Se o valor passado for `null`, ele lançará uma exceção `NullPointerException`.
```java
Optional<Integer> numero = Optional.of(10);
```
### empty
Utilize `Optional.empty()` para criar um Optional vazio. Essa é a forma recomendada quando você deseja explicitamente representar a ausência de valor.
```java
Optional<Integer> numero = Optional.empty();
```
### ofNullable
O método `Optional.ofNullable(T value)` é utilizado para criar um Optional que pode ser vazio se o valor for `null`.
Isso evita a necessidade de verificações adicionais, encapsulando a lógica de nulos de forma segura.
```java
Optional<Integer> numero = Optional.ofNullable(valorQuePodeSerNulo);
```
---
## Usando Optional
### isPresent
O método `isPresent()` verifica se existe um valor presente no Optional. Retorna `true` se o valor estiver presente, caso contrário, `false`.
```java
Optional<Integer> numero = converteEmNumero("1");
System.out.println(numero.isPresent());
```
### get
O método `get()` retorna o valor encapsulado no Optional.
**Cuidado:** Deve ser chamado apenas se tiver certeza que o valor está presente, caso contrário, lançará uma exceção `NoSuchElementException`.
```java
Integer valor = numero.get();
```
### ifPresent
O método `ifPresent(Consumer<? super T> consumer)` executa uma ação se o valor estiver presente, eliminando a necessidade de verificações explícitas de nulo.
```java
converteEmNumero("1").ifPresent(n -> System.out.println(n));
```
Também é possível utilizar referência de método:
```java
converteEmNumero("1").ifPresent(System.out::println);
```
### orElse
O método `orElse(T other)` retorna o valor presente ou um valor padrão caso o Optional esteja vazio.
```java
Integer numero = converteEmNumero("Inscreva-se!").orElse(2);
System.out.println(numero);
```
### orElseGet
Semelhante ao `orElse`, porém recebe um _Supplier_ que só é executado se o Optional estiver vazio. Ideal para operações custosas.
```java
Integer numero = converteEmNumero("Inscreva-se!")
                     .orElseGet(() -> operacaoPesada());
System.out.println(numero);
```
### orElseThrow
Retorna o valor presente ou lança uma exceção customizada se estiver vazio. É útil para falhas críticas onde a ausência de um valor não é aceitável.
```java
Integer numero = converteEmNumero("1")
                     .orElseThrow(() -> new NullPointerException("Valor Vazio."));
System.out.println(numero);
```
---
## Optional para Tipos Primitivos
Para evitar o _boxing_ desnecessário, Java oferece classes opcionais específicas para tipos primitivos, como `OptionalInt`, `OptionalDouble` e `OptionalLong`.
```java
public static OptionalInt converteEmNumero(String numeroStr) {
    try {
        int integer = Integer.parseInt(numeroStr);
        return OptionalInt.of(integer);
    } catch (Exception e) {
        return OptionalInt.empty();
    }
}
```
Uso:
```java
int numero = converteEmNumero("1")
                  .orElseThrow(() -> new NullPointerException("Valor Vazio."));
System.out.println(numero);
```
---
## Exemplos e Boas Práticas
### Exemplo Completo com Tratamento de Exceção
Um exemplo de conversão segura de uma `String` para um `Integer` utilizando Optional:
```java
public class Java8_Optional {
    public static void main(String[] args) {
        String s = "Inscreva-se no canal!";
        Optional<Integer> numero = converteEmNumero(s);
        System.out.println(numero);
    }
    public static Optional<Integer> converteEmNumero(String numeroStr) {
        try {
            Integer integer = Integer.valueOf(numeroStr);
            return Optional.of(integer);
        } catch (Exception e) {
            return Optional.empty();
        }
    }
}
```
### Usando ifPresent para Operações Condicionais
Utilize `ifPresent` para executar operações apenas quando o valor existe:
```java
public class Java8_Optional {
    public static void main(String[] args) {
        String s = "Inscreva-se!";
        Optional<Integer> numero = converteEmNumero(s);
        numero.ifPresent(n -> System.out.println(n));
    }
    public static Optional<Integer> converteEmNumero(String numeroStr) {
        try {
            Integer integer = Integer.valueOf(numeroStr);
            return Optional.of(integer);
        } catch (Exception e) {
            return Optional.empty();
        }
    }
}
```
### Encadeamento com Streams e Optional
Exemplo de uso do Optional com Streams:
```java
Optional<Integer> numero = Stream.of(1, 2, 3).findFirst();
numero.ifPresent(System.out::println);
```
---
## Considerações Finais
- **Evite retornos nulos:** Sempre retorne um Optional (vazio ou não) em vez de `null`. Isso promove um código mais seguro e alinhado com a filosofia da programação funcional.
- **Leia a documentação:** O Optional possui métodos adicionais que podem facilitar ainda mais o tratamento de valores nulos e a composição de operações.
- **Não abuse do get():** Prefira métodos como `ifPresent`, `orElse` e `orElseGet` para evitar exceções desnecessárias.
---