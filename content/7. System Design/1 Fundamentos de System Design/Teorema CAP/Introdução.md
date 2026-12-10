# 2. Teorema CAP
O Teorema CAP afirma que um sistema distribuído não pode garantir simultaneamente:
- Consistency
- Availability
- Partition Tolerance
É possível garantir apenas dois dos três.
---
## Consistency (Consistência)
Todos os usuários enxergam exatamente o mesmo dado.
```
João salva:
Saldo = 100
Maria imediatamente vê:
Saldo = 100
```
---
## Availability (Disponibilidade)
O sistema sempre responde.
Mesmo que parte da infraestrutura tenha falhado.
---
## Partition Tolerance
O sistema continua funcionando mesmo quando existe falha de comunicação entre servidores.
Esse é o cenário mais comum em sistemas distribuídos.
---
## Na prática
Como falhas de rede sempre existirão, praticamente todos os sistemas modernos precisam aceitar Partition Tolerance.
Então normalmente escolhe-se entre:
CP
ou
AP
---
## Exemplos
CP
- MongoDB (dependendo da configuração)
- HBase
AP
- Cassandra
- DynamoDB