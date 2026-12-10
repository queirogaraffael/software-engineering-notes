No driver oficial do MongoDB para Java, as operações de atualização são realizadas principalmente através dos métodos:
- `updateOne()` → atualiza um único documento.
- `updateMany()` → atualiza todos os documentos que correspondem ao filtro.
O processo de atualização sempre envolve três etapas:
1. Criar um **filtro** para encontrar os documentos.
2. Definir os **operadores de atualização**.
3. Executar a operação no banco.
---
# `updateOne()`
O método `updateOne()` modifica apenas o **primeiro documento encontrado** que corresponde ao filtro.
## Sintaxe
```java
collection.updateOne(
    filtro,
    atualização
);
```
---
## Exemplo
```java
MongoDatabase database = mongoClient.getDatabase("bank");
MongoCollection<Document> collection =
    database.getCollection("accounts");
Bson query =
    Filters.eq("account_id", "MDB12234728");
Bson updates =
    Updates.combine(
        Updates.set("account_status", "active"),
        Updates.inc("balance", 100)
    );
UpdateResult result =
    collection.updateOne(query, updates);
```
---
## Analisando o código
### Criando o filtro
```java
Filters.eq("account_id", "MDB12234728")
```
Procura documentos onde:
```json
{
  "account_id": "MDB12234728"
}
```
É equivalente ao Mongo Shell:
```jsx
{
    account_id: "MDB12234728"
}
```
---
# `Updates.combine()`
O método `combine()` permite aplicar múltiplas alterações em uma única operação.
Exemplo:
```java
Updates.combine(
    Updates.set("account_status", "active"),
    Updates.inc("balance", 100)
)
```
Gera:
```jsx
{
  $set: {
    account_status: "active"
  },
  $inc: {
    balance: 100
  }
}
```
---
# Operador `set()`
O operador `set()` altera ou cria um campo.
Java:
```java
Updates.set(
    "account_status",
    "active"
)
```
MongoDB:
```jsx
{
    $set: {
        account_status: "active"
    }
}
```
Antes:
```json
{
    "account_status": "pending"
}
```
Depois:
```json
{
    "account_status": "active"
}
```
---
# Operador `inc()`
O operador `inc()` incrementa ou decrementa valores numéricos.
Java:
```java
Updates.inc(
    "balance",
    100
)
```
MongoDB:
```jsx
{
    $inc: {
        balance: 100
    }
}
```
Exemplo:
Antes:
```json
{
    "balance": 500
}
```
Depois:
```json
{
    "balance": 600
}
```
Também pode diminuir valores:
```java
Updates.inc("balance", -100)
```
Resultado:
```json
{
    "balance": 400
}
```
---
# Equivalente no Mongo Shell
O código Java:
```java
collection.updateOne(
    query,
    updates
);
```
é equivalente a:
```jsx
db.accounts.updateOne(
    {
        account_id: "MDB12234728"
    },
    {
        $set: {
            account_status: "active"
        },
        $inc: {
            balance: 100
        }
    }
)
```
---
# `updateMany()`
O método `updateMany()` atualiza **todos os documentos** que correspondem ao filtro.
## Sintaxe
```java
collection.updateMany(
    filtro,
    atualização
);
```
---
## Exemplo
```java
Bson query =
    Filters.eq(
        "account_type",
        "savings"
    );
Bson updates =
    Updates.set(
        "minimum_balance",
        100
    );
UpdateResult result =
    collection.updateMany(
        query,
        updates
    );
```
---
## O que acontece?
Filtro:
```java
Filters.eq(
    "account_type",
    "savings"
)
```
Seleciona todas as contas:
```json
{
    "account_type": "savings"
}
```
Atualização:
```java
Updates.set(
    "minimum_balance",
    100
)
```
Adiciona:
```json
{
    "minimum_balance": 100
}
```
---
## Antes
```json
{
    "account_id": "A1",
    "account_type": "savings"
}
{
    "account_id": "A2",
    "account_type": "savings"
}
```
---
## Depois
```json
{
    "account_id": "A1",
    "account_type": "savings",
    "minimum_balance": 100
}
{
    "account_id": "A2",
    "account_type": "savings",
    "minimum_balance": 100
}
```
---
# Operadores de atualização no Java Driver
## `$set`
Altera ou cria um campo.
```java
Updates.set(
    "name",
    "Raffael"
)
```
MongoDB:
```jsx
{
    $set:{
        name:"Raffael"
    }
}
```
---
## `$inc`
Incrementa valores.
```java
Updates.inc(
    "points",
    10
)
```
MongoDB:
```jsx
{
    $inc:{
        points:10
    }
}
```
---
## `$unset`
Remove um campo.
Java:
```java
Updates.unset(
    "temporaryField"
)
```
MongoDB:
```jsx
{
    $unset:{
        temporaryField:""
    }
}
```
---
## `$push`
Adiciona elementos em arrays.
Java:
```java
Updates.push(
    "transactions",
    transaction
)
```
MongoDB:
```jsx
{
    $push:{
        transactions: transaction
    }
}
```
Exemplo:
Antes:
```json
{
    "tags": [
        "java",
        "mongodb"
    ]
}
```
Depois:
```json
{
    "tags": [
        "java",
        "mongodb",
        "spring"
    ]
}
```
---
## `$pull`
Remove elementos de arrays.
Java:
```java
Updates.pull(
    "tags",
    "inactive"
)
```
MongoDB:
```jsx
{
    $pull:{
        tags:"inactive"
    }
}
```
---
# Retorno: `UpdateResult`
Os métodos `updateOne()` e `updateMany()` retornam um objeto `UpdateResult`.
Exemplo:
```java
UpdateResult result =
    collection.updateOne(
        query,
        updates
    );
System.out.println(
    result.getMatchedCount()
);
System.out.println(
    result.getModifiedCount()
);
```
---
## Principais métodos
|Método|Significado|
|---|---|
|`getMatchedCount()`|Quantos documentos corresponderam ao filtro|
|`getModifiedCount()`|Quantos documentos realmente foram alterados|
|`wasAcknowledged()`|Se o MongoDB confirmou a operação|
|`getUpsertedId()`|ID criado caso tenha ocorrido um upsert|
---
# Exemplo de retorno
```json
{
    "acknowledged": true,
    "matchedCount": 5,
    "modifiedCount": 5
}
```
Significa:
- O MongoDB confirmou a operação.
- Cinco documentos foram encontrados.
- Cinco documentos sofreram alteração.
---
# `updateOne()` vs `updateMany()`
|Método|Comportamento|
|---|---|
|`updateOne()`|Atualiza apenas o primeiro documento encontrado|
|`updateMany()`|Atualiza todos os documentos encontrados|
Exemplo:
Documentos:
```json
[
    {
        "status":"inactive"
    },
    {
        "status":"inactive"
    },
    {
        "status":"active"
    }
]
```
Com:
```jsx
updateOne(
    {status:"inactive"},
    {$set:{status:"active"}}
)
```
Resultado:
```json
[
    {
        "status":"active"
    },
    {
        "status":"inactive"
    },
    {
        "status":"active"
    }
]
```
Com:
```jsx
updateMany(
    {status:"inactive"},
    {$set:{status:"active"}}
)
```
Resultado:
```json
[
    {
        "status":"active"
    },
    {
        "status":"active"
    },
    {
        "status":"active"
    }
]
```
---
# Resumo
|Operação|Função|
|---|---|
|`updateOne()`|Atualiza um documento|
|`updateMany()`|Atualiza vários documentos|
|`Filters`|Define quais documentos serão encontrados|
|`Updates`|Define as alterações|
|`Updates.combine()`|Junta várias alterações|
|`set()`|Altera ou cria campo|
|`inc()`|Incrementa valores|
|`unset()`|Remove campos|
|`push()`|Adiciona elementos em arrays|
|`pull()`|Remove elementos de arrays|
Regra prática:

> `updateOne()` e `updateMany()` possuem a mesma estrutura: o filtro decide **quem será alterado** e os operadores `Updates` decidem **como o documento será modificado**.