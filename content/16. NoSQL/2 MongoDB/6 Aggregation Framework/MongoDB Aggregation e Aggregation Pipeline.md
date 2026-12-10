## Introdução
A **Aggregation** (agregação) é um dos recursos mais importantes do MongoDB para realizar consultas avançadas e análises de dados.
Enquanto o método `find()` é utilizado principalmente para recuperar documentos que correspondem a um filtro, a **Aggregation** permite criar um fluxo de processamento capaz de:
- Filtrar documentos.
- Agrupar informações.
- Calcular valores.
- Transformar estruturas.
- Ordenar resultados.
- Combinar dados entre coleções.
- Gerar relatórios e análises.
A ideia principal é que os documentos passam por uma sequência de etapas chamada **Aggregation Pipeline**.
---
# O que é Aggregation?
Aggregation é o processo de coletar documentos, aplicar operações sobre eles e gerar um novo resultado.
Diferente de uma consulta simples, a agregação permite manipular os dados antes de retorná-los.
Exemplo de uma coleção `sales`:
```json
[
  {
    "product": "Notebook",
    "category": "Eletrônicos",
    "price": 3000
  },
  {
    "product": "Mouse",
    "category": "Eletrônicos",
    "price": 100
  },
  {
    "product": "Cadeira",
    "category": "Móveis",
    "price": 500
  }
]
```
Podemos utilizar Aggregation para calcular o total vendido por categoria.
Resultado:
```json
[
  {
    "_id": "Eletrônicos",
    "total": 3100
  },
  {
    "_id": "Móveis",
    "total": 500
  }
]
```
Nesse caso, o MongoDB:
1. Agrupa os documentos pela categoria.
2. Soma os valores de `price`.
3. Retorna uma nova estrutura de resultado.
---
# O que é um Stage?
Um **Stage** (estágio) é uma etapa individual dentro de uma Aggregation Pipeline.
Cada estágio recebe documentos como entrada, realiza uma operação e envia o resultado para o próximo estágio.
Características:
- Recebe documentos temporariamente.
- Executa uma transformação.
- Não modifica os documentos armazenados.
- Passa o resultado para o próximo estágio.
Exemplo:
```jsx
{
    $match: {
        category: "Eletrônicos"
    }
}
```
Esse stage filtra somente documentos da categoria `"Eletrônicos"`.
Ele não remove documentos da coleção.
---
# O que é uma Aggregation Pipeline?
Uma **Aggregation Pipeline** é uma sequência ordenada de stages executados pelo MongoDB.
A ideia é semelhante a uma linha de produção:
```
Documentos originais
        |
        v
     Stage 1
        |
        v
     Stage 2
        |
        v
     Stage 3
        |
        v
Resultado final
```
Cada etapa recebe o resultado da etapa anterior.
---
# Estrutura básica de uma Pipeline
A sintaxe geral:
```jsx
db.collection.aggregate([
    {
        $stage1: {
            expression1,
            expression2
        }
    },
    {
        $stage2: {
            expression1
        }
    }
])
```
Componentes:
|Elemento|Função|
|---|---|
|`aggregate()`|Executa uma operação de agregação|
|`[]`|Lista contendo os stages|
|`$stage`|Operação executada naquela etapa|
---
# Exemplo de Aggregation Pipeline
Considere uma coleção `orders`:
```json
[
  {
    "customer": "João",
    "status": "completed",
    "total": 200
  },
  {
    "customer": "Maria",
    "status": "pending",
    "total": 100
  },
  {
    "customer": "Pedro",
    "status": "completed",
    "total": 300
  }
]
```
Objetivo:
1. Buscar apenas pedidos concluídos.
2. Somar o valor total.
Pipeline:
```jsx
db.orders.aggregate([
    {
        $match: {
            status: "completed"
        }
    },
    {
        $group: {
            _id: null,
            totalSales: {
                $sum: "$total"
            }
        }
    }
])
```
---
# Stage `$match`
O `$match` funciona como um filtro.
Ele possui comportamento semelhante ao `find()` ou ao `WHERE` do SQL.
Exemplo:
```jsx
{
    $match: {
        status: "completed"
    }
}
```
Entrada:
```json
[
  {
    "customer": "João",
    "status": "completed",
    "total": 200
  },
  {
    "customer": "Maria",
    "status": "pending",
    "total": 100
  }
]
```
Após o `$match`:
```json
[
  {
    "customer": "João",
    "status": "completed",
    "total": 200
  }
]
```
Apenas documentos que satisfazem a condição continuam na pipeline.
---
# Stage `$group`
O `$group` agrupa documentos e permite executar operações de agregação.
Exemplo:
```jsx
{
    $group: {
        _id: null,
        totalSales: {
            $sum: "$total"
        }
    }
}
```
Elementos:
|Campo|Função|
|---|---|
|`_id`|Define como os documentos serão agrupados|
|`$sum`|Executa uma soma|
|`$total`|Campo utilizado no cálculo|
Resultado:
```json
{
  "_id": null,
  "totalSales": 500
}
```
---
# Principais Stages do MongoDB Aggregation
## `$match`
Responsável por filtrar documentos.
Equivalente ao:
```sql
WHERE
```
Exemplo:
```jsx
{
    $match: {
        age: {
            $gte: 18
        }
    }
}
```
Retorna documentos onde `age` é maior ou igual a 18.
---
## `$group`
Agrupa documentos.
Equivalente ao:
```sql
GROUP BY
```
Exemplo:
```jsx
{
    $group: {
        _id: "$category",
        count: {
            $sum: 1
        }
    }
}
```
Conta quantos documentos existem por categoria.
---
## `$sort`
Ordena documentos.
Exemplo:
```jsx
{
    $sort: {
        price: -1
    }
}
```
Ordenação:
- `1` → crescente.
- `1` → decrescente.
---
## `$project`
Define quais campos aparecem no resultado.
Exemplo:
```jsx
{
    $project: {
        name: 1,
        price: 1
    }
}
```
Resultado:
```json
{
  "name": "Notebook",
  "price": 3000
}
```
---
## `$limit`
Limita a quantidade de documentos retornados.
Exemplo:
```jsx
{
    $limit: 10
}
```
Retorna apenas os primeiros 10 documentos.
---
## `$lookup`
Realiza uma junção entre coleções.
É semelhante ao `JOIN` do SQL.
Exemplo:
```jsx
{
    $lookup: {
        from: "customers",
        localField: "customerId",
        foreignField: "_id",
        as: "customer"
    }
}
```
Ele combina dados de duas coleções diferentes.
---
# Comparação entre MongoDB Aggregation e SQL
MongoDB:
```jsx
db.orders.aggregate([
    {
        $group: {
            _id: "$status",
            total: {
                $sum: "$amount"
            }
        }
    }
])
```
SQL equivalente:
```sql
SELECT status, SUM(amount)
FROM orders
GROUP BY status;
```
Correspondência:
|MongoDB|SQL|
|---|---|
|`$match`|`WHERE`|
|`$group`|`GROUP BY`|
|`$lookup`|`JOIN`|
|`$sort`|`ORDER BY`|
|`$project`|`SELECT`|
---
# Características importantes da Aggregation
## Não altera os documentos originais
A pipeline trabalha com uma visão temporária dos dados.
Exemplo:
```jsx
db.users.aggregate([
    {
        $project: {
            name: 1
        }
    }
])
```
O resultado mostra apenas o campo `name`, mas o documento original continua com todos os campos armazenados.
---
## A ordem dos stages importa
Estas duas pipelines possuem comportamentos diferentes:
```jsx
[
    {
        $match: {}
    },
    {
        $group: {}
    }
]
```
e:
```jsx
[
    {
        $group: {}
    },
    {
        $match: {}
    }
]
```
Normalmente, filtros como `$match` são colocados no início para reduzir a quantidade de documentos processados.
---
## Cada Stage recebe o resultado do anterior
Exemplo:
```
Coleção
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
Dados agrupados
   |
   v
$sort
   |
   v
Resultado final
```
---
# Aggregation no Java Driver
No Java Driver, o conceito é o mesmo.
A aplicação cria uma lista de stages e envia para o método `aggregate()` da coleção.
Fluxo:
```
MongoCollection<Document>
          |
          v
Lista de Stages
          |
          v
aggregate()
          |
          v
Resultado processado
```
Exemplo conceitual:
```java
collection.aggregate(stages);
```
---
# Resumo
|Conceito|Descrição|
|---|---|
|Aggregation|Mecanismo para processar e analisar dados|
|Stage|Uma etapa individual da pipeline|
|Aggregation Pipeline|Sequência ordenada de stages|
|`aggregate()`|Executa a pipeline|
|`$match`|Filtra documentos|
|`$group`|Agrupa documentos|
|`$sort`|Ordena resultados|
|`$project`|Controla campos retornados|
|`$limit`|Limita resultados|
|`$lookup`|Junta coleções|
---
# Pontos importantes para prova
- Aggregation é usada para consultas complexas e análises.
- Uma pipeline é formada por vários stages executados em ordem.
- Stages não alteram os documentos originais.
- `$match` normalmente deve aparecer no início para melhorar desempenho.
- `$group` é usado para cálculos como soma, média e contagem.
- `$lookup` é o equivalente ao `JOIN` em bancos relacionais.
- O método utilizado para executar uma agregação é `aggregate()`.
- No Java Driver, a mesma lógica é aplicada através da API de agregação da coleção.