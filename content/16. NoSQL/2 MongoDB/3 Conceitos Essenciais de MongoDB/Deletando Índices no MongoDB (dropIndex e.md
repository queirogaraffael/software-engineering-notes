## Visão geral
Índices no MongoDB são estruturas que melhoram a velocidade das consultas, permitindo que o banco encontre documentos sem precisar analisar toda a coleção.
Porém, índices também possuem custos:
- ocupam espaço em disco;
- utilizam memória;
- aumentam o custo das operações de escrita (`insert`, `update`, `delete`).
Isso acontece porque sempre que um documento é alterado, os índices relacionados também precisam ser atualizados.
Por esse motivo, índices que não são mais utilizados podem ser removidos.
---
# Visualizando índices existentes
Antes de remover um índice, é importante verificar quais índices existem na coleção.
Usamos:
```jsx
db.customers.getIndexes()
```
Esse comando retorna todos os índices da coleção.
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
            "active": 1,
            "birthdate": -1,
            "name": 1
        },
        "name": "active_1_birthdate_-1_name_1"
    }
]
```
Nesse exemplo existem dois índices:
---
## Índice padrão `_id_`
Criado automaticamente pelo MongoDB:
```jsx
{
    _id: 1
}
```
Nome:
```
_id_
```
Ele garante que cada documento possua um identificador único.
---
## Índice criado pelo usuário
Exemplo:
```jsx
{
    active: 1,
    birthdate: -1,
    name: 1
}
```
Nome:
```
active_1_birthdate_-1_name_1
```
Esse índice foi criado manualmente usando `createIndex()`.
---
# O índice `_id_` não pode ser removido
Toda coleção MongoDB possui obrigatoriamente um índice no campo:
```jsx
_id
```
Exemplo:
```json
{
    "_id": ObjectId("6650abcd1234")
}
```
Esse índice:
- é criado automaticamente;
- garante unicidade do identificador;
- é utilizado internamente pelo MongoDB;
- não pode ser excluído.
Tentativa:
```jsx
db.customers.dropIndex("_id_")
```
Resultado:
```
Erro
```
O MongoDB impede essa operação.
---
# Removendo um índice com `dropIndex()`
O método:
```jsx
dropIndex()
```
remove um índice específico de uma coleção.
Existem duas formas principais de indicar qual índice deve ser removido:
1. pelo nome;
2. pela definição das chaves.
---
# Removendo índice pelo nome
Todo índice possui um nome.
Exemplo de criação:
```jsx
db.customers.createIndex({
    active: 1,
    birthdate: -1,
    name: 1
})
```
O MongoDB cria automaticamente:
```
active_1_birthdate_-1_name_1
```
Para remover:
```jsx
db.customers.dropIndex(
    "active_1_birthdate_-1_name_1"
)
```
O MongoDB encontra o índice pelo nome e o remove.
---
# Removendo índice pela definição das chaves
Também podemos passar a estrutura do índice:
```jsx
db.customers.dropIndex({
    active: 1,
    birthdate: -1,
    name: 1
})
```
O MongoDB procura um índice exatamente igual a essa definição.
---
## A ordem dos campos importa
Estes dois índices são diferentes:
Primeiro:
```jsx
{
    active: 1,
    birthdate: -1,
    name: 1
}
```
Segundo:
```jsx
{
    name: 1,
    active: 1,
    birthdate: -1
}
```
Apesar de possuírem os mesmos campos, a ordem muda a estrutura do índice.
Portanto, são índices diferentes.
---
# Removendo todos os índices com `dropIndexes()`
O método:
```jsx
db.customers.dropIndexes()
```
remove todos os índices criados pelo usuário.
Porém, mantém:
```jsx
{
    _id: 1
}
```
porque esse índice é obrigatório.
---
## Exemplo
Antes:
```
_id_
active_1
email_1
birthdate_-1
```
Executando:
```jsx
db.customers.dropIndexes()
```
Depois:
```
_id_
```
Todos os índices personalizados foram removidos.
---
# Removendo vários índices específicos
Também podemos informar uma lista de índices:
```jsx
db.customers.dropIndexes([
    "email_1",
    "birthdate_-1"
])
```
Exemplo:
Antes:
```
_id_
active_1
email_1
birthdate_-1
```
Depois:
```
_id_
active_1
```
Apenas os índices informados foram removidos.
---
# Diferença entre `dropIndex()` e `dropIndexes()`
|Método|Função|
|---|---|
|`dropIndex()`|Remove um único índice|
|`dropIndexes()`|Remove vários índices ou todos os índices criados pelo usuário|
---
## Exemplos
Remover um índice:
```jsx
db.customers.dropIndex(
    "email_1"
)
```
---
Remover todos os índices personalizados:
```jsx
db.customers.dropIndexes()
```
---
Remover vários índices:
```jsx
db.customers.dropIndexes([
    "email_1",
    "name_1"
])
```
---
# Boas práticas ao remover índices
## 1. Verificar índices existentes
Antes de remover qualquer índice:
```jsx
db.customers.getIndexes()
```
Isso evita apagar índices importantes por engano.
---
## 2. Verificar utilização dos índices
O MongoDB permite analisar o uso dos índices:
```jsx
db.customers.aggregate([
    {
        $indexStats: {}
    }
])
```
Esse comando mostra estatísticas de utilização.
Exemplo de informações retornadas:
```json
{
    "name": "email_1",
    "accesses": {
        "ops": 12000
    }
}
```
Um índice com poucos ou nenhum acesso pode ser um candidato à remoção.
---
## 3. Cuidado com consultas dependentes
Imagine uma consulta:
```jsx
db.customers.find({
    email: "user@example.com"
})
```
E existe o índice:
```jsx
{
    email: 1
}
```
O MongoDB pode fazer:
```
IXSCAN
```
usando o índice.
Se remover:
```jsx
db.customers.dropIndex("email_1")
```
a consulta poderá passar a executar:
```
COLLSCAN
```
Ou seja:
```
Coleção inteira
        |
        v
Documento por documento
```
Em coleções grandes, isso pode causar perda significativa de performance.
---
# Resumo
|Conceito|Descrição|
|---|---|
|`getIndexes()`|Lista os índices existentes|
|`_id_`|Índice obrigatório criado pelo MongoDB|
|`dropIndex()`|Remove um índice específico|
|`dropIndex(nome)`|Remove pelo nome|
|`dropIndex(chaves)`|Remove pela definição do índice|
|`dropIndexes()`|Remove todos os índices personalizados|
|`dropIndexes([...])`|Remove uma lista de índices|
|`$indexStats`|Mostra estatísticas de uso|
---
# Conceito principal
A remoção de índices deve ser feita com cuidado.
Um índice desnecessário pode aumentar custos de armazenamento e escrita, mas um índice removido incorretamente pode transformar consultas rápidas com:
```
IXSCAN
```
em buscas completas:
```
COLLSCAN
```
Por isso, antes de remover um índice em ambientes de produção, é importante:
1. verificar sua existência;
2. analisar seu uso;
3. confirmar que nenhuma consulta importante depende dele.