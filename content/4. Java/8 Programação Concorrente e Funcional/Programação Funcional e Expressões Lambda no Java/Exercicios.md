### **1. Introdução à Programação Funcional e Expressões Lambda**
1. Crie uma função lambda que receba um número inteiro e retorne seu quadrado.
2. Escreva uma expressão lambda que concatene duas strings.
3. Utilize uma função lambda para calcular a soma de dois números.
### **2. Refatorando Loops com Streams**
1. Dado um `List<Integer>`, use `stream` para dobrar os valores de todos os elementos.
2. Com uma lista de nomes, utilize `stream` para exibir apenas os nomes que começam com a letra "A".
3. Dado um `List<String>`, transforme todas as strings em maiúsculas utilizando `stream`.
### **3. Optional: Trabalhando com Valores Opcionais**
1. Crie um `Optional<String>` e verifique se um valor está presente.
2. Utilize `Optional` para fornecer um valor padrão caso o valor seja `null`.
3. Transforme um `Optional<Integer>` aplicando uma função que dobra o número, se ele existir.
### **4. Streams: Usando Reduce para Agregação de Dados**
1. Dado um `List<Integer>`, utilize `reduce` para calcular a soma de todos os elementos.
2. Usando `reduce`, encontre o maior número em uma lista de inteiros.
3. Com uma lista de strings, use `reduce` para concatenar todas em uma única string separada por vírgulas.
### **5. Collect: Transformando Streams em Coleções**
1. Dado um `List<Integer>`, filtre os números pares e colete-os em uma nova lista.
2. Transforme um `List<String>` em um `Set<String>` removendo duplicatas usando `collect`.
3. Dado um `Map<String, Integer>`, filtre apenas os valores maiores que 10 e colete o resultado em um novo `Map`.
### **6. Expressões Lambda no Java 8: Fundamentos e Exemplos**
1. Crie uma função lambda que inverta uma string.
2. Implemente uma expressão lambda que multiplique dois números de ponto flutuante.
3. Crie uma lista de números e use `removeIf` com uma expressão lambda para remover os números negativos.
### **7. Method Reference: Referências a Métodos**
1. Utilize method reference para converter uma lista de strings em maiúsculas.
2. Reescreva uma operação de soma utilizando method reference em vez de lambda.
3. Crie uma classe com um método estático e utilize method reference para invocá-lo a partir de um `stream`.
### **8. Interfaces Funcionais: Criando e Utilizando**
1. Crie uma interface funcional que recebe dois inteiros e retorna um booleano indicando se o primeiro é maior que o segundo.
2. Implemente uma interface funcional para calcular a potência de um número.
3. Crie uma interface funcional que aceite uma string e retorne o número de caracteres.
### **9. Criando Streams: Diferentes Formas de Gerar Fluxos de Dados**
1. Crie um `Stream` a partir de uma matriz de inteiros.
2. Gere um `Stream` infinito de números ímpares e exiba os 10 primeiros.
3. Utilize `Stream.of` para criar um fluxo de strings e exibir cada elemento.
### **10. Novos Métodos da Interface Collection no Java 8**
1. Utilize `forEach` para imprimir todos os elementos de uma lista.
2. Utilize `removeIf` para remover elementos menores que 5 de uma lista de inteiros.
3. Dado um `Map<String, Integer>`, utilize `computeIfPresent` para dobrar o valor de uma chave específica.