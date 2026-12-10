## Conceito
O `$unwind` transforma elementos de um array em documentos separados.
Antes:
```json
{
 "pedido":"P001",
 "itens":[
    "Mouse",
    "Teclado"
 ]
}
```
Depois:
```json
{
 "pedido":"P001",
 "itens":"Mouse"
}
{
 "pedido":"P001",
 "itens":"Teclado"
}
```
---
## Sintaxe
```jsx
{
 $unwind:"$itens"
}
```
---
## Uso clássico
Normalmente utilizado antes de:
```
$group
```
Exemplo:
Pergunta:
"Quanto foi vendido por categoria de produto?"
Pipeline:
```
$unwind
    ↓
$group
```
---
## Cuidado
Se um documento possui:
```
100 itens
```
Após unwind:
```
100 documentos
```