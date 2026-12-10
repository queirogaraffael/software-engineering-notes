O`**for...of**` é uma forma moderna e simples de percorrer arrays e outras estruturas de dados iteráveis em JavaScript. Com ele, você não precisa se preocupar com índices ou com condições de parada.
---
### **Exemplo Prático**
O loop `**for...of**` itera diretamente sobre os valores dos elementos. No exemplo abaixo, ele percorre cada string dentro do array `frutas` e as exibe no console.
```jsx
// Lista de frutas
const frutas = [
  "Maçã",
  "Banana",
  "Morango",
  "Uva"
];
// O loop passa por cada 'fruta' no array 'frutas'
for (const fruta of frutas) {
  console.log(`Eu gosto de ${fruta}`);
}
```
### **Resultado no Console**
```jsx
Eu gosto de Maçã
Eu gosto de Banana
Eu gosto de Morango
Eu gosto de Uva
```