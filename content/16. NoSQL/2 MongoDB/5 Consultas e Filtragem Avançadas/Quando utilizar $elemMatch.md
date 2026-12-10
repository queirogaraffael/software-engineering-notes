## Visão geral
O operador `**$elemMatch**` é utilizado quando precisamos garantir que **múltiplas condições sejam satisfeitas pelo mesmo elemento dentro de um array**.
Porém, ele não é necessário em todos os casos que envolvem arrays.
A necessidade do `$elemMatch` depende principalmente do **tipo de array** e de **como as condições devem ser aplicadas**.
---
# Regra principal
A pergunta que deve ser feita é:

> "As condições precisam ser verdadeiras para o mesmo elemento do array?"
- **Sim** → use `$elemMatch`.
- **Não** → a consulta normal pode ser suficiente.
---
# Caso 1: Array de valores simples
Arrays contendo valores primitivos, como:
- Strings
- Números
- Booleanos
- Datas
normalmente não precisam de `$elemMatch`.
Exemplo:
```jsx
{
   tags: [
      "mongodb",
      "database",
      "nosql"
   ]
}
```
Para verificar se o array contém determinados valores:
```jsx
db.posts.find({
   tags: {
      $all: [
         "mongodb",
         "database"
      ]
   }
})
```
O MongoDB verifica apenas se o array possui esses valores.
Resultado:
```
tags contém "mongodb"
E
tags contém "database"
```
Não existe a necessidade de garantir que os valores pertençam ao mesmo elemento, pois cada item do array é um valor individual.
---
# Caso 2: Array de subdocumentos
Quando o array possui objetos, o cenário muda.
Exemplo:
```jsx
{
   items: [
      {
         name: "laptop",
         price: 1000
      },
      {
         name: "mouse",
         price: 50
      }
   ]
}
```
Agora cada elemento possui múltiplos campos.
---
## Uma única condição
Neste caso, não é necessário utilizar `$elemMatch`.
Exemplo:
```jsx
db.sales.find({
   "items.name": "laptop"
})
```
O MongoDB procura qualquer elemento dentro de `items` onde:
```
name = "laptop"
```
Como existe apenas uma condição, não há risco de combinar elementos diferentes.
---
# Quando `$elemMatch` se torna necessário
Considere:
```jsx
db.sales.find({
   "items.name": "laptop",
   "items.price": { $gt: 800 }
})
```
O MongoDB pode interpretar essas condições separadamente:
```
Existe algum item com name = "laptop"?
→ Sim
Existe algum item com price > 800?
→ Sim
```
Porém, eles podem ser elementos diferentes.
Exemplo:
```jsx
{
   items: [
      {
         name: "laptop",
         price: 500
      },
      {
         name: "mouse",
         price: 1000
      }
   ]
}
```
Temos:
```
laptop → preço 500
mouse  → preço 1000
```
As duas condições existem no array, mas nenhum item satisfaz ambas.
---
# Solução com `$elemMatch`
Para garantir que o mesmo elemento cumpra todas as condições:
```jsx
db.sales.find({
   items: {
      $elemMatch: {
         name: "laptop",
         price: {
            $gt: 800
         }
      }
   }
})
```
Agora o MongoDB procura um único elemento:
```jsx
{
   name: "laptop",
   price: 1000
}
```
Que satisfaça:
```
name = "laptop"
E
price > 800
```
---
# Comparação prática
## Sem `$elemMatch`
```jsx
{
   "items.name": "laptop",
   "items.price": { $gt: 800 }
}
```
Significado:
```
Existe algum item com nome laptop
E
existe algum item com preço maior que 800
```
As condições podem estar em objetos diferentes.
---
## Com `$elemMatch`
```jsx
{
   items: {
      $elemMatch: {
         name: "laptop",
         price: { $gt: 800 }
      }
   }
}
```
Significado:
```
Existe um único item que possui:
name = laptop
e
price > 800
```
---
# Relação com índices
Arrays de subdocumentos podem utilizar **multikey indexes**.
Exemplo:
```jsx
db.sales.createIndex({
   "items.name": 1,
   "items.price": 1
})
```
Com `$elemMatch`, o MongoDB consegue entender que os campos indexados pertencem ao mesmo elemento do array.
Isso evita interpretações incorretas em consultas que possuem múltiplas condições.
---
# Resumo
|Situação|Precisa de `$elemMatch`?|
|---|---|
|Array de strings/números|Normalmente não|
|Procurar valores em array simples|Usar operadores como `$in` ou `$all`|
|Array de subdocumentos com uma condição|Normalmente não|
|Array de subdocumentos com múltiplas condições no mesmo objeto|Sim|
|Garantir que condições pertençam ao mesmo elemento|Sim|
---
# Regra para certificações e entrevistas
Sempre analise desta forma:
```
Tenho um array?
        |
        ↓
Possui subdocumentos?
        |
        ↓
Tenho múltiplas condições?
        |
        ↓
Elas precisam estar no mesmo elemento?
        |
        ↓
Sim → $elemMatch
```
A essência do `$elemMatch` é:

> Garantir que múltiplas condições sejam avaliadas sobre o mesmo elemento de um array.