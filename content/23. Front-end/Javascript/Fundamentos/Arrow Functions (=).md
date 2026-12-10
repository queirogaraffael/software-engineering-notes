### O que são Arrow Functions?
As **Arrow Functions**, ou "funções de seta", são uma forma mais curta e concisa de escrever funções em JavaScript. Elas foram introduzidas no **ES6 (2015)** e se tornaram um padrão na linguagem, especialmente para callbacks e funções anônimas.
Em vez de usar a palavra-chave `function`, você usa uma "setinha" `=>`.
### Exemplo de Comparação:
|   |   |
|---|---|
|Função Normal (Antes do ES6)|Arrow Function (Depois do ES6)|
|`javascript<br>function somar(a, b) {<br> return a + b;<br>}<br>`|`javascript<br>const somar = (a, b) => {<br> return a + b;<br>};<br>`|
---
### Sintaxe em Detalhes
A sintaxe de uma arrow function pode ser simplificada dependendo do número de parâmetros e do corpo da função.
### 1. Quando há um único parâmetro:
Você pode **omitir os parênteses** `()` para deixar o código ainda mais curto.
```jsx
// Exemplo:
const dobrar = numero => {
  return numero * 2;
};
```
### 2. Quando há zero ou mais de um parâmetro:
Os parênteses são **obrigatórios**.
```jsx
// Zero parâmetros:
const saudacao = () => {
  return "Olá!";
};
// Vários parâmetros:
const somar = (a, b) => {
  return a + b;
};
```
### 3. Retorno Implícito (Implicit Return)
Se sua função tiver apenas **uma única linha de retorno**, você pode **omitir as chaves** `**{}**` **e a palavra-chave** `**return**`. O valor da expressão será retornado automaticamente.
```jsx
const somar = (a, b) => a + b;
```
Este é o formato mais conciso e popular de arrow functions.
---
### Principais Diferenças e Vantagens
Além da sintaxe mais curta, as arrow functions têm diferenças cruciais de comportamento em relação às funções normais.
### 1. O `this` Léxico
Esta é a diferença mais importante. Arrow functions **não têm seu próprio valor de** `**this**`. Em vez disso, elas herdam o `this` do contexto (escopo) em que foram criadas. Isso resolve um problema comum em JavaScript onde o `this` mudava de valor dentro de callbacks.
```jsx
const usuario = {
  nome: 'Alice',
  saudar: function() {
    // A função normal tem seu próprio 'this' (referencia 'usuario')
    setTimeout(function() {
      // O 'this' aqui é global (window) ou undefined no modo estrito
      console.log('Olá, ' + this.nome); // 'Olá, ' + undefined
    }, 1000);
    // Arrow function herda o 'this' de 'saudar', que é 'usuario'
    setTimeout(() => {
      console.log('Olá, ' + this.nome); // 'Olá, Alice'
    }, 1000);
  }
};
```
### 2. Ausência de `arguments`
Arrow functions **não possuem o objeto** `**arguments**` (que contém todos os argumentos passados para a função). Para acessar argumentos, você deve usar o operador de "rest parameters" (`...`).
```jsx
const mostrarArgs = (...args) => console.log(args);
mostrarArgs(1, 2, 3); // [1, 2, 3]
```
### 3. Não podem ser construtores
Arrow functions não podem ser usadas como construtores com a palavra-chave `new` e, portanto, não possuem a propriedade `prototype`. Tentar usá-las como construtores resultará em um erro.