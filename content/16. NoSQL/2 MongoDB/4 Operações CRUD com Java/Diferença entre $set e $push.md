## Visão geral
No MongoDB, `**$set**` e `**$push**` são operadores utilizados em operações de atualização (`update`), porém possuem objetivos diferentes.
A principal diferença é:
- `**$set**` → define ou substitui o valor de um campo.
- `**$push**` → adiciona um novo elemento ao final de um array.
---
# `$set`
## Conceito
O operador `$set` é utilizado para:
- alterar o valor de um campo existente;
- criar um novo campo caso ele não exista;
- substituir completamente o valor atual do campo.
Sintaxe:
```jsx
{
   $set: {
      campo: valor
   }
}
```
---
## Exemplo
Documento inicial:
```json
{
  "_id": 1,
  "name": "Raffael",
  "age": 22,
  "skills": [
    "Java",
    "MongoDB"
  ]
}
```
Atualização:
```jsx
db.users.updateOne(
  {
    _id: 1
  },
  {
    $set: {
      age: 23
    }
  }
)
```
Resultado:
```json
{
  "_id": 1,
  "name": "Raffael",
  "age": 23,
  "skills": [
    "Java",
    "MongoDB"
  ]
}
```
O campo `age` foi substituído:
```
Antes:
age = 22
Depois:
age = 23
```
---
# `$push`
## Conceito
O operador `$push` é utilizado para adicionar novos elementos em um array.
Sintaxe:
```jsx
{
   $push: {
      array: valor
   }
}
```
Ele mantém os elementos existentes e adiciona o novo valor no final do array.
---
## Exemplo
Documento:
```json
{
  "_id": 1,
  "name": "Raffael",
  "skills": [
    "Java",
    "MongoDB"
  ]
}
```
Atualização:
```jsx
db.users.updateOne(
  {
    _id: 1
  },
  {
    $push: {
      skills: "Spring Boot"
    }
  }
)
```
Resultado:
```json
{
  "_id": 1,
  "name": "Raffael",
  "skills": [
    "Java",
    "MongoDB",
    "Spring Boot"
  ]
}
```
O array foi preservado e recebeu um novo elemento.
---
# Comparação direta
Documento inicial:
```json
{
  "_id": 1,
  "tags": [
    "java",
    "backend"
  ]
}
```
---
## Usando `$set`
Consulta:
```jsx
db.collection.updateOne(
  {
    _id: 1
  },
  {
    $set: {
      tags: [
        "mongodb"
      ]
    }
  }
)
```
Resultado:
```json
{
  "_id": 1,
  "tags": [
    "mongodb"
  ]
}
```
O array antigo foi substituído.
Antes:
```
["java", "backend"]
```
Depois:
```
["mongodb"]
```
---
## Usando `$push`
Consulta:
```jsx
db.collection.updateOne(
  {
    _id: 1
  },
  {
    $push: {
      tags: "mongodb"
    }
  }
)
```
Resultado:
```json
{
  "_id": 1,
  "tags": [
    "java",
    "backend",
    "mongodb"
  ]
}
```
O MongoDB adicionou um novo item sem remover os existentes.
---
# `$push` exige um array
O `$push` somente funciona quando o campo é um array.
Funcionará:
```json
{
   "tags": [
      "java",
      "mongodb"
   ]
}
```
Operação:
```jsx
{
   $push: {
      tags: "database"
   }
}
```
Resultado:
```json
{
   "tags": [
      "java",
      "mongodb",
      "database"
   ]
}
```
---
## Exemplo inválido
Documento:
```json
{
   "tags": "java"
}
```
Operação:
```jsx
{
   $push: {
      tags: "mongodb"
   }
}
```
Resultado:
```
Erro:
O campo tags não é um array.
```
O MongoDB não consegue adicionar um elemento em um campo que armazena um valor simples.
---
# Adicionando múltiplos elementos com `$each`
Por padrão, `$push` adiciona apenas um elemento por vez.
Para adicionar vários elementos, utiliza-se o modificador `$each`.
Exemplo:
```jsx
db.users.updateOne(
  {
    _id: 1
  },
  {
    $push: {
      skills: {
        $each: [
          "Docker",
          "Kubernetes"
        ]
      }
    }
  }
)
```
Resultado:
```json
{
  "skills": [
    "Java",
    "MongoDB",
    "Spring Boot",
    "Docker",
    "Kubernetes"
  ]
}
```
---
# Outros modificadores do `$push`
O `$push` possui modificadores úteis para controlar o comportamento da inserção.
## `$each`
Adiciona vários elementos:
```jsx
{
  $push: {
    skills: {
      $each: [
        "Docker",
        "Kubernetes"
      ]
    }
  }
}
```
---
## `$position`
Define a posição onde o elemento será inserido.
Exemplo:
```jsx
{
  $push: {
    skills: {
      $each: [
        "Java"
      ],
      $position: 0
    }
  }
}
```
Resultado:
```
["Java", "MongoDB", "Spring Boot"]
```
---
## `$slice`
Limita o tamanho final do array.
Exemplo:
```jsx
{
  $push: {
    scores: {
      $each: [100],
      $slice: -5
    }
  }
}
```
Mantém apenas os últimos 5 elementos.
---
# Comparação final
|Operador|Objetivo|Exemplo|
|---|---|---|
|`$set`|Substituir ou criar um valor|`age: 30`|
|`$push`|Adicionar elemento em array|`skills += "Java"`|
|`$push + $each`|Adicionar vários elementos|`skills += ["Docker", "Kubernetes"]`|
---
# Regra prática
```
Campo único
      ↓
    $set

Lista/Array
      ↓
    $push
```
Exemplos:
Alterar idade:
```jsx
{
   $set: {
      age: 30
   }
}
```
Adicionar uma habilidade:
```jsx
{
   $push: {
      skills: "Java"
   }
}
```
---
## Conceito-chave
A diferença essencial é:
```
$set  → substitui o valor existente
$push → preserva o array e adiciona um novo elemento
```
Portanto, antes de escolher o operador, pergunte:

> "Eu quero trocar o valor atual ou adicionar algo novo a uma coleção de valores?"