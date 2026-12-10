## Visão geral
O MongoDB possui diferentes formas de remover dados, dependendo do nível de remoção desejado:
- Remover um único documento.
- Remover vários documentos.
- Remover todos os documentos de uma coleção.
- Remover uma coleção inteira.
- Remover um banco de dados completo.
- Encontrar e remover um documento retornando seu conteúdo.
A escolha da operação depende do que precisa ser preservado.
---
# `deleteOne()`
## Conceito
O método `deleteOne()` remove **apenas o primeiro documento** que corresponde ao filtro informado.
Sintaxe:
```jsx
db.collection.deleteOne(
   <filter>
)
```
---
## Exemplo
Documento:
```json
[
   {
      "_id": 1,
      "name": "João"
   },
   {
      "_id": 2,
      "name": "João"
   }
]
```
Consulta:
```jsx
db.users.deleteOne({
   name: "João"
})
```
Resultado:
```json
[
   {
      "_id": 2,
      "name": "João"
   }
]
```
Apenas um documento foi removido.
---
## Retorno
```jsx
{
    acknowledged: true,
    deletedCount: 1
}
```
Significado:
|Campo|Descrição|
|---|---|
|`acknowledged`|MongoDB confirmou a operação|
|`deletedCount`|Quantidade de documentos removidos|
Possíveis resultados:
```jsx
{
    deletedCount: 1
}
```
Documento removido.
Ou:
```jsx
{
    deletedCount: 0
}
```
Nenhum documento correspondeu ao filtro.
---
# `deleteMany()`
## Conceito
O método `deleteMany()` remove **todos os documentos que correspondem ao filtro**.
Sintaxe:
```jsx
db.collection.deleteMany(
   <filter>
)
```
---
## Exemplo
Coleção inicial:
```jsx
[
   {
      "name": "Ana",
      "status": "inactive"
   },
   {
      "name": "Pedro",
      "status": "inactive"
   },
   {
      "name": "Carlos",
      "status": "active"
   }
]
```
Operação:
```jsx
db.users.deleteMany({
   status: "inactive"
})
```
Resultado:
```jsx
[
   {
      "name": "Carlos",
      "status": "active"
   }
]
```
Os dois documentos com:
```jsx
status: "inactive"
```
foram removidos.
---
## Retorno
```jsx
{
    acknowledged: true,
    deletedCount: 2
}
```
Significa:
```
Dois documentos foram removidos.
```
---
# `deleteMany({})` — remover todos os documentos
Quando o filtro é vazio:
```jsx
{}
```
todos os documentos correspondem.
Exemplo:
```jsx
db.users.deleteMany({})
```
Resultado:
```
Todos os documentos foram removidos.
```
Porém:
- a coleção continua existindo;
- os índices continuam existindo.
---
## Comparação com SQL
É semelhante a:
```sql
DELETE FROM users;
```
ou em alguns casos:
```sql
TRUNCATE TABLE users;
```
A diferença é que o MongoDB mantém a estrutura da coleção.
---
# `drop()`
## Conceito
O método `drop()` remove a coleção inteira.
Exemplo:
```jsx
db.users.drop()
```
Ele remove:
- documentos;
- índices;
- estrutura da coleção.
---
## Comparação
Antes:
```
Database
 └── users
      ├── documentos
      └── índices
```
Depois:
```
Database
```
A coleção deixa de existir.
---
# Diferença entre `deleteMany({})` e `drop()`
|Operação|Remove documentos|Remove coleção|Remove índices|
|---|---|---|---|
|`deleteMany({})`|Sim|Não|Não|
|`drop()`|Sim|Sim|Sim|
Regra:
```
Quero limpar os dados → deleteMany({})
Quero apagar a coleção → drop()
```
---
# `dropDatabase()`
## Conceito
Remove todo o banco de dados atual.
Sintaxe:
```jsx
db.dropDatabase()
```
Exemplo:
```jsx
use loja
db.dropDatabase()
```
Remove:
- todas as coleções;
- todos os documentos;
- todos os índices.
---
## Retorno
```jsx
{
    dropped: "loja",
    ok: 1
}
```
---
# `findOneAndDelete()`
## Conceito
O `findOneAndDelete()` combina:
```
Encontrar documento
+
Remover documento
+
Retornar documento removido
```
Tudo em uma única operação atômica.
---
## Exemplo
```jsx
db.users.findOneAndDelete({
   email: "joao@email.com"
})
```
Retorno:
```json
{
   "_id": ObjectId("..."),
   "name": "João",
   "email": "joao@email.com"
}
```
O documento removido é retornado.
---
## Diferença para `deleteOne()`
`deleteOne()`:
```jsx
db.users.deleteOne({
   _id: 1
})
```
Retorna:
```jsx
{
   deletedCount: 1
}
```
Não retorna o documento.
---
`findOneAndDelete()`:
```jsx
db.users.findOneAndDelete({
   _id: 1
})
```
Retorna:
```json
{
   "_id": 1,
   "name": "Raffael"
}
```
---
# Bulk Delete (`bulkWrite`)
## Conceito
Quando é necessário executar várias operações de remoção em uma única chamada, utiliza-se `bulkWrite()`.
Exemplo:
```jsx
db.users.bulkWrite([
   {
      deleteOne: {
         filter: {
            age: {
               $lt: 18
            }
         }
      }
   },
   {
      deleteMany: {
         filter: {
            status: "inactive"
         }
      }
   }
])
```
Executa múltiplas operações em lote.
---
# Comparação geral
|Operação|Uso|
|---|---|
|`deleteOne()`|Remove um documento|
|`deleteMany()`|Remove vários documentos|
|`deleteMany({})`|Limpa todos os documentos da coleção|
|`findOneAndDelete()`|Remove e retorna o documento|
|`bulkWrite()`|Executa várias remoções em lote|
|`drop()`|Remove a coleção inteira|
|`dropDatabase()`|Remove o banco inteiro|
---
# Regra prática
```
Remover um documento
        ↓
    deleteOne()

Remover vários documentos
        ↓
    deleteMany()

Remover tudo mantendo a coleção
        ↓
    deleteMany({})

Remover a coleção inteira
        ↓
    drop()

Remover o banco inteiro
        ↓
    dropDatabase()

Remover e receber o documento removido
        ↓
    findOneAndDelete()
```
---
# Conceito-chave para provas e entrevistas
A diferença mais importante é:
```
deleteMany({})
        ↓
Remove todos os documentos,
mas mantém a coleção e índices.

drop()
        ↓
Remove a coleção inteira,
incluindo índices.
```
Essa distinção costuma ser uma das questões mais cobradas sobre operações de remoção no MongoDB.