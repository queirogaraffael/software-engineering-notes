No **MongoDB Atlas Search**, os operadores `**near**` e `**range**` são utilizados para pesquisas baseadas em valores numéricos, datas e localização.
Enquanto o operador:
```jsx
text
```
procura correspondências em textos, os operadores:
```jsx
near
range
```
trabalham com valores ordenáveis, permitindo consultas baseadas em:
- proximidade;
- distância;
- intervalos;
- limites mínimos e máximos.
---
# 1. Operador `near`
O operador `**near**` busca documentos que possuem valores próximos de um valor de referência.
A ideia principal é:

> Encontre documentos cujo valor esteja mais próximo de um ponto definido.
Ele pode ser usado com:
- datas;
- números;
- coordenadas geográficas.
Diferentemente do `range`, o `near` não apenas filtra resultados. Ele também gera uma **pontuação de relevância (**`**searchScore**`**) baseada na proximidade**.
---
# Exemplo usando datas
Imagine uma coleção de filmes:
```json
{
    "title": "The Matrix",
    "released": "1999-03-31"
}
```
Queremos encontrar filmes lançados próximos de:
```
17/05/1999
```
Consulta:
```jsx
db.movies.aggregate([
   {
      "$search": {
         "index": "plotReleasedIndex",
         "near": {
            "path": "released",
            "origin": ISODate("1999-05-17T00:00:00.000Z"),
            "pivot": 2629746000
         }
      }
   }
])
```
---
# Estrutura do operador `near`
O formato básico é:
```jsx
{
    "near": {
        "path": "campo",
        "origin": valorReferencia,
        "pivot": distancia
    }
}
```
---
# `path`
Define o campo que será analisado.
Exemplo:
```jsx
"path": "released"
```
Nesse caso:
```json
{
    "released": "1999-03-31"
}
```
será o valor utilizado no cálculo de proximidade.
---
# `origin`
O campo:
```jsx
"origin": ISODate("1999-05-17T00:00:00.000Z")
```
define o ponto central da pesquisa.
O MongoDB calcula a distância entre cada documento e essa origem.
Exemplo:
```
1999-03-01
1999-05-10
1999-05-17  ← origin
1999-06-01
2000-01-01
```
Quanto mais próximo de:
```
1999-05-17
```
maior será a pontuação.
---
# `pivot`
O campo:
```jsx
"pivot": 2629746000
```
define a distância em que a pontuação começa a diminuir.
Esse valor é informado em milissegundos.
Conversão aproximada:
```
2629746000 ms
≈ 30,4 dias
```
Na prática:
- documentos dentro desse intervalo recebem maior relevância;
- documentos mais distantes recebem menor `searchScore`.
---
# Resultado usando `near`
Exemplo:
```json
[
    {
        "title": "Movie A",
        "released": "1999-05-20",
        "score": 0.98
    },
    {
        "title": "Movie B",
        "released": "1999-04-25",
        "score": 0.85
    },
    {
        "title": "Movie C",
        "released": "2002-01-01",
        "score": 0.10
    }
]
```
O primeiro documento possui maior relevância porque está mais próximo da origem.
---
# 2. Operador `range`
O operador `**range**` é utilizado para buscar documentos dentro de um intervalo específico.
Ele responde perguntas como:
- Quais filmes foram lançados entre 1990 e 2000?
- Quais produtos custam entre R$100 e R$500?
- Quais usuários possuem idade entre 18 e 30 anos?
Diferente do `near`, o objetivo principal é **filtrar valores**.
---
# Exemplo com datas
Consulta:
```jsx
db.movies.aggregate([
  {
    "$search": {
      "index": "plotReleasedIndex",
      "range": {
        "path": "released",
        "gt": ISODate("1994-01-01T00:00:00.000Z"),
        "lt": ISODate("1999-01-01T00:00:00.000Z")
      }
    }
  }
])
```
---
# Estrutura do operador `range`
Formato:
```jsx
{
    "range": {
        "path": "campo",
        "gt": valor,
        "lt": valor
    }
}
```
---
# `path`
Define o campo onde será aplicado o intervalo.
Exemplo:
```jsx
"path": "released"
```
O MongoDB irá verificar:
```json
{
    "released": "1997-05-10"
}
```
---
# Operadores de comparação
O `range` suporta:
|Operador|Significado|
|---|---|
|`gt`|Maior que|
|`gte`|Maior ou igual|
|`lt`|Menor que|
|`lte`|Menor ou igual|
---
## Exemplo com `gt` e `lt`
```jsx
{
    "range": {
        "path": "year",
        "gt": 2000,
        "lt": 2020
    }
}
```
Retorna:
```
2001
2005
2015
2019
```
Não retorna:
```
2000
2020
2021
```
---
## Exemplo incluindo limites
```jsx
{
    "range": {
        "path": "year",
        "gte": 2000,
        "lte": 2020
    }
}
```
Representa:
```
2000 <= year <= 2020
```
Agora os extremos fazem parte do resultado.
---
# Diferença entre `near` e `range`
|Característica|`near`|`range`|
|---|---|---|
|Objetivo|Buscar proximidade|Buscar intervalo|
|Faz ranking|Sim|Não como objetivo principal|
|Possui origem|Sim|Não|
|Usa distância|Sim|Não|
|Retorna score baseado em proximidade|Sim|Não|
|Exemplo|Filmes próximos de 1999|Filmes entre 1995 e 2000|
---
# Comparação prática
Imagine uma loja de produtos.
## Usando `range`
Usuário informa:
```
Produtos entre R$100 e R$500
```
Consulta:
```jsx
{
    "range": {
        "path": "price",
        "gte": 100,
        "lte": 500
    }
}
```
Resultado:
```
Produto A - R$120
Produto B - R$350
Produto C - R$490
```
Todos estão dentro do intervalo.
---
## Usando `near`
Usuário informa:
```
Produtos próximos de R$300
```
Consulta:
```jsx
{
    "near": {
        "path": "price",
        "origin": 300,
        "pivot": 100
    }
}
```
Resultado:
```
Produto A - R$310   score 0.95
Produto B - R$250   score 0.90
Produto C - R$450   score 0.40
```
Os produtos são ordenados pela proximidade.
---
# Quando usar cada operador?
## Use `near` quando a proximidade importa
Exemplos:
### Datas
"Filmes lançados próximos de 2000"
```jsx
near: {
    path: "released",
    origin: ISODate(...)
}
```
---
### Preços
"Produtos próximos de R$1000"
```jsx
near: {
    path: "price",
    origin: 1000
}
```
---
### Localização
"Restaurantes próximos da minha localização"
```jsx
near: {
    path: "location",
    origin: {
        type: "Point",
        coordinates: [...]
    }
}
```
---
## Use `range` quando o intervalo importa
Exemplos:
Filmes de uma década:
```jsx
range: {
    path: "year",
    gte: 1990,
    lte: 1999
}
```
Produtos por faixa de preço:
```jsx
range: {
    path: "price",
    gte: 50,
    lte: 200
}
```
Usuários por idade:
```jsx
range: {
    path: "age",
    gte: 18,
    lte: 30
}
```
---
# Resumo
|Conceito|Explicação|
|---|---|
|`near`|Pesquisa valores próximos de uma referência|
|`origin`|Define o ponto central da busca|
|`pivot`|Define a distância de influência|
|`range`|Pesquisa valores dentro de um intervalo|
|`gt`|Maior que|
|`gte`|Maior ou igual|
|`lt`|Menor que|
|`lte`|Menor ou igual|
|`searchScore`|Pontuação de relevância|
Os operadores `near` e `range` são fundamentais para construir filtros avançados no Atlas Search. O `near` é indicado quando a ordem dos resultados depende da proximidade, enquanto o `range` é indicado quando o objetivo é apenas selecionar documentos dentro de limites definidos.