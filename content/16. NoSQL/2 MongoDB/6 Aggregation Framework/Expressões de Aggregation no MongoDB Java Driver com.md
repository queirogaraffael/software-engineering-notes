## Introdução
Ao criar **Aggregation Pipelines** utilizando o MongoDB Java Driver, é comum utilizar builders como:
- `Aggregates`
- `Projections`
- `Filters`
Esses builders facilitam a criação dos stages da pipeline.
Porém, algumas operações de agregação não possuem um método auxiliar disponível no driver oficial. Nesses casos, é necessário representar a expressão diretamente como BSON utilizando objetos como `Document`.
Um exemplo comum é o operador de agregação:
```jsx
$multiply
```
que realiza multiplicações entre valores dentro de uma pipeline.
---
# Entendendo uma expressão de Aggregation
Uma expressão de agregação é uma operação executada pelo MongoDB durante o processamento dos documentos.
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
Esse estágio cria um novo campo chamado `total`.
Exemplo de documento:
```json
{
  "price": 50,
  "quantity": 4
}
```
Resultado:
```json
{
  "total": 200
}
```
---
# Criando `$multiply` com `Document`
No Java Driver oficial, uma forma comum de representar essa expressão é utilizando:
```java
new Document()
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
Esse código Java representa:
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
# Entendendo cada parte
## `Aggregates.project()`
Cria o estágio:
```jsx
$project
```
No Java:
```java
Aggregates.project(...)
```
Responsabilidade:
- Criar a etapa da pipeline.
- Definir quais campos serão retornados ou calculados.
---
## `Projections.computed()`
Define um campo calculado.
Exemplo:
```java
Projections.computed(
    "total",
    expression
)
```
Significa:
"Crie um campo chamado `total` usando essa expressão."
No exemplo:
```java
"total"
```
é o nome do campo criado.
---
## `new Document("$multiply", ...)`
Representa a expressão BSON:
```jsx
{
    $multiply: [...]
}
```
Exemplo:
```java
new Document("$multiply",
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
Aqui o `Document` não representa um documento salvo em uma coleção.
Ele representa uma parte da estrutura BSON da pipeline.
---
# Por que o driver utiliza `Document`?
O MongoDB Java Driver precisa converter o código Java em BSON para enviar ao banco.
Algumas operações possuem builders prontos.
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
Porém, diversos operadores de agregação não possuem builders específicos.
Exemplos:
```jsx
$multiply
$divide
$concat
$map
$reduce
```
Nesses casos, a abordagem comum é criar manualmente:
```java
new Document("$operador", valores)
```
---
# Alternativa usando `BsonDocument`
Também é possível criar a expressão utilizando classes BSON de baixo nível.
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
O resultado enviado ao MongoDB é o mesmo.
Porém, essa abordagem possui mais código e normalmente é menos utilizada.
Comparação:
## Com `Document`
```java
new Document("$multiply",
    Arrays.asList("$price", "$quantity")
)
```
## Com `BsonDocument`
```java
new BsonDocument("$multiply",
    new BsonArray(Arrays.asList(
        new BsonString("$price"),
        new BsonString("$quantity")
    ))
)
```
Na prática, `Document` costuma ser a opção mais simples.
---
# Builders de expressões
Algumas bibliotecas ou frameworks oferecem métodos auxiliares para expressões.
Exemplo:
```java
Expressions.multiply("$price", "$quantity")
```
Permitindo:
```java
Aggregates.project(
    Projections.computed(
        "total",
        Expressions.multiply("$price", "$quantity")
    )
)
```
Essa abordagem é mais próxima de uma API fluente.
Porém:
- Não está disponível no MongoDB Java Driver oficial padrão em todas as versões.
- Pode pertencer a frameworks ou abstrações adicionais.
- Depende das bibliotecas utilizadas no projeto.
---
# Comparação das abordagens
|Abordagem|Característica|
|---|---|
|`Document`|Mais comum no driver oficial|
|`BsonDocument`|Mais baixo nível e verboso|
|Builders de expressão|Mais legível, mas depende da biblioteca|
---
# Exemplo completo de Aggregation no Java Driver
Documento:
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
# Como interpretar a construção da pipeline
Fluxo:
```
Aggregates.project()
          |
          v
Cria o stage $project
          |
          v
Projections.computed()
          |
          v
Define o campo calculado
          |
          v
Document("$multiply")
          |
          v
Define a expressão BSON
```
Em resumo:
|Código|Responsabilidade|
|---|---|
|`Aggregates.project()`|Cria o estágio `$project`|
|`Projections.computed()`|Define um campo calculado|
|`Document("$multiply", ...)`|Define a regra de cálculo|
|`aggregate()`|Executa a pipeline|
---
# Pontos importantes para lembrar
- `Document` dentro de uma pipeline não representa necessariamente um documento salvo.
- Ele pode ser utilizado para construir estruturas BSON.
- Operadores de aggregation sem builders específicos geralmente são criados manualmente.
- `$multiply` recebe uma lista de expressões e retorna o produto dos valores.
- `Aggregates` e `Projections` ajudam a estruturar a pipeline.
- O resultado final enviado ao MongoDB é uma operação BSON equivalente ao JSON utilizado no MongoDB Shell.
---
# Resumo
No MongoDB Java Driver, uma pipeline de agregação combina builders e estruturas BSON:
```
Aggregates
    ↓
Define o stage
Projections
    ↓
Define campos
Document
    ↓
Define expressões
aggregate()
    ↓
Executa a operação
```
A utilização de `new Document("$multiply", ...)` é uma prática comum quando o driver oficial não oferece um builder específico para determinada expressão de agregação.