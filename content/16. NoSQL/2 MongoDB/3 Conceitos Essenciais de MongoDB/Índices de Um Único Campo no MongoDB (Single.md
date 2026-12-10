## Visão geral
Um **índice (index)** no MongoDB é uma estrutura de dados criada para melhorar a performance das consultas em uma coleção.
Sem índices, o MongoDB precisa verificar todos os documentos de uma coleção para encontrar os registros que correspondem a uma consulta. Esse processo é chamado de:
```
Collection Scan (COLLSCAN)
```
Com um índice, o MongoDB cria uma estrutura organizada que permite localizar documentos de forma mais eficiente.
Uma analogia simples é o índice de um livro:
- Sem índice: ler todas as páginas procurando uma informação.
- Com índice: consultar o índice e ir diretamente para a página desejada.
---
# Criando um índice de um único campo
Um **Single Field Index** é um índice criado sobre apenas um campo de um documento.
A criação é feita utilizando:
```jsx
db.collection.createIndex()
```
Exemplo:
```jsx
db.customers.createIndex({
    birthdate: 1
})
```
Nesse exemplo:
|Elemento|Significado|
|---|---|
|`customers`|Collection onde o índice será criado|
|`birthdate`|Campo que será indexado|
|`1`|Ordem crescente do índice|
O índice criado terá uma estrutura semelhante:
```
birthdate
------------
1990-01-10
1992-05-20
1995-08-01
2000-03-15
```
Agora consultas envolvendo `birthdate` podem utilizar essa estrutura.
Exemplo:
```jsx
db.customers.find({
    birthdate: {
        $gt: ISODate("1995-08-01")
    }
})
```
O MongoDB pode utilizar o índice para encontrar rapidamente os documentos posteriores a essa data.
---
# Collection Scan vs Index Scan
## Sem índice
Consulta:
```jsx
db.customers.find({
    birthdate: {
        $gt: ISODate("1995-08-01")
    }
})
```
Fluxo:
```
Todos os documentos
          |
          v
Verifica documento por documento
          |
          v
Retorna resultados
```
Esse processo é:
```
COLLSCAN
```
---
## Com índice
Fluxo:
```
Índice
  |
  v
Localiza valores correspondentes
  |
  v
Busca documentos necessários
  |
  v
Retorna resultados
```
Esse processo utiliza:
```
IXSCAN
```
---
# Ordem do índice
Ao criar um índice, o valor associado ao campo define sua direção.
---
## Índice crescente
Código:
```jsx
{
    birthdate: 1
}
```
Organização:
```
1990
1995
2000
```
---
## Índice decrescente
Código:
```jsx
{
    birthdate: -1
}
```
Organização:
```
2000
1995
1990
```
---
## Importância da direção
Para índices de um único campo, normalmente a diferença entre:
```jsx
{
    birthdate: 1
}
```
e:
```jsx
{
    birthdate: -1
}
```
não altera muito consultas simples.
Porém, essa direção se torna importante em:
- índices compostos;
- consultas com múltiplas ordenações;
- operações de `sort()`.
---
# Criando um índice único (Unique Index)
Além de acelerar consultas, um índice pode impor regras de unicidade.
Exemplo:
```jsx
db.customers.createIndex(
    {
        email: 1
    },
    {
        unique: true
    }
)
```
Esse índice garante que o campo:
```
email
```
não possua valores duplicados.
---
# Funcionamento de um índice único
Documento existente:
```json
{
    "_id": 1,
    "name": "Ana",
    "email": "ana@email.com"
}
```
Tentativa de inserção:
```json
{
    "_id": 2,
    "name": "Maria",
    "email": "ana@email.com"
}
```
O MongoDB rejeitará a operação:
```
DuplicateKeyError
```
porque já existe um documento utilizando esse valor.
---
# Casos comuns para índices únicos
Índices únicos são utilizados em campos que representam identificadores de negócio.
Exemplos:
- Email de usuário;
- CPF;
- CNPJ;
- Username;
- Código de produto.
Exemplo:
```jsx
db.users.createIndex(
    {
        username: 1
    },
    {
        unique: true
    }
)
```
Resultado:
Dois usuários não podem possuir o mesmo:
```
username
```
---
# Criação de índice único exige dados válidos
O MongoDB não consegue criar um índice único se já existirem valores duplicados.
Exemplo de coleção:
```json
[
    {
        "email": "a@email.com"
    },
    {
        "email": "b@email.com"
    },
    {
        "email": "a@email.com"
    }
]
```
Tentativa:
```jsx
db.customers.createIndex(
    {
        email: 1
    },
    {
        unique: true
    }
)
```
Resultado:
Falha, pois existem dois documentos com:
```
email = a@email.com
```
Antes de criar o índice, é necessário:
1. Encontrar duplicações;
2. Corrigir os dados;
3. Criar o índice novamente.
---
# Visualizando índices existentes
Para listar os índices de uma collection:
```jsx
db.customers.getIndexes()
```
Exemplo de retorno:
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
            "birthdate": 1
        },
        "name": "birthdate_1"
    }
]
```
---
# Índice automático `_id`
Todo documento MongoDB possui automaticamente um índice no campo:
```jsx
_id
```
Exemplo:
```json
{
    "_id": ObjectId("...")
}
```
Características:
- Criado automaticamente pelo MongoDB;
- Garante unicidade do `_id`;
- Não pode ser removido.
---
# Verificando utilização de índices com `explain()`
Criar um índice não significa que ele sempre será utilizado.
Para analisar como uma consulta foi executada usamos:
```jsx
explain()
```
Exemplo:
```jsx
db.customers.explain().find({
    birthdate: {
        $gt: ISODate("1995-08-01")
    }
})
```
O MongoDB retorna informações sobre o plano de execução.
---
# Estágios do plano de execução
## IXSCAN (Index Scan)
Indica que o MongoDB utilizou um índice.
Exemplo:
```json
{
    "stage": "IXSCAN",
    "indexName": "birthdate_1"
}
```
Significa que o índice:
```jsx
{
    birthdate: 1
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
# COLLSCAN (Collection Scan)
Indica que o MongoDB percorreu toda a coleção.
Exemplo:
```json
{
    "stage": "COLLSCAN"
}
```
Pode acontecer quando:
- Não existe índice adequado;
- O índice existente não é eficiente para a consulta;
- A consulta retorna muitos documentos.
Exemplo:
```jsx
db.customers.find({
    address: "Brazil"
})
```
Sem índice em:
```jsx
address
```
O MongoDB precisa verificar documento por documento.
---
# FETCH
O estágio `FETCH` acontece quando o MongoDB encontra referências através do índice, mas precisa buscar os documentos completos na coleção.
Fluxo:
```
IXSCAN
   |
   v
FETCH
```
Funcionamento:
1. O índice encontra documentos candidatos;
2. O MongoDB recupera os documentos reais.
---
# SORT
O estágio `SORT` aparece quando o MongoDB precisa ordenar resultados em memória.
Exemplo:
```jsx
db.customers.explain().find({
    birthdate: {
        $gt: ISODate("1995-08-01")
    }
}).sort({
    email: 1
})
```
Se existe apenas:
```jsx
{
    birthdate: 1
}
```
mas a ordenação é por:
```jsx
{
    email: 1
}
```
O MongoDB pode executar:
```
IXSCAN
   |
   v
FETCH
   |
   v
SORT
```
O estágio `SORT` pode consumir memória e prejudicar performance em grandes coleções.
---
# Índices e ordenação
Considere a consulta:
```jsx
db.customers.find({
    birthdate: {
        $gt: ISODate("1995-08-01")
    }
}).sort({
    email: 1
})
```
Ela possui:
Filtro:
```jsx
birthdate
```
Ordenação:
```jsx
email
```
Um índice simples:
```jsx
{
    birthdate: 1
}
```
ajuda no filtro, mas não resolve totalmente a ordenação.
Um índice composto seria:
```jsx
db.customers.createIndex({
    birthdate: 1,
    email: 1
})
```
Agora o MongoDB pode:
1. Encontrar registros pela data;
2. Retornar os resultados já ordenados pelo email.
---
# Resumo dos conceitos
|Conceito|Comando|Função|
|---|---|---|
|Criar índice|`createIndex()`|Cria uma estrutura de índice|
|Índice crescente|`{campo: 1}`|Ordenação ascendente|
|Índice decrescente|`{campo: -1}`|Ordenação descendente|
|Índice único|`{unique: true}`|Impede valores duplicados|
|Listar índices|`getIndexes()`|Exibe índices existentes|
|Analisar consulta|`explain()`|Mostra plano de execução|
|`IXSCAN`|—|Uso de índice|
|`COLLSCAN`|—|Leitura completa da coleção|
|`FETCH`|—|Recuperação dos documentos|
|`SORT`|—|Ordenação em memória|
---
# Boas práticas com índices
Índices são fundamentais para otimizar aplicações MongoDB, porém devem ser utilizados com planejamento.
Cada índice:
## Benefícios
- Acelera consultas;
- Reduz documentos analisados;
- Melhora operações de busca e ordenação.
## Custos
- Utiliza espaço em disco;
- Aumenta o consumo de memória;
- Adiciona custo em operações de escrita:
```
insert
update
delete
```
Isso acontece porque o MongoDB precisa atualizar os índices sempre que os dados são modificados.
---
# Conceito principal
Índices permitem que o MongoDB encontre informações sem precisar percorrer todos os documentos de uma coleção.
O objetivo é substituir:
```
COLLSCAN
```
por:
```
IXSCAN
```
sempre que existir um índice adequado.
Porém, a criação de índices deve ser baseada nos padrões reais de consulta da aplicação, pois índices incorretos podem aumentar custos sem trazer benefícios.