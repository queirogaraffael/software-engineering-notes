Operações:
- deleteOne
- deleteMany
- findOneAndDelete
- drop
---
# Delete By ID
Spring:
```java
repository.deleteById(id);
```
MongoDB:
```jsx
deleteOne({
_id:id
})
```
---
# Delete por filtro
Spring:
```java
repository.deleteByCategoria(
"Lixo"
);
```
MongoDB:
```jsx
deleteMany({
categoria:"Lixo"
})
```
---
# MongoTemplate remove()
```java
mongoTemplate.remove(query, Produto.class);
```
Remove todos que combinarem.
---
# findAndRemove
Busca e remove em uma única operação.
MongoDB:
```jsx
findOneAndDelete()
```
Útil para:
- auditoria
- logs
- recuperar documento removido
---
# deleteMany({}) vs drop()
## deleteMany({})
Remove:
- documentos
Mantém:
- collection
- índices
---
## drop()
Remove:
- documentos
- índices
- collection
Mais rápido para apagar tudo.