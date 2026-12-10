O Aggregation Framework é o mecanismo do MongoDB para realizar processamento e transformação de documentos.
Diferente de uma consulta simples utilizando `find()`, o aggregation permite criar uma sequência de etapas chamadas **stages**, onde cada etapa recebe documentos, modifica esses documentos e envia o resultado para a próxima etapa.
Modelo mental:
```
Collection
    |
    v
$match
    |
    v
$project
    |
    v
$group
    |
    v
$sort
    |
    v
Resultado Final
```
Cada estágio transforma o fluxo de documentos.
---
# Comparação com SQL
|MongoDB Aggregation|SQL|
|---|---|
|`$match`|WHERE|
|`$project`|SELECT|
|`$group`|GROUP BY|
|`$sort`|ORDER BY|
|`$limit`|LIMIT|
|`$skip`|OFFSET|
|`$lookup`|JOIN|
|`$count`|COUNT|
---
# Estrutura básica
MongoDB:
```jsx
db.collection.aggregate([
    {
        stage1
    },
    {
        stage2
    },
    {
        stage3
    }
])
```
Exemplo:
```jsx
db.pedidos.aggregate([
    {
        $match: {
            status: "entregue"
        }
    },
    {
        $group: {
            _id: "$categoria",
            total: {
                $sum: "$totalPedido"
            }
        }
    }
])
```
---
# Regras importantes para performance
## Sempre filtre o mais cedo possível
Bom:
```
$match
$group
$sort
```
Ruim:
```
$group
$match
$sort
```
Motivo:
- reduz documentos processados;
- permite uso de índices;
- diminui custo dos próximos stages.
---
# Dataset utilizado nos exemplos
Collection:
```
pedidos
```
Documento:
```json
{
    "numeroPedido": "P001",
    "clienteNome": "Ana",
    "clienteCidade": "São Paulo",
    "status": "entregue",
    "categoria": "Eletrônicos",
    "totalPedido": 1500,
    "quantidadeItens": 2,
    "itens": [
        {
            "nomeProduto": "Notebook",
            "categoria": "Eletrônicos",
            "quantidade": 1,
            "precoUnitario": 1200
        }
    ]
}
```