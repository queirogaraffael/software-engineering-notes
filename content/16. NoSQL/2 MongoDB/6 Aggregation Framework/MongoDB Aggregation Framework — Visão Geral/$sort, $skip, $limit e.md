## `$sort`
Ordena documentos.
SQL:
```sql
ORDER BY
```
Exemplo:
```jsx
{
 $sort:{
    totalPedido:-1
 }
}
```
Valores:
```
1  = crescente
-1 = decrescente
```
Spring:
```java
SortOperation sort =
    Aggregation.sort(
        Sort.Direction.DESC,
        "totalPedido"
    );
```
---
# `$limit`
Limita quantidade de documentos retornados.
SQL:
```sql
LIMIT
```
Exemplo:
```jsx
{
 $limit:5
}
```
Java:
```java
Aggregation.limit(5);
```
---
# `$skip`
Ignora documentos.
SQL:
```sql
OFFSET
```
Exemplo:
```jsx
{
 $skip:10
}
```
Uso comum:
Paginação.
Ordem recomendada:
```
$sort
$skip
$limit
```
---
# `$count`
Conta documentos.
Exemplo:
```jsx
{
 $count:"total"
}
```
Resultado:
```json
{
 "total":3
}
```