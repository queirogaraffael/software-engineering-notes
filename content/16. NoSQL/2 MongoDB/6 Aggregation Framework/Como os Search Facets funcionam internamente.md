Um **facet** não altera os documentos e não cria agrupamentos permanentes.
Ele funciona como uma operação de **agregação sobre os resultados encontrados pelo Atlas Search**.
O fluxo mental é:
```
Usuário faz uma busca
        |
        v
Atlas Search encontra documentos relevantes
        |
        v
Facet agrupa esses documentos por categorias
        |
        v
Retorna contagens dos grupos
```
Por exemplo:
Busca:
```
"space"
```
Documentos encontrados:
```json
[
  {
    "title": "Interstellar",
    "genres": ["Sci-Fi", "Adventure"]
  },
  {
    "title": "Gravity",
    "genres": ["Sci-Fi", "Drama"]
  },
  {
    "title": "Apollo 13",
    "genres": ["Drama"]
  }
]
```
O facet transforma isso em:
```json
{
  "Sci-Fi": 2,
  "Adventure": 1,
  "Drama": 2
}
```
---
# Tipos de Facets
O Atlas Search possui principalmente três tipos de facets:
## 1. String Facet
Usado para valores categóricos.
Exemplos:
```json
{
  "genres": [
    "Action",
    "Comedy"
  ]
}
```
ou:
```json
{
  "brand": "Apple"
}
```
Mapeamento:
```jsx
{
  "genres": {
    "type": "stringFacet"
  }
}
```
Resultado:
```json
{
  "buckets": [
    {
      "_id": "Action",
      "count": 120
    },
    {
      "_id": "Comedy",
      "count": 80
    }
  ]
}
```
Casos comuns:
- categorias;
- marcas;
- tags;
- status.
---
# 2. Number Facet
Usado para valores numéricos agrupados em intervalos.
Exemplo:
Produtos:
```json
{
  "price": 250
}
```
Podemos criar faixas:
```
0 - 100
100 - 500
500 - 1000
```
Mapeamento:
```jsx
{
  "price": {
    "type": "numberFacet"
  }
}
```
---
Consulta:
```jsx
{
  "$searchMeta": {
    "facet": {
      "facets": {
        "priceFacet": {
          "type": "number",
          "path": "price",
          "boundaries": [
            0,
            100,
            500,
            1000
          ]
        }
      }
    }
  }
}
```
Resultado:
```json
{
  "buckets": [
    {
      "_id": "0-100",
      "count": 50
    },
    {
      "_id": "100-500",
      "count": 200
    }
  ]
}
```
Muito usado em:
- filtros de preço;
- idade;
- tamanho;
- pontuação.
---
# 3. Date Facet
Funciona de forma semelhante ao número, mas usando datas.
Exemplo:
Filmes:
```json
{
  "released": ISODate("2024-05-01")
}
```
Podemos criar grupos:
```
Antes de 2000
2000-2010
2010-2020
Após 2020
```
Mapeamento:
```jsx
{
  "released": {
    "type": "dateFacet"
  }
}
```
---
Consulta:
```jsx
{
 "$searchMeta": {
   "facet": {
     "facets": {
       "yearFacet": {
          "type": "date",
          "path": "released",
          "boundaries": [
             ISODate("2000-01-01"),
             ISODate("2010-01-01"),
             ISODate("2020-01-01")
          ]
       }
     }
   }
 }
}
```
---
# Estrutura completa de um Search Facet
Uma consulta facet normalmente possui esta estrutura:
```jsx
db.collection.aggregate([
  {
    "$searchMeta": {
      "index": "nomeDoIndice",
      "facet": {
        "operator": {
        },
        "facets": {
        }
      }
    }
  }
])
```
Temos dois conceitos diferentes:
---
# `operator`
Define quais documentos entram no cálculo.
Exemplo:
```jsx
"operator": {
  "text": {
    "query": "space",
    "path": "plot"
  }
}
```
Significa:
"Primeiro encontre filmes relacionados a space."
Depois:
"Calcule os facets desses filmes."
Fluxo:
```
Coleção completa
       |
       v
Busca textual "space"
       |
       v
Facet por gênero
```
---
# `facets`
Define como os resultados serão agrupados.
Exemplo:
```jsx
"facets": {
  "genreFacet": {
    "type": "string",
    "path": "genres"
  }
}
```
Significa:
"Depois de encontrar os documentos, agrupe pelo campo genres."
---
# Exemplo completo
Imagine:
Documento:
```json
{
  "title": "Interstellar",
  "plot": "space exploration",
  "genres": [
    "Sci-Fi",
    "Adventure"
  ],
  "released": ISODate("2014-01-01")
}
```
Índice:
```jsx
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "plot": {
        "type": "string"
      },
      "genres": {
        "type": "stringFacet"
      },
      "released": {
        "type": "dateFacet"
      }
    }
  }
}
```
Consulta:
```jsx
db.movies.aggregate([
 {
   "$searchMeta": {
     "index": "moviesFacetIndex",
     "facet": {
       "operator": {
          "text": {
             "query": "space",
             "path": "plot"
          }
       },
       "facets": {
          "genreFacet": {
             "type": "string",
             "path": "genres"
          }
       }
     }
   }
 }
])
```
Resultado:
```json
{
  "facet": {
    "genreFacet": {
      "buckets": [
        {
          "_id": "Sci-Fi",
          "count": 250
        },
        {
          "_id": "Adventure",
          "count": 120
        }
      ]
    }
  }
}
```
---
# Facet junto com `$search`
Um padrão comum em aplicações é executar duas consultas:
## 1. Buscar resultados
Usa:
```jsx
$search
```
Retorna documentos:
```json
[
 {
   "title": "Interstellar"
 }
]
```
---
## 2. Buscar filtros disponíveis
Usa:
```jsx
$searchMeta
```
Retorna:
```json
{
 "genres": [
   {
    "_id":"Sci-Fi",
    "count":120
   }
 ]
}
```
A interface junta os dois:
```
Resultados:
Interstellar
Gravity
Apollo 13

Filtros:
Gênero
[x] Sci-Fi (120)
[ ] Drama (80)
[ ] Adventure (50)
```
---
# Facet x `$group`
Apesar de parecerem semelhantes, eles têm objetivos diferentes.
## `$group`
Pertence ao Aggregation Framework tradicional:
```jsx
{
 "$group": {
   "_id": "$genres",
   "count": {
      "$sum":1
   }
 }
}
```
Ele agrupa documentos já dentro da pipeline.
---
## Search Facet
Pertence ao mecanismo de busca:
```jsx
$searchMeta
   |
   facet
```
Ele é otimizado para cenários de busca.
A principal diferença é:
```
$group
    ↓
Processa documentos
facet
    ↓
Processa resultados do mecanismo de busca
```
---
# Boas práticas
## Use `stringFacet` para categorias
Exemplo:
```jsx
category: "electronics"
```
ou:
```jsx
genres: [
 "Drama",
 "Comedy"
]
```
---
## Não use facet em campos com muitos valores únicos
Evite:
```json
{
 "userId": "653728273829"
}
```
Criaria milhares de buckets:
```
user1
user2
user3
...
```
Isso normalmente não tem valor para o usuário.
---
## Use facets para dados de navegação
Bons candidatos:
- categorias;
- marcas;
- gêneros;
- status;
- faixas de preço;
- períodos.
---
Em resumo:
- `**$search**` encontra documentos.
- `**$searchMeta**` retorna informações sobre a busca.
- **Facets** agrupam resultados em categorias e contam ocorrências.
- `**stringFacet**` é usado para categorias textuais.
- `**numberFacet**` e `**dateFacet**` são usados para intervalos.
- O campo `operator` define quais documentos serão analisados.
- O campo `facets` define como os resultados serão agrupados.
Search Facets são uma das principais funcionalidades que permitem transformar o Atlas Search em uma experiência de busca semelhante às utilizadas em grandes catálogos e sistemas de comércio eletrônico.