# 1. Como escalar um sistema para 1 milhão de usuários
Quando uma aplicação nasce, normalmente existe apenas:
```
Usuário
     │
Servidor
     │
Banco de Dados
```
Esse modelo funciona para poucos usuários.
À medida que o tráfego cresce, surgem problemas como:
- CPU em 100%
- Memória insuficiente
- Banco de dados lento
- Lentidão nas respostas
- Quedas do sistema
A evolução normalmente segue algumas etapas.
---
## Etapa 1 — Escala Vertical (Scale Up)
Consiste em aumentar o poder da máquina.
Exemplo:
- mais CPU
- mais RAM
- SSD mais rápido
```
Servidor pequeno
↓
Servidor maior
```
### Vantagens
Muito simples.
### Desvantagens
Existe um limite físico.
Não é possível comprar um servidor infinito.
---
## Etapa 2 — Escala Horizontal (Scale Out)
Ao invés de uma máquina gigante, utiliza várias máquinas menores.
```
               Load Balancer
              /      |      \
          Server1 Server2 Server3
```
Agora cada servidor atende parte dos usuários.
Essa é a base da computação em nuvem.
---
## Etapa 3 — Cache
Grande parte das consultas é repetida.
Ao invés de consultar o banco sempre:
```
Cliente
↓
Cache (Redis)
↓
Banco
```
Isso reduz drasticamente:
- tempo de resposta
- uso do banco
- consumo de CPU
---
## Etapa 4 — CDN
Arquivos estáticos são distribuídos mundialmente.
Exemplos:
- imagens
- vídeos
- CSS
- JavaScript
Assim o usuário baixa o conteúdo do servidor mais próximo.
---
## Etapa 5 — Banco de Dados Escalável
Depois de um tempo, até o banco vira gargalo.
Então entram conceitos como:
- replicação
- particionamento
- sharding
- cache
---
## Etapa 6 — Arquiteturas Distribuídas
Quando o sistema fica enorme:
- filas
- microserviços
- event-driven
- bancos especializados