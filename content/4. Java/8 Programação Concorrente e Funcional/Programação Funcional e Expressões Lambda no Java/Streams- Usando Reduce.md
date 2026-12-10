O **reduce** é uma operação terminal das Streams no Java 8 que permite acumular elementos de uma coleção em um único resultado. Essa operação é inspirada na programação funcional e permite realizar diversas operações, como somas, multiplicações e concatenações, utilizando funções de acumulação. Além disso, o uso do _reduce_ reforça a importância de se utilizar funções associativas, garantindo a correta combinação dos resultados quando executados em paralelo.
---
## Conceitos Básicos
A operação **reduce** transforma uma Stream em um único valor por meio de uma função de acumulação. Em resumo, ela percorre os elementos da Stream, combinando-os de acordo com a função fornecida. Quando a operação não possui valor de identidade, o resultado é envolvido em um `Optional<T>`. Caso haja um valor de identidade, o resultado é retornado diretamente.

> Nota: Para operações em paralelo, a função de acumulação deve ser associativa para garantir que a combinação dos resultados seja correta, independentemente da ordem de execução.
---
## Função de Acumulação
A função de acumulação é o coração do reduce. Ela define como dois elementos serão combinados para gerar um único resultado.
### Soma
Utilizada para somar todos os elementos de uma lista.
```java
Optional<Integer> soma = list.stream()
                             .reduce((n1, n2) -> n1 + n2);
System.out.println(soma.get());
```
Quando usado com valor de identidade, o código fica:
```java
Integer soma2 = list.stream()
                    .reduce(0, (n1, n2) -> n1 + n2);
System.out.println(soma2);
```
### Multiplicação
Utilizada para multiplicar todos os elementos.
```java
Optional<Integer> multiplicacao = list.stream()
                                      .reduce((n1, n2) -> n1 * n2);
System.out.println(multiplicacao.get());
```
Com valor de identidade:
```java
Integer multiplicacao2 = list.stream()
                             .reduce(1, (n1, n2) -> n1 * n2);
System.out.println(multiplicacao2);
```
### Concatenação
É possível concatenar strings utilizando _reduce_. Em Streams de Strings, a função de acumulação une os elementos.
```java
Optional<String> concatenacao = listStr.stream()
                                       .reduce((s1, s2) -> s1.concat(s2));
System.out.println(concatenacao.get());
```
Ou, definindo um valor de identidade (string vazia):
```java
String concatenacao2 = listStr.stream()
                              .reduce("", (s1, s2) -> s1.concat(s2));
System.out.println(concatenacao2);
```
---
## Valor de Identidade
O **valor de identidade** é o valor inicial que, ao ser combinado com qualquer outro elemento da Stream, não altera o resultado final da operação. Por exemplo:
- Para soma: 0
- Para multiplicação: 1
- Para concatenação: ""
- Para encontrar o menor valor com `Math.min`: Pode-se usar um valor apropriado dependendo do contexto
Ao definir um valor de identidade, a operação reduce retorna um valor direto, não um Optional.
---
## Função de Combinação
Em operações paralelas, além da função de acumulação, uma **função de combinação** é necessária para mesclar os resultados parciais. Essa função combina os valores obtidos por diferentes threads.
Um exemplo com _map_ e _combiner_:
```java
String resultado = list.stream()
                       .reduce(
                           "",
                           (n1, n2) -> n1.toString().concat(n2.toString()),
                           (n1, n2) -> n1.concat(n2)
                       );
System.out.println(resultado);
```
Nesse exemplo, o primeiro parâmetro é o valor de identidade, o segundo é a função de acumulação e o terceiro é a função de combinação.
---
## Reduce x Collect
Embora o _reduce_ seja uma operação poderosa para agregar dados, para algumas tarefas, o método **collect** pode ser mais adequado e flexível, principalmente quando o objetivo é transformar a Stream em coleções, mapas ou outros tipos de resultados mais complexos.

> Dica: Use reduce para operações simples de agregação (como soma ou concatenação) e collect para transformar e acumular os dados em coleções customizadas.
---
## Exemplos Práticos
### Exemplo Completo: Soma, Multiplicação e Concatenação
```java
public class Java8_Streams_Reduce {
    public static void main(String[] args) {
        List<Integer> list = Arrays.asList(1,2,3,4,5,6);
        String s = "Inscreva-se no canal e compartilhe esse vídeo!";
        List<String> listStr = Arrays.asList(s.split(" "));
        // Reduce - Soma
        Optional<Integer> soma = list.stream()
                                     .reduce((n1, n2) -> n1 + n2);
        System.out.println("Soma: " + soma.get());
        // Reduce - Multiplicação
        Optional<Integer> multiplicacao = list.stream()
                                              .reduce((n1, n2) -> n1 * n2);
        System.out.println("Multiplicação: " + multiplicacao.get());
        // Reduce - Concatenação
        Optional<String> concatenacao = listStr.stream()
                                               .reduce((s1, s2) -> s1.concat(s2));
        System.out.println("Concatenação: " + concatenacao.get());
        // Usando valor de identidade
        Integer soma2 = list.stream()
                            .reduce(0, (n1, n2) -> n1 + n2);
        System.out.println("Soma com identidade: " + soma2);
        Integer multiplicacao2 = list.stream()
                                     .reduce(1, (n1, n2) -> n1 * n2);
        System.out.println("Multiplicação com identidade: " + multiplicacao2);
        String concatenacao2 = listStr.stream()
                                      .reduce("", (s1, s2) -> s1.concat(s2));
        System.out.println("Concatenação com identidade: " + concatenacao2);
    }
}
```
### Encontrando o Menor Valor com Reduce
Utilizando `DoubleStream` e a função `Math.min`:
```java
OptionalDouble menorValor = DoubleStream.of(1.5, 2.9, 6.7)
                                          .reduce((d1, d2) -> Math.min(d1, d2));
System.out.println("Menor valor: " + menorValor.getAsDouble());
```
### Transformando e Combinando Elementos
Exemplo de redução com _map_ para converter inteiros em strings e depois concatená-los:
```java
Optional<String> resultado = list.stream()
                                 .map(n -> n.toString())
                                 .reduce((n1, n2) -> n1.concat(n2));
System.out.println("Resultado concatenado: " + resultado.get());
```
---
## Considerações Finais
- **Função Associativa:** Para que o reduce funcione corretamente (especialmente em streams paralelas), a função de acumulação precisa ser associativa. Operações como subtração não são associativas e, portanto, podem levar a resultados inesperados.
- **Escolha entre reduce e collect:** Utilize _reduce_ para operações simples e _collect_ quando precisar de maior flexibilidade na agregação ou transformação dos dados.
- **Valor de Identidade:** A escolha correta do valor de identidade é fundamental para evitar resultados errados e garantir que a operação _reduce_ seja segura.
---
Este documento aborda os principais conceitos e exemplos de uso do _reduce_ em Java 8, permitindo que você compreenda e aplique esses conceitos em suas aplicações de programação funcional. Sinta-se à vontade para personalizar e expandir este conteúdo conforme seus estudos evoluam.
Bons estudos!