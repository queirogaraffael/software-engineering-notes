## Visão geral
O operador `**$elemMatch**` é utilizado para consultar documentos que possuem **arrays contendo pelo menos um elemento que satisfaça múltiplas condições simultaneamente**.
Ele é especialmente importante quando trabalhamos com **arrays de documentos embutidos (embedded documents)**, pois garante que todas as condições sejam avaliadas sobre o **mesmo elemento do array**.
---
# Problema que o `$elemMatch` resolve
Considere a seguinte coleção:
```jsx
{
   _id: 1,
   name: "João",
   scores: [
      { subject: "Math", grade: 90 },
      { subject: "English", grade: 70 }
   ]
}
```
Queremos encontrar alunos que possuem uma nota de **Math maior que 80**.
---
## Usando `$elemMatch`
Consulta:
```jsx
db.students.find({
   scores: {
      $elemMatch: {
         subject: "Math",
         grade: { $gt: 80 }
      }
   }
})
```
Resultado:
```jsx
{
   _id: 1,
   name: "João",
   scores: [
      { subject: "Math", grade: 90 },
      { subject: "English", grade: 70 }
   ]
}
```
O MongoDB verifica se existe **um único elemento dentro do array** `**scores**` que satisfaça todas as condições:
```
subject = "Math"
grade > 80
```
O elemento:
```jsx
{ subject: "Math", grade: 90 }
```
atende às duas regras, então o documento é retornado.
---
# Problema sem `$elemMatch`
Considere:
```jsx
{
   _id: 2,
   scores: [
      { subject: "Math", grade: 60 },
      { subject: "English", grade: 90 }
   ]
}
```
Consulta:
```jsx
db.students.find({
   "scores.subject": "Math",
   "scores.grade": { $gt: 80 }
})
```
Esse documento também seria retornado.
Por quê?
O MongoDB avalia as condições separadamente:
```
Existe algum elemento com subject = "Math"?
→ Sim
Existe algum elemento com grade > 80?
→ Sim
```
Porém, as condições estão em elementos diferentes:
```jsx
{ subject: "Math", grade: 60 }
{ subject: "English", grade: 90 }
```
Nenhum elemento possui:
```
subject = "Math"
E
grade > 80
```
ao mesmo tempo.
---
# Comparação: com e sem `$elemMatch`
## Sem `$elemMatch`
```jsx
{
   "scores.subject": "Math",
   "scores.grade": { $gt: 80 }
}
```
Significado:
```
Existe algum elemento com subject = Math
E
existe algum elemento com grade > 80
```
As condições podem estar em elementos diferentes.
---
## Com `$elemMatch`
```jsx
{
   scores: {
      $elemMatch: {
         subject: "Math",
         grade: { $gt: 80 }
      }
   }
}
```
Significado:
```
Existe um mesmo elemento do array
que possui subject = Math
e grade > 80
```
---
# `$elemMatch` em arrays simples
O operador também funciona com arrays de valores simples.
Documento:
```jsx
{
   _id: 1,
   numbers: [10, 20, 30, 40]
}
```
Consulta:
```jsx
db.collection.find({
   numbers: {
      $elemMatch: {
         $gt: 15,
         $lt: 35
      }
   }
})
```
Resultado:
```
Documento encontrado
```
Porque existem elementos que satisfazem as duas condições:
```
20 > 15 e 20 < 35
30 > 15 e 30 < 35
```
O elemento individual precisa atender ambas as regras.
---
# Uso na Aggregation Pipeline
Dentro de um estágio `$match`, o `$elemMatch` pode ser utilizado para filtrar documentos.
Exemplo:
```jsx
db.orders.aggregate([
   {
      $match: {
         items: {
            $elemMatch: {
               quantity: { $gte: 5 },
               price: { $gt: 100 }
            }
         }
      }
   }
])
```
Esse filtro retorna pedidos que possuem pelo menos um item contendo:
```
quantity >= 5
```
e:
```
price > 100
```
no mesmo objeto do array.
Exemplo de documento válido:
```jsx
{
   items: [
      {
         quantity: 10,
         price: 150
      }
   ]
}
```
---
# Relação com índices
Arrays criam **multikey indexes** no MongoDB.
Exemplo:
```jsx
db.students.createIndex({
   "scores.subject": 1,
   "scores.grade": 1
})
```
Esse índice permite indexar campos internos de elementos de arrays.
Quando uma consulta utiliza:
```jsx
{
   scores: {
      $elemMatch: {
         subject: "Math",
         grade: { $gt: 80 }
      }
   }
}
```
o MongoDB consegue entender que os campos pertencem ao **mesmo elemento do array**, permitindo uma utilização mais eficiente do índice.
---
# Regra prática
Use `$elemMatch` quando:
- O campo consultado é um **array**.
- O array contém **documentos ou valores**.
- Existem **duas ou mais condições**.
- Todas as condições precisam ser verdadeiras para o **mesmo elemento do array**.
---
# Exemplo mental
Documento:
```jsx
{
   tags: [
      { name: "java", level: 3 },
      { name: "mongodb", level: 5 }
   ]
}
```
Consulta:
```jsx
{
   tags: {
      $elemMatch: {
         name: "java",
         level: { $gte: 3 }
      }
   }
}
```
Interpretação:

> Existe algum elemento dentro de `tags` onde `name` seja `"java"` e `level` seja maior ou igual a 3?
O MongoDB procura dentro do array:
```jsx
{ name: "java", level: 3 }
```
Esse elemento satisfaz ambas as condições.
---
# Resumo
|Operador|Função|
|---|---|
|`$elemMatch`|Procura um elemento de um array que satisfaça múltiplas condições|
|Sem `$elemMatch`|Condições em arrays podem ser satisfeitas por elementos diferentes|
|Uso principal|Arrays de documentos embutidos|
|Regra principal|Todas as condições devem pertencer ao mesmo elemento do array|
---
## Conceito-chave
O objetivo do `$elemMatch` é garantir que:
```
Múltiplas condições
        ↓
Mesmo elemento do array
```
Ele evita que o MongoDB combine valores de elementos diferentes dentro do array para satisfazer uma consulta.