## Visão geral
O **Atlas Search** é o mecanismo de busca textual do MongoDB Atlas baseado no **Apache Lucene**.
Diferente das consultas tradicionais usando:
```jsx
find()
```
com filtros simples ou:
```jsx
$regex
```
o Atlas Search oferece recursos avançados de busca, como:
- relevância dos resultados;
- pontuação de correspondência;
- autocomplete;
- fuzzy search;
- busca textual otimizada;
- análise de termos.
O fluxo básico do Atlas Search possui quatro etapas:
1. Criar um **Search Index**;
2. Executar uma consulta utilizando `$search`;
3. Personalizar os resultados retornados;
4. Obter informações adicionais usando `$searchMeta`.
---
# 1. Criando um Search Index
Para utilizar o Atlas Search, primeiro é necessário criar um índice de busca.
Exemplo:
```jsx
db.movies.createSearchIndex(
    "plotIndex",
    {
        mappings: {
            fields: {
                plot: {
                    type: "string"
                }
            }
        }
    }
)
```
---
## `createSearchIndex()`
O método:
```jsx
createSearchIndex()
```
cria um índice específico para o mecanismo do Atlas Search.
Ele é diferente dos índices tradicionais do MongoDB.
---
## Índice tradicional
Criado com:
```jsx
db.movies.createIndex({
    title: 1
})
```
Esse índice é utilizado pelo mecanismo normal de consultas:
```jsx
find()
```
Exemplo:
```jsx
db.movies.find({
    title: "Interstellar"
})
```
---
## Search Index
Criado com:
```jsx
createSearchIndex()
```
é utilizado pelo estágio:
```jsx
$search
```
da pipeline de agregação.
Exemplo:
```jsx
db.movies.aggregate([
    {
        $search: {}
    }
])
```
---
# Nome do índice
No exemplo:
```jsx
"plotIndex"
```
é o nome dado ao Search Index.
Esse nome será utilizado posteriormente na consulta:
```jsx
index: "plotIndex"
```
---
# Mapeamento dos campos
A configuração:
```jsx
mappings: {
    fields: {
        plot: {
            type: "string"
        }
    }
}
```
define quais campos serão indexados.
Nesse caso:
```jsx
plot
```
será tratado como texto.
---
Exemplo de documento:
```json
{
    "_id": 1,
    "title": "Interstellar",
    "plot": "A group of explorers travel through space searching for a new planet."
}
```
O Atlas Search irá analisar o conteúdo do campo:
```jsx
plot
```
e criar uma estrutura otimizada para buscas textuais.
---
# 2. Executando uma busca com `$search`
Depois de criar o índice, podemos realizar pesquisas.
Exemplo:
```jsx
db.movies.aggregate([
    {
        $search: {
            index: "plotIndex",
            text: {
                query: "space",
                path: "plot"
            }
        }
    }
])
```
Aqui utilizamos uma pipeline de agregação:
```jsx
aggregate([])
```
com o estágio:
```jsx
$search
```
---
# Estrutura do `$search`
Formato básico:
```jsx
{
    $search: {
        index: "nome_do_indice",
        text: {
            query: "termo",
            path: "campo"
        }
    }
}
```
---
# Campo `index`
Exemplo:
```jsx
index: "plotIndex"
```
Indica qual Search Index será utilizado.
Nesse caso:
```
plotIndex
```
é o índice criado anteriormente.
---
# Campo `query`
Exemplo:
```jsx
query: "space"
```
Representa o termo pesquisado.
O Atlas Search procurará documentos relacionados ao termo:
```
space
```
---
# Campo `path`
Exemplo:
```jsx
path: "plot"
```
Define onde a busca será realizada.
Nesse caso:
```
Procure "space" dentro do campo plot
```
---
# Exemplo de funcionamento
Documento:
```json
{
    "title": "Interstellar",
    "plot": "A journey through space and time."
}
```
Busca:
```jsx
query: "space"
```
Campo:
```jsx
path: "plot"
```
Resultado:
O documento será considerado uma correspondência porque o termo aparece no campo pesquisado.
---
# 3. Personalizando resultados
Normalmente uma aplicação não retorna todos os documentos encontrados.
É comum limitar resultados e escolher quais campos serão exibidos.
Exemplo:
```jsx
db.movies.aggregate([
    {
        $search: {
            index: "plotIndex",
            text: {
                query: "space",
                path: "plot"
            }
        }
    },
    {
        $limit: 3
    },
    {
        $project: {
            _id: 0,
            title: 1,
            plot: 1,
            score: {
                $meta: "searchScore"
            }
        }
    }
])
```
Nesse pipeline temos:
1. `$search`
2. `$limit`
3. `$project`
---
# `$limit`
O estágio:
```jsx
{
    $limit: 3
}
```
define a quantidade máxima de documentos retornados.
Sem limite:
```
Resultado:
1
2
3
4
5
6
...
```
Com:
```jsx
$limit: 3
```
Resultado:
```
1
2
3
```
É muito utilizado em sistemas de busca com paginação.
---
# `$project`
O estágio:
```jsx
{
    $project: {
        _id: 0,
        title: 1,
        plot: 1
    }
}
```
controla quais campos aparecem na resposta.
---
Documento original:
```json
{
    "_id": 123,
    "title": "Interstellar",
    "plot": "Space exploration",
    "year": 2014,
    "actors": []
}
```
Resultado:
```json
{
    "title": "Interstellar",
    "plot": "Space exploration"
}
```
---
# Obtendo a pontuação com `searchScore`
O Atlas Search calcula uma pontuação de relevância para cada resultado.
Código:
```jsx
score: {
    $meta: "searchScore"
}
```
Exemplo:
```json
{
    "title": "Interstellar",
    "plot": "Space exploration",
    "score": 4.82
}
```
Quanto maior a pontuação, maior a relevância calculada.
A pontuação considera fatores como:
- frequência do termo;
- correspondência dos termos;
- relevância do campo;
- quantidade de ocorrências.
---
# Ordenação por relevância
Por padrão, o Atlas Search retorna os documentos ordenados pela relevância.
Exemplo:
```
Interstellar   8.9
Gravity        7.5
Apollo 13      6.8
```
O documento mais relevante aparece primeiro.
---
# 4. Obtendo informações com `$searchMeta`
O estágio:
```jsx
$searchMeta
```
é usado para obter informações sobre a busca.
Exemplo:
```jsx
db.movies.aggregate([
    {
        $searchMeta: {
            index: "plotIndex",
            text: {
                query: "space",
                path: "plot"
            },
            count: {
                type: "total"
            }
        }
    }
])
```
A diferença principal:
|Estágio|Retorno|
|---|---|
|`$search`|Documentos encontrados|
|`$searchMeta`|Informações sobre a busca|
---
# Exemplo com `$search`
Resultado:
```json
[
    {
        "title": "Interstellar",
        "plot": "..."
    },
    {
        "title": "Gravity",
        "plot": "..."
    }
]
```
Retorna documentos.
---
# Exemplo com `$searchMeta`
Resultado:
```json
{
    "count": {
        "total": 542
    }
}
```
Retorna informações da pesquisa.
---
# Campo `count`
Configuração:
```jsx
count: {
    type: "total"
}
```
solicita ao Atlas Search a quantidade total de resultados.
Exemplo:
Busca:
```
space
```
Retorno:
```json
{
    "count": {
        "total": 1250
    }
}
```
Isso é útil para implementar paginação.
Exemplo:
```
Resultados encontrados: 1250
Página 1 de 125
```
---
# Comparação com uma aplicação real
Imagine uma aplicação de filmes.
Usuário pesquisa:
```
space adventure
```
Fluxo:
---
## 1. Índice criado
```jsx
createSearchIndex()
```
O Atlas prepara o campo:
```jsx
plot
```
para busca textual.
---
## 2. Usuário executa uma pesquisa
```jsx
$search
```
O mecanismo procura documentos relevantes.
---
## 3. Resultados recebem pontuação
Cada documento recebe:
```jsx
searchScore
```
Exemplo:
```
Interstellar    8.9
Gravity         7.5
Apollo 13       6.8
```
---
## 4. Interface apresenta resultados
Exemplo:
```
Resultados encontrados: 3
Interstellar
Gravity
Apollo 13
```
---
# Diferença entre `createIndex()` e `createSearchIndex()`
|Método|Utilização|
|---|---|
|`createIndex()`|Índices tradicionais do MongoDB|
|`createSearchIndex()`|Índices para Atlas Search|
---
## `createIndex()`
Usado com:
```jsx
find()
```
Exemplo:
```jsx
db.movies.find({
    title: "Interstellar"
})
```
---
## `createSearchIndex()`
Usado com:
```jsx
$search
```
Exemplo:
```jsx
db.movies.aggregate([
    {
        $search: {
            text: {
                query: "space",
                path: "plot"
            }
        }
    }
])
```
---
# Resumo
|Conceito|Função|
|---|---|
|Atlas Search|Mecanismo de busca textual do MongoDB Atlas|
|`createSearchIndex()`|Cria índice de busca|
|`$search`|Executa pesquisa textual|
|`$searchMeta`|Retorna metadados da pesquisa|
|`query`|Termo pesquisado|
|`path`|Campo onde pesquisar|
|`$limit`|Limita resultados|
|`$project`|Define campos retornados|
|`$meta: searchScore`|Mostra relevância|
|`count.total`|Retorna quantidade de resultados|
---
# Conceito principal
O **Atlas Search** permite construir experiências de busca modernas utilizando o MongoDB Atlas.
Enquanto consultas tradicionais são adequadas para buscas estruturadas:
```jsx
{
    status: "active"
}
```
o Atlas Search é indicado para buscas textuais mais complexas:
```
"filmes de ficção científica sobre exploração espacial"
```
Ele combina índices baseados em Lucene com a flexibilidade dos documentos MongoDB, permitindo recursos semelhantes aos encontrados em mecanismos de busca especializados.