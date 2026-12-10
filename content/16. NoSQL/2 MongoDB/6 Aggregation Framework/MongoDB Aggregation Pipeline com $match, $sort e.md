## Visão geral
No MongoDB Aggregation Pipeline, os estágios `$match`, `$sort` e `$project` são frequentemente utilizados em conjunto para realizar consultas mais refinadas e preparar os dados antes de retorná-los.
Esse pipeline possui três etapas principais:
1. `**$match**` → Filtra os documentos que atendem a determinados critérios.
2. `**$sort**` → Ordena os documentos encontrados.
3. `**$project**` → Define quais campos serão retornados e permite criar novos campos calculados.
Fluxo de execução:
```
Documentos da Collection
          |
          v
       $match
          |
          v
       $sort
          |
          v
      $project
          |
          v
    Resultado final
```
---
# Criando a conexão com MongoDB
Exemplo de conexão utilizando o MongoDB Java Driver:
```java
String connectionString = System.getProperty("mongodb.uri");
try (MongoClient mongoClient = MongoClients.create(connectionString)) {
    MongoDatabase db = mongoClient.getDatabase("bank");
    MongoCollection<Document> accounts = db.getCollection("accounts");
    matchSortAndProjectStages(accounts);
}
```
## Componentes utilizados
|Código|Responsabilidade|
|---|---|
|`MongoClient`|Cria uma conexão com o servidor MongoDB|
|`getDatabase()`|Seleciona o banco de dados|
|`getCollection()`|Acessa uma collection específica|
Exemplo de documento armazenado na collection:
```json
{
    "account_id": "12345",
    "account_type": "checking",
    "balance": 2500
}
```
---
# Estágio `$match`
## Conceito
O estágio `$match` funciona como um filtro dentro do pipeline de agregação.
Ele seleciona apenas os documentos que satisfazem determinadas condições.
No Java Driver:
```java
Bson matchStage =
    Aggregates.match(
        Filters.and(
            Filters.gt("balance", 1500),
            Filters.eq("account_type", "checking")
        )
    );
```
Esse código representa:
```jsx
{
    $match: {
        balance: {
            $gt: 1500
        },
        account_type: "checking"
    }
}
```
---
## Entendendo os filtros
### `Filters.gt()`
Representa o operador:
```jsx
$gt
```
Significa:
```
greater than
```
Ou seja:
"maior que"
Exemplo:
```java
Filters.gt("balance", 1500)
```
Equivale a:
```jsx
balance > 1500
```
---
### `Filters.eq()`
Representa:
```jsx
$eq
```
Significa:
"Igual a"
Exemplo:
```java
Filters.eq("account_type", "checking")
```
Equivale a:
```jsx
account_type = "checking"
```
---
## Exemplo de funcionamento
Antes do `$match`:
```json
[
    {
        "account_id": "001",
        "account_type": "checking",
        "balance": 2000
    },
    {
        "account_id": "002",
        "account_type": "saving",
        "balance": 5000
    },
    {
        "account_id": "003",
        "account_type": "checking",
        "balance": 800
    }
]
```
Depois do filtro:
```json
[
    {
        "account_id": "001",
        "account_type": "checking",
        "balance": 2000
    }
]
```
Os documentos que não atendem aos critérios são removidos do pipeline.
---
# Estágio `$sort`
## Conceito
O estágio `$sort` organiza os documentos de acordo com um ou mais campos.
Código Java:
```java
Bson sortStage =
    Aggregates.sort(
        Sorts.orderBy(
            descending("balance")
        )
    );
```
Representação MongoDB:
```jsx
{
    $sort: {
        balance: -1
    }
}
```
---
## Direção da ordenação
No MongoDB:
|Valor|Ordem|
|---|---|
|`1`|Crescente|
|`-1`|Decrescente|
Exemplo:
```jsx
{
    $sort: {
        balance: -1
    }
}
```
Ordena:
```
Maior saldo → Menor saldo
```
---
## Exemplo
Entrada:
```json
[
    {
        "account_id": "001",
        "balance": 2000
    },
    {
        "account_id": "002",
        "balance": 5000
    },
    {
        "account_id": "003",
        "balance": 3000
    }
]
```
Após `$sort`:
```json
[
    {
        "account_id": "002",
        "balance": 5000
    },
    {
        "account_id": "003",
        "balance": 3000
    },
    {
        "account_id": "001",
        "balance": 2000
    }
]
```
---
# Estágio `$project`
## Conceito
O estágio `$project` controla a estrutura dos documentos retornados.
Ele permite:
- Incluir campos existentes;
- Remover campos;
- Renomear campos;
- Criar campos calculados.
Código Java:
```java
Bson projectStage =
    Aggregates.project(
        Projections.fields(
            Projections.include(
                "account_id",
                "account_type",
                "balance"
            ),
            Projections.computed(
                "euro_balance",
                new Document(
                    "$divide",
                    asList("$balance", 1.20F)
                )
            ),
            Projections.excludeId()
        )
    );
```
---
# Incluindo campos com `Projections.include`
Código:
```java
Projections.include(
    "account_id",
    "account_type",
    "balance"
)
```
Mantém apenas:
```json
{
    "account_id": "001",
    "account_type": "checking",
    "balance": 2400
}
```
Outros campos não especificados são removidos.
---
# Criando campos calculados com `Projections.computed`
O método:
```java
Projections.computed()
```
permite criar um novo campo utilizando operadores de agregação.
Exemplo:
```java
Projections.computed(
    "euro_balance",
    new Document(
        "$divide",
        asList("$balance", 1.20F)
    )
)
```
Gera:
```jsx
{
    $project: {
        euro_balance: {
            $divide: [
                "$balance",
                1.20
            ]
        }
    }
}
```
---
## Entendendo `$divide`
O operador:
```jsx
$divide
```
realiza uma divisão entre valores.
Estrutura:
```jsx
{
    $divide: [
        valor1,
        valor2
    ]
}
```
Neste caso:
```jsx
{
    $divide: [
        "$balance",
        1.20
    ]
}
```
O MongoDB pega o valor do campo `balance` e divide por `1.20`.
Exemplo:
Documento:
```json
{
    "balance": 2400
}
```
Cálculo:
```
2400 / 1.20 = 2000
```
Resultado:
```json
{
    "balance": 2400,
    "euro_balance": 2000
}
```
---
# Removendo o campo `_id`
Por padrão, todo documento retornado pelo MongoDB possui o campo:
```json
{
    "_id": ObjectId("...")
}
```
Para removê-lo:
```java
Projections.excludeId()
```
Gera:
```jsx
{
    _id: 0
}
```
Resultado:
Antes:
```json
{
    "_id": "123abc",
    "account_id": "001"
}
```
Depois:
```json
{
    "account_id": "001"
}
```
---
# Executando o Aggregation Pipeline
O pipeline é executado através do método:
```java
accounts.aggregate(
    asList(
        matchStage,
        sortStage,
        projectStage
    )
)
.forEach(
    document -> System.out.print(document.toJson())
);
```
A ordem dos estágios será:
```jsx
[
    {
        $match: {
            balance: {
                $gt: 1500
            },
            account_type: "checking"
        }
    },
    {
        $sort: {
            balance: -1
        }
    },
    {
        $project: {
            account_id: 1,
            account_type: 1,
            balance: 1,
            euro_balance: {
                $divide: [
                    "$balance",
                    1.20
                ]
            },
            _id: 0
        }
    }
]
```
---
# Resultado final
Dados iniciais:
```json
[
    {
        "account_id": "A1",
        "account_type": "checking",
        "balance": 3000
    },
    {
        "account_id": "A2",
        "account_type": "checking",
        "balance": 1800
    },
    {
        "account_id": "A3",
        "account_type": "saving",
        "balance": 9000
    }
]
```
Após o pipeline:
```json
{
    "account_id": "A1",
    "account_type": "checking",
    "balance": 3000,
    "euro_balance": 2500
}
```
```json
{
    "account_id": "A2",
    "account_type": "checking",
    "balance": 1800,
    "euro_balance": 1500
}
```
O documento `A3` foi removido porque:
```
account_type != checking
```
---
# Importância da ordem dos estágios
A ordem dentro do pipeline altera o resultado e pode impactar a performance.
Exemplo:
```java
aggregate(
    asList(
        matchStage,
        sortStage,
        projectStage
    )
)
```
Executa:
## 1. `$match`
Reduz a quantidade de documentos processados.
## 2. `$sort`
Ordena somente os documentos restantes.
## 3. `$project`
Prepara a saída final.
---
# Boas práticas
## Coloque `$match` no início quando possível
Exemplo:
```jsx
[
    {
        $match: {
            status: "active"
        }
    },
    {
        $sort: {
            createdAt: -1
        }
    }
]
```
Benefícios:
- Menos documentos passam pelo pipeline;
- Menor custo de processamento;
- Maior chance de utilização de índices.
---
# Resumo dos estágios
|Estágio|Função|Java Driver|
|---|---|---|
|`$match`|Filtrar documentos|`Aggregates.match()`|
|`$sort`|Ordenar documentos|`Aggregates.sort()`|
|`$project`|Definir saída e criar campos|`Aggregates.project()`|
---
# Conceito principal
Um Aggregation Pipeline no MongoDB funciona como uma sequência de transformações. Cada estágio recebe o resultado do estágio anterior e modifica os documentos antes de enviá-los para a próxima etapa.
Nesse exemplo:
```
Filtrar contas válidas
        ↓
Ordenar por saldo
        ↓
Formatar resultado
        ↓
Retornar documentos finais
```
O uso combinado de `$match`, `$sort` e `$project` é uma das formas mais comuns de construir consultas analíticas e relatórios utilizando MongoDB.