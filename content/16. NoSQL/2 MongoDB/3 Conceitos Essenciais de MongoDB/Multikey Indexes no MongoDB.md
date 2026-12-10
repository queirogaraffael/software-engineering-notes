## Visão geral
Um **Multikey Index** é um tipo especial de índice do MongoDB criado automaticamente quando um índice é aplicado sobre um campo que contém um **array**.
A regra principal é:

> Se um índice possui pelo menos um campo que armazena arrays, esse índice será um Multikey Index.
Ele permite que o MongoDB crie entradas de índice para cada elemento individual de um array, tornando consultas sobre listas de valores muito mais eficientes.
---
# Por que existem Multikey Indexes?
O MongoDB é orientado a documentos e permite armazenar arrays diretamente dentro dos documentos.
Exemplo:
```json
{
    "_id": 1,
    "name": "Raffael",
    "accounts": [
        627788,
        998877,
        445566
    ]
}
```
O campo:
```jsx
accounts
```
é um array.
Uma consulta comum seria:
```jsx
db.customers.find({
    accounts: 627788
})
```
O objetivo é encontrar documentos onde o valor:
```
627788
```
existe dentro do array.
---
# Consulta sem índice
Sem um índice, o MongoDB precisa verificar cada documento:
```
Documento 1:
accounts contém 627788?
Sim
Documento 2:
accounts contém 627788?
Não
Documento 3:
accounts contém 627788?
Sim
```
Esse processo é chamado:
```
COLLSCAN
```
ou:
```
Collection Scan
```
Em coleções grandes, essa operação pode ser custosa porque todos os documentos precisam ser analisados.
---
# Consulta utilizando Multikey Index
Criando um índice:
```jsx
db.customers.createIndex({
    accounts: 1
})
```
Como o campo `accounts` contém um array, o MongoDB automaticamente transforma esse índice em um:
```
Multikey Index
```
Internamente, o MongoDB cria entradas individuais para cada valor do array.
Documento:
```json
{
    "_id": 1,
    "accounts": [
        627788,
        998877,
        445566
    ]
}
```
Índice:
|Valor indexado|Documento|
|---|---|
|445566|1|
|627788|1|
|998877|1|
Agora, quando a consulta:
```jsx
db.customers.find({
    accounts: 627788
})
```
é executada, o MongoDB pode localizar diretamente o valor no índice.
---
# Criando um Single Field Multikey Index
A criação é feita normalmente usando:
```jsx
db.collection.createIndex()
```
Exemplo:
```jsx
db.customers.createIndex({
    accounts: 1
})
```
Como `accounts` é um array, o MongoDB identifica automaticamente que deve criar um Multikey Index.
---
# Ordem do índice
Assim como índices comuns, podemos definir a direção:
## Crescente
```jsx
{
    accounts: 1
}
```
## Decrescente
```jsx
{
    accounts: -1
}
```
O valor:
```
1
```
representa:
```
ascending order
```
E:
```
-1
```
representa:
```
descending order
```
---
# Visualizando Multikey Indexes
Para listar os índices existentes:
```jsx
db.customers.getIndexes()
```
Exemplo:
```json
[
    {
        "v": 2,
        "key": {
            "_id": 1
        },
        "name": "_id_"
    },
    {
        "v": 2,
        "key": {
            "accounts": 1
        },
        "name": "accounts_1"
    }
]
```
O índice:
```json
{
    "key": {
        "accounts": 1
    }
}
```
é um Multikey Index porque o campo indexado contém arrays.
---
# Verificando se uma consulta usa o índice
A criação do índice não garante que o MongoDB sempre irá utilizá-lo.
Para analisar o plano de execução:
```jsx
db.customers.explain().find({
    accounts: 627788
})
```
O método:
```jsx
explain()
```
mostra como o MongoDB executou a consulta.
---
# Estágios importantes do Execution Plan
## IXSCAN
Significa:
```
Index Scan
```
O MongoDB está utilizando um índice.
Exemplo:
```json
{
    "stage": "IXSCAN",
    "indexName": "accounts_1"
}
```
Isso indica que o índice:
```jsx
{
    accounts: 1
}
```
foi utilizado.
Fluxo:
```
Índice
  |
  v
Documentos encontrados
```
---
# COLLSCAN
Significa:
```
Collection Scan
```
O MongoDB percorreu todos os documentos da coleção.
Exemplo:
```json
{
    "stage": "COLLSCAN"
}
```
Fluxo:
```
Coleção inteira
        |
        v
Verifica documento por documento
        |
        v
Resultado
```
Pode acontecer quando:
- Não existe índice adequado;
- O índice existente não melhora a consulta;
- A consulta retorna uma grande quantidade de documentos.
---
# FETCH
O estágio `FETCH` ocorre quando o MongoDB encontra documentos candidatos através do índice, mas precisa buscar os documentos completos.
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
O índice normalmente armazena:
- Valores indexados;
- Referências para os documentos.
Para retornar todos os campos, o MongoDB precisa acessar a coleção.
---
# SORT
O estágio `SORT` aparece quando o MongoDB precisa ordenar resultados em memória.
Exemplo:
```jsx
db.customers.find({
    accounts: 627788
}).sort({
    name: 1
})
```
Se não existir um índice que também suporte essa ordenação, o MongoDB pode executar:
```
COLLSCAN
    |
    v
SORT
    |
    v
Resultado
```
Em grandes coleções, isso pode consumir muita memória.
---
# Exemplo completo usando Multikey Index
Coleção:
```json
[
    {
        "_id": 1,
        "name": "Ana",
        "accounts": [
            111,
            222,
            333
        ]
    },
    {
        "_id": 2,
        "name": "João",
        "accounts": [
            444,
            555,
            666
        ]
    }
]
```
Criando o índice:
```jsx
db.customers.createIndex({
    accounts: 1
})
```
Consulta:
```jsx
db.customers.explain().find({
    accounts: 555
})
```
Plano esperado:
```
IXSCAN
   |
   v
FETCH
   |
   v
Resultado
```
Processo:
1. O MongoDB procura `555` no índice;
2. Encontra o documento correspondente;
3. Busca o documento completo;
4. Retorna o resultado.
---
# Multikey Index em índices compostos
Também é possível criar índices compostos com arrays.
Exemplo:
```jsx
db.customers.createIndex({
    name: 1,
    accounts: 1
})
```
Como:
```jsx
accounts
```
é um array, o índice inteiro será considerado um Multikey Index.
---
# Restrição importante: dois arrays no mesmo índice composto
O MongoDB não permite criar um índice composto onde dois campos diferentes são arrays.
Exemplo:
```jsx
db.customers.createIndex({
    accounts: 1,
    orders: 1
})
```
Se os documentos possuem:
```json
{
    "accounts": [
        111,
        222
    ],
    "orders": [
        "A",
        "B"
    ]
}
```
o MongoDB teria que criar todas as combinações possíveis:
```
111 + A
111 + B
222 + A
222 + B
```
Esse crescimento de combinações torna a estrutura inviável.
Por isso, o MongoDB impede esse tipo de índice.
---
# Casos de uso de Multikey Index
Multikey Indexes são úteis quando consultas frequentemente pesquisam valores dentro de arrays.
---
## Tags
Documento:
```json
{
    "title": "MongoDB",
    "tags": [
        "database",
        "nosql",
        "backend"
    ]
}
```
Índice:
```jsx
db.posts.createIndex({
    tags: 1
})
```
Consulta:
```jsx
db.posts.find({
    tags: "nosql"
})
```
---
## Lista de usuários
Documento:
```json
{
    "project": "Sistema X",
    "members": [
        "user1",
        "user2",
        "user3"
    ]
}
```
Consulta:
```jsx
db.projects.find({
    members: "user2"
})
```
---
## Produtos e categorias
Documento:
```json
{
    "product": "Notebook",
    "categories": [
        "electronics",
        "computers"
    ]
}
```
Consulta:
```jsx
db.products.find({
    categories: "computers"
})
```
---
# Resumo
|Conceito|Explicação|
|---|---|
|Multikey Index|Índice criado sobre campos que possuem arrays|
|Criação|`createIndex({arrayField: 1})`|
|Funcionamento|Cada elemento do array recebe uma entrada no índice|
|Visualizar índices|`getIndexes()`|
|Analisar consulta|`explain()`|
|`IXSCAN`|Consulta utilizando índice|
|`COLLSCAN`|Varredura completa da coleção|
|`FETCH`|Recupera documentos completos|
|`SORT`|Ordenação em memória|
|Restrição|Índices compostos não podem possuir dois campos arrays|
---
# Conceito principal
Multikey Indexes são uma extensão natural do modelo orientado a documentos do MongoDB.
Como documentos frequentemente utilizam arrays para representar:
- listas;
- categorias;
- relacionamentos;
- múltiplos valores;
os Multikey Indexes permitem manter a flexibilidade desse modelo sem perder eficiência nas consultas.
O objetivo é substituir:
```
COLLSCAN
```
por:
```
IXSCAN
```
sempre que existir um índice adequado para a consulta.