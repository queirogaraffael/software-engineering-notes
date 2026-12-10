O Java 8 trouxe diversas melhorias para as APIs de Collections e Map, permitindo operações mais funcionais e concisas. Entre esses métodos, destacam-se:
- **forEach** – para iteração sobre elementos;
- **removeIf** – para remoção condicional de elementos;
- **replaceAll** – para atualizar todos os elementos;
- **compute, merge, forEach e replaceAll (em Map)** – para operações avançadas sobre mapas.
---
## Métodos em Collections
### forEach
O método `forEach` permite iterar sobre cada elemento da coleção utilizando uma expressão lambda ou _method reference_.
**Exemplo com List:**
```java
List<String> nomes = Arrays.asList("Ana", "Bruno", "Carlos");
nomes.forEach(nome -> System.out.println(nome));
// Ou utilizando method reference:
nomes.forEach(System.out::println);
```
### removeIf
`removeIf` remove todos os elementos da coleção que satisfazem um predicado.
**Exemplo:**
```java
List<Integer> numeros = new ArrayList<>(Arrays.asList(1, 2, 3, 4, 5));
numeros.removeIf(n -> n % 2 == 0); // Remove números pares
System.out.println(numeros); // Saída: [1, 3, 5]
```
### replaceAll
`replaceAll` substitui cada elemento da coleção pelo resultado de uma função unária aplicada a esse elemento.
**Exemplo:**
```java
List<String> palavras = new ArrayList<>(Arrays.asList("java", "python", "c++"));
palavras.replaceAll(p -> p.toUpperCase());
System.out.println(palavras); // Saída: [JAVA, PYTHON, C++]
```
---
## Métodos em Map
O Java 8 também enriqueceu a interface Map com métodos que permitem operações diretas sobre chaves e valores.
### compute
O método `compute` permite calcular e atualizar o valor associado a uma chave com base na sua presença no mapa.
**Exemplo:**
```java
Map<String, Integer> map = new HashMap<>();
map.put("a", 1);
map.compute("a", (k, v) -> v == null ? 1 : v + 10);
System.out.println(map); // Saída: {a=11}
```
### forEach
Em Map, o `forEach` itera sobre cada entrada do mapa.
**Exemplo:**
```java
map.forEach((chave, valor) -> System.out.println(chave + ": " + valor));
```
### merge
O método `merge` permite combinar um valor existente com um novo valor usando uma função de mesclagem, ou adicionar o valor caso a chave não exista.
**Exemplo:**
```java
Map<String, Integer> frequencia = new HashMap<>();
frequencia.put("Java", 1);
frequencia.merge("Java", 1, Integer::sum); // Incrementa a contagem
System.out.println(frequencia); // Saída: {Java=2}
```
### replaceAll
`replaceAll` atualiza todos os valores do mapa aplicando uma função à cada par chave-valor.
**Exemplo:**
```java
Map<String, Integer> pontuacoes = new HashMap<>();
pontuacoes.put("Alice", 50);
pontuacoes.put("Bob", 70);
pontuacoes.replaceAll((k, v) -> v + 10);
System.out.println(pontuacoes); // Saída: {Alice=60, Bob=80}
```
---
## Considerações Finais
- **Código mais conciso:** Esses métodos eliminam a necessidade de loops explícitos e ajudam a evitar erros comuns, como modificações indevidas em iterações.
- **Programação funcional:** Ao adotar lambdas e _method references_, o código se torna mais legível e declarativo.
- **Uso em paralelo:** Em conjunto com a API de Streams, esses métodos podem ser aproveitados para operações em coleções de forma eficiente.
---
Este documento apresenta os novos métodos adicionados às Collections e Maps no Java 8, demonstrando como essas melhorias facilitam o desenvolvimento de aplicações mais modernas e funcionais. Explore esses recursos para escrever um código mais limpo e expressivo!
Bons estudos e boa prática!