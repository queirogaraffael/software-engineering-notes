# Conceito
Um Multikey Index é um índice criado automaticamente quando o campo indexado contém um array.
MongoDB entende que arrays precisam ser indexados elemento por elemento.
---
# Exemplo
Documento:
```json
{
 "nome":"Ana",
 "tags":[
    "java",
    "mongodb",
    "backend"
 ]
}
```
Campo:
```java
private List<String> tags;
```
---
O MongoDB cria internamente:
```
tags
java
mongodb
backend
```
Cada elemento vira uma entrada no índice.
---
# Criando Multikey Index
Não existe uma anotação:
```java
@Multikey
```
O MongoDB detecta automaticamente.
Exemplo:
```java
@Indexed
private List<String> tags;
```
O MongoDB percebe:
```
tags = array
```
e cria:
```
Multikey Index
```
---
# Consulta usando Multikey
Documento:
```json
{
 "tags":[
    "java",
    "mongodb"
 ]
}
```
Query:
```jsx
db.pessoas.find({
 tags:"java"
})
```
Retorna o documento.
Não é necessário:
```jsx
{
 tags:[
   "java"
 ]
}
```
---
# Como funciona?
Documento:
```json
{
 tags:[
   "java",
   "spring",
   "mongodb"
 ]
}
```
Índice:
```
java      → Documento A
spring    → Documento A
mongodb   → Documento A
```
---
# Arrays de documentos
MongoDB também suporta:
```json
{
 "produtos":[
    {
      "nome":"Notebook",
      "preco":5000
    },
    {
      "nome":"Mouse",
      "preco":100
    }
 ]
}
```
Pode criar índice:
```jsx
{
 "produtos.nome":1
}
```
---
# Limitação importante
MongoDB não permite:
```
Compound Multikey Index
```
quando ambos os campos são arrays.
Exemplo:
Documento:
```json
{
 tags:[
 ],
 categorias:[
 ]
}
```
Índice:
```jsx
{
 tags:1,
 categorias:1
}
```
Não permitido.
Motivo:
Geraria combinação cartesiana.
---
# Quando usar Multikey?
Casos comuns:
## Tags
```json
{
 tags:[
 "java",
 "backend"
 ]
}
```
---
## Categorias
```json
{
 categorias:[
 "eletronicos",
 "informatica"
 ]
}
```
---
## Permissões
```json
{
 roles:[
 "ADMIN",
 "USER"
 ]
}
```
---
# Cuidados
Arrays grandes podem gerar muitos índices.
Exemplo:
```json
{
 tags:[
 10000 elementos
 ]
}
```
Esse documento gera milhares de entradas no índice.
Impactos:
- mais espaço;
- escrita mais lenta;
- maior uso de memória.