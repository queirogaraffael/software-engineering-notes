## Conceito
O `$lookup` realiza um relacionamento entre collections.
Equivalente:
```sql
LEFT JOIN
```
---
## Sintaxe
```jsx
{
 $lookup:{
    from:"clientes",
    localField:"clienteId",
    foreignField:"_id",
    as:"cliente"
 }
}
```
---
Resultado:
```json
{
 "numeroPedido":"P001",
 "cliente":[
    {
      "_id":"CLI001",
      "nome":"Ana"
    }
 ]
}
```
---
# Características importantes
O resultado sempre é um array.
Mesmo quando existe apenas um documento:
```json
"cliente":[
   {...}
]
```
---
# `$lookup` + `$unwind`
Para transformar:
Antes:
```json
cliente:[
 {
  nome:"Ana"
 }
]
```
Depois:
```json
cliente:{
 nome:"Ana"
}
```
Utilizamos:
```
$lookup
    |
$unwind
```
---
# Performance
O `$lookup` pode ser caro.
Boas práticas:
- criar índice no `foreignField`;
- evitar joins desnecessários;
- preferir documentos embutidos quando os dados sempre são usados juntos.