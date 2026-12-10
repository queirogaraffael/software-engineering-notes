O principal ponto é:
```
let   → escopo de bloco
const → escopo de bloco
var   → escopo de função
```
A diferença está principalmente em **até onde a variável pode ser acessada**.
---
# 1. `let` — Escopo de bloco
Um **bloco** é delimitado por `{ }`.
Isso acontece em estruturas como:
- `if`
- `for`
- `while`
- `{}`
Exemplo:
```jsx
if (true) {
    let nome = "Raffael";
    console.log(nome);
}
console.log(nome);
```
O primeiro `console.log` funciona porque está dentro do bloco.
O segundo gera erro porque `nome` só existe dentro do bloco:
```
if
{
    let nome
    ↑
    └── existe somente aqui
}
```
---
# 2. `const` — Escopo de bloco
`const` funciona da mesma maneira que `let` em relação ao escopo.
```jsx
if (true) {
    const idade = 27;
    console.log(idade);
}
console.log(idade);
```
A variável `idade` só existe dentro do bloco:
```
if
{
    const idade
    ↑
    └── existe somente aqui
}
```
Portanto:
```
let   → escopo de bloco
const → escopo de bloco
```
---
# 3. `var` — Escopo de função
O `var` possui **escopo de função**.
Isso significa que ele não fica limitado por blocos como `if`, `for` ou `while`.
Exemplo:
```jsx
if (true) {
    var nome = "Raffael";
}
console.log(nome);
```
Nesse caso, o `console.log` consegue acessar `nome`.
Isso acontece porque o `if` cria um bloco, mas **não cria um novo escopo de função**.
```
if
{
    var nome
}
console.log(nome)
       ↑
       │
       └── ainda pode acessar
```
---
# 4. `var` dentro de uma função
Embora `var` ignore blocos, ele fica limitado à função onde foi declarado.
```jsx
function exemplo() {
    var nome = "Raffael";
    console.log(nome);
}
console.log(nome);
```
Dentro da função:
```
function exemplo()
{
    var nome
    ↑
    └── disponível dentro da função
}
```
Fora da função, a variável não está disponível.
---
# 5. Comparação
|Declaração|Escopo|
|---|---|
|`let`|Bloco|
|`const`|Bloco|
|`var`|Função|
### Exemplo visual
```
function
│
├── var
│     ↑
│     └── disponível dentro da função
│
├── if {
│     │
│     ├── let
│     │     ↑
│     │     └── somente dentro do bloco
│     │
│     └── const
│           ↑
│           └── somente dentro do bloco
│
└── ...
```
---
# 6. Para memorizar
A regra principal é:
```
const → bloco
let   → bloco
var   → função
```
Ou, de forma ainda mais simples:

> `**let**` **e** `**const**` **respeitam** `**{ }**`**;** `**var**` **respeita funções.**
Essa diferença de escopo é uma das principais razões pelas quais `let` e `const` substituíram o uso de `var` no JavaScript moderno.