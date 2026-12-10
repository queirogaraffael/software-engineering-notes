# 10. Particionamento de Dados
Também chamado de Sharding.
Consiste em dividir os dados.
Ao invés de:
```
Banco gigante
```
Temos:
```
Shard 1
Shard 2
Shard 3
```
Cada servidor armazena apenas parte dos dados.
Pode ser feito por:
- intervalo
- hash
- região
- cliente
---
Benefícios
- escala horizontal
- menor carga
- mais armazenamento
---
Desafios
- consultas entre shards
- rebalanceamento
- escolha da shard key