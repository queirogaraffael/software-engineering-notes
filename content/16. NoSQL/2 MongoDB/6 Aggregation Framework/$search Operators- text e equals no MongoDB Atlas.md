O estágio `**$search**` do **MongoDB Atlas Search** permite realizar consultas utilizando um **Search Index** criado previamente. Diferente do mecanismo tradicional do MongoDB com `find()`, o Atlas Search utiliza índices baseados no Apache Lucene para oferecer recursos avançados como:
- busca textual completa;
- relevância dos resultados;
- pontuação (`score`);
- autocomplete;
- fuzzy search;
- filtros avançados.
Dois operadores fundamentais dentro do `$search` são:
|Operador|Função|
|---|---|
|`text`|Realiza busca textual (_full-text search_)|
|`equals`|Realiza comparação exata de valores|
---
# 1. Operador `text`
O operador `**text**` é utilizado para pesquisar palavras ou termos dentro de campos de texto indexados.
Ele é indicado para campos como:
- títulos;
- descrições;
- comentários;
- resumos;
- textos longos.
Exemplo de documento:
```json
{
  "_id": 1,
  "title": "Into the Wild",
  "plot": "A young man leaves society to explore nature and discover himself."
}
```
Queremos encontrar documentos onde o campo `plot` contenha o termo:
```
nature
```
Consulta:
```jsx
db.movies.aggregate([
  {
    "$search": {
      "index": "plotReleasedIndex",
      "text": {
        "query": "nature",
        "path": "plot"
      }
    }
  }
])
```
---
# Estrutura do operador `text`
O operador possui principalmente dois campos:
```jsx
"text": {
    "query": "termo",
    "path": "campo"
}
```
---
## `query`
Define o termo pesquisado.
Exemplo:
```jsx
"query": "nature"
```
O Atlas Search procurará documentos relacionados ao termo informado.
O mecanismo pode considerar:
- análise de texto;
- separação de palavras (_tokenization_);
- relevância;
- frequência dos termos.
---
## `path`
Define onde a busca será realizada.
Exemplo:
```jsx
"path": "plot"
```
Significa:

> Pesquise o termo dentro do campo `plot`.
Se o documento possui:
```json
{
  "plot": "A journey through nature and wilderness."
}
```
ele será considerado um resultado.
---
# Score de relevância no `text`
Uma das principais diferenças do Atlas Search em relação ao `find()` é que os resultados recebem uma pontuação de relevância.
Exemplo:
```json
{
  "title": "Into the Wild",
  "score": 5.8
}
```
Outro documento:
```json
{
  "title": "Nature Documentary",
  "score": 3.2
}
```
O documento com maior `score` tende a aparecer primeiro.
A pontuação considera fatores como:
- frequência do termo;
- quantidade de correspondências;
- importância do campo;
- relevância textual.
Para visualizar o score:
```jsx
{
  "$project": {
    "title": 1,
    "score": {
      "$meta": "searchScore"
    }
  }
}
```
---
# 2. Operador `equals`
O operador `**equals**` realiza uma comparação exata entre um campo e um valor.
Ele não faz análise textual.
É utilizado principalmente para:
- datas;
- números;
- booleanos;
- `ObjectId`;
- valores específicos.
---
## Exemplo
Documento:
```json
{
  "title": "The Matrix",
  "released": "1999-03-31"
}
```
Queremos encontrar exatamente filmes lançados nessa data.
Consulta:
```jsx
db.movies.aggregate([
  {
    "$search": {
      "index": "plotReleasedIndex",
      "equals": {
        "path": "released",
        "value": ISODate("1999-03-31T00:00:00.000Z")
      }
    }
  }
])
```
---
# Estrutura do operador `equals`
O formato é:
```jsx
"equals": {
    "path": "campo",
    "value": valor
}
```
---
## `path`
Define o campo onde será feita a comparação.
Exemplo:
```jsx
"path": "released"
```
O Atlas Search irá analisar o campo:
```
released
```
---
## `value`
Define o valor exato procurado.
Exemplo:
```jsx
"value": ISODate("1999-03-31T00:00:00.000Z")
```
Somente documentos com exatamente esse valor serão retornados.
---
# Exemplo com números
Documento:
```json
{
    "title": "Movie A",
    "year": 2024
}
```
Consulta:
```jsx
{
  "$search": {
    "equals": {
      "path": "year",
      "value": 2024
    }
  }
}
```
Resultado:
```json
{
    "title": "Movie A",
    "year": 2024
}
```
---
# Diferença entre `text` e `equals`
|Característica|`text`|`equals`|
|---|---|---|
|Tipo de busca|Textual|Exata|
|Trabalha com relevância|Sim|Não|
|Retorna score|Sim|Não como busca textual|
|Uso principal|Pesquisa por palavras|Filtros específicos|
|Exemplo|Procurar "space" em uma descrição|Procurar ano igual a 2024|
---
# Comparação com consultas tradicionais
## Busca exata usando `find()`
MongoDB tradicional:
```jsx
db.movies.find({
    released: ISODate("1999-03-31T00:00:00.000Z")
})
```
Equivalente no Atlas Search:
```jsx
{
    "$search": {
        "equals": {
            "path": "released",
            "value": ISODate("1999-03-31T00:00:00.000Z")
        }
    }
}
```
---
## Busca textual usando regex
MongoDB tradicional:
```jsx
db.movies.find({
    plot: /nature/
})
```
Com Atlas Search:
```jsx
{
    "$search": {
        "text": {
            "query": "nature",
            "path": "plot"
        }
    }
}
```
A diferença é que o Atlas Search utiliza um índice especializado, enquanto uma regex geralmente precisa analisar documentos da coleção.
---
# Combinando `text` e `equals`
Em aplicações reais, normalmente precisamos combinar pesquisa textual com filtros.
Exemplo:

> Encontrar filmes que falam sobre espaço e foram lançados em 2014.
Pipeline:
```jsx
db.movies.aggregate([
  {
    "$search": {
      "compound": {
        "must": [
          {
            "text": {
              "query": "space",
              "path": "plot"
            }
          }
        ],
        "filter": [
          {
            "equals": {
              "path": "year",
              "value": 2014
            }
          }
        ]
      }
    }
  }
])
```
Fluxo:
```
Busca textual
      |
      v
text: "space"
+
Filtro exato
      |
      v
equals: year = 2014
```
Resultado:
```json
{
    "title": "Interstellar",
    "year": 2014,
    "plot": "A group of explorers travel through space..."
}
```
---
# Quando usar cada operador?
## Use `text` quando:
- o usuário digita palavras em uma barra de pesquisa;
- precisa encontrar termos dentro de textos;
- deseja resultados ordenados por relevância.
Exemplo:
```
filmes sobre exploração espacial
```
---
## Use `equals` quando:
- precisa filtrar um valor específico;
- trabalha com datas;
- busca por IDs;
- filtra status ou categorias.
Exemplos:
```jsx
status = "active"
```
```jsx
year = 2025
```
```jsx
category = "action"
```
---
# Resumo
|Conceito|Explicação|
|---|---|
|`$search`|Estágio de busca do Atlas Search|
|`text`|Pesquisa palavras em campos de texto|
|`equals`|Compara valores exatamente|
|`query`|Termo pesquisado pelo `text`|
|`path`|Campo onde a busca acontece|
|`value`|Valor comparado pelo `equals`|
|`searchScore`|Pontuação de relevância|
|`compound`|Combina múltiplos operadores|
O operador `text` é voltado para experiências de busca semelhantes a mecanismos de pesquisa modernos, enquanto o `equals` funciona como um filtro exato otimizado pelo índice do Atlas Search. Em sistemas reais, os dois costumam ser usados juntos para criar pesquisas completas, combinando relevância textual e filtros estruturados.