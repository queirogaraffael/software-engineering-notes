No driver oficial do MongoDB para Java, o método principal para buscar documentos é o `**find()**`.
Ele recebe um **filtro (query)** e retorna todos os documentos que correspondem aos critérios informados.
A estrutura básica é:
```java
collection.find(filtro)
```
O resultado é um conjunto de documentos que pode ser percorrido utilizando um cursor ou convertido para um único documento.
---
# 1. Usando `find()`
Exemplo:
```java
MongoDatabase database =
    mongoClient.getDatabase("bank");
MongoCollection<Document> collection =
    database.getCollection("accounts");
try (MongoCursor<Document> cursor =
        collection.find(
            and(
                gte("balance", 1000),
                eq("account_type", "checking")
            )
        ).iterator()) {
    while (cursor.hasNext()) {
        System.out.println(
            cursor.next().toJson()
        );
    }
}
```
---
# Entendendo o código
## Obtendo a coleção
```java
MongoCollection<Document> collection =
    database.getCollection("accounts");
```
Representa a coleção:
```
bank.accounts
```
onde os documentos estão armazenados.
Exemplo de documento:
```json
{
    "_id": 1,
    "account_type": "checking",
    "balance": 2500
}
```
---
# Criando o filtro
```java
and(
    gte("balance", 1000),
    eq("account_type", "checking")
)
```
Esse código representa:
```jsx
{
    balance: {
        $gte: 1000
    },
    account_type: "checking"
}
```
Ou seja:

> Encontre todas as contas cujo saldo seja maior ou igual a 1000 e cujo tipo seja "checking".
---
## Principais filtros utilizados
### `eq()`
Representa igualdade.
Java:
```java
eq(
    "account_type",
    "checking"
)
```
MongoDB:
```jsx
{
    account_type: "checking"
}
```
---
### `gte()`
Significa:
```
Greater Than or Equal
```
Maior ou igual.
Java:
```java
gte(
    "balance",
    1000
)
```
MongoDB:
```jsx
{
    balance: {
        $gte: 1000
    }
}
```
---
### `and()`
Combina múltiplas condições usando AND lógico.
Java:
```java
and(
    condição1,
    condição2
)
```
MongoDB:
```jsx
{
    condição1,
    condição2
}
```
---
# Executando a consulta
```java
collection.find(...)
```
Retorna um objeto:
```java
FindIterable<Document>
```
Esse objeto representa os documentos encontrados.
Ele ainda não carrega necessariamente todos os documentos na memória.
---
# Usando `MongoCursor`
```java
.iterator()
```
Converte o resultado em um:
```java
MongoCursor<Document>
```
O cursor permite percorrer os resultados um documento por vez.
Exemplo:
```
Documento 1
      |
      v
Documento 2
      |
      v
Documento 3
```
Isso é importante quando a consulta retorna muitos documentos, pois evita carregar tudo simultaneamente na memória.
---
# Percorrendo os documentos
```java
while(cursor.hasNext()) {
    Document document = cursor.next();
    System.out.println(
        document.toJson()
    );
}
```
Métodos:
|Método|Função|
|---|---|
|`hasNext()`|Verifica se existe outro documento|
|`next()`|Retorna o próximo documento|
|`toJson()`|Converte o documento para JSON|
---
Exemplo de saída:
```json
{
    "_id": "abc123",
    "account_type": "checking",
    "balance": 2500
}
```
---
# Por que usar `try-with-resources`?
Exemplo:
```java
try(MongoCursor<Document> cursor = ...)
```
O cursor implementa:
```java
AutoCloseable
```
Então, ao final do bloco, o Java executa automaticamente:
```java
cursor.close();
```
Isso libera recursos utilizados pela conexão.
Sem isso:
```java
cursor.close();
```
teria que ser chamado manualmente.
---
# 2. Usando `find().first()`
Quando você precisa somente de um documento, pode utilizar:
```java
Document document =
    collection.find(
        eq(
            "email",
            "rafael@email.com"
        )
    ).first();
```
---
## Como funciona?
Primeiro:
```java
collection.find(...)
```
Executa a consulta.
Depois:
```java
.first()
```
Retorna somente o primeiro documento encontrado.
Equivale ao:
```jsx
db.accounts.findOne({
    email: "rafael@email.com"
})
```
---
# Quando usar `first()`
Use quando espera apenas um resultado.
Exemplos:
## Buscar usuário por email
```java
Document user =
    collection.find(
        eq(
            "email",
            "rafael@email.com"
        )
    ).first();
```
---
## Buscar conta pelo número
```java
Document account =
    collection.find(
        eq(
            "account_number",
            12345
        )
    ).first();
```
---
# Cuidado com retorno `null`
Caso nenhum documento seja encontrado:
```java
Document document =
    collection.find(filter).first();
```
O resultado será:
```java
null
```
Por isso:
```java
if(document != null){
    System.out.println(
        document.toJson()
    );
}else{
    System.out.println(
        "Documento não encontrado."
    );
}
```
---
# `find()` vs `find().first()`
|Método|Retorno|Uso|
|---|---|---|
|`find()`|Todos os documentos encontrados|Consultas com múltiplos resultados|
|`find().first()`|Primeiro documento encontrado|Consultas que esperam um único resultado|
|`iterator()`|Cursor de navegação|Grandes volumes de dados|
---
# Comparação com Mongo Shell
Java:
```java
collection.find(
    and(
        gte("balance",1000),
        eq("account_type","checking")
    )
);
```
Mongo Shell:
```jsx
db.accounts.find({
    balance:{
        $gte:1000
    },
    account_type:"checking"
})
```
---
# Resumo
|Conceito|Descrição|
|---|---|
|`find()`|Busca documentos que correspondem ao filtro|
|`first()`|Retorna somente o primeiro resultado|
|`MongoCursor`|Percorre resultados um por um|
|`iterator()`|Cria um cursor para a consulta|
|`eq()`|Igualdade (`$eq`)|
|`gte()`|Maior ou igual (`$gte`)|
|`and()`|Combina filtros com AND|
Regra prática:
- Use `find()` quando espera vários documentos.
- Use `find().first()` quando precisa de apenas um documento.
- Use `MongoCursor` quando o resultado pode ser grande.
A API Java do MongoDB apenas traduz os operadores da linguagem de consulta do MongoDB (`$eq`, `$gte`, `$and`, etc.) para métodos Java como `eq()`, `gte()` e `and()`, mantendo a mesma lógica das consultas feitas no Mongo Shell.