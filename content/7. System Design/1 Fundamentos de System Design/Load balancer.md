# 4. Load Balancer
Recebe todas as requisições.
Depois distribui entre vários servidores.
```
Clientes
↓
Load Balancer
↓
Server A
Server B
Server C
```
Benefícios:
- alta disponibilidade
- escalabilidade
- redundância
Algoritmos comuns:
- Round Robin
- Least Connections
- IP Hash
- Weighted