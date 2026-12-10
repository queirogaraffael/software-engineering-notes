## Visão geral
No **MongoDB Atlas Search**, o tipo de dado definido em um campo determina **como esse campo será indexado e quais tipos de consulta poderão ser executados sobre ele**.
A definição dos tipos acontece dentro da configuração:
```jsx
mappings
```
de um **Search Index**.
É importante observar que os tipos do Atlas Search não são exatamente iguais aos tipos tradicionais do MongoDB.
Por exemplo:
- Um campo `string` no MongoDB representa texto armazenado.
- Um campo `string` no Atlas Search define como esse texto será analisado e pesquisado.
---
# Definindo o tipo de um campo
Para definir o tipo de um campo usamos a propriedade:
```jsx
type
```
Exemplo:
```jsx
db.collection.createSearchIndex(
    "indexName",
    {
        mappings: {
            dynamic: false,
            fields: {
                fieldName: {
                    type: "string"
                }
            }
        }
    }
)
```
Nesse caso:
```jsx
fieldName: {
    type: "string"
}
```
informa ao Atlas Search:

> Esse campo deve ser indexado como texto.
---
# Tipo `string`
O tipo:
```jsx
string
```
é utilizado para campos de texto.
Exemplo de documento:
```json
{
    "_id": 1,
    "title": "The Matrix"
}
```
Configuração:
```jsx
{
    mappings: {
        fields: {
            title: {
                type: "string"
            }
        }
    }
}
```
Agora o campo:
```
title
```
pode ser pesquisado utilizando:
```jsx
db.movies.aggregate([
    {
        $search: {
            text: {
                query: "Matrix",
                path: "title"
            }
        }
    }
])
```
---
# O que acontece durante a indexação?
Quando um campo é configurado como:
```jsx
type: "string"
```
o Atlas Search processa o texto utilizando analisadores.
Exemplo:
Documento:
```json
{
    "title": "The Matrix Reloaded"
}
```
O mecanismo pode transformar esse texto em termos pesquisáveis:
```
the
matrix
reloaded
```
Assim, consultas textuais podem encontrar documentos relevantes.
---
# Tipo `embeddedDocuments`
O tipo:
```jsx
embeddedDocuments
```
é utilizado quando temos **arrays contendo documentos aninhados**.
Exemplo:
```json
{
    "title": "Movie A",
    "directors": [
        {
            "name": "Christopher Nolan",
            "age": 53
        },
        {
            "name": "Denis Villeneuve",
            "age": 57
        }
    ]
}
```
O campo:
```jsx
directors
```
é um array de documentos.
---
A configuração:
```jsx
{
    mappings: {
        dynamic: false,
        fields: {
            directors: {
                type: "embeddedDocuments"
            }
        }
    }
}
```
informa ao Atlas Search:

> Esse campo contém documentos internos que também precisam ser indexados.
---
# Dynamic dentro de `embeddedDocuments`
Um `embeddedDocuments` pode utilizar:
- `dynamic: true`
- `dynamic: false`
---
# Embedded Documents com Dynamic Mapping
Exemplo:
```jsx
{
    type: "embeddedDocuments",
    dynamic: true
}
```
Nesse caso, todos os campos suportados dentro dos documentos internos serão descobertos automaticamente.
Documento:
```json
{
    "directors": [
        {
            "name": "Christopher Nolan",
            "country": "UK",
            "birthYear": 1970
        }
    ]
}
```
Com:
```jsx
dynamic: true
```
o Atlas Search pode indexar:
```
directors.name
directors.country
directors.birthYear
```
---
# Embedded Documents com Static Mapping
Também podemos controlar exatamente quais campos serão indexados.
Exemplo:
```jsx
{
    type: "embeddedDocuments",
    dynamic: false,
    fields: {
        name: {
            type: "string"
        }
    }
}
```
Agora somente:
```
directors.name
```
será pesquisável.
O campo:
```
directors.country
```
não será indexado.
---
# Comparação Dynamic vs Static em Embedded Documents
|Configuração|Comportamento|
|---|---|
|`dynamic: true`|Descobre campos automaticamente|
|`dynamic: false`|Exige declarar cada campo|
|`dynamic: true`|Mais flexível|
|`dynamic: false`|Mais controle|
---
# Múltiplos tipos em um mesmo campo
O Atlas Search permite que um campo possua mais de uma definição de tipo.
Isso é feito passando um array:
```jsx
fields: {
    directors: [
        {
            type: "string"
        },
        {
            type: "objectId"
        }
    ]
}
```
Nesse caso, o campo:
```jsx
directors
```
possui dois tipos de indexação:
1. Texto;
2. Identificador MongoDB.
---
# Exemplo prático
Documento:
```json
{
    "title": "Inception",
    "directors": [
        "Christopher Nolan",
        "64f123456789"
    ]
}
```
Com:
```jsx
[
    {
        type: "string"
    },
    {
        type: "objectId"
    }
]
```
O Atlas Search consegue tratar o campo de duas formas.
Busca textual:
```jsx
{
    query: "Christopher Nolan"
}
```
ou busca por identificador:
```jsx
{
    query: ObjectId("64f123456789")
}
```
---
# Por que usar múltiplos tipos?
Isso é útil quando um campo possui diferentes representações.
Exemplo:
```json
{
    "director": [
        "Christopher Nolan",
        ObjectId("64abc123")
    ]
}
```
Esse modelo mistura:
- nome legível;
- referência para outro documento.
Com múltiplos tipos, o Search Index consegue suportar ambos os cenários.
---
# Principais tipos do Atlas Search
|Tipo|Utilização|
|---|---|
|`string`|Texto, nomes, descrições|
|`autocomplete`|Sugestões enquanto digita|
|`number`|Valores numéricos|
|`date`|Datas|
|`boolean`|Verdadeiro ou falso|
|`objectId`|Identificadores MongoDB|
|`embeddedDocuments`|Arrays de documentos|
|`document`|Objetos aninhados|
---
# Relação entre tipos e Dynamic Mapping
A escolha entre declarar tipos manualmente ou deixar o Atlas descobrir depende da configuração de:
```jsx
dynamic
```
---
# Dynamic true
Exemplo:
```jsx
{
    mappings: {
        dynamic: true
    }
}
```
O Atlas Search tenta identificar automaticamente os campos e seus tipos.
Vantagens:
- menos configuração;
- rápido para protótipos;
- adequado para schemas que mudam bastante.
Desvantagens:
- pode indexar campos desnecessários;
- aumenta o tamanho do índice;
- reduz o controle.
---
# Dynamic false
Exemplo:
```jsx
{
    mappings: {
        dynamic: false,
        fields: {
            title: {
                type: "string"
            },
            year: {
                type: "number"
            }
        }
    }
}
```
Agora apenas os campos definidos serão indexados.
Vantagens:
- maior controle;
- menor custo de indexação;
- melhor previsibilidade.
Desvantagens:
- exige configuração manual.
---
# Estratégia recomendada
Em aplicações reais, normalmente é utilizado um modelo híbrido.
Exemplo:
```jsx
{
    mappings: {
        dynamic: false,
        fields: {
            title: {
                type: "string"
            },
            description: {
                type: "string"
            },
            attributes: {
                type: "embeddedDocuments",
                dynamic: true
            }
        }
    }
}
```
Nesse caso:
Indexado:
```
title
description
attributes.*
```
Não indexado:
```
outros campos não declarados
```
---
# Resumo
|Conceito|Função|
|---|---|
|`type`|Define como o campo será indexado|
|`string`|Busca textual|
|`embeddedDocuments`|Arrays contendo documentos|
|`dynamic: true`|Indexação automática|
|`dynamic: false`|Indexação controlada|
|`fields`|Define campos manualmente|
|Múltiplos tipos|Permite diferentes formas de busca no mesmo campo|
---
# Conceito principal
No Atlas Search, escolher corretamente os tipos dos campos é fundamental para construir um índice eficiente.
Uma configuração comum em aplicações de produção é:
- usar `dynamic: false` no nível principal;
- declarar explicitamente campos importantes;
- utilizar `embeddedDocuments` com `dynamic: true` apenas em estruturas internas que realmente precisam de flexibilidade.
Isso mantém o Search Index menor, mais previsível e alinhado com as consultas que a aplicação realmente executa.