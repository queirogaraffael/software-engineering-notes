Um dos padrões mais comuns.
Exemplo:
"Total vendido por categoria apenas pedidos entregues"
Pipeline:
```jsx
[
 {
  $match:{
    status:"entregue"
  }
 },
 {
  $group:{
    _id:"$categoria",
    total:{
      $sum:"$totalPedido"
    }
 }
 },
 {
  $sort:{
    total:-1
  }
 }
]
```
---
# `$unwind → $group`
Usado quando agrupamos elementos de arrays.
Exemplo:
"Total vendido por categoria de produto"
Fluxo:
```
Pedido
 |
$unwind itens
 |
Cada item vira documento
 |
$group por categoria
```
---
# `$lookup → $unwind → $project`
Padrão para relacionamentos 1:1.
Fluxo:
```
Busca relacionamento
        |
Transforma array
        |
Seleciona campos finais
```