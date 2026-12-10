## 1. O que é o Elastic Beanstalk?
O **AWS Elastic Beanstalk** é um serviço da AWS que facilita o **deploy, gerenciamento e escalabilidade de aplicações** sem que você precise configurar manualmente toda a infraestrutura.
A ideia principal é:

> Você entrega o código da aplicação, e o Beanstalk cuida de boa parte da infraestrutura necessária para executá-la.
Por exemplo, você possui uma aplicação Java com Spring Boot.
Sem Beanstalk, você poderia precisar configurar:
```
EC2
Security Groups
Load Balancer
Auto Scaling Group
CloudWatch
Deploy da aplicação
Configurações de ambiente
```
Com o Beanstalk, você fornece a aplicação e define algumas configurações, e ele provisiona e coordena esses recursos para você.
---
# 2. Beanstalk não é um servidor
Esse é um ponto muito importante.
O **Elastic Beanstalk não é uma máquina virtual** como uma EC2.
Ele é uma camada de gerenciamento de aplicações.
Por baixo dos panos, o Beanstalk utiliza outros serviços da AWS, como:
```
Elastic Beanstalk
       |
       +-- EC2
       +-- Auto Scaling
       +-- Elastic Load Balancing
       +-- CloudWatch
       +-- S3
```
Ou seja:

> O Beanstalk não substitui necessariamente esses serviços. Ele automatiza a configuração e o gerenciamento deles.
---
# 3. Como funciona?
Imagine uma aplicação Spring Boot.
Você possui:
```
Minha aplicação
      |
      v
Elastic Beanstalk
      |
      +--> EC2
      |
      +--> Load Balancer
      |
      +--> Auto Scaling
      |
      +--> CloudWatch
```
O Beanstalk cria um ambiente para executar sua aplicação.
Dependendo da configuração, ele pode criar múltiplas instâncias EC2 e distribuir o tráfego através de um Load Balancer.
---
# 4. Environment
O conceito de **Environment** é muito importante no Beanstalk.
Um Environment representa o ambiente onde sua aplicação está sendo executada.
Por exemplo:
```
Elastic Beanstalk
       |
       +-- Environment: produção
       |
       +-- Environment: homologação
```
Você poderia ter:
```
my-app-prod
my-app-dev
```
Cada Environment pode possuir suas próprias configurações e recursos.
---
# 5. Application
No Beanstalk, existe também o conceito de **Application**.
Podemos pensar em:
```
Application
     |
     +-- Environment 1
     |
     +-- Environment 2
```
Por exemplo:
```
Application: Sistema de Vendas
Environments:
    ├── vendas-dev
    └── vendas-prod
```
A **Application** representa o projeto/aplicação, enquanto o **Environment** representa uma instância configurada dessa aplicação em determinado contexto.
---
# 6. Platform
O Beanstalk precisa saber **como executar sua aplicação**.
Isso é definido pela plataforma.
Exemplos de plataformas incluem:
- Java
- Python
- Node.js
- .NET
- PHP
- Go
- Ruby
- Docker
Por exemplo:
```
Aplicação Spring Boot
        |
        v
Elastic Beanstalk
        |
        v
Plataforma Java
        |
        v
EC2 executando a aplicação
```
Portanto, o Beanstalk sabe qual ambiente preparar para executar seu código.
---
# 7. Deploy
Uma das principais funções do Beanstalk é facilitar o **deploy**.
Você pode enviar uma nova versão da aplicação e o Beanstalk realiza o processo de implantação no Environment.
Conceitualmente:
```
Versão 1
   |
   v
Beanstalk
   |
   v
Environment
   |
   v
Aplicação rodando
```
Depois:
```
Versão 2
   |
   v
Beanstalk
   |
   v
Atualização do Environment
```
Isso reduz a quantidade de configuração manual necessária.
---
# 8. Escalabilidade
O Beanstalk pode utilizar **Auto Scaling** para aumentar ou diminuir a quantidade de instâncias EC2.
Imagine:
```
Pouco tráfego
EC2
EC2
```
Quando o tráfego aumenta:
```
Muito tráfego
EC2
EC2
EC2
EC2
EC2
```
Quando o tráfego diminui:
```
Pouco tráfego
EC2
EC2
```
Isso permite que a aplicação se adapte à demanda.
---
# 9. Load Balancer
Em uma configuração de alta disponibilidade, o Beanstalk pode trabalhar com um **Elastic Load Balancer**.
Por exemplo:
```
                Usuários
                   |
                   v
              Load Balancer
              /            \
             v              v
           EC2            EC2
           App            App
```
O Load Balancer distribui as requisições entre as instâncias.
Isso também permite que o Auto Scaling adicione ou remova instâncias sem que o usuário precise saber quais máquinas estão executando a aplicação.
---
# 10. Alta disponibilidade
O Beanstalk também pode ser configurado para executar aplicações em múltiplas Availability Zones.
Por exemplo:
```
              Load Balancer
               /          \
              /            \
           AZ-a            AZ-b
            |                |
           EC2              EC2
```
Se uma instância ou até mesmo uma Availability Zone apresentar problemas, outras instâncias podem continuar atendendo às requisições.
---
# 11. Monitoramento
O Elastic Beanstalk também se integra ao **Amazon CloudWatch**.
Isso permite acompanhar informações como:
- CPU
- tráfego
- requisições
- erros
- saúde das instâncias
- métricas da aplicação
Conceitualmente:
```
Aplicação
    |
    v
Elastic Beanstalk
    |
    v
CloudWatch
    |
    v
Métricas / Logs / Monitoramento
```
---
# 12. Health
O Beanstalk monitora a saúde do ambiente.
Por exemplo:
```
Environment
    |
    +-- EC2 1 -> Healthy
    |
    +-- EC2 2 -> Healthy
    |
    +-- EC2 3 -> Unhealthy
```
Isso ajuda a identificar problemas nas instâncias e na aplicação.
Dependendo da configuração, o Auto Scaling pode substituir instâncias que estejam apresentando problemas.
---
# 13. Configuração do ambiente
O Beanstalk permite definir configurações relacionadas à aplicação.
Por exemplo:
```
Environment Variables
DATABASE_URL
REDIS_HOST
SPRING_PROFILES_ACTIVE
JWT_SECRET
```
Isso é particularmente útil para aplicações Spring Boot.
Por exemplo:
```
SPRING_PROFILES_ACTIVE=prod
```
A aplicação pode utilizar essa variável para saber que está sendo executada em produção.
---
# 14. Elastic Beanstalk e Docker
O Elastic Beanstalk também pode executar aplicações utilizando **Docker**.
Nesse caso, você pode empacotar sua aplicação em um container:
```
Dockerfile
    |
    v
Docker Image
    |
    v
Elastic Beanstalk
    |
    v
Ambiente AWS
```
Isso é interessante porque você controla o ambiente de execução através do container.
---
# 15. Elastic Beanstalk vs EC2
Uma comparação importante:
|EC2|Elastic Beanstalk|
|---|---|
|Infraestrutura diretamente gerenciada por você|Gerenciamento de aplicação facilitado|
|Você configura mais coisas manualmente|Automatiza várias configurações|
|Mais controle|Mais abstração|
|Você administra o servidor|Beanstalk ajuda a administrar o ambiente|
|Mais responsabilidade operacional|Menos trabalho operacional|
Uma forma simples de pensar:
```
EC2
↓
"Eu quero controlar a máquina."
Elastic Beanstalk
↓
"Eu quero colocar minha aplicação para rodar
sem precisar configurar tudo manualmente."
```
---
# 16. Elastic Beanstalk vs ECS
Também é importante não confundir Beanstalk com **ECS**.
### Elastic Beanstalk
Foco:

> Facilitar o deploy e gerenciamento de aplicações.
Você entrega sua aplicação e o Beanstalk gerencia boa parte do ambiente.
### ECS
Foco:

> Executar e gerenciar containers.
Você trabalha diretamente com conceitos como:
```
Cluster
Task Definition
Task
Service
Container
```
Uma comparação simples:
```
Elastic Beanstalk
        ↓
"Quero facilitar o gerenciamento da minha aplicação."
ECS
        ↓
"Quero controlar a execução dos meus containers."
```
---
# 17. Elastic Beanstalk vs Lambda
Também não são a mesma coisa.
### Elastic Beanstalk
Normalmente mantém uma aplicação rodando continuamente em infraestrutura como EC2.
```
Usuário
   |
   v
Load Balancer
   |
   v
EC2
   |
   v
Aplicação
```
### Lambda
Executa funções em resposta a eventos e requisições.
```
Evento
   |
   v
Lambda
   |
   v
Código executado
```
Lambda é **serverless**, enquanto o Beanstalk normalmente utiliza infraestrutura como EC2 por baixo.
---
# 18. O que o Beanstalk gerencia?
Uma das principais vantagens é que o Beanstalk pode gerenciar vários aspectos do ambiente.
Entre eles:
- Deploy
- Provisionamento de infraestrutura
- Auto Scaling
- Load Balancing
- Monitoramento
- Health checks
- Atualizações da aplicação
- Configurações do ambiente
Mas é importante entender:

> O Beanstalk não elimina a infraestrutura. Ele simplifica o gerenciamento dela.
---
# 19. Arquitetura mental para a prova
Para entender o Beanstalk para a **AWS Solutions Architect Associate**, pense assim:
```
                   Elastic Beanstalk
                          |
              Gerenciamento da aplicação
                          |
        +-----------------+-----------------+
        |                 |                 |
       EC2              ELB            Auto Scaling
        |                 |                 |
        +-----------------+-----------------+
                          |
                     CloudWatch
```
Você fornece:
```
Código da aplicação
        +
Configurações
```
E o Beanstalk ajuda a cuidar de:
```
Infraestrutura
Deploy
Escalabilidade
Load Balancing
Monitoramento
```
---
# 20. Resumo para memorizar
**Elastic Beanstalk = PaaS da AWS para facilitar o deploy e gerenciamento de aplicações.**
Principais pontos:
- Você envia o **código da aplicação**.
- O Beanstalk provisiona e gerencia o ambiente necessário.
- Pode utilizar **EC2** por baixo.
- Pode utilizar **Load Balancer**.
- Pode utilizar **Auto Scaling**.
- Integra-se com **CloudWatch**.
- Suporta várias plataformas, como **Java, Python, Node.js, .NET e Docker**.
- Possui o conceito de **Application** e **Environment**.
- Facilita o **deploy e atualização** das aplicações.
- Reduz o trabalho operacional, mas **não elimina a infraestrutura**.
- É mais abstrato que trabalhar diretamente com EC2.
- É diferente de **ECS**, que é focado em containers.
- É diferente de **Lambda**, que é serverless e orientado à execução de funções.
### Frase-chave

> **Elastic Beanstalk permite que você se concentre mais na aplicação e menos na configuração e gerenciamento da infraestrutura necessária para executá-la.**