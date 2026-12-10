## Visão geral
No MongoDB, os métodos `**sort()**` e `**limit()**` são utilizados para controlar a forma como os documentos retornados por uma consulta são organizados e quantos resultados serão exibidos.
- `sort()` → define a ordem dos documentos.
- `limit()` → define a quantidade máxima de documentos retornados.
Eles são frequentemente utilizados juntos em consultas, principalmente em rankings, páginas de listagem e sistemas de paginação.
---
# 1. Método `sort()`
O método `sort()` define a ordenação dos documentos retornados.
## Sintaxe
```jsx
db.collection.find(filtro).sort({
   campo: ordem
})
```
Onde:
|Valor|Significado|
|---|---|
|`1`|Ordem crescente|
|`-1`|Ordem decrescente|
---
## Ordenação crescente
Exemplo:
```jsx
db.companies.find({
   category_code: "music"
})
.sort({
   name: 1
})
```
Documentos:
```jsx
{
   name: "Sony Music"
}
{
   name: "Apple Music"
}
{
   name: "Spotify"
}
```
Resultado:
```
Apple Music
Sony Music
Spotify
```
A ordenação segue:
```
A → Z
```
ou:
```
1 → 10
```
---
## Ordenação decrescente
Exemplo:
```jsx
db.companies.find()
.sort({
   number_of_employees: -1
})
```
Resultado:
```
Empresa A → 5000 funcionários
Empresa B → 3000 funcionários
Empresa C → 1000 funcionários
```
A ordem é:
```
Maior → menor
```
---
# 2. Ordenação por múltiplos campos
O `sort()` pode receber vários campos.
Exemplo:
```jsx
db.users.find()
.sort({
   name: 1,
   _id: 1
})
```
O MongoDB segue a prioridade dos campos:
1. Ordena por `name`.
2. Em caso de empate, usa `_id`.
---
## Exemplo
Documentos:
```jsx
{
   _id: 1,
   name: "Spotify"
}
{
   _id: 2,
   name: "Spotify"
}
{
   _id: 3,
   name: "Apple"
}
```
Consulta:
```jsx
.sort({
   name: 1,
   _id: 1
})
```
Resultado:
```
Apple
Spotify (_id: 1)
Spotify (_id: 2)
```
---
# 3. Por que adicionar `_id` no `sort()`?
O MongoDB não garante uma ordem fixa para documentos que possuem o mesmo valor no campo ordenado.
Exemplo:
```jsx
.sort({
   name: 1
})
```
Se existirem vários documentos:
```jsx
{
   name: "Spotify"
}
```
a ordem entre eles pode variar.
Para garantir uma ordenação determinística:
```jsx
.sort({
   name: 1,
   _id: 1
})
```
Como `_id` é único, cada documento terá uma posição definida.
---
# 4. Método `limit()`
O método `limit()` restringe a quantidade de documentos retornados.
## Sintaxe
```jsx
db.collection.find().limit(n)
```
Onde:
```
n = quantidade máxima de documentos
```
---
## Exemplo
```jsx
db.companies.find({
   category_code: "music"
})
.limit(3)
```
Retorna apenas:
```
3 documentos
```
Mesmo que existam centenas de empresas que correspondam ao filtro.
---
# 5. Usando `sort()` e `limit()` juntos
Essa combinação é muito comum.
Exemplo:
```jsx
db.companies.find({
   category_code: "music"
})
.sort({
   number_of_employees: -1,
   _id: 1
})
.limit(3)
```
Fluxo:
### 1. Filtra
Busca apenas:
```jsx
category_code: "music"
```
---
### 2. Ordena
Ordena por:
```jsx
number_of_employees: -1
```
Do maior para o menor.
---
### 3. Limita
Retorna somente os três primeiros resultados.
Exemplo:
Antes:
```
Empresa A → 5000 funcionários
Empresa B → 3000 funcionários
Empresa C → 2000 funcionários
Empresa D → 1500 funcionários
```
Depois:
```
Empresa A
Empresa B
Empresa C
```
---
# Ordem lógica da operação
Uma consulta como:
```jsx
db.users.find()
.sort({
   age: -1
})
.limit(10)
```
Representa:
```
1. Encontrar documentos
2. Ordenar documentos
3. Retornar os primeiros 10
```
Não significa:
```
1. Pegar 10 documentos aleatórios
2. Ordenar esses 10
```
O MongoDB primeiro aplica a ordenação e depois limita o resultado.
---
# 6. Relação com índices
O uso de `sort()` pode exigir que o MongoDB faça uma ordenação em memória.
Exemplo:
```jsx
db.users.find({
   status: "active"
})
.sort({
   age: -1
})
```
Um índice adequado seria:
```jsx
db.users.createIndex({
   status: 1,
   age: -1
})
```
Esse índice permite que o MongoDB:
1. Encontre rapidamente documentos com:
```jsx
status: "active"
```
1. Já receba os documentos ordenados por:
```jsx
age: -1
```
Assim ele evita uma etapa extra de ordenação.
---
# Regra ESR para índices
A ordem recomendada dos campos em índices segue o padrão ESR:
|Letra|Significado|Exemplo|
|---|---|---|
|E|Equality|`status: "active"`|
|S|Sort|`age: -1`|
|R|Range|`price: { $gt: 100 }`|
Exemplo:
Consulta:
```jsx
db.products.find({
   category: "notebook",
   price: {
      $gt: 3000
   }
})
.sort({
   rating: -1
})
```
Um índice seguindo ESR seria:
```jsx
{
   category: 1,
   rating: -1,
   price: 1
}
```
---
# 7. `limit()` em paginação
Uma aplicação geralmente combina:
- `sort()`
- `skip()`
- `limit()`
Exemplo:
```jsx
db.users.find()
.sort({
   _id: 1
})
.skip(20)
.limit(10)
```
Significado:
```
Ignorar os primeiros 20 documentos
Retornar os próximos 10
```
Resultado:
```
Página 3 de resultados
```
---
# Exemplos práticos
## Top 5 usuários mais velhos
```jsx
db.users.find()
.sort({
   age: -1
})
.limit(5)
```
---
## Empresas menores primeiro
```jsx
db.companies.find()
.sort({
   number_of_employees: 1
})
```
---
## Últimos registros cadastrados
```jsx
db.orders.find()
.sort({
   createdAt: -1
})
.limit(10)
```
---
# Resumo
|Método|Função|
|---|---|
|`sort({ campo: 1 })`|Ordena crescente|
|`sort({ campo: -1 })`|Ordena decrescente|
|`sort({ a: 1, b: 1 })`|Usa `b` como critério de desempate|
|`limit(n)`|Retorna no máximo `n` documentos|
|`sort().limit()`|Ordena antes de limitar|
|`_id` no `sort()`|Garante ordem consistente|
|Índice adequado|Pode evitar ordenação em memória|
---
## Regra mental
Em uma consulta MongoDB:
```jsx
db.collection.find(
   filtro
)
.sort(
   ordenacao
)
.limit(
   quantidade
)
```
Pense:
```
find()
→ escolhe os documentos
sort()
→ organiza os documentos
limit()
→ define quantos serão retornados
```
Definição para entrevistas e certificações:

> `sort()` organiza os documentos retornados por um ou mais campos, enquanto `limit()` restringe a quantidade de documentos retornados pela consulta. Quando utilizados juntos, o MongoDB ordena os resultados e então retorna apenas a quantidade especificada.