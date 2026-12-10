O MongoDB possui duas operações principais:
- `insertOne`
- `insertMany`
No Spring Data MongoDB:
- `repository.save()`
- `repository.saveAll()`
- `mongoTemplate.insert()`
---
# Insert One
## MongoDB
```jsx
db.produtos.insertOne({
    nome: "Teclado Mecânico",
    preco: 399.99
})
```
---
## Spring Data Repository
```java
Produto produto = Produto.builder()
        .nome("Teclado Mecânico")
        .categoria("Periféricos")
        .preco(new BigDecimal("399.99"))
        .estoque(50)
        .disponivel(true)
        .build();
repository.save(produto);
```
---
# save()
Comportamento:
|Situação|Resultado|
|---|---|
|Objeto sem `_id`|INSERT|
|Objeto com `_id` inexistente|INSERT|
|Objeto com `_id` existente|REPLACE|
Atenção:
```java
repository.save(produto);
```
com ID existente não é um update parcial.
Ele substitui o documento inteiro.
---
# MongoTemplate.insert()
```java
mongoTemplate.insert(produto);
```
Diferença:
- Sempre realiza INSERT.
- Não realiza upsert.
- Se o `_id` existir:
```
DuplicateKeyException
```
---
# Insert Many
MongoDB:
```jsx
db.produtos.insertMany([
 {
   nome:"Mouse Gamer"
 },
 {
   nome:"Monitor 4K"
 }
])
```
Spring:
```java
repository.saveAll(produtos);
```
---
# Ordered vs Unordered Insert
## Ordered
Padrão:
```
ordered=true
```
Comportamento:
- Insere na ordem.
- Para no primeiro erro.
- Documentos anteriores permanecem inseridos.
Exemplo:
```
Produto A
Produto B
Produto B (erro duplicado)
Produto C não inserido
```
---
## Unordered
```
ordered=false
```
Comportamento:
- Continua mesmo após erro.
- Maior throughput.
- Pode gerar inserções parciais.
Importante:
`ordered=false` não é uma transaction.