## Visão geral
No MongoDB, os métodos `**skip()**` e `**limit()**` são utilizados para controlar a quantidade e a posição dos documentos retornados por uma consulta.
Eles são principalmente utilizados em cenários de **paginação**, onde é necessário dividir grandes conjuntos de dados em páginas menores.
---
# `limit()`
## Conceito
O método `**limit()**` define a quantidade máxima de documentos que uma consulta pode retornar.
Sintaxe:
```jsx
db.collection.find().limit(numero)
```
Exemplo:
```jsx
db.produtos.find().limit(5)
```
Resultado:
```
Documento 1
Documento 2
Documento 3
Documento 4
Documento 5
```
A consulta retorna somente os **5 primeiros documentos encontrados**.
---
# `skip()`
## Conceito
O método `**skip()**` define quantos documentos devem ser ignorados antes de iniciar o retorno dos resultados.
Sintaxe:
```jsx
db.collection.find().skip(numero)
```
Exemplo:
```jsx
db.produtos.find().skip(5)
```
Resultado:
```
Documento 1  → ignorado
Documento 2  → ignorado
Documento 3  → ignorado
Documento 4  → ignorado
Documento 5  → ignorado
Documento 6
Documento 7
Documento 8
...
```
Os primeiros documentos são descartados da resposta.
---
# Utilizando `skip()` e `limit()` juntos
A combinação dos dois métodos é muito comum para implementar **paginação**.
Exemplo:
Imagine uma coleção com 100 produtos.
Cada página deve mostrar 10 produtos.
---
## Página 1
```jsx
db.produtos.find()
           .skip(0)
           .limit(10)
```
Resultado:
```
Produtos 1 até 10
```
---
## Página 2
```jsx
db.produtos.find()
           .skip(10)
           .limit(10)
```
Resultado:
```
Produtos 11 até 20
```
---
## Página 3
```jsx
db.produtos.find()
           .skip(20)
           .limit(10)
```
Resultado:
```
Produtos 21 até 30
```
---
# Como funciona internamente
A lógica é:
```
skip() → define o ponto inicial
limit() → define quantos documentos retornar
```
Exemplo:
```jsx
db.produtos.find()
           .skip(10)
           .limit(5)
```
Processo:
```
Documentos:
[1][2][3][4][5][6][7][8][9][10][11][12][13][14][15]
skip(10)
[11][12][13][14][15]
limit(5)
[11][12][13][14][15]
```
Resultado:
```
Ignora os 10 primeiros documentos
Retorna os próximos 5 documentos
```
---
# Utilização em Java Driver
No MongoDB Driver para Java, o comportamento é o mesmo:
```java
collection.find()
          .skip(10)
          .limit(5);
```
Interpretação:
```
Ignorar os primeiros 10 documentos
Retornar somente os próximos 5
```
---
# Uso na Aggregation Pipeline
Na Aggregation Pipeline, existem estágios equivalentes:
## `$skip`
Ignora uma quantidade específica de documentos:
```jsx
{
  $skip: 10
}
```
---
## `$limit`
Limita a quantidade de documentos retornados:
```jsx
{
  $limit: 5
}
```
---
Exemplo completo:
```jsx
db.produtos.aggregate([
  {
    $skip: 10
  },
  {
    $limit: 5
  }
])
```
Equivalente a:
```jsx
db.produtos.find()
           .skip(10)
           .limit(5)
```
---
# Paginação com `sort()`
Para paginação, o ideal é combinar `skip()` e `limit()` com `sort()`.
Exemplo:
```jsx
db.produtos.find()
           .sort({nome: 1})
           .skip(20)
           .limit(10)
```
Isso garante que a ordem dos documentos seja previsível.
Sem um `sort()`, o MongoDB não garante uma ordem específica dos documentos retornados, o que pode causar resultados inconsistentes ao navegar entre páginas.
---
# Exemplo de paginação em aplicações
Suponha:
```
Tamanho da página: 20 documentos
Página atual: 3
```
A fórmula para calcular o `skip` é:
```
skip = (página - 1) × tamanho da página
```
Aplicando:
```
skip = (3 - 1) × 20
skip = 40
```
Consulta:
```jsx
db.produtos.find()
           .sort({createdAt: -1})
           .skip(40)
           .limit(20)
```
Resultado:
```
Retorna os documentos 41 até 60
```
---
# Resumo
|Operador|Função|
|---|---|
|`skip(n)`|Ignora os primeiros `n` documentos|
|`limit(n)`|Define o máximo de documentos retornados|
|`skip(10).limit(5)`|Ignora 10 documentos e retorna os próximos 5|
|`$skip`|Versão usada na Aggregation Pipeline|
|`$limit`|Versão usada na Aggregation Pipeline|
---
# Boas práticas
- Utilize `sort()` junto com `skip()` e `limit()` para garantir resultados consistentes.
- Evite grandes valores de `skip()` em coleções muito grandes, pois o MongoDB ainda precisa percorrer os documentos ignorados.
- Para paginações em grandes volumes de dados, considere utilizar **paginação baseada em cursor** (por exemplo, usando o último `_id` retornado) em vez de `skip()`.
**Conceitos principais:**
- `skip()` controla **onde começar**.
- `limit()` controla **quantos retornar**.
- A combinação dos dois permite construir sistemas de paginação.