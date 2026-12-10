## Visão geral
No MongoDB, **Projection** (projeção) é utilizada para controlar **quais campos serão retornados em uma consulta**.
Ela é o segundo parâmetro do método `find()` e permite retornar apenas os dados necessários, evitando trazer informações desnecessárias.
Sintaxe:
```jsx
db.collection.find(
   <filter>,
   <projection>
)
```
Onde:
|Parâmetro|Função|
|---|---|
|`<filter>`|Define quais documentos serão encontrados|
|`<projection>`|Define quais campos serão retornados|
---
# Incluindo campos (`1`)
Quando um campo recebe o valor `1`, ele será incluído no resultado.
Exemplo:
```jsx
db.users.find(
   {},
   {
      name: 1,
      age: 1
   }
)
```
Documento armazenado:
```jsx
{
   _id: ObjectId("123"),
   name: "Raffael",
   age: 25,
   city: "Campina Grande"
}
```
Resultado:
```jsx
{
   _id: ObjectId("123"),
   name: "Raffael",
   age: 25
}
```
O MongoDB retornou:
```
name → incluído
age  → incluído
city → removido
_id  → incluído automaticamente
```
---
# Excluindo campos (`0`)
Quando um campo recebe o valor `0`, ele será removido do resultado.
Exemplo:
```jsx
db.users.find(
   {},
   {
      city: 0
   }
)
```
Documento:
```jsx
{
   _id: ObjectId("123"),
   name: "Raffael",
   age: 25,
   city: "Campina Grande"
}
```
Resultado:
```jsx
{
   _id: ObjectId("123"),
   name: "Raffael",
   age: 25
}
```
Nesse caso, todos os campos são retornados, exceto `city`.
---
# Comportamento especial do `_id`
O campo `_id` possui uma regra diferente.
Por padrão:
```
_id sempre é retornado
```
Mesmo usando:
```jsx
db.users.find(
   {},
   {
      name: 1
   }
)
```
Resultado:
```jsx
{
   _id: ObjectId("123"),
   name: "Raffael"
}
```
---
## Removendo o `_id`
Para ocultar o `_id`, utilize:
```jsx
db.users.find(
   {},
   {
      name: 1,
      _id: 0
   }
)
```
Resultado:
```jsx
{
   name: "Raffael"
}
```
O `_id` é o único campo que pode ser excluído junto com uma projeção de inclusão.
---
# Regra principal: não misturar inclusão e exclusão
O MongoDB não permite misturar campos incluídos (`1`) e excluídos (`0`) na mesma projeção.
Exemplo inválido:
```jsx
db.users.find(
   {},
   {
      name: 1,
      age: 1,
      city: 0
   }
)
```
Isso gera erro.
A projeção deve seguir um dos dois modelos:
---
## Apenas inclusão
```jsx
db.users.find(
   {},
   {
      name: 1,
      age: 1
   }
)
```
Significa:
```
Retorne apenas name e age
```
---
## Apenas exclusão
```jsx
db.users.find(
   {},
   {
      city: 0,
      email: 0
   }
)
```
Significa:
```
Retorne tudo, exceto city e email
```
---
# Exceção: `_id`
A única combinação permitida entre inclusão e exclusão é:
```jsx
db.users.find(
   {},
   {
      name: 1,
      age: 1,
      _id: 0
   }
)
```
Resultado:
```jsx
{
   name: "Raffael",
   age: 25
}
```
---
# Projection de campos aninhados
Campos dentro de objetos podem ser acessados usando **dot notation**.
Documento:
```jsx
{
   name: "Raffael",
   address: {
      city: "Campina Grande",
      zip: "58400-000"
   }
}
```
Consulta:
```jsx
db.users.find(
   {},
   {
      "address.zip": 1
   }
)
```
Resultado:
```jsx
{
   _id: ObjectId("123"),
   address: {
      zip: "58400-000"
   }
}
```
Apenas o campo aninhado solicitado é retornado.
---
# Projection em arrays
Também é possível controlar campos dentro de arrays de documentos.
Exemplo:
Documento:
```jsx
{
   name: "Raffael",
   orders: [
      {
         product: "Notebook",
         price: 5000
      }
   ]
}
```
Consulta:
```jsx
db.users.find(
   {},
   {
      "orders.product": 1
   }
)
```
Resultado:
```jsx
{
   _id: ObjectId("123"),
   orders: [
      {
         product: "Notebook"
      }
   ]
}
```
---
# Por que utilizar Projection?
Sem projeção:
```jsx
db.users.find({})
```
Retorna o documento completo.
Exemplo:
```jsx
{
   _id: 1,
   name: "Raffael",
   password: "123456",
   address: "...",
   history: [...]
}
```
Com projeção:
```jsx
db.users.find(
   {},
   {
      name: 1
   }
)
```
Retorna:
```jsx
{
   _id: 1,
   name: "Raffael"
}
```
Benefícios:
- reduz dados trafegados pela rede;
- reduz consumo de memória;
- melhora eficiência das consultas;
- evita retornar informações desnecessárias.
---
# Relação com índices: Covered Query
Uma **covered query** ocorre quando o MongoDB consegue responder uma consulta usando apenas um índice, sem acessar os documentos da coleção.
Exemplo de índice:
```jsx
db.users.createIndex({
   status: 1,
   age: 1
})
```
Consulta:
```jsx
db.users.find(
   {
      status: "active"
   },
   {
      age: 1,
      _id: 0
   }
)
```
O MongoDB pode usar apenas o índice:
```
Índice
  ↓
Resultado da consulta
```
Sem precisar buscar o documento completo.
Isso pode melhorar bastante a performance.
---
# Exemplos rápidos
## Retornar apenas nome
```jsx
db.users.find(
   {},
   {
      name: 1,
      _id: 0
   }
)
```
Resultado:
```jsx
{
   name: "Raffael"
}
```
---
## Retornar tudo menos senha
```jsx
db.users.find(
   {},
   {
      password: 0
   }
)
```
Resultado:
```jsx
{
   _id: 1,
   name: "Raffael",
   email: "teste@email.com"
}
```
---
## Retornar apenas campos específicos
```jsx
db.users.find(
   {},
   {
      name: 1,
      email: 1,
      _id: 0
   }
)
```
Resultado:
```jsx
{
   name: "Raffael",
   email: "teste@email.com"
}
```
---
# Resumo
|Projeção|Significado|
|---|---|
|`{ name: 1 }`|Retorna `name` e `_id`|
|`{ name: 1, _id: 0 }`|Retorna somente `name`|
|`{ city: 0 }`|Retorna tudo menos `city`|
|`{ "address.zip": 1 }`|Retorna campo aninhado|
|Misturar `1` e `0`|Não permitido|
|`_id: 0` com inclusão|Permitido|
---
# Regra mental
No método `find()`:
```jsx
db.collection.find(
   filtro,
   projeção
)
```
Pense:
```
Primeiro parâmetro:
"Quais documentos eu quero?"

Segundo parâmetro:
"Quais campos desses documentos eu quero ver?"
```
Definição para provas e entrevistas:

> Projection no MongoDB é o mecanismo usado para controlar os campos retornados por uma consulta, permitindo incluir ou excluir informações específicas dos documentos encontrados.