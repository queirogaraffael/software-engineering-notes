## Introdução
No **MongoDB Java Driver**, a operação principal para consultar documentos é o método `find()`.
Diferentemente do MongoDB Shell, onde existe o método `findOne()`, o driver oficial para Java não possui um método com esse nome.
No Java Driver, a abordagem padrão é:
- `find()` → realiza a consulta e retorna um conjunto de resultados.
- `first()` → obtém apenas o primeiro documento encontrado.
O conceito principal é que uma consulta pode retornar:
- Nenhum documento.
- Um documento.
- Vários documentos.
---
# Utilizando `find()`
O método `find()` é responsável por executar consultas em uma coleção.
Exemplo:
```java
MongoCollection<Document> collection = database.getCollection("accounts");
FindIterable<Document> documents = collection.find();
```
O retorno do método é um:
```java
FindIterable<Document>
```
Esse objeto representa uma sequência iterável de documentos encontrados.
---
# Buscando um único documento com `first()`
Como o Java Driver não possui `findOne()`, o padrão para obter apenas um documento é utilizar `first()`.
Exemplo:
```java
Document doc = collection.find(
    Filters.eq("email", "teste@email.com")
).first();
```
Funcionamento:
1. `find()` executa a consulta.
2. O filtro `Filters.eq()` define a condição de busca.
3. `first()` retorna somente o primeiro documento encontrado.
Caso nenhum documento corresponda ao filtro:
```java
doc == null
```
---
## Comparação com MongoDB Shell
No MongoDB Shell:
```jsx
db.collection.findOne({
  email: "teste@email.com"
})
```
No Java Driver:
```java
collection.find(
    Filters.eq("email", "teste@email.com")
).first();
```
Ambos possuem o mesmo objetivo: retornar apenas um documento.
---
# Utilizando filtros nas consultas
O Java Driver utiliza a classe `Filters` para criar condições de busca.
Exemplo:
```java
Filters.eq("account_type", "checking")
```
Equivale ao MongoDB Shell:
```jsx
{
  account_type: "checking"
}
```
Outros filtros comuns:
|Método Java|Operação MongoDB|
|---|---|
|`Filters.eq()`|Igualdade (`$eq`)|
|`Filters.gt()`|Maior que (`$gt`)|
|`Filters.gte()`|Maior ou igual (`$gte`)|
|`Filters.lt()`|Menor que (`$lt`)|
|`Filters.lte()`|Menor ou igual (`$lte`)|
|`Filters.in()`|Valor dentro de uma lista (`$in`)|
---
# Consultando múltiplos documentos
Quando uma consulta pode retornar vários documentos, utiliza-se o resultado do `find()` como um iterável.
Exemplo:
```java
MongoCursor<Document> cursor = collection.find(
    Filters.eq("account_type", "savings")
).iterator();
while (cursor.hasNext()) {
    Document doc = cursor.next();
    System.out.println(doc.toJson());
}
```
Nesse caso:
1. `find()` retorna todos os documentos correspondentes.
2. `iterator()` cria um cursor para percorrer os resultados.
3. `hasNext()` verifica se existem mais documentos.
4. `next()` obtém o próximo documento.
---
# Trabalhando com `MongoCursor`
O `MongoCursor<Document>` representa o cursor responsável por navegar pelos documentos retornados.
Exemplo:
```java
while (cursor.hasNext()) {
    Document document = cursor.next();
}
```
Fluxo:
```
Consulta
   |
   v
find()
   |
   v
MongoCursor
   |
   v
hasNext()
   |
   v
next()
   |
   v
Document
```
---
# Limitando resultados
Outra forma de controlar a quantidade de documentos retornados é utilizar `limit()`.
Exemplo:
```java
collection.find(query)
          .limit(1);
```
Isso limita o resultado da consulta para apenas um documento.
Porém, quando a intenção é simplesmente obter um único documento, o padrão recomendado é:
```java
collection.find(query).first();
```
---
# Comparação entre MongoDB Shell e Java Driver
|MongoDB Shell|Java Driver|
|---|---|
|`find()`|`find()`|
|`findOne()`|`find().first()`|
|Cursor de resultados|`FindIterable<Document>`|
|Documento único|`Document`|
|Iteração manual|`MongoCursor<Document>`|
---
# Pontos importantes para lembrar
- O Java Driver oficial não possui `findOne()`.
- `find()` é a operação base de consulta.
- `first()` retorna apenas o primeiro documento encontrado.
- Se nenhum documento existir, `first()` retorna `null`.
- Consultas com múltiplos resultados normalmente utilizam `MongoCursor`.
- A classe `Filters` é utilizada para criar filtros de consulta.
- `FindIterable<Document>` representa os documentos encontrados pela consulta.
---
# Fluxo mental de consultas no Java Driver
```
MongoCollection<Document>
          |
          v
       find()
          |
          +----------------+
          |                |
          v                v
      first()        iterator()
          |                |
          v                v
      Document       MongoCursor
```
No Java Driver, o conceito principal é tratar toda consulta como uma operação que pode retornar múltiplos documentos e, quando necessário, utilizar `first()` para obter apenas um resultado.