O estágio `**$match**` e o estágio `**$group**` são dois dos recursos mais utilizados dentro de uma **Aggregation Pipeline** do MongoDB.
Eles geralmente aparecem juntos porque seguem uma lógica comum:
1. `**$match**` → reduz os documentos que serão processados.
2. `**$group**` → agrupa esses documentos e calcula informações agregadas.
No **MongoDB Java Driver**, esses estágios são criados através da classe `Aggregates`.
---
# 1. Criando um `$match` em Java
O `$match` funciona como um filtro dentro do pipeline.
Ele possui comportamento semelhante ao método `find()`:
MongoDB:
```jsx
db.accounts.find({
    account_id: "MDB310054629"
})
```
Aggregation:
```jsx
{
    $match: {
        account_id: "MDB310054629"
    }
}
```
No Java Driver:
```java
Bson matchStage = Aggregates.match(
    Filters.eq("account_id", "MDB310054629")
);
```
Esse código gera:
```jsx
{
    $match: {
        account_id: "MDB310054629"
    }
}
```
---
## Entendendo `Aggregates.match()`
O método:
```java
Aggregates.match(filtro)
```
cria um estágio `$match`.
Ele recebe um objeto `Bson` representando a condição de filtro.
Exemplo:
```java
Aggregates.match(
    Filters.eq("status", "completed")
)
```
Representa:
```jsx
{
    $match: {
        status: "completed"
    }
}
```
---
## Entendendo `Filters.eq()`
O método:
```java
Filters.eq("campo", valor)
```
cria uma condição de igualdade.
Exemplo:
```java
Filters.eq("account_type", "checking")
```
Significa:

> Retorne documentos onde `account_type` seja igual a `"checking"`.
---
# Exemplo completo com `$match`
```java
private static void matchStage(MongoCollection<Document> accounts){
    Bson matchStage = Aggregates.match(
        Filters.eq("account_id", "MDB310054629")
    );
    accounts.aggregate(
        Arrays.asList(matchStage)
    )
    .forEach(document ->
        System.out.println(document.toJson())
    );
}
```
Pipeline gerado:
```jsx
db.accounts.aggregate([
    {
        $match: {
            account_id: "MDB310054629"
        }
    }
])
```
---
# 2. Criando um `$group` em Java
O `$group` é utilizado para:
- agrupar documentos;
- realizar cálculos;
- gerar relatórios.
Ele é equivalente ao `GROUP BY` do SQL.
Exemplo SQL:
```sql
SELECT
    account_type,
    SUM(balance),
    AVG(balance)
FROM accounts
GROUP BY account_type;
```
MongoDB:
```jsx
{
    $group: {
        _id: "$account_type",
        total_balance: {
            $sum: "$balance"
        },
        average_balance: {
            $avg: "$balance"
        }
    }
}
```
---
## Criando `$group` no Java Driver
Código:
```java
Bson groupStage = Aggregates.group(
    "$account_type",
    Accumulators.sum("total_balance", "$balance"),
    Accumulators.avg("average_balance", "$balance")
);
```
Gera:
```jsx
{
    $group: {
        _id: "$account_type",
        total_balance: {
            $sum: "$balance"
        },
        average_balance: {
            $avg: "$balance"
        }
    }
}
```
---
# Entendendo o campo `_id` no `$group`
Dentro do `$group`, o campo `_id` define **a chave de agrupamento**.
Ele não representa necessariamente o `_id` original do documento.
Exemplo:
```jsx
{
    $group: {
        _id: "$account_type"
    }
}
```
Significa:

> Agrupe todos os documentos que possuem o mesmo `account_type`.
---
Documentos:
```json
[
  {
    "account_type": "checking",
    "balance": 1000
  },
  {
    "account_type": "checking",
    "balance": 3000
  },
  {
    "account_type": "savings",
    "balance": 5000
  }
]
```
O MongoDB cria dois grupos:
```
checking
    1000
    3000
savings
    5000
```
Resultado:
```json
[
  {
    "_id": "checking"
  },
  {
    "_id": "savings"
  }
]
```
---
# Accumulators no `$group`
Os acumuladores são responsáveis pelos cálculos dentro de cada grupo.
Principais:
|Acumulador|Função|
|---|---|
|`$sum`|Soma valores|
|`$avg`|Calcula média|
|`$min`|Retorna menor valor|
|`$max`|Retorna maior valor|
|`$count`|Conta documentos|
No Java Driver eles ficam na classe `Accumulators`.
---
# Usando `sum()`
Java:
```java
Accumulators.sum(
    "total_balance",
    "$balance"
)
```
MongoDB:
```jsx
{
    total_balance: {
        $sum: "$balance"
    }
}
```
Exemplo:
Dados:
```json
[
  {
    "account_type": "checking",
    "balance": 1000
  },
  {
    "account_type": "checking",
    "balance": 3000
  }
]
```
Resultado:
```json
{
    "_id": "checking",
    "total_balance": 4000
}
```
---
# Usando `avg()`
Java:
```java
Accumulators.avg(
    "average_balance",
    "$balance"
)
```
MongoDB:
```jsx
{
    average_balance: {
        $avg: "$balance"
    }
}
```
Resultado:
```json
{
    "_id": "checking",
    "average_balance": 2000
}
```
---
# Usando `$match` e `$group juntos`
Exemplo:
```java
accounts.aggregate(
    Arrays.asList(
        matchStage,
        groupStage
    )
);
```
Representa:
```jsx
db.accounts.aggregate([
    {
        $match: {
            account_id: "MDB310054629"
        }
    },
    {
        $group: {
            _id: "$account_type",
            total_balance: {
                $sum: "$balance"
            },
            average_balance: {
                $avg: "$balance"
            }
        }
    }
])
```
---
# Fluxo da execução
A pipeline funciona desta forma:
```
Coleção accounts
        |
        v
     $match
        |
        v
Documentos filtrados
        |
        v
     $group
        |
        v
Resultado agregado
```
---
# Exemplo completo
Coleção `accounts`:
```json
[
  {
    "account_id": "MDB310054629",
    "account_type": "checking",
    "balance": 1000
  },
  {
    "account_id": "MDB310054629",
    "account_type": "checking",
    "balance": 3000
  },
  {
    "account_id": "MDB310054629",
    "account_type": "savings",
    "balance": 5000
  }
]
```
Depois do `$match`:
```json
[
  {
    "account_type": "checking",
    "balance": 1000
  },
  {
    "account_type": "checking",
    "balance": 3000
  },
  {
    "account_type": "savings",
    "balance": 5000
  }
]
```
Depois do `$group`:
```json
[
  {
    "_id": "checking",
    "total_balance": 4000,
    "average_balance": 2000
  },
  {
    "_id": "savings",
    "total_balance": 5000,
    "average_balance": 5000
  }
]
```
---
# Por que colocar `$match` antes do `$group`?
A ordem dos estágios influencia o desempenho.
Menos eficiente:
```
10 milhões de documentos
        |
        v
      $group
        |
        v
      $match
```
Nesse caso, o MongoDB precisa agrupar muitos documentos que talvez nem fossem necessários.
---
Mais eficiente:
```
10 milhões de documentos
        |
        v
      $match
        |
        v
Poucos documentos
        |
        v
      $group
```
O `$group` trabalha com uma quantidade menor de dados.
---
# Resumo
|Componente|Função|Equivalente SQL|
|---|---|---|
|`$match`|Filtrar documentos|`WHERE`|
|`$group`|Agrupar documentos|`GROUP BY`|
|`_id` no `$group`|Definir chave de agrupamento|Coluna do `GROUP BY`|
|`$sum`|Somar valores|`SUM()`|
|`$avg`|Calcular média|`AVG()`|
|`Aggregates.match()`|Criar `$match` em Java|—|
|`Aggregates.group()`|Criar `$group` em Java|—|
|`Accumulators.sum()`|Criar `$sum` em Java|—|
|`Accumulators.avg()`|Criar `$avg` em Java|—|
Em aplicações Java com MongoDB, a combinação:
```java
Aggregates.match(...)
Aggregates.group(...)
```
é uma das formas mais utilizadas para criar relatórios, estatísticas e consultas analíticas usando Aggregation Pipeline.