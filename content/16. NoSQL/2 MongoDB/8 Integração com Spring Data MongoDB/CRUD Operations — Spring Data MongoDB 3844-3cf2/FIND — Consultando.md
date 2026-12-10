Operações:
- Buscar por ID
- Buscar todos
- Filtrar documentos
- Ordenar
- Paginar
- Projetar campos
---
# Find By ID
MongoDB:
```jsx
db.produtos.findOne({
    _id:ObjectId("...")
})
```
Spring:
```java
repository.findById(id);
```
Retorno:
```java
Optional<Produto>
```
Nunca retorna `null`.
---
# Filtros simples
MongoDB:
```jsx
db.produtos.find({
 categoria:"Periféricos"
})
```
Spring:
```java
repository.findByCategoria("Periféricos");
```
---
# Query Methods
O Spring Data cria queries pelo nome:
|Método|MongoDB|
|---|---|
|findByCategoria|`{categoria:value}`|
|findByCategoriaAndDisponivel|`{categoria:value, disponivel:true}`|
|findByPrecoGreaterThan|`{preco:{$gt:value}}`|
|findByCategoriaIn|`{categoria:{$in:[...]}}`|
---
# Operadores de comparação
|Operador|Significado|
|---|---|
|`$eq`|Igual|
|`$ne`|Diferente|
|`$gt`|Maior|
|`$gte`|Maior ou igual|
|`$lt`|Menor|
|`$lte`|Menor ou igual|
Exemplo:
```jsx
{
 preco:{
   $gt:200
 }
}
```
---
# Operadores lógicos
## OR
```jsx
{
 $or:[
   {categoria:"Periféricos"},
   {preco:{$lt:100}}
 ]
}
```
---
## AND
```jsx
{
 $and:[
   {disponivel:true},
   {estoque:{$gt:30}}
 ]
}
```
---
# Arrays
## Buscar elemento
```jsx
{
 tags:"gamer"
}
```
Retorna documentos onde:
```json
tags:[
 "gamer"
]
```
---
## `$all`
Exige todos os valores:
```jsx
{
 tags:{
   $all:[
     "gamer",
     "rgb"
   ]
 }
}
```
---
# Projection
Controla quais campos retornam.
## Inclusion
```jsx
{
 nome:1,
 preco:1
}
```
Retorna:
```json
{
 nome:"Mouse",
 preco:200
}
```
---
## Exclusion
```jsx
{
 tags:0
}
```
Retorna tudo menos tags.
Regra:
Não misture:
```jsx
{
 nome:1,
 tags:0
}
```
(exceto `_id`)
---
# Sorting
MongoDB:
```jsx
.sort({
 preco:1
})
```
ASC:
```
1
```
DESC:
```
-1
```
Spring:
```java
Sort.by(
 Direction.DESC,
 "preco"
);
```
---
# Pagination
Spring:
```java
PageRequest.of(
0,
10
);
```
Internamente:
```
skip()
+
limit()
```
Cuidado:
Grandes valores de `skip` são lentos.
Alternativa:
Cursor pagination.