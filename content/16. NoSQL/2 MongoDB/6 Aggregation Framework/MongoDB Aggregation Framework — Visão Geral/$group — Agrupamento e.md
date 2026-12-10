## Conceito
Agrupa documentos baseado em um campo.
Equivalente:
```sql
GROUP BY
```
---
## Sintaxe
```jsx
{
 $group:{
    _id:"$campo",
    acumulador:{
        operador:"$campo"
    }
 }
}
```
---
# Agrupando por categoria
MongoDB:
```jsx
{
 $group:{
    _id:"$categoria",
    total:{
        $sum:1
    }
 }
}
```
Resultado:
```json
{
 "_id":"Eletrônicos",
 "total":2
}
```
---
# Acumuladores principais
|Operador|Função|
|---|---|
|`$sum`|soma|
|`$avg`|média|
|`$min`|menor|
|`$max`|maior|
|`$push`|cria array|
|`$addToSet`|array sem repetição|
|`$first`|primeiro|
|`$last`|último|
---
# Agrupar tudo
Quando:
```jsx
_id:null
```
Todos os documentos ficam em um único grupo.
Exemplo:
```jsx
{
 $group:{
    _id:null,
    total:{
        $sum:1
    }
 }
}
```
Equivalente:
```sql
SELECT COUNT(*)
```