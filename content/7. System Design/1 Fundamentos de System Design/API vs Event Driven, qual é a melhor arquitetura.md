# 13. API vs Event Driven
## API
Comunicação síncrona.
```
A
↓
B
↓
Resposta
```
Quem chamou espera a resposta.
Ideal para:
- login
- pagamentos
- consultas
---
## Event Driven
Comunicação assíncrona.
```
Pedido Criado
↓
Fila
↓
Email
↓
Estoque
↓
Financeiro
```
Quem gera o evento não espera ninguém.
Tecnologias:
- Kafka
- RabbitMQ
- SQS
Ideal para sistemas distribuídos.