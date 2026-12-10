### **Manipulação e Busca**
`**indexOf()**`: Procura o primeiro índice onde um valor (para arrays) ou texto (para strings) aparece1. Se o valor for encontrado, retorna o índice; caso contrário, retorna
```jsx
const frutas = ['maçã', 'banana', 'morango'];
const indice = frutas.indexOf('banana'); // Retorna 1
const naoEncontrado = frutas.indexOf('uva'); // Retorna -1
```
`**includes()**`: Verifica se um valor existe dentro de um array ou string. Retorna`true` ou `false`.
```jsx
const numeros = [1, 2, 3, 4, 5];
const incluiTres = numeros.includes(3); // Retorna true
const incluiDez = numeros.includes(10); // Retorna false
```
`**find()**`: Retorna o valor do primeiro elemento de um array que satisfaz a função de teste fornecida. Se nenhum elemento passar no teste, JavaScript
`undefined` é retornado.
```jsx
const idades = [15, 25, 32, 18];
const maiorDe20 = idades.find(idade => idade > 20); // Retorna 25
const maiorDe50 = idades.find(idade => idade > 50); // Retorna undefined
```
---
### **Criação e Transformação de Arrays**
`**map()**`: Cria um novo array transformando cada item do array original com uma função. Ele não modifica o array de origem e sempre mantém o mesmo tamanho.
```jsx
const precos = [10, 20, 30];
const precosComTaxa = precos.map(preco => preco * 1.1); // Retorna [11, 22, 33]
console.log(precos); // O array original permanece [10, 20, 30]
```
`**filter()**`: Cria um novo array com todos os elementos que passaram no teste implementado pela função fornecida. O novo array é construído com todos os valores para os quais o callback retornou
`true` ou um valor que seja convertido para `true`9.
```jsx
const alunos = ['João', 'Maria', 'Pedro', 'Ana'];
const comecamComA = alunos.filter(aluno => aluno.startsWith('A')); // Retorna ['Ana']
```
`**concat()**`: Retorna um novo array que contém todos os arrays ou valores passados como parâmetro, na ordem em que foram dados.
```jsx
const array1 = [1, 2];
const array2 = [3, 4];
const novoArray = array1.concat(array2); // Retorna [1, 2, 3, 4]
```
---
### **Adição e Remoção de Elementos**
`**push()**`: Adiciona um ou mais elementos no final de um array e retorna o novo comprimento desse array.
```jsx
const lista = ['a', 'b'];
lista.push('c');
console.log(lista); // O array se torna ['a', 'b', 'c']
```
`**pop()**`: Remove o último elemento de um array e retorna esse elemento.
```jsx
const lista = ['a', 'b', 'c'];
const ultimo = lista.pop();
console.log(lista); // O array se torna ['a', 'b']
console.log(ultimo); // Retorna 'c'
```
`**unshift()**`: Adiciona um ou mais elementos no início de um array e retorna o número de elementos (propriedade `length`) atualizado.
```jsx
const lista = ['b', 'c'];
lista.unshift('a');
console.log(lista); // O array se torna ['a', 'b', 'c']
```
`**shift()**`: Remove o primeiro elemento de um array e retorna esse elemento. Este método muda o tamanho do array.
```jsx
const lista = ['a', 'b', 'c'];
const primeiro = lista.shift();
console.log(lista); // O array se torna ['b', 'c']
console.log(primeiro); // Retorna 'a'
```
---
### **Outras Funções Úteis**
`**forEach()**`: Executa uma função para cada item de um array. Ele não retorna um novo array, apenas executa uma ação para cada elemento.
```jsx
const cores = ['vermelho', 'verde', 'azul'];
cores.forEach(cor => {
  console.log(`A cor é: ${cor}`);
});
// Saída no console: "A cor é: vermelho", "A cor é: verde", "A cor é: azul"
```
`**join()**`: Junta todos os itens do array em uma única string, usando um separador entre eles. Não altera o array original.
```jsx
const palavras = ['Olá', 'Mundo', '!'];
const frase = palavras.join(' '); // Retorna a string "Olá Mundo !"
```
`**fill()**`: Preenche todos os valores do array a partir de um índice inicial até um índice final com um valor estático. O intervalo de preenchimento é`[início, fim)`.
```jsx
const array = [1, 2, 3, 4];
array.fill(0, 1, 3); // Preenche o array com 0, começando no índice 1 e terminando no 3
console.log(array); // Retorna [1, 0, 0, 4]
```