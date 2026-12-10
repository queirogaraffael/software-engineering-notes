## Conceito
`$match` seleciona apenas documentos que atendem determinada condição.
É equivalente ao:
```sql
WHERE
```
---
## Sintaxe MongoDB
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
    $match:{
        status:"entregue"
    }
}
```
---
## Spring Data MongoTemplate
```java
MatchOperation match =
    Aggregation.match(
        Criteria.where("status").is("entregue")
    );
```
---
# Operadores comuns
|Operador|Função|
|---|---|
|`$eq`|igual|
|`$ne`|diferente|
|`$gt`|maior|
|`$gte`|maior ou igual|
|`$lt`|menor|
|`$lte`|menor ou igual|
|`$in`|pertence ao array|
|`$nin`|não pertence|
---
Exemplo:
MongoDB:
```jsx
{
 $match:{
    totalPedido:{
        $gte:500
    }
 }
}
```
Java:
```java
Criteria.where("totalPedido")
        .gte(new BigDecimal("500"));
```
---
# Dica de prova
O `$match` deve normalmente ser o primeiro stage.
Motivo:
```
menos documentos entrando no pipeline
=
menor custo computacional
```