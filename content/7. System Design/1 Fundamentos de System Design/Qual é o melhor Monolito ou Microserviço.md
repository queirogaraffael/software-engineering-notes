# 12. Monolito vs Microserviços
## Monolito
Toda aplicação é um único projeto.
Vantagens
- simples
- fácil de desenvolver
- fácil de testar
- deploy único
Desvantagens
- difícil escalar parcialmente
- forte acoplamento
---
## Microserviços
Cada domínio é um serviço separado.
Exemplo:
```
Usuários
Pedidos
Pagamento
Notificações
```
Cada serviço:
- deploy independente
- banco independente
- escala independente
Desvantagens
Maior complexidade.
---
Regra prática
Comece com monólito.
Migre quando houver necessidade real.