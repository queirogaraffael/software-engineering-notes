## Visão geral
Um **Compound Index** (índice composto) é um índice que contém **dois ou mais campos** de um documento.
Ele é utilizado quando consultas frequentemente envolvem múltiplos campos ao mesmo tempo, permitindo que o MongoDB encontre e organize os dados de maneira mais eficiente.
Enquanto um índice simples possui apenas um campo:
```jsx
db.customers.createIndex({
    birthdate: 1
})
```
Um índice composto possui vários campos:
```jsx
db.customers.createIndex({
    active: 1,
    birthdate: -1,
    name: 1
})
```
Nesse exemplo, o índice contém:
|Campo|Ordem|
|---|---|
|`active`|Crescente (`1`)|
|`birthdate`|Decrescente (`-1`)|
|`name`|Crescente (`1`)|
A ordem dos campos dentro do índice é fundamental para determinar quais consultas poderão utilizá-lo.
---
# Como o MongoDB organiza um Compound Index
Considere os seguintes documentos:
```json
[
    {
        "name": "Ana",
        "birthdate": "1990-05-10",
        "active": true
    },
    {
        "name": "Carlos",
        "birthdate": "1980-03-20",
        "active": true
    },
    {
        "name": "Bruno",
        "birthdate": "1995-01-15",
        "active": false
    }
]
```
Com o índice:
```jsx
{
    active: 1,
    birthdate: -1,
    name: 1
}
```
O MongoDB organiza os dados seguindo a ordem dos campos:
1. `active`
2. `birthdate`
3. `name`
Representação simplificada:
```
active=true
    |
    +-- birthdate=1990
    |       |
    |       +-- name=Carlos
    |
    +-- birthdate=1980

active=false
    |
    +-- birthdate=1995
            |
            +-- name=Bruno
```
O primeiro campo funciona como o nível principal de organização.
---
# Regra de ordenação dos campos
Ao criar índices compostos, uma regra bastante utilizada é:
```
Equality → Sort → Range
```
Ou seja:
1. Campos utilizados em igualdade;
2. Campos utilizados para ordenação;
3. Campos utilizados em intervalos.
---
# 1. Equality (igualdade)
Equality ocorre quando buscamos um valor exato.
Exemplo:
```jsx
{
    active: true
}
```
O MongoDB procura exatamente:
```
active = true
```
Exemplo de consulta:
```jsx
db.customers.find({
    active: true
})
```
Como o valor é conhecido, o MongoDB consegue navegar diretamente para a parte correspondente do índice.
---
# 2. Sort (ordenação)
O estágio `sort` define como os resultados devem ser organizados.
Exemplo:
```jsx
.sort({
    birthdate: -1,
    name: 1
})
```
Significa:
1. Ordenar `birthdate` do maior para o menor;
2. Caso exista empate, ordenar `name` em ordem crescente.
O índice:
```jsx
{
    active: 1,
    birthdate: -1,
    name: 1
}
```
já possui essa ordenação.
---
# 3. Range (intervalo)
Range acontece quando usamos operadores de comparação.
Exemplo:
```jsx
{
    birthdate: {
        $gte: ISODate("1977-01-01")
    }
}
```
Significa:
"Buscar documentos onde `birthdate` seja maior ou igual a 01/01/1977."
Operadores comuns:
|Operador|Significado|
|---|---|
|`$gt`|Maior que|
|`$gte`|Maior ou igual|
|`$lt`|Menor que|
|`$lte`|Menor ou igual|
---
# Exemplo completo de Compound Index
Consulta:
```jsx
db.customers.find({
    birthdate: {
        $gte: ISODate("1977-01-01")
    },
    active: true
})
.sort({
    birthdate: -1,
    name: 1
})
```
Essa consulta possui três características:
---
## Equality
Filtro:
```jsx
active: true
```
Busca clientes ativos.
---
## Sort
Ordenação:
```jsx
.sort({
    birthdate: -1,
    name: 1
})
```
Ordena por:
1. Data de nascimento;
2. Nome.
---
## Range
Filtro:
```jsx
birthdate: {
    $gte: ISODate("1977-01-01")
}
```
Busca datas dentro de um intervalo.
---
O índice ideal:
```jsx
db.customers.createIndex({
    active: 1,
    birthdate: -1,
    name: 1
})
```
Segue a estrutura:
```
active      → Equality
birthdate   → Sort + Range
name        → Sort
```
---
# Por que a ordem dos campos importa?
Considere:
```jsx
{
    active: 1,
    birthdate: -1,
    name: 1
}
```
Esse índice funciona muito bem para:
```jsx
{
    active: true
}
```
porque a consulta começa pelo primeiro campo.
Também funciona para:
```jsx
{
    active: true,
    birthdate: {
        $gte: ISODate("2000-01-01")
    }
}
```
porque segue a ordem:
```
active → birthdate
```
---
Porém, uma consulta apenas com:
```jsx
{
    birthdate: {
        $gte: ISODate("2000-01-01")
    }
}
```
não aproveita totalmente o índice.
Motivo:
O MongoDB não sabe inicialmente qual valor de `active` deve procurar.
O índice está organizado assim:
```
active
   |
   +-- birthdate
```
e não:
```
birthdate
   |
   +-- active
```
---
# Regra prática: Prefixo do índice
Um Compound Index pode ser utilizado pelas consultas que começam pelos primeiros campos do índice.
Índice:
```jsx
{
    active: 1,
    birthdate: -1,
    name: 1
}
```
Pode ajudar consultas como:
```jsx
{
    active: true
}
```
ou:
```jsx
{
    active: true,
    birthdate: {
        $gte: ISODate("2000-01-01")
    }
}
```
ou:
```jsx
{
    active: true,
    birthdate: {
        $gte: ISODate("2000-01-01")
    }
}
.sort({
    name: 1
})
```
Mas não é ideal para:
```jsx
{
    name: "Ana"
}
```
porque `name` é o terceiro campo.
---
# Visualizando índices existentes
Para listar índices:
```jsx
db.customers.getIndexes()
```
Exemplo:
```json
[
    {
        "name": "_id_",
        "key": {
            "_id": 1
        }
    },
    {
        "name": "active_1_birthdate_-1_name_1",
        "key": {
            "active": 1,
            "birthdate": -1,
            "name": 1
        }
    }
]
```
Todo documento MongoDB possui automaticamente um índice:
```jsx
{
    _id: 1
}
```
Esse índice é criado pelo MongoDB.
---
# Analisando utilização do índice com `explain()`
Para verificar como uma consulta foi executada:
```jsx
explain()
```
Exemplo:
```jsx
db.customers.explain().find({
    birthdate: {
        $gte: ISODate("1977-01-01")
    },
    active: true
})
.sort({
    birthdate: -1,
    name: 1
})
```
O MongoDB retorna o plano de execução.
---
# Estágios importantes do Execution Plan
## IXSCAN
Significa:
```
Index Scan
```
Indica que o MongoDB está utilizando um índice.
Exemplo:
```json
{
    "stage": "IXSCAN",
    "indexName": "active_1_birthdate_-1_name_1"
}
```
Fluxo:
```
Índice
  |
  v
Documentos encontrados
```
Esse é geralmente o comportamento desejado.
---
# COLLSCAN
Significa:
```
Collection Scan
```
O MongoDB precisa percorrer toda a coleção.
Exemplo:
```
COLLSCAN
```
Fluxo:
```
Todos os documentos
        |
        v
Análise documento por documento
        |
        v
Resultado
```
Em uma coleção com milhões de documentos, isso pode ser muito custoso.
---
# FETCH
O estágio `FETCH` ocorre quando o MongoDB encontra documentos usando o índice, mas precisa buscar os dados completos.
Fluxo:
```
IXSCAN
   |
   v
FETCH
   |
   v
Documento completo
```
O índice normalmente contém:
- Valores indexados;
- Referência para o documento original.
---
# SORT
O estágio `SORT` indica que o MongoDB precisou ordenar os dados em memória.
Exemplo:
```
IXSCAN
   |
   v
FETCH
   |
   v
SORT
```
Isso pode indicar que o índice não está adequado para a ordenação.
Um índice bem planejado pode eliminar essa etapa.
---
# Covered Query (Consulta coberta pelo índice)
Uma consulta é chamada de **covered query** quando o MongoDB consegue responder utilizando apenas o índice.
Fluxo:
```
Índice
  |
  v
Resultado
```
Sem acessar os documentos originais.
---
# Exemplo sem Covered Query
Consulta:
```jsx
db.customers.find({
    active: true
})
```
Retorno:
```json
{
    "name": "Carlos",
    "birthdate": "1990-01-01",
    "active": true,
    "address": "Brazil"
}
```
O MongoDB precisa buscar o documento completo.
Fluxo:
```
IXSCAN
 |
FETCH
```
---
# Exemplo com Covered Query
Imagine o índice:
```jsx
{
    active: 1,
    birthdate: -1,
    name: 1
}
```
Consulta:
```jsx
db.customers.explain().find(
    {
        birthdate: {
            $gte: ISODate("1977-01-01")
        },
        active: true
    },
    {
        name: 1,
        birthdate: 1,
        _id: 0
    }
)
.sort({
    birthdate: -1,
    name: 1
})
```
A projeção solicita apenas:
```
name
birthdate
```
Esses campos já estão no índice.
Então o MongoDB pode retornar diretamente:
```
IXSCAN
 |
PROJECTION_COVERED
```
Sem:
```
FETCH
```
---
# Comparação dos planos
## Sem índice
```
COLLSCAN
 |
FETCH
 |
SORT
```
Processo:
1. Lê todos os documentos;
2. Filtra;
3. Ordena.
---
## Com Compound Index
```
IXSCAN
 |
FETCH
```
Processo:
1. Pesquisa no índice;
2. Busca somente documentos necessários.
---
## Com Covered Query
```
IXSCAN
 |
PROJECTION_COVERED
```
Processo:
1. Pesquisa no índice;
2. Retorna diretamente os dados.
---
# Resumo
|Conceito|Significado|
|---|---|
|Compound Index|Índice com múltiplos campos|
|`createIndex()`|Cria um índice|
|Ordem dos campos|Define quais consultas podem usar o índice|
|Equality|Busca exata (`active:true`)|
|Sort|Ordenação dos resultados|
|Range|Intervalos (`$gte`, `$lte`)|
|Prefixo do índice|Campos iniciais que determinam utilização|
|`getIndexes()`|Lista índices existentes|
|`explain()`|Mostra plano de execução|
|`IXSCAN`|Usa índice|
|`COLLSCAN`|Varre coleção inteira|
|`FETCH`|Busca documento completo|
|Covered Query|Resultado obtido apenas pelo índice|
---
# Boas práticas
Compound Indexes devem ser criados considerando as consultas reais da aplicação.
Um índice bem planejado:
- reduz tempo de busca;
- evita `COLLSCAN`;
- pode eliminar operações de ordenação;
- pode permitir Covered Queries.
Por outro lado, muitos índices podem prejudicar a aplicação:
- aumentam o espaço utilizado;
- consomem memória;
- tornam operações de escrita mais lentas.
Cada operação de:
```
insert
update
delete
```
precisa atualizar todos os índices relacionados.
---
# Conceito principal
Um **Compound Index** é uma ferramenta para otimizar consultas que utilizam múltiplos campos.
A eficiência depende principalmente de:
1. Quais campos são indexados;
2. A ordem desses campos;
3. Como a aplicação consulta os dados.
A regra fundamental é:

> O MongoDB aproveita melhor um índice composto quando a consulta utiliza os campos seguindo o prefixo inicial definido no índice.