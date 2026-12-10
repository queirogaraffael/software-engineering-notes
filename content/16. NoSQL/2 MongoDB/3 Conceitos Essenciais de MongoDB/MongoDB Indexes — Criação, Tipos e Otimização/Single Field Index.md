## Conceito
Single Field Index é um índice criado utilizando apenas um campo.
Exemplo:
```jsx
db.pessoas.createIndex({
 nome:1
})
```
O MongoDB cria uma estrutura ordenada baseada nesse campo.
---
# Criando no Spring Data
Utilizamos:
```java
@Indexed
private String nome;
```
O equivalente:
```jsx
db.pessoas.createIndex({
 nome:1
})
```
---
# Ordem do índice
Índices podem ser:
## Ascendente
```jsx
{
 nome:1
}
```
Ordem:
```
Ana
Bruno
Carlos
```
---
## Descendente
```jsx
{
 nome:-1
}
```
Ordem:
```
Carlos
Bruno
Ana
```
---
# Unique Index
Exemplo:
```java
@Indexed(unique=true)
private String email;
```
Significa:
Não podem existir dois documentos:
```json
{
 email:"ana@email.com"
}
```
---
Segundo documento:
```json
{
 email:"ana@email.com"
}
```
Resultado:
```
DuplicateKeyException
```
---
# Quando usar Unique?
Exemplos:
- email de usuário;
- CPF;
- código de produto;
- username.
---
# Consultas utilizando índice
Índice:
```jsx
{
 email:1
}
```
Consulta:
```jsx
db.pessoas.find({
 email:"ana@email.com"
})
```
O MongoDB pode executar:
```
IXSCAN
```
---
Consulta sem índice:
```jsx
db.pessoas.find({
 salario:8000
})
```
Resultado provável:
```
COLLSCAN
```
---
# Limitação
Um índice simples só ajuda consultas relacionadas ao campo indexado.
Índice:
```jsx
{
 nome:1
}
```
Ajuda:
```jsx
{
 nome:"Ana"
}
```
Não ajuda:
```jsx
{
 cidade:"São Paulo"
}
```