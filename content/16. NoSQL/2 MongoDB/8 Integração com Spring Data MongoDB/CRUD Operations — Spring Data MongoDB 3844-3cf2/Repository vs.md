# Spring Data Repository
Interface:
```java
MongoRepository<Produto,String>
```
Fornece:
```java
save()
findById()
findAll()
deleteById()
count()
existsById()
```
---
# Vantagens
- Menos código
- Mais simples
- Ideal para CRUD comum
- Query derivada pelo nome
Exemplo:
```java
findByCategoria(
"Periféricos"
)
```
---
# MongoTemplate
Permite:
- Queries complexas
- Updates parciais
- Aggregation
- Projection
- Bulk operations
- Operações atômicas
Exemplo:
```java
Query query =
Query.query(
Criteria.where("preco")
.gt(200)
);
```
---
# Comparação direta
|Operação|Repository|MongoTemplate|
|---|---|---|
|Insert simples|save|insert|
|Find simples|melhor opção|possível|
|Query complexa|limitado|melhor|
|Update parcial|ruim|ideal|
|Aggregation|limitado|ideal|
|Delete simples|melhor|possível|
|Controle total|não|sim|
---
# Regra prática
Use:
```
Repository
```
para:
- CRUD simples
- buscas comuns
- paginação simples
Use:
```
MongoTemplate
```
quando precisar:
- controle fino
- queries complexas
- atualização parcial
- operações avançadas