## Introdução
O MongoDB permite inserir documentos utilizando o **Java Driver** através de dois principais métodos:
- `insertOne()` → utilizado para inserir um único documento.
- `insertMany()` → utilizado para inserir múltiplos documentos em uma única operação.
Esses métodos são equivalentes aos comandos `insertOne()` e `insertMany()` utilizados no `mongosh`.
O fluxo comum para inserção de dados em uma aplicação Java é:
1. Obter uma coleção com `getCollection()`.
2. Criar objetos `Document` representando documentos BSON.
3. Executar `insertOne()` ou `insertMany()` para persistir os dados.
---
# Inserindo um documento com `insertOne()`
O método `insertOne()` adiciona apenas um documento em uma coleção.
## Obtendo a coleção
Primeiro, é necessário acessar o banco de dados e a coleção desejada:
```java
MongoDatabase database = mongoClient.getDatabase("sample_training");
MongoCollection<Document> collection = database.getCollection("inspections");
```
- `MongoDatabase` representa um banco de dados MongoDB.
- `MongoCollection<Document>` representa uma coleção onde os documentos serão armazenados.
---
## Criando um documento
Um documento MongoDB é representado no Java através da classe `Document`.
Exemplo:
```java
Document inspection = new Document("_id", new ObjectId())
    .append("id", "10021-2015-ENFO")
    .append("certificate_number", 9278806)
    .append("business_name", "ATLIXCO DELI GROCERY INC.");
```
Esse código gera um documento BSON equivalente a:
```json
{
  "_id": ObjectId("..."),
  "id": "10021-2015-ENFO",
  "certificate_number": 9278806,
  "business_name": "ATLIXCO DELI GROCERY INC."
}
```
Cada chamada do método `append()` adiciona um novo campo ao documento.
---
## Executando a inserção
Para inserir o documento:
```java
InsertOneResult result = collection.insertOne(inspection);
```
Após a execução:
- O documento é enviado para o MongoDB.
- A coleção recebe o novo documento.
- O método retorna um objeto `InsertOneResult` com informações da operação.
---
# Obtendo o ID do documento inserido
O resultado da inserção permite acessar o identificador criado:
```java
BsonValue id = result.getInsertedId();
System.out.println(id);
```
Exemplo de saída:
```
ObjectId("6848f6c0e5f0b2a2e4d12345")
```
Esse valor representa o identificador único do documento dentro da coleção.
---
# Trabalhando com o campo `_id`
Todo documento MongoDB possui um campo `_id` obrigatório.
Existem duas formas principais de defini-lo.
## Criando manualmente
```java
new Document("_id", new ObjectId())
```
Nesse caso, a aplicação cria o identificador antes da inserção.
---
## Deixando o MongoDB criar automaticamente
O `_id` não precisa ser informado:
```java
Document doc = new Document("nome", "Raffael");
collection.insertOne(doc);
```
Quando o campo `_id` não existe, o MongoDB gera automaticamente um `ObjectId`.
---
# Inserindo múltiplos documentos com `insertMany()`
Quando vários documentos precisam ser inseridos, utilizar `insertMany()` é mais eficiente do que executar vários `insertOne()`.
Exemplo:
```java
collection.insertOne(doc1);
collection.insertOne(doc2);
```
Pode ser substituído por:
```java
List<Document> accounts = Arrays.asList(doc1, doc2);
InsertManyResult result = collection.insertMany(accounts);
```
A vantagem é reduzir a quantidade de comunicação entre a aplicação Java e o banco MongoDB.
---
# Criando documentos para inserção
Exemplo com dois documentos:
```java
Document doc1 = new Document()
    .append("account_holder", "john doe")
    .append("account_id", "MDB99115881")
    .append("balance", 1785)
    .append("account_type", "checking");

Document doc2 = new Document()
    .append("account_holder", "jane doe")
    .append("account_id", "MDB79101843")
    .append("balance", 1468)
    .append("account_type", "checking");
```
Cada objeto `Document` representa um documento BSON no MongoDB.
Exemplo equivalente:
```json
{
  "account_holder": "john doe",
  "account_id": "MDB99115881",
  "balance": 1785,
  "account_type": "checking"
}
```
---
# Utilizando `Arrays.asList()`
O método `insertMany()` recebe uma lista de documentos:
```java
insertMany(List<Document>)
```
Por isso os documentos precisam ser agrupados em uma estrutura `List`:
```java
List<Document> accounts = Arrays.asList(doc1, doc2);
```
A lista representa todos os documentos que serão enviados na operação.
O código abaixo não funcionaria:
```java
collection.insertMany(doc1, doc2);
```
Porque o método não recebe documentos separados, mas sim uma coleção de documentos.
---
# Obtendo IDs inseridos com `insertMany()`
Após executar:
```java
InsertManyResult result = collection.insertMany(accounts);
```
É possível acessar todos os IDs gerados:
```java
result.getInsertedIds()
```
O retorno é um:
```java
Map<Integer, BsonValue>
```
Exemplo:
```java
{
  0 = ObjectId(...),
  1 = ObjectId(...)
}
```
O índice representa a posição do documento dentro da lista:
|Índice|Documento|
|---|---|
|`0`|Primeiro documento inserido|
|`1`|Segundo documento inserido|
---
## Percorrendo os IDs retornados
Exemplo:
```java
result.getInsertedIds()
      .forEach((index, id) -> System.out.println(id.asObjectId()));
```
O `forEach` recebe:
```java
(index, id)
```
Onde:
- `index` → posição do documento na lista.
- `id` → identificador gerado pelo MongoDB.
Saída:
```
ObjectId("6848f6c0e5f0b2a2e4d12345")
ObjectId("6848f6c0e5f0b2a2e4d67890")
```
---
# Comparação dos métodos
|Método|Descrição|
|---|---|
|`insertOne(document)`|Insere um único documento|
|`insertMany(list)`|Insere vários documentos de uma vez|
|`InsertOneResult`|Resultado de uma inserção individual|
|`InsertManyResult`|Resultado de uma inserção em lote|
|`getInsertedId()`|Retorna o ID do documento inserido|
|`getInsertedIds()`|Retorna todos os IDs inseridos|
|`new ObjectId()`|Cria manualmente um identificador `_id`|
|`Arrays.asList()`|Cria uma lista usada pelo `insertMany()`|
---
# Pontos importantes para lembrar
- Todo documento MongoDB possui um campo `_id`.
- Caso o `_id` não seja informado, o MongoDB cria automaticamente um `ObjectId`.
- `insertOne()` é utilizado quando apenas um documento precisa ser inserido.
- `insertMany()` é recomendado para inserções em lote.
- `insertMany()` recebe uma `List<Document>`, não documentos individuais.
- `InsertOneResult` e `InsertManyResult` permitem verificar informações retornadas após a operação.
---
# Fluxo mental da inserção no Java Driver
```
MongoClient
      |
      v
MongoDatabase
      |
      v
MongoCollection<Document>
      |
      v
Document
      |
      v
insertOne() / insertMany()
      |
      v
MongoDB
```
Esse é o padrão utilizado em aplicações Java para persistir documentos MongoDB através do driver oficial.