## Visão geral
O método `**updateMany()**` é utilizado para atualizar **todos os documentos que correspondem a um determinado filtro** dentro de uma coleção MongoDB.
Diferente do `updateOne()`, que modifica apenas o primeiro documento encontrado, o `updateMany()` aplica a atualização em todos os documentos compatíveis.
---
# Sintaxe
```jsx
db.collection.updateMany(
   <filter>,
   <update>,
   <options>
)
```
Parâmetros:
|Parâmetro|Função|
|---|---|
|`<filter>`|Define quais documentos serão encontrados|
|`<update>`|Define quais alterações serão aplicadas|
|`<options>`|Configurações adicionais, como `upsert`|
---
# Exemplo básico
Documento inicial:
```json
[
  {
    "_id": 1,
    "name": "João",
    "status": "inactive"
  },
  {
    "_id": 2,
    "name": "Maria",
    "status": "inactive"
  },
  {
    "_id": 3,
    "name": "Pedro",
    "status": "active"
  }
]
```
Operação:
```jsx
db.users.updateMany(
   {
      status: "inactive"
   },
   {
      $set: {
         status: "active"
      }
   }
)
```
Resultado:
```json
[
  {
    "_id": 1,
    "name": "João",
    "status": "active"
  },
  {
    "_id": 2,
    "name": "Maria",
    "status": "active"
  },
  {
    "_id": 3,
    "name": "Pedro",
    "status": "active"
  }
]
```
Os dois documentos que possuíam:
```jsx
status: "inactive"
```
foram atualizados.
---
# Diferença entre `updateOne()` e `updateMany()`
## `updateOne()`
Atualiza apenas o primeiro documento encontrado.
```jsx
db.users.updateOne(
   {
      status: "inactive"
   },
   {
      $set: {
         status: "active"
      }
   }
)
```
Antes:
```
João    inactive
Maria   inactive
Pedro   inactive
```
Depois:
```
João    active
Maria   inactive
Pedro   inactive
```
Apenas um documento foi alterado.
---
## `updateMany()`
Atualiza todos os documentos encontrados.
```jsx
db.users.updateMany(
   {
      status: "inactive"
   },
   {
      $set: {
         status: "active"
      }
   }
)
```
Antes:
```
João    inactive
Maria   inactive
Pedro   inactive
```
Depois:
```
João    active
Maria   active
Pedro   active
```
Todos os documentos correspondentes foram modificados.
---
# Operadores comuns no `updateMany()`
O segundo parâmetro utiliza operadores de atualização.
---
## `$set`
Define ou substitui o valor de um campo.
Exemplo:
```jsx
db.users.updateMany(
   {},
   {
      $set: {
         country: "Brazil"
      }
   }
)
```
Resultado:
Todos os documentos recebem:
```json
{
   "country": "Brazil"
}
```
---
## `$inc`
Incrementa valores numéricos.
Exemplo:
```jsx
db.users.updateMany(
   {
      age: {
         $gte: 18
      }
   },
   {
      $inc: {
         points: 10
      }
   }
)
```
Documento:
Antes:
```json
{
   "age": 25,
   "points": 100
}
```
Depois:
```json
{
   "age": 25,
   "points": 110
}
```
---
## `$unset`
Remove campos.
Exemplo:
```jsx
db.users.updateMany(
   {},
   {
      $unset: {
         oldField: ""
      }
   }
)
```
Remove o campo:
```jsx
oldField
```
de todos os documentos.
---
## `$push`
Adiciona elementos em arrays.
Exemplo:
```jsx
db.users.updateMany(
   {},
   {
      $push: {
         roles: "user"
      }
   }
)
```
Documento:
Antes:
```json
{
   "roles": [
      "admin"
   ]
}
```
Depois:
```json
{
   "roles": [
      "admin",
      "user"
   ]
}
```
---
# Atualizar todos os documentos da coleção
Um filtro vazio:
```jsx
{}
```
significa que todos os documentos correspondem.
Exemplo:
```jsx
db.users.updateMany(
   {},
   {
      $set: {
         active: true
      }
   }
)
```
Resultado:
Todos os documentos recebem:
```json
{
   "active": true
}
```
Cuidado:
```
Filtro vazio = atualização da coleção inteira
```
---
# `upsert` no `updateMany()`
O `updateMany()` também suporta `upsert`.
O comportamento é:
- encontrou documentos → atualiza;
- não encontrou nenhum → cria um documento.
Exemplo:
```jsx
db.users.updateMany(
   {
      email: "rafael@email.com"
   },
   {
      $set: {
         name: "Rafael"
      }
   },
   {
      upsert: true
   }
)
```
Se nenhum documento possuir:
```jsx
email: "rafael@email.com"
```
o MongoDB cria um novo documento.
---
# Retorno do `updateMany()`
Exemplo:
```jsx
{
  "acknowledged": true,
  "matchedCount": 5,
  "modifiedCount": 5,
  "upsertedCount": 0
}
```
---
## `acknowledged`
Indica se o MongoDB confirmou a operação.
```json
"acknowledged": true
```
Significa:
```
O servidor confirmou a execução.
```
---
## `matchedCount`
Quantidade de documentos que corresponderam ao filtro.
Exemplo:
Filtro:
```jsx
{
   status: "inactive"
}
```
Resultado:
```json
"matchedCount": 5
```
Significa:
```
5 documentos possuíam status = inactive
```
---
## `modifiedCount`
Quantidade de documentos que realmente foram alterados.
Exemplo:
```json
"modifiedCount": 5
```
Significa:
```
5 documentos tiveram alguma mudança aplicada.
```
---
## `upsertedCount`
Quantidade de documentos criados usando `upsert`.
Exemplo:
```json
"upsertedCount": 1
```
Significa:
```
Um novo documento foi criado porque nenhum correspondia ao filtro.
```
---
# Atomicidade no `updateMany()`
Um ponto importante:
O `updateMany()` **não é uma operação atômica para todos os documentos**.
Ele funciona assim:
```
Documento 1 → atualização atômica
Documento 2 → atualização atômica
Documento 3 → atualização atômica
```
Porém:
```
Todas as atualizações juntas
não possuem rollback automático
```
Exemplo:
```
Atualiza documento A ✓
Atualiza documento B ✓
Atualiza documento C ✗
```
Os documentos A e B podem permanecer alterados.
---
## Quando usar Transaction?
Se você precisa garantir:
```
ou todos os documentos são atualizados
ou nenhum documento é alterado
```
deve utilizar uma **transaction**.
---
# Relação com SQL
Em SQL:
```sql
UPDATE users
SET status = 'active'
WHERE status = 'inactive';
```
Equivalente em MongoDB:
```jsx
db.users.updateMany(
   {
      status: "inactive"
   },
   {
      $set: {
         status: "active"
      }
   }
)
```
---
# Comparação da API MongoDB
|Operação|Método|
|---|---|
|Criar um documento|`insertOne()`|
|Criar vários documentos|`insertMany()`|
|Atualizar um documento|`updateOne()`|
|Atualizar vários documentos|`updateMany()`|
|Remover um documento|`deleteOne()`|
|Remover vários documentos|`deleteMany()`|
---
# Regra prática
```
updateOne()
      ↓
Atualiza apenas um documento

updateMany()
      ↓
Atualiza todos os documentos encontrados pelo filtro
```
Definição para provas e entrevistas:

> `updateMany()` é um método do MongoDB utilizado para aplicar uma atualização em todos os documentos que correspondem a um filtro, retornando informações sobre quantos documentos foram encontrados, modificados ou criados via upsert.