A seguir, um exemplo de documento organizado para sua página do Notion sobre **Criando Streams no Java 8**. Este conteúdo abrange diversas fontes para a criação de streams, como coleções, arrays, métodos utilitários da API de streams, leitura de arquivos, geração de números aleatórios e processamento de expressões regulares.
---
# Criando Streams no Java 8
As Streams são uma poderosa abstração para trabalhar com coleções de dados de forma funcional e declarativa. O Java 8 oferece várias maneiras de criar streams, permitindo que você manipule dados de diversas fontes de forma concisa e eficiente.
---
## Sumário
- [Streams a partir de Coleções](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#streams-a-partir-de-cole%C3%A7%C3%B5es)
- [Streams a partir de Arrays](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#streams-a-partir-de-arrays)
- [Stream.of](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#streamof)
- [IntStream.range](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#intstreamrange)
- [BufferedReader e Files](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#bufferedreader-e-files)
- [Random](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#random)
- [Pattern](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#pattern)
- [Exemplos Práticos](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#exemplos-pr%C3%A1ticos)
- [Considerações Finais](https://chatgpt.com/c/67f174d5-2eac-8013-b510-5a9580cb4417#considera%C3%A7%C3%B5es-finais)
---
## Streams a partir de Coleções
Qualquer coleção do Java pode ser transformada em uma stream utilizando o método `stream()`. Essa abordagem é ideal para processar listas, conjuntos e outras estruturas de dados.
```java
List<Integer> list = Arrays.asList(1, 2, 3, 4);
list.stream().forEach(System.out::println);
```
---
## Streams a partir de Arrays
Arrays também podem ser convertidos em streams com o auxílio do método `Arrays.stream()`. Isso facilita a aplicação de operações funcionais em arrays.
```java
Integer[] intArray = new Integer[] {1, 2, 3, 4};
Arrays.stream(intArray).forEach(System.out::println);
```
---
## Stream.of
O método `Stream.of()` permite criar uma stream a partir de uma sequência de elementos fornecida explicitamente.
```java
Stream.of("Se", "inscreva", "no", "canal", "!")
      .forEach(System.out::println);
```
---
## IntStream.range
Para trabalhar com números inteiros, o `IntStream.range()` cria uma stream de números em um intervalo especificado. Esse método é útil para gerar sequências numéricas.
```java
IntStream.range(15, 20).forEach(System.out::println);
```
---
## BufferedReader e Files
Você pode transformar o conteúdo de um arquivo em uma stream utilizando `BufferedReader.lines()`. Isso permite processar arquivos linha a linha com operações funcionais.
```java
// Usando BufferedReader - lines
File file = new File("streams.txt");
FileReader in = new FileReader(file);
try (BufferedReader br = new BufferedReader(in)) {
    br.lines().forEach(System.out::println);
}
// Usando Files para listar arquivos em um diretório
Path p = Paths.get("");
Files.list(p).forEach(System.out::println);
```
---
## Random
A classe `Random` pode gerar streams infinitas de números aleatórios. Utilize o método `ints()` para criar uma stream de inteiros e limite-a conforme necessário.
```java
new Random().ints()
            .limit(10)
            .forEach(System.out::println);
```
---
## Pattern
A classe `Pattern` pode converter uma string em uma stream através do método `splitAsStream()`. Isso é útil para dividir uma string com base em um padrão regular.
```java
String s = "Deixe um curtir no vídeo!";
Pattern pa = Pattern.compile(" ");
pa.splitAsStream(s).forEach(System.out::println);
```
---
## Exemplos Práticos
### Exemplo Completo
```java
public class CriandoStreams {
    public static void main(String[] args) throws Exception {
        // Collection
        List<Integer> list = Arrays.asList(1, 2, 3, 4);
        System.out.println("Stream de Collection:");
        list.stream().forEach(System.out::println);
        // Arrays
        Integer[] intArray = new Integer[] {1, 2, 3, 4};
        System.out.println("\nStream de Array:");
        Arrays.stream(intArray).forEach(System.out::println);
        // Stream.of
        System.out.println("\nStream.of:");
        Stream.of("Se", "inscreva", "no", "canal", "!")
              .forEach(System.out::println);
        // IntStream.range
        System.out.println("\nIntStream.range:");
        IntStream.range(15, 20).forEach(System.out::println);
        // BufferedReader - lines
        System.out.println("\nBufferedReader - lines:");
        File file = new File("streams.txt");
        FileReader in = new FileReader(file);
        try (BufferedReader br = new BufferedReader(in)) {
            br.lines().forEach(System.out::println);
        }
        // Files.list
        System.out.println("\nFiles.list:");
        Path p = Paths.get(".");
        Files.list(p).forEach(System.out::println);
        // Random.ints
        System.out.println("\nRandom.ints:");
        new Random().ints().limit(10).forEach(System.out::println);
        // Pattern.splitAsStream
        System.out.println("\nPattern.splitAsStream:");
        String s = "Deixe um curtir no vídeo!";
        Pattern pa = Pattern.compile(" ");
        pa.splitAsStream(s).forEach(System.out::println);
    }
}
```
---
## Considerações Finais
- **Diversidade de Fontes:** O Java 8 oferece várias formas de criar streams, permitindo que você trabalhe com dados de coleções, arrays, arquivos e até mesmo expressões regulares.
- **Processamento Funcional:** Ao transformar suas fontes de dados em streams, você pode aplicar uma série de operações funcionais (como map, filter, reduce, etc.) de maneira concisa e legível.
- **Eficiência e Concisão:** O uso de streams promove um código mais limpo e potencialmente mais eficiente, especialmente ao aproveitar operações em paralelo.
---
Este documento cobre os principais métodos para criar streams no Java 8. Use estes exemplos para explorar a API de streams e melhorar a manipulação e o processamento de dados em seus projetos Java.
Bons estudos e boa prática!