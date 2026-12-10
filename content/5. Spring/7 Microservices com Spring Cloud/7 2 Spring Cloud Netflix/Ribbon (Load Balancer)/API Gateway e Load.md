## 1. O que é um API Gateway
Um **API Gateway** é um ponto de entrada único para todos os clientes que consomem os microserviços de um sistema. Ele é responsável por:
- **Roteamento de requisições** para os serviços apropriados.
- **Autenticação e autorização** das requisições.
- **Logging e monitoramento** das chamadas.
- **Caching** de respostas quando necessário.
- **Transformação de payloads** e agregação de respostas de múltiplos serviços.
No **Spring Boot**, o Spring Cloud Gateway é uma implementação popular de API Gateway.
---
## 2. O que é um Load Balancer
Um **Load Balancer** é responsável por distribuir as requisições entre múltiplas instâncias de um serviço, garantindo:
- **Alta disponibilidade**, evitando que uma instância fique sobrecarregada.
- **Escalabilidade**, permitindo que mais instâncias sejam adicionadas conforme a demanda.
- **Resiliência**, redirecionando requisições caso uma instância esteja indisponível.
No Spring Cloud, o load balancing pode ser feito com:
- **Ribbon** (mais antigo)
- **Spring Cloud LoadBalancer** (mais moderno)
O Load Balancer **não é o API Gateway**, mas o gateway pode utilizá-lo para decidir qual instância do serviço chamar.
---
## 3. Fluxo típico de requisição em microserviços Spring Boot
1. **Cliente** faz uma requisição HTTP → entra no **API Gateway**.
2. **API Gateway** consulta o **Service Registry** (como Eureka ou Consul) para localizar instâncias disponíveis do serviço.
3. O **Load Balancer** escolhe uma instância específica do serviço para processar a requisição.
4. **API Gateway** envia a requisição para a instância selecionada.
5. A **resposta** retorna do serviço → **API Gateway** → **Cliente**.
---
## 4. Resumo
- O **API Gateway** é o ponto de entrada e pode realizar diversas funções de gerenciamento e segurança.
- O **Load Balancer** distribui requisições entre instâncias de serviços.
- O **Gateway** pode usar o Load Balancer, mas eles são componentes distintos.