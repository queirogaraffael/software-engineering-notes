## Introdução
No MongoDB Java Driver, o método `Projections.computed()` é utilizado para **criar campos calculados dentro de uma projeção**.
Ele permite retornar informações que **não existem originalmente no documento**, mas que são geradas dinamicamente através de uma expressão de agregação do MongoDB.
A ideia principal é:

> "Em vez de apenas selecionar campos existentes, criar um novo campo cujo valor é calculado durante a consulta."
Ele é muito utilizado em:
- Estágios `$project` de uma **Aggregation Pipeline**.
- Operações de projeção utilizando `find().projection()`.
---
# Sintaxe
A assinatura do método segue o conceito:
```java
Projections.computed(String fieldName, Bson expression)
```
Parâmetros:
|Parâmetro|Descrição|
|---|---|
|`fieldName`|Nome do novo campo criado|
|`expression`|Expressão MongoDB responsável pelo cálculo|
Exemplo:
```java
Projections.computed(
    "novoCampo",
    expression
)
```
Gera um campo chamado `novoCampo` no resultado.
---
# Criando um campo calculado
Imagine uma coleção de contas:
```json
{
  "_id": 1,
  "account_type": "checking",
  "balance": 2000
}
```
Queremos criar um novo campo chamado `adjusted_balance`, adicionando uma taxa de 10% ao saldo.
Código Java:
```java
collection.find()
    .projection(
        Projections.computed(
            "adjusted_balance",
            new Document(
                "$multiply",
                Arrays.asList("$balance", 1.10)
            )
        )
    );
```
O MongoDB interpreta como:
```jsx
{
    $project: {
        adjusted_balance: {
            $multiply: [
                "$balance",
                1.10
            ]
        }
    }
}
```
Resultado:
```json
{
  "_id": 1,
  "adjusted_balance": 2200
}
```
O campo:
```
adjusted_balance
```
não existia no documento original.
Ele foi criado durante a operação.
---
# Diferença entre `include()` e `computed()`
## `Projections.include()`
O método `include()` apenas retorna campos que já existem.
Exemplo:
```java
Projections.include("balance")
```
Documento original:
```json
{
  "_id": 1,
  "balance": 2000,
  "account_type": "checking"
}
```
Resultado:
```json
{
  "_id": 1,
  "balance": 2000
}
```
Nenhuma informação nova foi criada.
---
## `Projections.computed()`
O método `computed()` cria um novo campo.
Exemplo:
```java
Projections.computed(
    "double_balance",
    new Document(
        "$multiply",
        Arrays.asList("$balance", 2)
    )
)
```
Resultado:
```json
{
  "_id": 1,
  "double_balance": 4000
}
```
O campo foi calculado durante a consulta.
---
# Usando `computed()` com Aggregation Pipeline
O uso mais comum é dentro de um estágio `$project`.
Exemplo:
```java
List<Bson> pipeline = Arrays.asList(
    Aggregates.project(
        Projections.fields(
            Projections.include(
                "account_type",
                "balance"
            ),
            Projections.computed(
                "balance_category",
                new Document(
                    "$cond",
                    Arrays.asList(
                        new Document(
                            "$gte",
                            Arrays.asList("$balance", 1000)
                        ),
                        "high",
                        "low"
                    )
                )
            )
        )
    )
);
collection.aggregate(pipeline);
```
---
## Pipeline equivalente no MongoDB
O Java acima representa:
```jsx
{
    $project: {
        account_type: 1,
        balance: 1,
        balance_category: {
            $cond: [
                {
                    $gte: [
                        "$balance",
                        1000
                    ]
                },
                "high",
                "low"
            ]
        }
    }
}
```
---
## Resultado
Documento original:
```json
{
  "account_type": "checking",
  "balance": 2000
}
```
Resultado:
```json
{
  "account_type": "checking",
  "balance": 2000,
  "balance_category": "high"
}
```
---
# Exemplo com concatenação de campos
Também podemos criar campos usando operadores de string.
Documento:
```json
{
  "first_name": "Raffael",
  "last_name": "Queiroga"
}
```
Código:
```java
Projections.computed(
    "full_name",
    new Document(
        "$concat",
        Arrays.asList(
            "$first_name",
            " ",
            "$last_name"
        )
    )
)
```
Equivalente:
```jsx
{
    $project: {
        full_name: {
            $concat: [
                "$first_name",
                " ",
                "$last_name"
            ]
        }
    }
}
```
Resultado:
```json
{
  "full_name": "Raffael Queiroga"
}
```
---
# Combinando várias projeções com `fields()`
Normalmente, `computed()` é combinado com outras projeções.
Exemplo:
```java
Projections.fields(
    Projections.include("balance"),
    Projections.computed(
        "tax",
        new Document(
            "$multiply",
            Arrays.asList("$balance", 0.1)
        )
    )
)
```
Resultado:
```json
{
  "balance": 2000,
  "tax": 200
}
```
---
# Diferença entre métodos de projeção
|Método|Função|
|---|---|
|`include()`|Mantém campos existentes|
|`exclude()`|Remove campos existentes|
|`computed()`|Cria novos campos calculados|
|`fields()`|Combina múltiplas projeções|
---
# Relação com `$project`
No MongoDB Shell:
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
No Java Driver:
```java
Aggregates.project(
    Projections.computed(
        "total",
        new Document(
            "$multiply",
            Arrays.asList("$price", "$quantity")
        )
    )
)
```
O objetivo é o mesmo: criar um campo calculado dentro do resultado.
---
# Como pensar sobre `computed()`
Fluxo:
```
Documento original
        |
        v
$project
        |
        v
computed()
        |
        v
Expressão MongoDB
        |
        v
Novo campo calculado
        |
        v
Resultado final
```
Exemplo:
```java
Projections.computed(
    "total",
    new Document("$multiply", ...)
)
```
Significa:
- `total` → nome do campo criado.
- `$multiply` → regra de cálculo.
- Resultado → novo campo retornado.
---
# Pontos importantes para lembrar
- `Projections.computed()` cria campos que não existem no documento original.
- Ele utiliza expressões BSON para definir como o valor será calculado.
- É muito utilizado junto com `$project`.
- Pode ser usado com operadores como:
	- `$multiply`
	- `$concat`
	- `$cond`
	- `$sum`
	- `$avg`
- `include()` apenas seleciona campos existentes.
- `computed()` transforma a saída da consulta sem alterar os dados armazenados.
---
# Resumo
`Projections.computed()` é o recurso do MongoDB Java Driver utilizado para representar campos calculados em projeções.
Estrutura:
```
Projections.computed()
        |
        v
Nome do campo
        +
        |
        v
Expressão BSON
        |
        v
Novo campo no resultado
```
Ele permite criar consultas mais poderosas, transformando documentos durante a leitura sem modificar os dados persistidos no MongoDB.