## Introdução
Ao utilizar **Aggregation Pipeline** no MongoDB com Java, muitas operações possuem builders prontos através das classes:
- `Aggregates`
- `Projections`
- `Filters`
- `Sorts`
Porém, algumas **expressões de agregação** do MongoDB não possuem um método auxiliar direto no driver oficial.
Nesses casos, é comum utilizar a classe `Document` para representar manualmente a expressão BSON que será enviada ao MongoDB.
Um exemplo comum é o operador:
```jsx
$multiply
```
que realiza multiplicações dentro de uma pipeline.
---
# Expressões de Aggregation no MongoDB
Uma expressão de agregação representa uma operação que será calculada durante o processamento da pipeline.
Exemplo no MongoDB:
```jsx
{
    $project: {
        total: {
            $multiply: [
                "$price",
                "$quantity"
            ]
        }
    }
}
```
Nesse exemplo:
- `$project` cria ou modifica campos no resultado.
- `total` é o novo campo calculado.
- `$multiply` multiplica os valores dos campos `price` e `quantity`.
Documento original:
```json
{
  "price": 10,
  "quantity": 5
}
```
Resultado:
```json
{
  "total": 50
}
```
---
# Utilizando `Aggregates.project()` com `Projections.computed()`
No Java Driver, o estágio `$project` pode ser criado utilizando:
```java
Aggregates.project()
```
E campos calculados podem ser adicionados utilizando:
```java
Projections.computed()
```
Exemplo:
```java
Aggregates.project(
    Projections.computed(
        "total",
        new Document("$multiply",
            Arrays.asList("$price", "$quantity")
        )
    )
)
```
Esse código gera uma pipeline equivalente a:
```jsx
{
    $project: {
        total: {
            $multiply: [
                "$price",
                "$quantity"
            ]
        }
    }
}
```
---
# Entendendo cada parte do código
## `Aggregates.project()`
Responsável por criar o stage:
```jsx
$project
```
Exemplo:
```java
Aggregates.project(...)
```
Equivale a:
```jsx
{
    $project: {
        ...
    }
}
```
---
## `Projections.computed()`
Cria um campo calculado dentro do resultado.
Exemplo:
```java
Projections.computed(
    "total",
    expression
)
```
Significa:
"Crie um campo chamado `total` usando essa expressão."
---
## `new Document("$multiply", ...)`
Representa diretamente uma expressão BSON.
Exemplo:
```java
new Document(
    "$multiply",
    Arrays.asList("$price", "$quantity")
)
```
Gera:
```jsx
{
    $multiply: [
        "$price",
        "$quantity"
    ]
}
```
O `Document` aqui não representa um documento armazenado na coleção.
Ele apenas representa uma estrutura BSON que será usada dentro da pipeline.
---
# Por que usar `Document`?
O driver Java oficial precisa transformar o código Java em BSON.
Algumas operações possuem builders:
Exemplo:
```java
Filters.eq("status", "active")
```
Gera:
```jsx
{
    status: "active"
}
```
Porém, para várias expressões de agregação, não existe um método pronto.
Exemplo:
```jsx
$multiply
$divide
$concat
$map
$reduce
```
Nesses casos, a alternativa comum é criar manualmente:
```java
new Document("$operador", valores)
```
---
# Alternativa usando `BsonDocument`
Também é possível criar o BSON manualmente utilizando `BsonDocument`.
Exemplo:
```java
Aggregates.project(
    Projections.computed(
        "total",
        new BsonDocument("$multiply",
            new BsonArray(Arrays.asList(
                new BsonString("$price"),
                new BsonString("$quantity")
            ))
        )
    )
)
```
O resultado é equivalente.
Porém, essa abordagem costuma ser mais verbosa.
Comparação:
## Usando `Document`
```java
new Document("$multiply",
    Arrays.asList("$price", "$quantity")
)
```
## Usando `BsonDocument`
```java
new BsonDocument("$multiply",
    new BsonArray(Arrays.asList(
        new BsonString("$price"),
        new BsonString("$quantity")
    ))
)
```
Para a maioria dos casos, `Document` é mais simples e legível.
---
# Builders de Expressões
Algumas bibliotecas ou abstrações fornecem helpers como:
```java
Expressions.multiply("$price", "$quantity")
```
Permitindo algo como:
```java
Aggregates.project(
    Projections.computed(
        "total",
        Expressions.multiply("$price", "$quantity")
    )
)
```
Porém, é importante lembrar:
- Isso não faz parte do conjunto padrão do MongoDB Java Driver em todas as versões.
- Pode pertencer a frameworks ou bibliotecas adicionais.
- A disponibilidade depende da versão e das dependências utilizadas.
---
# Comparação das abordagens
|Abordagem|Característica|
|---|---|
|`Document`|Forma mais comum no driver oficial|
|`BsonDocument`|Mais baixo nível e verboso|
|Builders de expressão|Mais limpo, mas depende da biblioteca|
---
# Exemplo completo de uma pipeline
Imagine documentos:
```json
{
  "price": 100,
  "quantity": 3
}
```
Pipeline:
```java
List<Bson> pipeline = Arrays.asList(
    Aggregates.project(
        Projections.computed(
            "total",
            new Document("$multiply",
                Arrays.asList("$price", "$quantity")
            )
        )
    )
);
collection.aggregate(pipeline);
```
Resultado:
```json
{
  "total": 300
}
```
---
# Como pensar sobre o uso do `Document`
Na API de Aggregation do Java Driver:
```
Aggregates
      |
      v
Cria o Stage
      |
      v
Projections
      |
      v
Define campos retornados
      |
      v
Document
      |
      v
Define a expressão BSON
```
Ou seja:
- `Aggregates.project()` define **qual estágio será executado**.
- `Projections.computed()` define **qual campo será criado**.
- `Document("$multiply", ...)` define **como o valor será calculado**.
---
# Pontos importantes para lembrar
- Expressões de aggregation são diferentes de documentos normais.
- `Document` pode ser usado para representar partes do BSON da pipeline.
- Nem todos os operadores de aggregation possuem builders no Java Driver.
- `$multiply` é frequentemente escrito usando `new Document()`.
- `Aggregates` e `Projections` ajudam a montar pipelines de forma mais organizada.
- O resultado final enviado ao MongoDB continua sendo uma estrutura BSON.
---
# Resumo
No MongoDB Java Driver, a criação de pipelines mistura builders e estruturas BSON:
|Componente|Responsabilidade|
|---|---|
|`Aggregates`|Cria stages da pipeline|
|`Projections`|Define campos retornados|
|`Document`|Representa expressões BSON|
|`$multiply`|Realiza multiplicações|
|`aggregate()`|Executa a pipeline|
A utilização de `Document` dentro de uma Aggregation Pipeline é uma prática comum no driver oficial quando precisamos utilizar operadores de agregação que não possuem um builder específico.