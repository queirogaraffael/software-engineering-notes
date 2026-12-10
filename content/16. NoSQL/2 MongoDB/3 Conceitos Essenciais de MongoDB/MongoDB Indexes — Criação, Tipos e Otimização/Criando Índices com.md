# Formas de criar índices
No Spring Data MongoDB existem três abordagens principais:
1. Anotações;
2. MongoTemplate;
3. Migrations.
---
# 1. Anotações
A forma mais simples.
Exemplo:
```java
@Indexed
private String nome;
```
---
Compound:
```java
@CompoundIndex(
 name="idx_nome_cidade",
 def="{nome:1,cidade:1}"
)
```
---
Text:
```java
@TextIndexed
private String bio;
```
---
TTL:
```java
@Indexed(
 expireAfterSeconds=3600
)
private Instant criadoEm;
```
---
# Vantagens
- simples;
- próximo do modelo;
- fácil de entender.
---
# Desvantagens
Em produção:
- criação automática pode ser perigosa;
- difícil controlar versionamento;
- alteração de índice fica ligada ao deploy.
---
# auto-index-creation
Configuração:
```yaml
spring:
 data:
  mongodb:
   auto-index-creation:true
```
Quando ativo:
Spring lê:
```java
@Indexed
```
e cria índices.
---
# Produção
Recomendação:
```yaml
spring:
 data:
  mongodb:
   auto-index-creation:false
```
---
Motivos:
Imagine:
Collection:
```
500 milhões de documentos
```
Aplicação inicia.
Spring tenta criar:
```jsx
createIndex()
```
Pode:
- consumir recursos;
- atrasar startup;
- impactar usuários.
---
# 2. MongoTemplate
Forma programática.
Exemplo:
```java
IndexOperations ops =
mongoTemplate.indexOps(Pessoa.class);
ops.ensureIndex(
 new Index(
   "nome",
   Sort.Direction.ASC
 )
);
```
---
Equivalente:
```jsx
db.pessoas.createIndex(
{
 nome:1
}
)
```
---
# Unique
Java:
```java
ops.ensureIndex(
 new Index("email",
 Sort.Direction.ASC)
 .unique()
);
```
MongoDB:
```jsx
{
 email:1
},
{
 unique:true
}
```
---
# Compound
Java:
```java
ops.ensureIndex(
 new Index()
 .on(
  "cidade",
  Sort.Direction.ASC
 )
 .on(
  "score",
  Sort.Direction.DESC
 )
);
```
MongoDB:
```jsx
{
 cidade:1,
 score:-1
}
```
---
# 3. Migrations
Em produção, muitas equipes preferem migrations.
Fluxo:
```
Deploy
 |
Migration executa
 |
Índice criado
 |
Aplicação inicia
```
---
Vantagens:
- versionamento;
- auditoria;
- rollback;
- controle.