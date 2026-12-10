## Introdução
O estágio `**$out**` dentro de uma **Aggregation Pipeline** do MongoDB é utilizado para **salvar o resultado final de uma agregação em uma coleção**.
Normalmente, uma agregação apenas retorna documentos como resultado da consulta:
```jsx
db.collection.aggregate([
    {
        $stage: {}
    }
])
```
Com o `$out`, o comportamento muda:

> O resultado produzido pelo pipeline é gravado permanentemente em uma coleção dentro do banco de dados.
Estrutura básica:
```jsx
{
    $out: "nome_da_colecao"
}
```
---
# Exemplo básico utilizando `$out`
Imagine uma coleção chamada `sales`:
```jsx
db.sales.aggregate([
    {
        $match: {
            status: "completed"
        }
    },
    {
        $group: {
            _id: "$customer_id",
            totalSpent: {
                $sum: "$amount"
            }
        }
    },
    {
        $out: "customer_totals"
    }
])
```
Esse pipeline possui três etapas:
## 1. `$match`
Filtra apenas vendas concluídas:
```jsx
{
    $match: {
        status: "completed"
    }
}
```
---
## 2. `$group`
Agrupa as vendas por cliente:
```jsx
{
    $group: {
        _id: "$customer_id",
        totalSpent: {
            $sum: "$amount"
        }
    }
}
```
Resultado temporário:
```json
{
    "_id": 101,
    "totalSpent": 3500
}
```
---
## 3. `$out`
Salva o resultado:
```jsx
{
    $out: "customer_totals"
}
```
O MongoDB cria uma coleção:
```
customer_totals
```
contendo:
```json
{
    "_id": 101,
    "totalSpent": 3500
}
```
---
# Como o `$out` funciona
Quando o pipeline chega no `$out`:
1. O MongoDB executa todos os estágios anteriores.
2. Obtém o resultado final.
3. Cria ou substitui a coleção de destino.
4. Grava os documentos resultantes.
Fluxo:
```
Coleção original
        |
        v
Aggregation Pipeline
        |
        v
Resultado final
        |
        v
$out
        |
        v
Nova coleção permanente
```
---
# `$out` cria uma nova coleção
Se a coleção informada não existir:
```jsx
{
    $out: "sales_report"
}
```
O MongoDB cria automaticamente:
```
database
 |
 |-- sales
 |
 |-- customers
 |
 |-- sales_report
```
A nova coleção passa a existir como qualquer outra coleção do banco.
---
# `$out` substitui uma coleção existente
Um ponto importante:

> O `$out` não adiciona documentos em uma coleção existente. Ele substitui o conteúdo dela.
Exemplo:
Coleção existente:
```
daily_report
```
Antes:
```json
[
    {
        "day": "Monday",
        "sales": 100
    }
]
```
Pipeline:
```jsx
db.sales.aggregate([
    {
        $group: {
            _id: "$day",
            sales: {
                $sum: "$amount"
            }
        }
    },
    {
        $out: "daily_report"
    }
])
```
Depois:
```json
[
    {
        "_id": "Tuesday",
        "sales": 500
    },
    {
        "_id": "Wednesday",
        "sales": 700
    }
]
```
O documento antigo foi substituído.
---
# Diferença entre `$out` e `$merge`
O MongoDB possui outro estágio parecido chamado `$merge`.
## `$out`
Características:
- Substitui completamente a coleção.
- Possui comportamento simples.
- Usado para gerar relatórios ou reconstruir coleções.
Exemplo:
```jsx
{
    $out: "monthly_sales"
}
```
Funcionamento:
```
Resultado da agregação
          |
          v
Substitui coleção inteira
```
---
## `$merge`
O `$merge` oferece mais controle sobre como os documentos serão persistidos.
Permite:
- Inserir novos documentos.
- Atualizar documentos existentes.
- Mesclar resultados.
- Definir comportamento para conflitos.
Exemplo:
```jsx
{
    $merge: {
        into: "monthly_sales",
        whenMatched: "merge",
        whenNotMatched: "insert"
    }
}
```
Comportamento:
|Situação|Ação|
|---|---|
|Documento já existe|Atualiza|
|Documento não existe|Insere|
---
# Comparação entre `$out` e `$merge`
|Característica|`$out`|`$merge`|
|---|---|---|
|Cria coleção|Sim|Sim|
|Substitui coleção inteira|Sim|Não necessariamente|
|Atualiza documentos existentes|Não|Sim|
|Insere novos documentos|Sim|Sim|
|Controle sobre conflitos|Baixo|Alto|
|Uso comum|Relatórios completos|Atualizações incrementais|
---
# Casos de uso do `$out`
## 1. Criar coleções de relatórios
Exemplo:
```jsx
db.transactions.aggregate([
    {
        $group: {
            _id: "$category",
            revenue: {
                $sum: "$price"
            }
        }
    },
    {
        $out: "category_report"
    }
])
```
Resultado:
```json
{
    "_id": "electronics",
    "revenue": 50000
}
```
A coleção `category_report` passa a armazenar o relatório pronto.
---
# 2. Criar dados processados
Imagine uma coleção com dados brutos:
```
raw_logs
```
Podemos gerar uma coleção tratada:
```
processed_logs
```
Pipeline:
```jsx
db.raw_logs.aggregate([
    {
        $project: {
            timestamp: 1,
            message: 1,
            severity: 1
        }
    },
    {
        $out: "processed_logs"
    }
])
```
Resultado:
```
raw_logs
    |
    v
Aggregation
    |
    v
processed_logs
```
---
# 3. Criar cache de consultas pesadas
Algumas agregações podem ser caras:
```jsx
db.orders.aggregate([
    // vários estágios complexos
    {
        $out: "cached_statistics"
    }
])
```
Depois a aplicação pode consultar diretamente:
```jsx
db.cached_statistics.find()
```
Em vez de recalcular todos os dados novamente.
---
# Usando `$out` no Java Driver
No driver oficial do MongoDB para Java, o `$out` pode ser criado usando `Aggregates.out()`.
Exemplo:
```java
MongoCollection<Document> collection =
        database.getCollection("orders");
collection.aggregate(Arrays.asList(
    Aggregates.match(
        Filters.eq("status", "completed")
    ),
    Aggregates.group(
        "$customer_id",
        Accumulators.sum("total", "$amount")
    ),
    Aggregates.out("customer_totals")
));
```
Pipeline equivalente:
```
orders
   |
   v
$match
   |
   v
$group
   |
   v
$out
   |
   v
customer_totals
```
---
# Limitações do `$out`
## Deve ser o último estágio
Correto:
```jsx
[
    {
        $match: {}
    },
    {
        $group: {}
    },
    {
        $out: "result"
    }
]
```
Incorreto:
```jsx
[
    {
        $out: "result"
    },
    {
        $match: {}
    }
]
```
O `$out` encerra o pipeline porque ele grava o resultado final.
---
## Não retorna documentos ao cliente
Quando utilizamos:
```jsx
db.collection.aggregate([
    {
        $out: "result"
    }
])
```
O resultado não é enviado como documentos para a aplicação.
O objetivo é persistir os dados.
---
## Precisa de permissão de escrita
Como o `$out` modifica o banco, o usuário precisa possuir permissões adequadas.
---
# Resumo dos principais estágios da Aggregation
|Estágio|Função|
|---|---|
|`$match`|Filtra documentos|
|`$group`|Agrupa e calcula valores|
|`$project`|Controla campos de saída|
|`$set`|Cria ou modifica campos|
|`$sort`|Ordena documentos|
|`$limit`|Limita resultados|
|`$out`|Salva resultado em uma coleção substituindo o conteúdo|
|`$merge`|Salva resultados com controle de atualização e inserção|
---
## Resumo final
O estágio `**$out**` transforma o resultado de uma **Aggregation Pipeline** em uma coleção permanente.
Ele é utilizado principalmente para:
- Criar relatórios materializados.
- Armazenar resultados de consultas complexas.
- Criar coleções derivadas.
- Fazer cache de dados processados.
A principal diferença para uma consulta comum é:
```
aggregate()
        |
        v
Resultado temporário
```
com `$out`:
```
aggregate()
        |
        v
Resultado
        |
        v
Coleção permanente no MongoDB
```
Quando a necessidade é substituir completamente uma coleção com o resultado de uma agregação, `$out` é a opção adequada. Quando é necessário atualizar ou combinar dados existentes, normalmente utiliza-se `$merge`.