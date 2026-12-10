## Visão geral
O método `**findAndModify()**` é uma operação atômica do MongoDB que permite:
1. Encontrar um documento.
2. Modificar ou remover esse documento.
3. Retornar o documento afetado.
Todas essas etapas acontecem como **uma única operação no servidor MongoDB**.
Ele é útil principalmente quando precisamos garantir que a busca e a alteração ocorram juntas, evitando condições de concorrência.
---
# Sintaxe básica
```jsx
db.collection.findAndModify({
   query: { status: "pending" },
   update: { $set: { status: "processing" } },
   new: true
})
```
Funcionamento:
|Campo|Função|
|---|---|
|`query`|Define qual documento será encontrado|
|`update`|Define a alteração aplicada|
|`new`|Define se retorna o documento antes ou depois da alteração|
---
## Exemplo
Documento inicial:
```json
{
   "_id": 1,
   "status": "pending"
}
```
Operação:
```jsx
db.jobs.findAndModify({
   query: {
      status: "pending"
   },
   update: {
      $set: {
         status: "processing"
      }
   },
   new: true
})
```
Resultado:
```json
{
   "_id": 1,
   "status": "processing"
}
```
O documento foi:
```
Encontrado
   ↓
Atualizado
   ↓
Retornado
```
---
# Principais opções
## `query`
Define o filtro utilizado para encontrar o documento.
Exemplo:
```jsx
query: {
   username: "Raffael"
}
```
O MongoDB procura um documento que corresponda a essa condição.
---
# `update`
Define quais alterações serão aplicadas.
Exemplo:
```jsx
update: {
   $inc: {
      loginCount: 1
   }
}
```
Incrementa o campo:
```
loginCount = loginCount + 1
```
---
# `remove`
Permite remover o documento encontrado em vez de atualizá-lo.
Exemplo:
```jsx
db.users.findAndModify({
   query: {
      inactive: true
   },
   remove: true
})
```
O MongoDB:
1. Encontra o documento.
2. Remove o documento.
3. Retorna o documento removido.
---
# `sort`
Quando vários documentos correspondem ao filtro, o `sort` define qual documento será escolhido.
Exemplo:
```jsx
db.jobs.findAndModify({
   query: {
      status: "pending"
   },
   sort: {
      createdAt: 1
   },
   update: {
      $set: {
         status: "processing"
      }
   }
})
```
Se existirem vários jobs pendentes:
```
Job A - criado 10:00
Job B - criado 10:05
Job C - criado 10:10
```
O MongoDB seleciona:
```
Job A
```
porque possui a menor data.
---
# `new`
Controla qual versão do documento será retornada.
---
## `new: false` (padrão)
Retorna o documento **antes da alteração**.
Documento inicial:
```json
{
   "_id": 1,
   "score": 10
}
```
Operação:
```jsx
update: {
   $inc: {
      score: 1
   }
}
```
Retorno:
```json
{
   "_id": 1,
   "score": 10
}
```
Mas o documento armazenado passa a ser:
```json
{
   "_id": 1,
   "score": 11
}
```
---
## `new: true`
Retorna o documento após a alteração.
Retorno:
```json
{
   "_id": 1,
   "score": 11
}
```
---
# `upsert`
O parâmetro `upsert` combina:
```
update + insert
```
Comportamento:
- Se encontrar o documento → atualiza.
- Se não encontrar → cria um novo.
Exemplo:
```jsx
db.counters.findAndModify({
   query: {
      _id: "invoice"
   },
   update: {
      $inc: {
         value: 1
      }
   },
   upsert: true,
   new: true
})
```
Se não existir:
```json
{
   "_id": "invoice",
   "value": 1
}
```
O MongoDB cria o documento.
---
# Caso de uso clássico: contador sequencial
Um uso histórico do `findAndModify()` era criar IDs sequenciais.
Coleção:
```json
{
   "_id": "orderId",
   "seq": 0
}
```
Operação:
```jsx
db.counters.findAndModify({
   query: {
      _id: "orderId"
   },
   update: {
      $inc: {
         seq: 1
      }
   },
   new: true
})
```
Resultados:
Primeira chamada:
```json
{
   "_id": "orderId",
   "seq": 1
}
```
Segunda chamada:
```json
{
   "_id": "orderId",
   "seq": 2
}
```
Terceira chamada:
```json
{
   "_id": "orderId",
   "seq": 3
}
```
Como a operação é atômica, dois clientes não recebem o mesmo número.
---
# Diferença entre `findAndModify()` e `updateOne()`
## `updateOne()`
Exemplo:
```jsx
db.users.updateOne(
   {
      _id: 1
   },
   {
      $set: {
         age: 30
      }
   }
)
```
Retorna apenas informações da operação:
```json
{
   "acknowledged": true,
   "matchedCount": 1,
   "modifiedCount": 1
}
```
Não retorna o documento atualizado.
---
## `findAndModify()`
Exemplo:
```jsx
db.users.findAndModify({
   query: {
      _id: 1
   },
   update: {
      $set: {
         age: 30
      }
   },
   new: true
})
```
Retorna o documento:
```json
{
   "_id": 1,
   "name": "Raffael",
   "age": 30
}
```
---
# Métodos modernos equivalentes
O método `findAndModify()` ainda existe, mas atualmente os drivers utilizam métodos mais específicos:
|Operação|Método moderno|
|---|---|
|Encontrar e atualizar|`findOneAndUpdate()`|
|Encontrar e substituir|`findOneAndReplace()`|
|Encontrar e remover|`findOneAndDelete()`|
Exemplo:
```jsx
db.users.findOneAndUpdate(
   {
      _id: 1
   },
   {
      $set: {
         age: 30
      }
   },
   {
      returnDocument: "after"
   }
)
```
Esse método possui o mesmo objetivo de `findAndModify()`, mas com uma API mais clara.
---
# Comparação final
|Característica|`updateOne()`|`findAndModify()`|
|---|---|---|
|Encontra documento|Sim|Sim|
|Atualiza documento|Sim|Sim|
|Retorna documento atualizado|Não|Sim|
|Operação atômica|Sim|Sim|
|Pode remover documento|Não|Sim|
|Pode ordenar resultados|Não|Sim|
|Suporta upsert|Sim|Sim|
---
# Regra prática
Use:
```
updateOne()
```
quando você apenas precisa modificar dados.
Use:
```
findAndModify()
```
quando precisa:
```
Encontrar
    ↓
Alterar/remover
    ↓
Receber o documento afetado
```
Tudo em uma única operação atômica.
**Definição para provas e entrevistas:**

> `findAndModify()` é uma operação atômica do MongoDB que localiza um documento, executa uma alteração ou remoção e retorna o documento afetado antes ou depois da operação.