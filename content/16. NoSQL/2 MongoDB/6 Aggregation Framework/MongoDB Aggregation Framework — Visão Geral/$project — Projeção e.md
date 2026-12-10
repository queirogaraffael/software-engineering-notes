## Conceito
Controla quais campos aparecem no resultado.
Também permite criar novos campos.
---
## Inclusão
```jsx
{
 $project:{
    clienteNome:1,
    totalPedido:1
 }
}
```
Resultado:
```json
{
 "clienteNome":"Ana",
 "totalPedido":1500
}
```
---
## Exclusão
```jsx
{
 $project:{
    status:0
 }
}
```
Remove o campo.
---
# Criando campos calculados
Exemplo:
```jsx
{
 $project:{
    totalComDesconto:{
        $multiply:[
            "$totalPedido",
            0.9
        ]
    }
 }
}
```
Resultado:
```json
{
 "totalComDesconto":1350
}
```
---
Spring:
```java
ProjectionOperation project =
    Aggregation.project(
        "clienteNome",
        "totalPedido"
    )
    .andExpression(
        "totalPedido * 0.9"
    )
    .as("totalComDesconto");
```