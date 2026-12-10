## Questão 01 — Inserindo múltiplos documentos
**Enunciado**
Você quer inserir três documentos na coleção `movies` em um único comando. Qual afirmação está correta?
### Alternativas
**A**
```jsx
db.movies.insertOne([{...}, {...}, {...}])
```
**B**
```jsx
db.movies.insertMany([{...}, {...}, {...}])
```
**C**
```jsx
db.movies.insert(3, {...}, {...}, {...})
```
**D**
```jsx
db.movies.addMany({...}, {...}, {...})
```
### Resposta correta
✅ **B —** `**insertMany()**`
### Explicação
O método `insertMany()` é utilizado para inserir vários documentos em uma coleção.
Exemplo:
```jsx
db.movies.insertMany([
  {
    title: "Matrix"
  },
  {
    title: "Avatar"
  },
  {
    title: "Interstellar"
  }
])
```
---
# Questão 02 — Atualização de documentos com `updateOne`
**Enunciado**
Para o documento:
```json
{
  "_id": 1,
  "name": "Ada",
  "role": "dev"
}
```
Você executa:
```jsx
updateOne(
  {
    _id:1
  },
  {
    name:"Ada",
    city:"Rome"
  }
)
```
O que acontece?
### Alternativas
**A**
Só `name` é atualizado e `city` é adicionado; `role` é preservado.
**B**
Erro: o documento de update não contém operadores atômicos.
**C**
`role` é preservado e `city` é adicionado.
**D**
Nada acontece porque `_id` não pode ser correspondido.
### Resposta correta
✅ **B — Erro: o documento de update não contém operadores atômicos**
### Explicação
Atualizações no MongoDB normalmente utilizam operadores como:
```jsx
$set
$inc
$push
$unset
```
Forma correta:
```jsx
db.collection.updateOne(
  {
    _id:1
  },
  {
    $set:{
      city:"Rome"
    }
  }
)
```
---
# Questão 03 — Consultando elementos de um array
**Enunciado**
`Scores` é um array de números.
Você deseja encontrar documentos onde **um mesmo elemento** seja:
```
> 80
```
e:
```
< 90
```
Qual query está correta?
### Alternativas
**A**
```jsx
find({
  scores:{
    $gt:80,
    $lt:90
  }
})
```
**B**
```jsx
find({
  scores:{
    $elemMatch:{
      $gt:80,
      $lt:90
    }
  }
})
```
**C**
```jsx
find({
  $and:[
    {
      scores:{
        $gt:80
      }
    },
    {
      scores:{
        $lt:90
      }
    }
  ]
})
```
**D**
```jsx
find({
  scores:{
    $all:[
      {
        $gt:80
      },
      {
        $lt:90
      }
    ]
  }
})
```
### Resposta correta
✅ **B — Uso de** `**$elemMatch**`
### Explicação
O `$elemMatch` garante que as condições sejam aplicadas ao mesmo elemento do array.
Exemplo:
```json
{
  "scores":[50,85,95]
}
```
O valor `85` satisfaz:
```
85 > 80
85 < 90
```
---
# Questão 04 — Aggregation Pipeline com `$match` e `$group`
**Enunciado**
Qual pipeline retorna a média de `price` por `category` apenas para documentos com:
```jsx
status:"active"
```
### Alternativas
**A**
```jsx
[
 {
   $group:{
      _id:"$category",
      avg:{
        $avg:"$price"
      }
   }
 },
 {
   $match:{
      status:"active"
   }
 }
]
```
**B**
```jsx
[
 {
   $match:{
      status:"active"
   }
 },
 {
   $group:{
      _id:"$category",
      avg:{
        $avg:"$price"
      }
   }
 }
]
```
**C**
```jsx
[
 {
   $match:{
      status:"active"
   }
 },
 {
   $group:{
      category:"$category",
      avg:{
        $sum:"$price"
      }
   }
 }
]
```
**D**
```jsx
[
 {
   $group:{
      _id:"$status",
      avg:{
        $avg:"$price"
      }
   }
 }
]
```
### Resposta correta
✅ **B**
### Explicação
O fluxo correto é:
```
Documentos
    |
    v
$match
    |
    v
$group
    |
    v
Média por categoria
```
O `$match` reduz os documentos antes do agrupamento.
---
# Questão 05 — Estágio `$lookup`
**Enunciado**
No estágio `$lookup`, qual conjunto de parâmetros é necessário para um left outer join de `orders` para `customers`?
### Alternativas
**A**
```jsx
{
 from,
 localField,
 foreignField,
 as
}
```
**B**
```jsx
{
 collection,
 on,
 into
}
```
**C**
```jsx
{
 join,
 key,
 output
}
```
**D**
```jsx
{
 from,
 on,
 as
}
```
### Resposta correta
✅ **A**
### Explicação
O formato tradicional do `$lookup`:
```jsx
{
  $lookup:{
    from:"customers",
    localField:"customerId",
    foreignField:"_id",
    as:"customer"
  }
}
```
---
# Questão 06 — Compound Index e regra ESR
**Enunciado**
Uma query:
- filtra `status` usando igualdade;
- ordena por `createdAt`;
- filtra `price` usando faixa (`$gte`).
Pela regra ESR, qual índice composto é ótimo?
### Alternativas
**A**
```jsx
{
 price:1,
 createdAt:1,
 status:1
}
```
**B**
```jsx
{
 status:1,
 createdAt:1,
 price:1
}
```
**C**
```jsx
{
 createdAt:1,
 status:1,
 price:1
}
```
**D**
```jsx
{
 status:1,
 price:1,
 createdAt:1
}
```
### Resposta correta
✅ **B**
### Explicação
A regra ESR:
```
Equality → Sort → Range
```
Aplicação:
|Tipo|Campo|
|---|---|
|Equality|status|
|Sort|createdAt|
|Range|price|
Índice:
```jsx
{
 status:1,
 createdAt:1,
 price:1
}
```
---
# Questão 07 — `explain()` e `COLLSCAN`
**Enunciado**
Você executa `.explain()` e o estágio vencedor é:
```
COLLSCAN
```
O que isso indica?
### Alternativas
**A**
A query usou um índice de forma eficiente.
**B**
A query varreu todos os documentos — nenhum índice adequado foi usado.
**C**
A coleção não tem documentos.
**D**
A query foi rejeitada pelo otimizador.
### Resposta correta
✅ **B**
### Explicação
`COLLSCAN` significa:
```
Collection Scan
```
O MongoDB analisou todos os documentos da coleção.
Exemplo:
```
Documento 1
Documento 2
Documento 3
...
Documento 10000000
```
---
# Questão 08 — PyMongo e conexão SRV
**Enunciado**
Em PyMongo, qual trecho conecta corretamente com uma string SRV e insere um documento?
### Alternativas
**A**
```python
MongoClient(
 "mongodb+srv://user:pw@cluster.mongodb.net"
).collection.insert_one(
 {
  "x":1
 }
)
```
**B**
```python
MongoConnect(
 "mongodb://..."
).col.add(
 {
  "x":1
 }
)
```
**C**
```python
MongoClient(
 "mongo://..."
).collection.insertOne(
 {
  "x":1
 }
)
```
**D**
```python
MongoClient.connect(
 "..."
).client.insert(
 {
  "x":1
 }
)
```
### Resposta correta
✅ **A**
### Explicação
O driver oficial Python utiliza:
```python
MongoClient()
```
e:
```python
insert_one()
```
---
# Questão 09 — Anti-pattern de Schema
**Enunciado**
Qual cenário é um anti-pattern de schema no MongoDB?
### Alternativas
**A**
Embutir uma lista pequena e limitada de endereços recentes no documento do usuário.
**B**
Armazenar um array ilimitado de todos os eventos já emitidos por um dispositivo em um único documento.
**C**
Referenciar a coleção `products` a partir de `orders` pelo `_id` do produto.
**D**
Embutir um objeto de perfil 1:1 dentro do documento pai.
### Resposta correta
✅ **B**
### Explicação
Arrays ilimitados podem causar:
- crescimento excessivo do documento;
- problemas de performance;
- aproximação do limite de tamanho BSON.
Uma abordagem melhor é separar os eventos em outra coleção.
---
# Questão 10 — BSON vs JSON
**Enunciado**
Qual afirmação sobre BSON vs JSON no MongoDB está correta?
### Alternativas
**A**
BSON não consegue representar datas nem dados binários.
**B**
BSON adiciona tipos que o JSON não possui:
- Date;
- ObjectId;
- Decimal128;
- int32;
- int64.
**C**
Todo documento de uma coleção deve ter exatamente os mesmos campos e tipos.
**D**
O campo `_id` é opcional e o MongoDB nunca o adiciona automaticamente.
### Resposta correta
✅ **B**
### Explicação
BSON significa:
```
Binary JSON
```
Ele adiciona tipos específicos para bancos de dados:
```jsx
ObjectId()
Date()
Decimal128()
Int32()
Int64()
```
MongoDB possui schema flexível, portanto documentos da mesma coleção podem possuir estruturas diferentes.
---
# Gabarito Final
|Questão|Resposta|
|---|---|
|01|B|
|02|B|
|03|B|
|04|B|
|05|A|
|06|B|
|07|B|
|08|A|
|09|B|
|10|B|