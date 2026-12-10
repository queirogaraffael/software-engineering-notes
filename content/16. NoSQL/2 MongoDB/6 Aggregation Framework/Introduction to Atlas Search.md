## O que é Atlas Search?
O **Atlas Search** é o mecanismo de busca nativo do MongoDB Atlas, baseado no Apache Lucene. Ele permite realizar pesquisas avançadas em documentos, semelhantes às buscas encontradas em mecanismos como Google, mas diretamente dentro do MongoDB.
Com ele, você pode fazer:
- Busca por texto completo (full-text search)
- Pesquisas por relevância
- Filtros combinados com busca textual
- Autocomplete
- Facetas (faceted search)
- Pesquisas geoespaciais e por intervalos
---
## 1. Criando um Search Index
Antes de realizar buscas, é necessário criar um **Search Index**.
O índice é uma estrutura otimizada para pesquisa que o Atlas utiliza para localizar documentos rapidamente.
Exemplo de índice:
```json
{
  "mappings": {
    "dynamic": true
  }
}
```
### Mapeamento (Field Mappings)
Você pode definir quais campos serão indexados e como eles serão tratados.
Exemplo:
```json
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "nome": {
        "type": "string"
      }
    }
  }
}
```
Neste caso apenas o campo `nome` será indexado.
---
## 2. Criando uma Query de Busca
As consultas utilizam o estágio:
```jsx
$search
```
Exemplo:
```jsx
db.produtos.aggregate([
  {
    $search: {
      text: {
        query: "notebook",
        path: "nome"
      }
    }
  }
])
```
O Atlas procura a palavra "notebook" no campo `nome`.
---
## 3. Operadores de Busca
Os operadores definem como a pesquisa será realizada.
### Text Operator
Busca por texto.
```jsx
{
  $search: {
    text: {
      query: "java",
      path: "titulo"
    }
  }
}
```
Procura documentos que contenham "java" no campo `titulo`.
---
### Equals Operator
Busca valores exatos.
```jsx
{
  $search: {
    equals: {
      path: "status",
      value: "ativo"
    }
  }
}
```
Retorna apenas documentos com:
```json
{
  "status": "ativo"
}
```
---
### Near Operator
Busca valores próximos de um ponto de referência.
Exemplo com datas:
```jsx
{
  $search: {
    near: {
      path: "dataPublicacao",
      origin: ISODate("2025-01-01"),
      pivot: 86400000
    }
  }
}
```
Quanto mais próxima a data estiver de `2025-01-01`, maior será sua relevância.
Também pode ser usado para coordenadas geográficas.
---
### Range Operator
Busca documentos dentro de um intervalo.
Exemplo:
```jsx
{
  $search: {
    range: {
      path: "preco",
      gte: 100,
      lte: 500
    }
  }
}
```
Equivale a:
```jsx
{
  preco: {
    $gte: 100,
    $lte: 500
  }
}
```
mas utilizando o índice do Atlas Search.
---
## 4. Facets (Busca por Facetas)
Facetas permitem agrupar resultados e mostrar contagens.
Exemplo de e-commerce:
Você pesquisa por:
```
notebook
```
E recebe:
```
Marca
- Dell (15)
- Lenovo (12)
- Acer (8)
Categoria
- Gamer (10)
- Trabalho (20)
```
Isso é uma **facet**.
Exemplo simplificado:
```jsx
{
  $searchMeta: {
    facet: {
      operator: {
        text: {
          query: "notebook",
          path: "nome"
        }
      },
      facets: {
        categoriaFacet: {
          type: "string",
          path: "categoria"
        }
      }
    }
  }
}
```
O Atlas retorna quantos documentos existem para cada categoria.
---
## 5. Retornando Metadados da Busca
Além dos documentos, o Atlas Search pode retornar:
- Score (pontuação de relevância)
- Contagem total de resultados
- Facetas
- Estatísticas da pesquisa
Exemplo:
```jsx
{
  $project: {
    nome: 1,
    score: {
      $meta: "searchScore"
    }
  }
}
```
Resultado:
```json
{
  "nome": "Curso de Java",
  "score": 7.85
}
```
Quanto maior o score, mais relevante o documento.
---
# Resumo para Revisão
### Atlas Search
- Sistema de busca avançada do MongoDB Atlas.
- Baseado no Apache Lucene.
- Utiliza o estágio `$search`.
### Search Index
- Necessário para realizar buscas.
- Define quais campos serão indexados.
### Principais Operadores
|Operador|Função|
|---|---|
|`text`|Busca textual|
|`equals`|Busca valor exato|
|`near`|Busca valores próximos|
|`range`|Busca dentro de intervalos|
### Facets
- Agrupam resultados.
- Mostram contagens por categoria.
- Muito utilizadas em e-commerces.
### Metadados
- Score de relevância.
- Quantidade de resultados.
- Informações de facetas.
### Fluxo Geral
1. Criar um Search Index.
2. Definir os campos indexados.
3. Utilizar `$search` dentro de um pipeline de aggregation.
4. Escolher operadores (`text`, `equals`, `near`, `range`).
5. Opcionalmente usar facetas e metadados para enriquecer a busca.
Para quem vem do Java Driver, o ponto principal é entender que o Atlas Search é apenas mais um estágio do pipeline de aggregation, semelhante a `match()`, `group()` ou `sort()`, mas especializado em buscas avançadas.