## Introdução
Dentro de uma **Aggregation Pipeline** do MongoDB, os estágios `$project`, `$set` e `$count` são utilizados para **transformar, controlar e analisar os documentos que passam pelo pipeline**.
Eles possuem responsabilidades diferentes:
- `**$project**` → define quais campos aparecem no resultado e pode criar novos campos.
- `**$set**` → adiciona novos campos ou modifica campos existentes.
- `**$count**` → contabiliza quantos documentos chegaram naquele ponto do pipeline.
Uma pipeline sempre executa seus estágios em ordem:
```jsx
db.collection.aggregate([
    {
        $stage1: {}
    },
    {
        $stage2: {}
    },
    {
        $stage3: {}
    }
])
```
Cada estágio recebe como entrada o resultado produzido pelo estágio anterior.
---
# 1. `$project`
O estágio `$project` é usado para **controlar a estrutura dos documentos retornados**.
Ele permite:
- Incluir campos existentes.
- Remover campos.
- Renomear campos.
- Criar campos derivados usando expressões.
Estrutura:
```jsx
{
    $project: {
        campo1: 1,
        campo2: 0
    }
}
```
Regras:
|Valor|Comportamento|
|---|---|
|`1`|Mantém o campo|
|`0`|Remove o campo|
---
# Exemplo utilizando `$project`
Documento original:
```json
{
    "_id": "35004",
    "city": "Acmar",
    "state": "AL",
    "pop": 6055,
    "zip": "35004"
}
```
Pipeline:
```jsx
db.zips.aggregate([
    {
        $project: {
            state: 1,
            zip: 1,
            population: "$pop",
            _id: 0
        }
    }
])
```
Resultado:
```json
{
    "state": "AL",
    "zip": "35004",
    "population": 6055
}
```
---
## Entendendo cada campo
### Mantendo campos existentes
```jsx
state: 1
```
Mantém o campo:
```json
{
    "state": "AL"
}
```
---
```jsx
zip: 1
```
Mantém:
```json
{
    "zip": "35004"
}
```
---
## Criando um novo campo
```jsx
population: "$pop"
```
Cria um novo campo usando o valor de outro campo.
Antes:
```json
{
    "pop": 6055
}
```
Depois:
```json
{
    "population": 6055
}
```
---
## Removendo o `_id`
Por padrão, o MongoDB sempre retorna o campo `_id`.
Para removê-lo:
```jsx
_id: 0
```
Resultado:
```json
{
    "state": "AL",
    "zip": "35004"
}
```
---
# Quando utilizar `$project`
## Retornar apenas campos necessários
```jsx
{
    $project: {
        name: 1,
        email: 1
    }
}
```
Resultado:
```json
{
    "name": "Raffael",
    "email": "rafael@example.com"
}
```
---
## Renomear campos
```jsx
{
    $project: {
        nomeCompleto: "$name"
    }
}
```
Resultado:
```json
{
    "nomeCompleto": "Raffael"
}
```
---
# 2. `$set`
O estágio `$set` é utilizado para **adicionar novos campos ou alterar valores existentes**.
Ele não remove campos que já existem.
Estrutura:
```jsx
{
    $set: {
        novoCampo: valor
    }
}
```
---
# Criando um novo campo com `$set`
Documento:
```json
{
    "city": "New York",
    "state": "NY"
}
```
Pipeline:
```jsx
db.locations.aggregate([
    {
        $set: {
            place: {
                $concat: [
                    "$city",
                    ", ",
                    "$state"
                ]
            }
        }
    }
])
```
Resultado:
```json
{
    "city": "New York",
    "state": "NY",
    "place": "New York, NY"
}
```
---
## Como funciona o `$concat`
O operador:
```jsx
$concat
```
junta strings.
Neste exemplo:
```jsx
[
    "$city",
    ", ",
    "$state"
]
```
O MongoDB interpreta como:
```
valor de city + ", " + valor de state
```
Resultado:
```
New York, NY
```
---
# Alterando um campo existente
Documento:
```json
{
    "city": "Boston",
    "pop": 5000
}
```
Pipeline:
```jsx
{
    $set: {
        pop: 10000
    }
}
```
Resultado:
```json
{
    "city": "Boston",
    "pop": 10000
}
```
O valor anterior foi substituído.
---
# Criando campos calculados
Um uso comum do `$set` é criar valores derivados.
Documento:
```json
{
    "price": 100,
    "quantity": 3
}
```
Pipeline:
```jsx
{
    $set: {
        total: {
            $multiply: [
                "$price",
                "$quantity"
            ]
        }
    }
}
```
Resultado:
```json
{
    "price": 100,
    "quantity": 3,
    "total": 300
}
```
---
# 3. `$count`
O estágio `$count` é usado para **contar quantos documentos passaram pelo pipeline até aquele ponto**.
Estrutura:
```jsx
{
    $count: "nomeDoCampo"
}
```
---
# Exemplo básico
Coleção:
```json
[
    {
        "state": "CA"
    },
    {
        "state": "NY"
    },
    {
        "state": "TX"
    }
]
```
Pipeline:
```jsx
db.zips.aggregate([
    {
        $count: "total_zips"
    }
])
```
Resultado:
```json
{
    "total_zips": 3
}
```
O MongoDB substitui os documentos originais por um documento contendo a contagem.
---
# Usando `$count` com `$match`
Exemplo:

> Quantos documentos possuem população maior que 10000?
Pipeline:
```jsx
db.zips.aggregate([
    {
        $match: {
            pop: {
                $gt: 10000
            }
        }
    },
    {
        $count: "large_population_zips"
    }
])
```
Fluxo:
```
Documentos originais
        |
        v
$match filtra documentos
        |
        v
$count contabiliza resultados
        |
        v
Quantidade final
```
Resultado:
```json
{
    "large_population_zips": 5000
}
```
---
# Diferença entre `$project` e `$set`
|Estágio|Função|
|---|---|
|`$project`|Controla a estrutura da saída|
|`$set`|Adiciona ou modifica campos|
|`$count`|Conta documentos|
---
## Exemplo comparativo
Documento inicial:
```json
{
    "name": "John",
    "age": 30,
    "city": "NY"
}
```
---
## Usando `$project`
```jsx
{
    $project: {
        name: 1
    }
}
```
Resultado:
```json
{
    "name": "John"
}
```
Os outros campos desaparecem.
---
## Usando `$set`
```jsx
{
    $set: {
        country: "USA"
    }
}
```
Resultado:
```json
{
    "name": "John",
    "age": 30,
    "city": "NY",
    "country": "USA"
}
```
Os campos existentes continuam.
---
## Usando `$count`
```jsx
{
    $count: "total"
}
```
Resultado:
```json
{
    "total": 1
}
```
O documento original deixa de existir no resultado.
---
# Exemplo combinando `$set`, `$project` e `$count`
Documento:
```json
{
    "city": "Chicago",
    "state": "IL",
    "pop": 2700000
}
```
Pipeline:
```jsx
db.zips.aggregate([
    {
        $set: {
            location: {
                $concat: [
                    "$city",
                    ", ",
                    "$state"
                ]
            }
        }
    },
    {
        $project: {
            location: 1,
            population: "$pop",
            _id: 0
        }
    },
    {
        $count: "cities"
    }
])
```
---
## Etapa 1: `$set`
Adiciona:
```json
{
    "location": "Chicago, IL"
}
```
---
## Etapa 2: `$project`
Transforma o documento:
```json
{
    "location": "Chicago, IL",
    "population": 2700000
}
```
---
## Etapa 3: `$count`
Conta quantos documentos sobraram:
```json
{
    "cities": 1
}
```
---
# Resumo
|Estágio|Objetivo|
|---|---|
|`$project`|Definir quais campos aparecem no resultado|
|`$set`|Criar ou atualizar campos|
|`$count`|Contar documentos no pipeline|
Regra prática:
- Use `**$project**` quando quiser formatar a resposta.
- Use `**$set**` quando precisar criar informações novas ou modificar valores.
- Use `**$count**` quando precisar saber quantos documentos existem após alguma etapa da agregação.
Esses três estágios são fundamentais para transformar dados dentro de uma Aggregation Pipeline antes de entregar o resultado final para a aplicação.