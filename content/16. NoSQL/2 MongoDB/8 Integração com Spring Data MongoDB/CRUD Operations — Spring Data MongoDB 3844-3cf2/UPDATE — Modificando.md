Operadores principais:
|Operador|Função|
|---|---|
|`$set`|Define campo|
|`$unset`|Remove campo|
|`$inc`|Incrementa valor|
|`$push`|Adiciona array|
|`$pull`|Remove array|
|`$addToSet`|Adiciona sem duplicar|
---
# `$set`
Atualiza apenas campos informados.
MongoDB:
```jsx
updateOne(
{
 nome:"Mouse Gamer"
},
{
 $set:{
  preco:279
 }
}
)
```
---
# `$unset`
Remove completamente:
Antes:
```json
{
 tags:["gamer"]
}
```
Depois:
```json
{
}
```
Diferença:
```jsx
{
campo:null
}
```
não remove o campo.
---
# `$inc`
Incremento atômico.
Exemplo:
```jsx
{
 $inc:{
  estoque:-1
 }
}
```
Seguro para concorrência.
---
# Arrays
## `$push`
Permite duplicados.
```jsx
{
$push:{
tags:"rgb"
}
}
```
---
## `$addToSet`
Não duplica:
```jsx
{
$addToSet:{
tags:"rgb"
}
}
```
---
## `$pull`
Remove:
```jsx
{
$pull:{
tags:"rgb"
}
}
```
---
# updateFirst vs updateMulti
|Método|Equivalente|
|---|---|
|updateFirst|updateOne|
|updateMulti|updateMany|
---
# Upsert
Combinação:
```
UPDATE + INSERT
```
Se existe:
```
UPDATE
```
Se não existe:
```
INSERT
```
---
# save() vs update()
## save()
Faz:
```
replaceOne
```
Substitui documento inteiro.
---
## update()
Faz:
```
updateOne
```
Modifica apenas campos informados.
Preferível para alterações parciais.