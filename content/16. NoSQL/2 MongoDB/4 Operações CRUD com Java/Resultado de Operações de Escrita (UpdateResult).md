## Visão geral
Operações de escrita no MongoDB, como:
- `updateOne()`
- `updateMany()`
- `replaceOne()`
- operações equivalentes usando drivers
retornam informações sobre o resultado da execução.
Esses dados permitem saber:
- se o MongoDB confirmou a operação;
- quantos documentos foram encontrados;
- quantos foram modificados;
- se algum documento foi criado através de `upsert`.
Exemplo de retorno:
```json
{
    "acknowledged": true,
    "insertedId": null,
    "matchedCount": 1,
    "modifiedCount": 1,
    "upsertedCount": 0
}
```
---
# `acknowledged`
## Conceito
Indica se o MongoDB confirmou que recebeu e processou a operação.
Exemplo:
```json
"acknowledged": true
```
Significa:
```
O servidor MongoDB confirmou a execução da escrita.
```
Exemplo em Java:
```java
collection.updateOne(
    Filters.eq("name", "Raffael"),
    Updates.set("age", 25)
);
```
Retorno esperado:
```json
{
    "acknowledged": true
}
```
---
## Write Concern
O valor depende da configuração de escrita.
Com uma escrita confirmada:
```
writeConcern: { w: 1 }
```
O cliente aguarda a confirmação do servidor.
Resultado:
```json
"acknowledged": true
```
---
Com uma escrita não confirmada:
```
writeConcern: { w: 0 }
```
O cliente envia a operação sem esperar resposta.
Resultado possível:
```json
"acknowledged": false
```
---
# `insertedId`
## Conceito
Representa o `_id` de um documento inserido.
É utilizado principalmente em operações de:
```jsx
insertOne()
```
Exemplo:
```jsx
db.users.insertOne({
    name: "João"
})
```
Retorno:
```json
{
    "acknowledged": true,
    "insertedId": ObjectId("665abc123...")
}
```
O MongoDB criou automaticamente o campo `_id`.
---
## Em operações de update
Exemplo:
```json
"insertedId": null
```
Significa:
```
Nenhum documento foi inserido.
```
Isso normalmente ocorre porque a operação foi um `update`.
---
# `matchedCount`
## Conceito
Indica quantos documentos foram encontrados pelo filtro da operação.
Exemplo:
Documento:
```json
{
    "_id": 1,
    "name": "Raffael",
    "age": 20
}
```
Consulta:
```jsx
db.users.updateOne(
    {
        name: "Raffael"
    },
    {
        $set: {
            age: 25
        }
    }
)
```
Resultado:
```json
"matchedCount": 1
```
Significa:
```
O MongoDB encontrou 1 documento que correspondia ao filtro.
```
---
## `matchedCount` não significa alteração
Encontrar um documento não significa que ele foi modificado.
Exemplo:
Documento atual:
```json
{
    "name": "Raffael",
    "age": 25
}
```
Operação:
```jsx
db.users.updateOne(
    {
        name: "Raffael"
    },
    {
        $set: {
            age: 25
        }
    }
)
```
Retorno:
```json
{
    "matchedCount": 1,
    "modifiedCount": 0
}
```
Explicação:
```
Encontrou o documento.
Porém o valor já era 25.
Nenhuma alteração ocorreu.
```
---
# `modifiedCount`
## Conceito
Indica quantos documentos realmente tiveram alterações aplicadas.
Exemplo:
Antes:
```json
{
    "name": "Raffael",
    "age": 20
}
```
Update:
```jsx
{
    $set: {
        age: 25
    }
}
```
Depois:
```json
{
    "name": "Raffael",
    "age": 25
}
```
Resultado:
```json
{
    "matchedCount": 1,
    "modifiedCount": 1
}
```
Significado:
```
Um documento foi encontrado e alterado.
```
---
# Relação entre `matchedCount` e `modifiedCount`
|Situação|matchedCount|modifiedCount|
|---|---|---|
|Documento não encontrado|0|0|
|Documento encontrado e alterado|1|1|
|Documento encontrado, mas sem mudança|1|0|
---
# `upsertedCount`
## Conceito
Relaciona-se ao recurso **upsert**:
```
update + insert
```
Com `upsert: true`:
- se encontrar → atualiza;
- se não encontrar → cria um novo documento.
---
## Exemplo
```jsx
db.users.updateOne(
    {
        email: "teste@email.com"
    },
    {
        $set: {
            name: "Raffael"
        }
    },
    {
        upsert: true
    }
)
```
Caso o usuário não exista:
MongoDB cria:
```json
{
    "_id": ObjectId("..."),
    "email": "teste@email.com",
    "name": "Raffael"
}
```
Retorno:
```json
{
    "matchedCount": 0,
    "modifiedCount": 0,
    "upsertedCount": 1
}
```
Interpretação:
```
Nenhum documento existente foi encontrado.
Nenhum documento foi modificado.
Um novo documento foi criado.
```
---
# Interpretando um retorno completo
Exemplo:
```json
{
    "acknowledged": true,
    "insertedId": null,
    "matchedCount": 1,
    "modifiedCount": 1,
    "upsertedCount": 0
}
```
Significado:
|Campo|Valor|Significado|
|---|---|---|
|`acknowledged`|`true`|MongoDB confirmou a operação|
|`insertedId`|`null`|Nenhum insert aconteceu|
|`matchedCount`|`1`|Um documento correspondeu ao filtro|
|`modifiedCount`|`1`|Um documento foi alterado|
|`upsertedCount`|`0`|Nenhum documento novo foi criado|
---
# Fluxo mental para interpretar
Ao receber um resultado de update:
```
1. acknowledged?
        |
        ↓
MongoDB confirmou?

2. matchedCount
        |
        ↓
Quantos documentos foram encontrados?

3. modifiedCount
        |
        ↓
Quantos realmente mudaram?

4. upsertedCount
        |
        ↓
Algum documento novo foi criado?
```
---
# Resumo final
|Campo|Pergunta respondida|
|---|---|
|`acknowledged`|O MongoDB confirmou a operação?|
|`insertedId`|Qual documento foi inserido?|
|`matchedCount`|Quantos documentos bateram com o filtro?|
|`modifiedCount`|Quantos documentos sofreram alteração?|
|`upsertedCount`|Quantos documentos foram criados via upsert?|
Exemplo em linguagem natural:

> "O MongoDB confirmou a operação, encontrou um documento correspondente ao filtro, alterou esse documento, não inseriu nenhum documento novo e não executou nenhum upsert."