# O que é um índice?
Um índice é uma estrutura de dados criada pelo MongoDB para acelerar consultas.
Sem índice, o MongoDB precisa procurar o documento diretamente dentro da collection.
Exemplo:
Collection:
```json
{
 "_id":1,
 "nome":"Ana",
 "email":"ana@email.com"
}
```
Consulta:
```jsx
db.pessoas.find({
 email:"ana@email.com"
})
```
Sem índice:
```
MongoDB
 |
 |
Percorre documento 1
 |
Percorre documento 2
 |
Percorre documento 3
 |
...
 |
Encontra resultado
```
Esse comportamento é chamado de:
```
COLLSCAN
```
Collection Scan.
---
# Problema do COLLSCAN
Imagine:
```
Collection:
10 milhões de usuários
```
Consulta:
```jsx
db.users.find({
 email:"usuario@email.com"
})
```
Sem índice:
MongoDB precisa analisar:
```
Documento 1
Documento 2
Documento 3
...
Documento 10.000.000
```
Mesmo que o documento esteja no começo ou no fim.
Complexidade:
```
O(n)
```
Quanto maior a collection, pior a performance.
---
# Como o índice resolve?
O MongoDB cria uma estrutura auxiliar.
Exemplo:
Collection:
```
pessoas
```
Índice:
```
email_index
ana@email.com
      |
      Documento 1

bruno@email.com
      |
      Documento 2

carla@email.com
      |
      Documento 3
```
Agora a consulta:
```jsx
db.pessoas.find({
 email:"ana@email.com"
})
```
faz:
```
Query
 ↓
Busca no índice
 ↓
Encontra referência
 ↓
Busca documento
```
Esse comportamento aparece como:
```
IXSCAN
```
Index Scan.
---
# COLLSCAN vs IXSCAN
## COLLSCAN
Representa:
```
Collection Scan
```
O MongoDB percorre documentos.
Exemplo:
```json
{
 stage:"COLLSCAN"
}
```
Indica:
- ausência de índice;
- índice inadequado;
- query que não consegue utilizar índice.
---
## IXSCAN
Representa:
```
Index Scan
```
O MongoDB utiliza um índice.
Exemplo:
```json
{
 stage:"IXSCAN"
}
```
Normalmente indica:
- consulta otimizada;
- menos documentos analisados;
- melhor performance.
---
# Estrutura interna dos índices
O MongoDB utiliza uma estrutura baseada em:
```
B-Tree
```
Uma árvore balanceada que mantém valores ordenados.
Exemplo:
Índice:
```
idade
18
22
25
30
35
40
```
Consulta:
```jsx
{
 idade:{
   $gte:30
 }
}
```
O MongoDB não precisa verificar:
```
18
22
25
```
Ele começa diretamente:
```
30
35
40
```
---
# Índices e ordenação
Uma vantagem dos índices é evitar ordenações em memória.
Exemplo:
Consulta:
```jsx
db.pessoas.find()
.sort({
 score:-1
})
```
Sem índice:
MongoDB:
1. busca documentos;
2. carrega resultados;
3. ordena em memória.
Com índice:
```jsx
{
 score:-1
}
```
Os dados já estão ordenados.
---
# O custo dos índices
Índices melhoram leitura, porém possuem custos.
---
# 1. Espaço de armazenamento
Cada índice ocupa espaço.
Exemplo:
Collection:
```
pessoas
20GB
```
Índices:
```
email_index       2GB
nome_index        1GB
cidade_index      1GB
```
Total:
```
24GB
```
---
# 2. Operações de escrita
Quando ocorre:
```jsx
insertOne()
```
O MongoDB precisa:
1. inserir documento;
2. atualizar todos os índices relacionados.
Exemplo:
Documento:
```json
{
 email:"ana@email.com",
 cidade:"São Paulo"
}
```
Índices:
```
email
cidade
```
Ambos precisam ser atualizados.
Consequência:
Mais índices:
- leitura mais rápida;
- escrita mais lenta.
---
# Regra geral
Não devemos criar índice em todos os campos.
O processo correto:
```
Analisar queries reais
↓
Identificar campos utilizados
↓
Criar índices adequados
↓
Validar usando explain()
```