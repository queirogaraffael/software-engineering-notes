## Visão geral
O método `**countDocuments()**` é utilizado para contar a quantidade de documentos que correspondem a um determinado filtro em uma coleção MongoDB.
Ele funciona de forma semelhante ao `find()`, porém em vez de retornar os documentos encontrados, retorna apenas a quantidade de documentos.
---
# Sintaxe
```jsx
db.collection.countDocuments(
   <query>,
   <options>
)
```
Parâmetros:
|Parâmetro|Função|
|---|---|
|`<query>`|Define quais documentos serão contados|
|`<options>`|Configurações adicionais da operação|
---
# Contando todos os documentos
Para contar todos os documentos de uma coleção, utilize um filtro vazio:
```jsx
db.users.countDocuments({})
```
O `{}` significa:
```
Nenhum filtro aplicado
```
Portanto, todos os documentos serão considerados.
---
## Exemplo
Coleção:
```jsx
[
   {
      "name": "João"
   },
   {
      "name": "Maria"
   },
   {
      "name": "Pedro"
   }
]
```
Consulta:
```jsx
db.users.countDocuments({})
```
Resultado:
```jsx
3
```
---
# Contando documentos com filtro
O `countDocuments()` aceita os mesmos filtros utilizados no `find()`.
---
## Exemplo: documentos com idade maior que 18
```jsx
db.users.countDocuments({
   age: {
      $gt: 18
   }
})
```
O MongoDB conta apenas documentos onde:
```
age > 18
```
---
## Exemplo: múltiplas condições
```jsx
db.trips.countDocuments({
   tripduration: {
      $gt: 120
   },
   usertype: "Subscriber"
})
```
Equivale ao filtro:
```jsx
db.trips.find({
   tripduration: {
      $gt: 120
   },
   usertype: "Subscriber"
})
```
A diferença é:
```
find()
    ↓
Retorna documentos

countDocuments()
    ↓
Retorna quantidade de documentos
```
---
# Comparação com `find()`
## `find()`
Consulta:
```jsx
db.users.find({
   age: {
      $gt: 18
   }
})
```
Resultado:
```jsx
[
   {
      "name": "João",
      "age": 25
   },
   {
      "name": "Maria",
      "age": 30
   }
]
```
---
## `countDocuments()`
Consulta:
```jsx
db.users.countDocuments({
   age: {
      $gt: 18
   }
})
```
Resultado:
```jsx
2
```
Ele retorna apenas o número de documentos encontrados.
---
# Usando operadores de consulta
Como o filtro é o mesmo do `find()`, todos os operadores de consulta podem ser utilizados.
---
## `$and`
Conta documentos que atendem todas as condições.
```jsx
db.users.countDocuments({
   $and: [
      {
         age: {
            $gte: 18
         }
      },
      {
         status: "active"
      }
   ]
})
```
---
## `$or`
Conta documentos que atendem pelo menos uma condição.
```jsx
db.users.countDocuments({
   $or: [
      {
         status: "active"
      },
      {
         status: "pending"
      }
   ]
})
```
---
## `$in`
Conta documentos cujo campo possui um dos valores informados.
```jsx
db.users.countDocuments({
   role: {
      $in: [
         "admin",
         "manager"
      ]
   }
})
```
---
# Contagem em arrays
O `countDocuments()` também funciona com arrays.
Exemplo:
Documento:
```jsx
{
   products: [
      "CurrencyService",
      "Brokerage"
   ]
}
```
Consulta:
```jsx
db.accounts.countDocuments({
   products: "CurrencyService"
})
```
Esse documento será contado porque o MongoDB verifica se existe algum elemento no array igual a:
```jsx
"CurrencyService"
```
---
# Diferença entre `countDocuments()` e `estimatedDocumentCount()`
## `countDocuments()`
Exemplo:
```jsx
db.users.countDocuments({})
```
Características:
- Realiza uma contagem precisa.
- Aceita filtros.
- Analisa os documentos conforme a consulta.
- Pode ser mais custoso em coleções muito grandes.
---
## `estimatedDocumentCount()`
Exemplo:
```jsx
db.users.estimatedDocumentCount()
```
Características:
- Não aceita filtros.
- Utiliza informações internas da coleção.
- É mais rápido.
- Retorna uma estimativa da quantidade de documentos.
---
## Comparação
|Método|Filtro|Precisão|Uso|
|---|---|---|---|
|`countDocuments()`|Sim|Exata|Consultas e estatísticas|
|`estimatedDocumentCount()`|Não|Estimada|Contagem rápida da coleção|
---
# Uso em paginação
Um uso comum é calcular quantos registros existem antes de dividir os resultados em páginas.
Exemplo:
```jsx
const total = db.posts.countDocuments({
   category: "mongodb"
})
```
Com o resultado:
```
total = 150
```
Você pode calcular:
```
15 páginas de 10 documentos
```
Depois utilizar:
```jsx
skip()
```
e:
```jsx
limit()
```
para buscar cada página.
---
# Retorno
O retorno do método é simplesmente um número:
```jsx
25
```
Significa:
```
25 documentos correspondem ao filtro informado.
```
---
# Comparação geral dos métodos
|Método|Retorno|
|---|---|
|`find()`|Documentos encontrados|
|`countDocuments()`|Quantidade exata de documentos encontrados|
|`estimatedDocumentCount()`|Quantidade aproximada de documentos da coleção|
---
# Regra prática
Pense no `countDocuments()` como:
```
find()
   +
contagem dos resultados
```
Exemplo mental:
```jsx
db.users.find({
   status: "active"
})
```
Retorna:
```
Usuário 1
Usuário 2
Usuário 3
```
Enquanto:
```jsx
db.users.countDocuments({
   status: "active"
})
```
Retorna:
```
3
```
Definição para provas e entrevistas:

> `countDocuments()` é um método do MongoDB utilizado para retornar a quantidade exata de documentos que correspondem a um filtro de consulta, utilizando a mesma sintaxe de filtros do método `find()`.