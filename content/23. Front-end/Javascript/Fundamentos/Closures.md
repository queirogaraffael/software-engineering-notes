Closures são um conceito fundamental e poderoso em JavaScript. Eles permitem que uma função "lembre" e acesse as variáveis do seu escopo externo, mesmo depois que a função externa já terminou de ser executada.
---
### **Como funcionam?**
Considere o exemplo de uma função `criarContador()`, que possui uma variável local chamada `valor`. Essa função retorna um objeto com vários métodos (`incrementar`, `decrementar`, `resetar`, `pegarValor`).
```jsx
function criarContador() {
  let valor = 0; // Variável privada, só existe dentro da função
  return {
    incrementar: function() {
      valor++;
      console.log(`Valor atual: ${valor}`);
    },
    decrementar: function() {
      valor--;
      console.log(`Valor atual: ${valor}`);
    },
    resetar: function() {
      valor = 0;
      console.log("O contador foi resetado!");
    },
    pegarValor: function() {
      return valor;
    }
  };
}
```
Quando você chama `criarContador()`, um novo escopo é criado, e a variável `valor` é inicializada. Os métodos retornados no objeto, como `incrementar()`, **mantêm uma referência** a essa variável `valor`, mesmo após a execução de `criarContador()` ter sido finalizada.
---
### **Por que isso é um Closure?**
1. A variável `valor` é **inacessível de fora**. Ninguém consegue acessar ou manipular `valor` diretamente, pois ela é uma variável local.
2. Somente os métodos internos (`incrementar`, `decrementar`, `resetar`, `pegarValor`) têm acesso à variável `valor`.
3. Cada vez que você chama a função externa `criarContador()`, um **novo e isolado espaço de memória** é criado. As funções retornadas "lembram" desse espaço, permitindo que o estado (`valor`) seja mantido de forma privada para cada contador.
O resultado é um contador que pode ser manipulado por seus próprios métodos, mas cujo estado interno (o valor) permanece seguro e isolado, agindo como uma variável privada.