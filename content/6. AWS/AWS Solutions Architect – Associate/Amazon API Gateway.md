# Amazon API Gateway
O **Amazon API Gateway** é um serviço gerenciado da AWS que funciona como a **porta de entrada (entry point)** para APIs. Ele recebe requisições HTTP(S) dos clientes, aplica regras de segurança, autenticação, controle de tráfego e roteamento, encaminhando cada solicitação para o backend responsável.
O backend pode ser praticamente qualquer serviço, como:
- AWS Lambda
- Amazon EC2
- ECS/Fargate
- Application Load Balancer (ALB)
- Serviços internos via VPC Link
- APIs externas
Em outras palavras, o API Gateway é a camada que fica entre o cliente e sua aplicação.
---
# Como o API Gateway funciona
```
                Cliente
          HTTPS Request
                │
                ▼
      Amazon API Gateway
     ┌─────────────────────┐
     │ Autenticação        │
     │ Autorização         │
     │ Rate Limiting       │
     │ Logging             │
     │ Validação           │
     │ Roteamento          │
     └─────────────────────┘
                │
      ┌─────────┴──────────┐
      ▼                    ▼
 AWS Lambda            Amazon EC2
      │                    │
      └─────────┬──────────┘
                ▼
          HTTP Response
```
O cliente nunca acessa diretamente o backend.
Toda comunicação passa pelo API Gateway.
---
# Principais responsabilidades do API Gateway
## Roteamento
Decide para qual backend enviar cada requisição.
Exemplo:
```
GET /users
        │
        ▼
Lambda Users
GET /products
        │
        ▼
EC2 Product API
```
Cada rota pode possuir um backend completamente diferente.
---
## Segurança
O API Gateway centraliza diversos mecanismos de segurança, como:
- Amazon Cognito
- JWT
- IAM Authentication
- Lambda Authorizers
- API Keys
- Resource Policies
Isso evita que cada serviço implemente autenticação individualmente.
---
## Throttling (Rate Limiting)
Permite limitar quantas requisições um cliente pode realizar.
Exemplo:
```
Cliente
5000 requests/segundo
        │
API Gateway
Limite configurado:
100 requests/segundo
        │
Apenas 100 passam
429 Too Many Requests
para o restante
```
Isso protege o backend contra sobrecarga.
---
## Validação de requisições
O API Gateway pode validar:
- parâmetros
- headers
- query parameters
- corpo da requisição
Assim, requisições inválidas são bloqueadas antes mesmo de chegar ao backend.
---
## Monitoramento
Integra facilmente com:
- CloudWatch
- X-Ray
- CloudTrail
Permitindo observar:
- erros
- latência
- quantidade de chamadas
- métricas de uso
---
# API Gateway + AWS Lambda
Essa é a arquitetura Serverless mais comum da AWS.
Fluxo:
```
Cliente
      │
HTTP Request
      │
API Gateway
      │
Evento JSON
      │
AWS Lambda
      │
Executa código
      │
Resposta JSON
      │
API Gateway
      │
HTTP Response
      │
Cliente
```
---
# O que o API Gateway faz para a Lambda?
A Lambda **não recebe uma requisição HTTP diretamente**.
Ela recebe um **evento JSON**.
O API Gateway é responsável por converter a requisição HTTP em um objeto que a função Lambda consegue interpretar.
Exemplo:
Cliente envia:
```
GET /users/10
Authorization: Bearer token
```
O Lambda recebe algo semelhante a:
```json
{
  "httpMethod": "GET",
  "path": "/users/10",
  "headers": {
    "Authorization": "Bearer token"
  },
  "queryStringParameters": {},
  "body": null
}
```
Depois que a Lambda termina sua execução, ela retorna um objeto JSON para o API Gateway.
Exemplo:
```json
{
  "statusCode": 200,
  "body": "{ \"name\": \"John\" }"
}
```
O API Gateway converte novamente isso para uma resposta HTTP.
---
# Integração Proxy
A forma mais comum de integrar API Gateway e Lambda é utilizando a **Lambda Proxy Integration**.
Nesse modelo:
- todos os headers são enviados
- todos os parâmetros são enviados
- query strings são enviadas
- body completo é enviado
- contexto da requisição também é enviado
Ou seja, praticamente toda a requisição HTTP chega ao código da Lambda.
Isso torna a implementação muito mais simples.
---
# Uma Lambda para cada endpoint
É muito comum utilizar uma função Lambda diferente para cada rota.
Exemplo:
```
POST /login
        │
        ▼
LoginLambda
GET /users
        │
        ▼
GetUsersLambda
POST /users
        │
        ▼
CreateUserLambda
DELETE /users/{id}
        │
        ▼
DeleteUserLambda
```
## Vantagens
- isolamento de falhas
- deploy independente
- código menor
- manutenção simplificada
- escalabilidade individual
- configuração de memória e timeout específica para cada função
Cada Lambda pode ter recursos diferentes conforme sua necessidade.
---
# API Gateway com EC2
O API Gateway não funciona apenas com Lambda.
Também é possível utilizá-lo na frente de aplicações tradicionais hospedadas em EC2.
Arquitetura:
```
Cliente
      │
API Gateway
      │
HTTP Integration
      │
EC2
      │
Spring Boot
Node
Python
.NET
```
Nesse cenário, o API Gateway continua responsável por:
- autenticação
- segurança
- rate limiting
- roteamento
- monitoramento
Enquanto a EC2 executa normalmente a aplicação.
---
# API Gateway com múltiplos backends
Uma das maiores vantagens do API Gateway é poder encaminhar diferentes rotas para diferentes infraestruturas.
Exemplo:
```
GET /users
        │
        ▼
Lambda
GET /products
        │
        ▼
EC2
GET /payments
        │
        ▼
Fargate
GET /reports
        │
        ▼
Outro serviço HTTP
```
Para o cliente, tudo continua parecendo uma única API.
---
# Migração gradual para Serverless
Essa flexibilidade permite migrar sistemas legados aos poucos.
Exemplo:
Antes:
```
Cliente
      │
EC2
```
Depois:
```
Cliente
      │
API Gateway
      ├──────────► Lambda
      │
      └──────────► EC2
```
Com o tempo, novas funcionalidades podem ser implementadas em Lambda enquanto o sistema antigo continua funcionando na EC2.
Isso evita migrações grandes e arriscadas.
---
# API Gateway como Gateway de Microsserviços
O Amazon API Gateway implementa o mesmo conceito do **API Gateway Pattern** utilizado em arquiteturas de microsserviços.
Ele atua como uma **fachada única** para todos os serviços internos.
```
              Cliente
                 │
          API Gateway
      ┌────────┼─────────┐
      ▼        ▼         ▼
 Serviço A Serviço B Serviço C
 Lambda     EC2      ECS
```
O cliente não precisa conhecer onde cada serviço está hospedado.
---
# Benefícios em arquiteturas de microsserviços
## Ponto único de entrada
Todas as chamadas passam pelo mesmo endpoint.
Exemplo:
```
api.empresa.com
```
Em vez de:
```
users.internal.com
payments.internal.com
orders.internal.com
```
---
## Segurança centralizada
Toda autenticação fica em um único lugar.
Isso reduz duplicação de código entre os serviços.
---
## Roteamento
O Gateway decide qual microsserviço deve atender cada rota.
---
## Transformação de dados
O Gateway pode modificar:
- headers
- parâmetros
- payload
- formato das respostas
Antes de enviar ao backend.
---
## Controle de tráfego
É possível limitar chamadas para proteger serviços mais sensíveis.
---
# Principais casos de uso
## APIs Serverless
```
Cliente
↓
API Gateway
↓
Lambda
```
Ideal para aplicações totalmente serverless.
---
## APIs tradicionais
```
Cliente
↓
API Gateway
↓
EC2
```
Ideal para aplicações existentes.
---
## Arquiteturas híbridas
```
Cliente
↓
API Gateway
↓
Lambda
↓
EC2
↓
Fargate
```
Permite combinar diferentes tecnologias atrás de uma única API.
---
# Quando utilizar o API Gateway?
O API Gateway é recomendado quando você precisa:
- expor APIs de forma segura
- centralizar autenticação
- proteger o backend contra excesso de requisições
- monitorar chamadas
- criar APIs Serverless com Lambda
- unificar múltiplos serviços sob um único endpoint
- realizar migrações graduais entre arquiteturas tradicionais e Serverless
- implementar o padrão **API Gateway** em arquiteturas de microsserviços
---
# Resumo
O Amazon API Gateway é muito mais do que um serviço para publicar APIs. Ele atua como uma camada intermediária entre clientes e backends, centralizando segurança, autenticação, roteamento, validação e controle de tráfego.
Seu backend pode ser uma **AWS Lambda**, uma **EC2**, um serviço no **ECS/Fargate**, um **Application Load Balancer** ou qualquer endpoint HTTP. Essa flexibilidade permite criar desde aplicações totalmente serverless até arquiteturas híbridas e microsserviços, mantendo um único ponto de entrada para os clientes e simplificando a evolução da infraestrutura ao longo do tempo.