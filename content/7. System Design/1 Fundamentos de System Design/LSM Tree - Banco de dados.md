# 7. LSM Tree
LSM significa:
Log Structured Merge Tree
Foi criada pensando em muitas escritas.
Ao invés de atualizar diretamente no disco:
```
Memória
↓
Arquivos
↓
Merge
```
Benefícios:
- escrita muito rápida
- excelente para Big Data
Desvantagem:
Leitura pode ser mais complexa.
---
Usada por:
- Cassandra
- RocksDB
- ScyllaDB
- LevelDB