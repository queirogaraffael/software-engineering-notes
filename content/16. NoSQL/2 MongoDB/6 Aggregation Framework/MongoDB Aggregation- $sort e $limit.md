## Introdução
Dentro de uma **Aggregation Pipeline** do MongoDB, os estágios `$sort` e `$limit` são utilizados principalmente para:
- Ordenar documentos.
- Restringir a quantidade de documentos retornados.
Eles aparecem frequentemente em consultas como:
- "Quais são os 10 maiores clientes?"
- "Quais são os produtos mais vendidos?"
- "Quais são os registros mais recentes?"
A ideia principal é:
1. `**$sort**` → organiza os documentos.
2. `**$limit**` → mantém apenas uma quantidade específica de documentos.
Um padrão muito comum é:
```
Ordenar resultados
        |
        v
Selecionar apenas os primeiros registros
```
---
# Estágio `$sort`
O estágio `$sort` organiza documentos de acordo com um ou mais campos.
Sintaxe:
```jsx
{
  $sort: {
    campo: ordem
  }
}
```
A ordem pode ser:
|Valor|Tipo de ordenação|
|---|---|
|`1`|Crescente (ascending)|
|`-1`|Decrescente (descending)|
---
# Ordenação crescente
Exemplo utilizando uma coleção `students`:
```json
[
  {
    "name": "Ana",
    "score": 80
  },
  {
    "name": "Carlos",
    "score": 95
  },
  {
    "name": "João",
    "score": 70
  }
]
```
Pipeline:
```jsx
db.students.aggregate([
  {
    $sort: {
      score: 1
    }
  }
])
```
O campo `score` será ordenado do menor para o maior.
Resultado:
```json
[
  {
    "name": "João",
    "score": 70
  },
  {
    "name": "Ana",
    "score": 80
  },
  {
    "name": "Carlos",
    "score": 95
  }
]
```
---
# Ordenação decrescente
Para colocar os maiores valores primeiro:
```jsx
db.students.aggregate([
  {
    $sort: {
      score: -1
    }
  }
])
```
Resultado:
```json
[
  {
    "name": "Carlos",
    "score": 95
  },
  {
    "name": "Ana",
    "score": 80
  },
  {
    "name": "João",
    "score": 70
  }
]
```
---
# Ordenando por múltiplos campos
O `$sort` pode utilizar mais de um campo.
Exemplo:
```jsx
db.students.aggregate([
  {
    $sort: {
      grade: -1,
      name: 1
    }
  }
])
```
Funcionamento:
1. Primeiro ordena pela nota (`grade`) em ordem decrescente.
2. Caso existam notas iguais, ordena pelo nome em ordem alfabética.
---
## Exemplo
Antes:
```json
[
  {
    "name": "Carlos",
    "grade": 90
  },
  {
    "name": "Ana",
    "grade": 90
  },
  {
    "name": "João",
    "grade": 80
  }
]
```
Depois:
```json
[
  {
    "name": "Ana",
    "grade": 90
  },
  {
    "name": "Carlos",
    "grade": 90
  },
  {
    "name": "João",
    "grade": 80
  }
]
```
---
# Estágio `$limit`
O estágio `$limit` define quantos documentos continuam no pipeline.
Sintaxe:
```jsx
{
  $limit: quantidade
}
```
Exemplo:
```jsx
db.students.aggregate([
  {
    $limit: 2
  }
])
```
Resultado:
```json
[
  {
    "name": "Ana",
    "score": 80
  },
  {
    "name": "Carlos",
    "score": 95
  }
]
```
---
# Importante sobre `$limit`
O `$limit` não escolhe os melhores documentos.
Ele apenas pega os primeiros documentos que chegam naquele ponto da pipeline.
Exemplo:
```jsx
[
  {
    $limit: 5
  }
]
```
Significa:

> Retorne os primeiros 5 documentos encontrados.
Se você deseja os 5 maiores valores, precisa ordenar antes.
---
# Usando `$sort` e `$limit` juntos
Um caso muito comum:
```jsx
db.zips.aggregate([
  {
    $sort: {
      pop: -1
    }
  },
  {
    $limit: 5
  }
])
```
Essa pipeline significa:
1. Ordene pela população do maior para o menor.
2. Retorne apenas os cinco primeiros documentos.
---
## Exemplo
Dados:
```json
[
  {
    "city": "New York",
    "pop": 8000000
  },
  {
    "city": "Los Angeles",
    "pop": 4000000
  },
  {
    "city": "Chicago",
    "pop": 2700000
  },
  {
    "city": "Houston",
    "pop": 2300000
  },
  {
    "city": "Phoenix",
    "pop": 1600000
  },
  {
    "city": "Miami",
    "pop": 500000
  }
]
```
Primeiro:
```jsx
{
  $sort: {
    pop: -1
  }
}
```
Resultado:
```json
[
  {
    "city": "New York",
    "pop": 8000000
  },
  {
    "city": "Los Angeles",
    "pop": 4000000
  },
  {
    "city": "Chicago",
    "pop": 2700000
  },
  {
    "city": "Houston",
    "pop": 2300000
  },
  {
    "city": "Phoenix",
    "pop": 1600000
  },
  {
    "city": "Miami",
    "pop": 500000
  }
]
```
Depois:
```jsx
{
  $limit: 5
}
```
Resultado final:
```json
[
  {
    "city": "New York",
    "pop": 8000000
  },
  {
    "city": "Los Angeles",
    "pop": 4000000
  },
  {
    "city": "Chicago",
    "pop": 2700000
  },
  {
    "city": "Houston",
    "pop": 2300000
  },
  {
    "city": "Phoenix",
    "pop": 1600000
  }
]
```
Resultado:

> As cinco cidades com maior população.
---
# A ordem dos estágios importa
Aggregation Pipeline executa os estágios na ordem em que aparecem.
## Ordem correta para buscar maiores valores
```jsx
[
  {
    $sort: {
      pop: -1
    }
  },
  {
    $limit: 5
  }
]
```
Fluxo:
```
Todos os documentos
        |
        v
Ordenação pela população
        |
        v
Seleciona os 5 primeiros
        |
        v
Resultado final
```
---
## Ordem diferente
```jsx
[
  {
    $limit: 5
  },
  {
    $sort: {
      pop: -1
    }
  }
]
```
Agora:
1. Primeiro pega 5 documentos.
2. Depois ordena somente esses 5.
Fluxo:
```
Primeiros 5 documentos
        |
        v
Ordena esses documentos
        |
        v
Resultado final
```
Esse resultado pode não conter as cinco maiores cidades.
---
# Usando `$match`, `$sort` e `$limit`
Uma pipeline real normalmente combina vários estágios.
Exemplo:
```jsx
db.orders.aggregate([
  {
    $match: {
      status: "completed"
    }
  },
  {
    $sort: {
      total: -1
    }
  },
  {
    $limit: 10
  }
])
```
Funcionamento:
1. Filtra apenas pedidos concluídos.
2. Ordena pelo valor total.
3. Retorna os 10 pedidos de maior valor.
Equivalente:

> "Mostre os 10 pedidos concluídos mais caros."
---
# Caso comum: registros mais recentes
Exemplo:
```jsx
db.products.aggregate([
  {
    $sort: {
      createdAt: -1
    }
  },
  {
    $limit: 10
  }
])
```
Funcionamento:
```
Produtos
    |
    v
Ordena pela data mais recente
    |
    v
Mantém apenas 10 documentos
```
Resultado:

> Os últimos 10 produtos cadastrados.
---
# Comparação com SQL
MongoDB:
```jsx
db.orders.aggregate([
  {
    $sort: {
      total: -1
    }
  },
  {
    $limit: 10
  }
])
```
SQL equivalente:
```sql
SELECT *
FROM orders
ORDER BY total DESC
LIMIT 10;
```
---
# Boas práticas
## Use `$sort` antes de `$limit`
Quando o objetivo é criar rankings:
- maiores valores;
- menores valores;
- registros mais recentes;
- primeiros colocados.
Exemplo:
```jsx
[
  {
    $sort: {
      sales: -1
    }
  },
  {
    $limit: 10
  }
]
```
Significa:

> Ordene todas as vendas e pegue as 10 maiores.
---
# Resumo
|Estágio|Função|
|---|---|
|`$sort`|Ordena documentos|
|`$sort: {campo: 1}`|Ordem crescente|
|`$sort: {campo: -1}`|Ordem decrescente|
|`$limit`|Limita quantidade de documentos|
|`$sort` + `$limit`|Cria rankings e consultas "Top N"|
Regra prática:

> Sempre que a intenção for buscar "os maiores", "os menores", "os mais recentes" ou "os primeiros colocados", normalmente utilize `$sort` antes de `$limit`.