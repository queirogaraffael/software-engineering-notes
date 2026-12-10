## Introdução
Dentro de uma **Aggregation Pipeline** do MongoDB, os estágios `$match` e `$group` são dois dos recursos mais utilizados.
Eles possuem conceitos semelhantes aos comandos encontrados em bancos relacionais:
|MongoDB|SQL|
|---|---|
|`$match`|`WHERE`|
|`$group`|`GROUP BY`|
A ideia principal é:
1. `**$match**` → filtra quais documentos continuam no pipeline.
2. `**$group**` → agrupa documentos e gera informações agregadas.
Uma pipeline funciona como uma sequência de etapas onde os documentos passam por transformações.
---
# Estágio `$match`
O estágio `$match` é responsável por selecionar apenas documentos que atendem a uma determinada condição.
Sintaxe:
```jsx
{
  $match: {
    campo: valor
  }
}
```
Exemplo:
```jsx
{
  $match: {
    state: "CA"
  }
}
```
Significado:

> Retorne somente documentos onde o campo `state` possui o valor `"CA"`.
Equivalente em SQL:
```sql
SELECT *
FROM zips
WHERE state = 'CA';
```
---
# Exemplo utilizando uma coleção `zips`
Documentos:
```json
[
  {
    "city": "Los Angeles",
    "state": "CA",
    "zip": "90001"
  },
  {
    "city": "San Diego",
    "state": "CA",
    "zip": "92101"
  },
  {
    "city": "Austin",
    "state": "TX",
    "zip": "73301"
  }
]
```
Pipeline:
```jsx
{
  $match: {
    state: "CA"
  }
}
```
Resultado:
```json
[
  {
    "city": "Los Angeles",
    "state": "CA",
    "zip": "90001"
  },
  {
    "city": "San Diego",
    "state": "CA",
    "zip": "92101"
  }
]
```
O documento do Texas não continua no pipeline.
---
# Estágio `$group`
O estágio `$group` é utilizado para agrupar documentos que possuem alguma característica em comum.
Ele funciona de forma semelhante ao:
```sql
GROUP BY
```
no SQL.
Sintaxe:
```jsx
{
  $group: {
    _id: expressão,
    campoCalculado: {
      operador: expressão
    }
  }
}
```
---
# O significado do `_id` dentro do `$group`
Dentro de um `$group`, o campo `_id` não representa necessariamente o `_id` original dos documentos.
Ele representa:

> A chave usada pelo MongoDB para criar os grupos.
Exemplo:
```jsx
{
  $group: {
    _id: "$city"
  }
}
```
Significa:

> Agrupe documentos que possuem o mesmo valor no campo `city`.
---
## Exemplo agrupando por cidade
Documentos:
```json
[
  {
    "city": "Los Angeles",
    "state": "CA"
  },
  {
    "city": "Los Angeles",
    "state": "CA"
  },
  {
    "city": "San Diego",
    "state": "CA"
  }
]
```
Pipeline:
```jsx
{
  $group: {
    _id: "$city"
  }
}
```
Resultado:
```json
[
  {
    "_id": "Los Angeles"
  },
  {
    "_id": "San Diego"
  }
]
```
Os documentos com a mesma cidade foram reunidos em um único grupo.
---
# Accumulators no `$group`
Normalmente, o `$group` é utilizado junto com operadores acumuladores.
Eles permitem calcular valores dentro de cada grupo.
Principais acumuladores:
|Operador|Função|
|---|---|
|`$sum`|Soma valores|
|`$avg`|Calcula média|
|`$min`|Retorna menor valor|
|`$max`|Retorna maior valor|
|`$count`|Conta documentos|
---
# Utilizando `$sum`
Exemplo:
```jsx
{
  $group: {
    _id: "$city",
    total: {
      $sum: 1
    }
  }
}
```
O significado de:
```jsx
$sum: 1
```
é:

> Para cada documento encontrado, adicione 1 ao contador do grupo.
É uma forma comum de contar documentos.
---
## Resultado
Entrada:
```json
[
  {
    "city": "Los Angeles"
  },
  {
    "city": "Los Angeles"
  },
  {
    "city": "San Diego"
  }
]
```
Saída:
```json
[
  {
    "_id": "Los Angeles",
    "total": 2
  },
  {
    "_id": "San Diego",
    "total": 1
  }
]
```
---
# Usando `$match` e `$group juntos`
Um exemplo comum:
```jsx
db.zips.aggregate([
  {
    $match: {
      state: "CA"
    }
  },
  {
    $group: {
      _id: "$city",
      totalZips: {
        $count: {}
      }
    }
  }
])
```
Essa pipeline possui duas etapas:
1. Filtrar documentos da Califórnia.
2. Agrupar por cidade e contar documentos.
---
# Primeira etapa: `$match`
Código:
```jsx
{
  $match: {
    state: "CA"
  }
}
```
Antes:
```
CA
CA
TX
NY
CA
```
Depois:
```
CA
CA
CA
```
Somente documentos da Califórnia continuam.
---
# Segunda etapa: `$group`
Código:
```jsx
{
  $group: {
    _id: "$city",
    totalZips: {
      $count: {}
    }
  }
}
```
O MongoDB:
1. Cria grupos utilizando o campo `city`.
2. Conta quantos documentos existem em cada grupo.
---
## Exemplo completo
Entrada:
```json
[
  {
    "city": "Los Angeles",
    "state": "CA",
    "zip": "90001"
  },
  {
    "city": "Los Angeles",
    "state": "CA",
    "zip": "90002"
  },
  {
    "city": "San Diego",
    "state": "CA",
    "zip": "92101"
  }
]
```
Pipeline:
```jsx
[
  {
    $match: {
      state: "CA"
    }
  },
  {
    $group: {
      _id: "$city",
      totalZips: {
        $count: {}
      }
    }
  }
]
```
Resultado:
```json
[
  {
    "_id": "Los Angeles",
    "totalZips": 2
  },
  {
    "_id": "San Diego",
    "totalZips": 1
  }
]
```
---
# Comparação com SQL
MongoDB:
```jsx
db.zips.aggregate([
  {
    $match: {
      state: "CA"
    }
  },
  {
    $group: {
      _id: "$city",
      totalZips: {
        $count: {}
      }
    }
  }
])
```
SQL equivalente:
```sql
SELECT
    city,
    COUNT(*) AS totalZips
FROM zips
WHERE state = 'CA'
GROUP BY city;
```
Correspondência:
|MongoDB|SQL|
|---|---|
|`$match`|`WHERE`|
|`$group`|`GROUP BY`|
|`_id` do `$group`|Coluna usada no agrupamento|
|`$count`|`COUNT(*)`|
|`$sum`|`SUM()`|
---
# A ordem dos stages importa
A pipeline é executada na ordem em que os estágios aparecem.
Exemplo:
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
Fluxo:
```
Documentos originais
        |
        v
Filtro
        |
        v
Agrupamento
        |
        v
Resultado final
```
---
Se inverter:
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
O comportamento muda, pois o agrupamento acontece antes do filtro.
---
# Boas práticas
## Coloque `$match` no início da pipeline
Normalmente, filtros devem aparecer antes de operações mais pesadas como `$group`.
Exemplo:
```jsx
[
  {
    $match: {
      state: "CA"
    }
  },
  {
    $group: {
      _id: "$city",
      total: {
        $sum: 1
      }
    }
  }
]
```
Vantagens:
- Menos documentos processados.
- Menor uso de memória.
- Melhor desempenho.
---
# Pontos importantes para lembrar
- `$match` filtra documentos dentro da pipeline.
- `$group` cria grupos baseados em uma expressão.
- O `_id` do `$group` define a chave de agrupamento.
- `$sum: 1` é uma técnica comum para contar documentos.
- `$count` também pode ser usado para contagem.
- A ordem dos stages altera o resultado.
- Colocar `$match` no início geralmente melhora a performance.
---
# Resumo
|Estágio|Função|Equivalente SQL|
|---|---|---|
|`$match`|Filtrar documentos|`WHERE`|
|`$group`|Agrupar documentos|`GROUP BY`|
|`_id` no `$group`|Definir agrupamento|Coluna do `GROUP BY`|
|`$count`|Contar documentos|`COUNT(*)`|
|`$sum`|Somar valores|`SUM()`|
Em resumo:

> Primeiro, o `$match` reduz os documentos que entram na pipeline. Depois, o `$group` organiza esses documentos em grupos e calcula informações agregadas sobre cada grupo.