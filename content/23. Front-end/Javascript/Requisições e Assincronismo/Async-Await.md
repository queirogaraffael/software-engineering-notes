### O que é uma Promise?
Antes de entender `async/await`, é fundamental saber o que é uma **Promise**.
Uma **Promise** é um objeto que representa a conclusão (ou falha) de uma operação assíncrona e seu valor resultante. Em outras palavras, é um valor que **ainda não está disponível**, mas que estará em algum momento no futuro.
Ela pode estar em três estados:
1. **pending** (pendente) – O estado inicial. A operação ainda está em andamento, esperando pelo resultado.
2. **fulfilled** (resolvida) – A operação foi concluída com sucesso. É nesse momento que você usa o método `.then()`.
3. **rejected** (rejeitada) – A operação falhou. É nesse caso que você usa o método `.catch()`.
---
### O que é `async`?
`async` é uma **palavra-chave** que você coloca antes de uma função para declará-la como assíncrona.
- Uma função `async` **sempre retornará uma Promise**.
- Se você retornar um valor simples, o JavaScript o converterá automaticamente em uma Promise resolvida (`Promise.resolve()`).
### Exemplo:
```jsx
async function teste() {
  return 42;
}
teste().then(v => console.log(v)); // 42
```
No exemplo acima, a função `teste` retorna o número `42`, mas o JavaScript a transforma em `Promise.resolve(42)`, permitindo que você encadeie `.then()`.
---
### O que é `await`?
`await` é uma **palavra-chave** que só pode ser usada **dentro de funções** `**async**`.
- Ela "pausa" a execução da função `async` até que a Promise à sua frente seja resolvida ou rejeitada.
- Isso permite que você escreva código assíncrono que se parece e se comporta de forma síncrona, simplificando a leitura.
### Exemplo:
```jsx
async function exemplo() {
  console.log("Início");
  const resposta = await fetch("https://jsonplaceholder.typicode.com/posts/1");
  const dados = await resposta.json();
  console.log(dados);
  console.log("Fim");
}
exemplo();
```
Sem `await`, você teria que usar o método `.then()` e aninhar as chamadas, o que pode levar a um código menos legível. Com `await`, o fluxo é sequencial e fácil de seguir.
---
### Como `async` e `await` funcionam juntos?
Eles são projetados para trabalhar em conjunto, oferecendo uma sintaxe mais limpa para lidar com operações assíncronas.
- `async` define o contexto assíncrono.
- `await` espera pela resolução de Promises dentro desse contexto.
### Exemplo:
```jsx
async function getNumero() {
  return 7;
}
async function exemplo() {
  const numero = await getNumero(); // espera a Promise de getNumero()
  console.log(numero); // 7
}
```
Aqui, a função `exemplo` chama a função `getNumero` e "espera" que ela retorne a sua Promise resolvida com o valor `7` antes de prosseguir com a próxima linha de código.
---
### Tratamento de erros com `try...catch`
Uma das maiores vantagens de `async/await` é que ele permite usar blocos `**try...catch**` para lidar com erros de forma mais intuitiva, como se o código fosse síncrono.
Se uma Promise for rejeitada, ela será "capturada" pelo bloco `catch`, permitindo que você trate o erro.
### Exemplo:
```jsx
async function buscarDadosInvalidos() {
  try {
    const resposta = await fetch("https://api.exemplo.com/dados-invalidos");
    if (!resposta.ok) {
      throw new Error(`Erro de rede: ${resposta.status}`);
    }
    const dados = await resposta.json();
    console.log(dados);
  } catch (erro) {
    console.error("Ocorreu um erro:", erro);
  }
}
buscarDadosInvalidos();
```
---
### Resumo
- `**async**` e `**await**` são a forma moderna e mais legível de trabalhar com Promises no JavaScript.
- Use `async` para transformar uma função em assíncrona, fazendo-a retornar uma Promise.
- Use `await` para "pausar" a execução do código até que uma Promise seja resolvida.
- Use `**try...catch**` para um tratamento de erros limpo e direto.