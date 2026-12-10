### **1. Tipos de Dados por Referência**
No JavaScript, os tipos por referência são coleções de dados mais complexas:
**Objeto**: Uma coleção de pares chave/valor, usada para agrupar dados relacionados111.
```jsx
let aluno = { nome: "Ana", nota: 9.5 };
```
**Array**: Uma lista ordenada de valores.
```jsx
let frutas = ["maçã", "banana", "uva"];
```
**Função**: Um bloco de código reutilizável que executa uma tarefa específica3.
```jsx
function saudacao() {
  console.log("Olá!");
}
```
---
### **2. Verificando o Tipo de um Valor**
Você pode usar o operador
`**typeof**` para verificar o tipo de qualquer valor no JavaScript.
```jsx
console.log(typeof "Oi"); // string
console.log(typeof 42); // number
console.log(typeof true); // boolean
console.log(typeof undefined); // undefined
console.log(typeof {}); // object
```
---
### **3. Conversões de Tipos**
A conversão de tipos pode ser explícita ou implícita.
### **Conversão Explícita (Boa Prática)**
Ocorre quando você **manda o JavaScript mudar o tipo** do dado. Essa é considerada uma boa prática, pois torna o código mais claro e previsível.
- **Exemplo: String para Número**JavaScript
    
	```jsx
	let valor = "42";
	let numero = Number(valor);
	console.log(numero, typeof numero); // Saída: 42 'number'
	```
    
### **Conversão Implícita (Coerção)**
Ocorre quando o JavaScript
**troca o tipo automaticamente**, dependendo da operação6. Essa coerção pode levar a resultados inesperados.
- **Exemplo: Multiplicação**JavaScript
    
	- O JavaScript tenta converter a string para um número antes de multiplicar.
    
	```jsx
	console.log("5" * 2); // Saída: 10 (string -> number)
	```
    
- **Exemplo: Soma com String**JavaScript
    
	- A soma com uma string resulta em concatenação.
    
	```jsx
	console.log("5" + 2); // Saída: "52"
	```