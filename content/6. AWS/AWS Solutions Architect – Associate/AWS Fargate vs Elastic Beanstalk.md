# 1. Visão geral
Amazon Web Services oferece diferentes maneiras de executar aplicações sem precisar gerenciar diretamente toda a infraestrutura.
Dois serviços que podem parecer semelhantes são:
- **AWS Fargate** → executa **containers** sem você precisar gerenciar servidores.
- **AWS Elastic Beanstalk** → facilita o deploy e gerenciamento de **aplicações**, cuidando automaticamente de grande parte da infraestrutura.
A principal diferença é:

> **Fargate é uma tecnologia de execução de containers. Beanstalk é uma plataforma de deployment e gerenciamento de aplicações.**
---
# 2. AWS Fargate
## O que é?
O **AWS Fargate** é um serviço **serverless para containers**.
Ele permite executar containers sem precisar criar ou administrar instâncias EC2.
Normalmente, Fargate é utilizado junto com:
- **Amazon ECS**
- **Amazon EKS**
Arquitetura simplificada:
```
Docker Image
     |
     v
   ECR
     |
     v
ECS / EKS
     |
     v
  Fargate
     |
     v
Container
```
Você define características como:
- CPU
- Memória
- Imagem Docker
- Portas
- Variáveis de ambiente
- Networking
- IAM Role
E a AWS cuida dos servidores que executam esses containers.
---
## 3. O que Fargate abstrai?
Com EC2, você precisa se preocupar com:
```
Servidor
├── EC2
├── Sistema operacional
├── Patches
├── Atualizações
├── Capacidade
└── Infraestrutura
```
Com Fargate:
```
AWS
├── Servidores
├── Sistema operacional
├── Infraestrutura
└── Capacidade física
Você
└── Container
```
Isso significa que você não precisa gerenciar diretamente as máquinas EC2.
---
# 4. Quando usar Fargate?
Fargate é especialmente interessante quando sua aplicação já está baseada em **containers**.
Exemplo:
```
Spring Boot
     |
     v
Docker
     |
     v
Amazon ECR
     |
     v
Amazon ECS
     |
     v
AWS Fargate
```
Você pode ter:
```
ALB
 |
 v
ECS Service
 |
 +---- Fargate Task
 |
 +---- Fargate Task
 |
 +---- Fargate Task
```
O ECS pode aumentar ou diminuir a quantidade de Tasks conforme a demanda.
---
# 5. AWS Elastic Beanstalk
## O que é?
O **AWS Elastic Beanstalk** é um serviço de **Platform as a Service (PaaS)**.
Ele simplifica o processo de colocar uma aplicação em produção.
Você fornece sua aplicação e o Beanstalk pode provisionar e gerenciar recursos como:
- EC2
- Auto Scaling Group
- Elastic Load Balancer
- Security Groups
- CloudWatch
- configuração de ambiente
Por exemplo:
```
Aplicação Java
      |
      v
Elastic Beanstalk
      |
      +---- EC2
      |
      +---- Auto Scaling
      |
      +---- Load Balancer
      |
      +---- CloudWatch
```
O objetivo é facilitar o deployment e o gerenciamento da aplicação.
---
# 6. O que o Beanstalk abstrai?
Sem Beanstalk, você poderia precisar configurar manualmente:
```
EC2
Auto Scaling Group
Load Balancer
Security Groups
Deployment
Monitoring
Scaling
```
Com Beanstalk:
```
Seu código
    |
    v
Elastic Beanstalk
    |
    +---- EC2
    +---- ALB
    +---- Auto Scaling
    +---- CloudWatch
```
O Beanstalk automatiza grande parte dessa configuração.
---
# 7. Beanstalk suporta containers?
Sim.
O Elastic Beanstalk pode executar aplicações utilizando containers, mas isso não significa que ele seja equivalente ao Fargate.
Esse é um ponto importante.
O foco do Beanstalk é:

> **Deploy e gerenciamento da aplicação.**
O foco do Fargate é:

> **Executar containers sem gerenciar servidores.**
---
# 8. Fargate vs Beanstalk
|Característica|Fargate|Elastic Beanstalk|
|---|---|---|
|Tipo|Container runtime/serverless compute|PaaS|
|Principal objetivo|Executar containers|Fazer deploy e gerenciar aplicações|
|Precisa gerenciar EC2?|Não|Normalmente não diretamente|
|Containers|Sim|Sim, dependendo da plataforma|
|ECS/EKS|Necessário para uso típico|Não|
|Auto Scaling|ECS Service / mecanismos associados|Auto Scaling|
|Load Balancer|Pode usar ALB/NLB|Pode provisionar/configurar ELB|
|Docker|Fundamental|Opcional|
|Controle sobre containers|Alto|Menor|
|Facilidade de deployment|Alta|Muito alta|
|Abstração de infraestrutura|Alta|Alta|
|Melhor para|Arquiteturas containerizadas|Aplicações tradicionais e deployments simplificados|
---
# 9. Uma diferença fundamental
É importante não pensar:
```
Fargate
     VS
Beanstalk
```
como se fossem exatamente o mesmo tipo de serviço.
Eles resolvem problemas diferentes.
### Fargate
Pergunta que ele responde:

> "Como posso executar meus containers sem administrar servidores?"
Resposta:

> **Use Fargate.**
---
### Elastic Beanstalk
Pergunta que ele responde:

> "Como posso fazer deploy e gerenciar minha aplicação sem configurar manualmente toda a infraestrutura?"
Resposta:

> **Use Elastic Beanstalk.**
---
# 10. Exemplo prático
Imagine uma aplicação Spring Boot.
## Opção 1 — Elastic Beanstalk
Você possui:
```
Spring Boot
```
Você pode fazer o deployment no Elastic Beanstalk.
O Beanstalk pode cuidar de:
```
Spring Boot
    |
    v
Elastic Beanstalk
    |
    +---- EC2
    +---- Auto Scaling
    +---- Load Balancer
```
Você não precisa necessariamente transformar sua aplicação em um container para usar Beanstalk.
---
## Opção 2 — Fargate
Você possui:
```
Spring Boot
```
Cria uma imagem:
```
Spring Boot
     |
     v
Docker Image
```
Coloca a imagem no:
```
Amazon ECR
```
E executa através de:
```
ECS
 |
 v
Fargate
 |
 v
Container
```
Nesse caso, você está adotando uma arquitetura baseada em containers.
---
# 11. Fargate não substitui o ECS
Esse é um ponto muito importante para a certificação AWS.
Fargate é o **compute engine** que executa os containers.
O ECS é responsável pela **orquestração dos containers**.
Podemos pensar:
```
ECS
 |
 +---- Task Definition
 |
 +---- Service
 |
 +---- Scheduling
 |
 +---- Scaling
 |
 v
Fargate
 |
 v
Container
```
Uma analogia simples:

> **ECS decide como os containers devem ser executados. Fargate fornece o ambiente onde eles são executados.**
---
# 12. EKS + Fargate
Fargate também pode ser utilizado com **Amazon EKS**.
Nesse caso:
```
Kubernetes
    |
    v
   EKS
    |
    v
 Fargate
    |
    v
Containers
```
Então Fargate pode funcionar tanto com:
```
ECS + Fargate
```
quanto:
```
EKS + Fargate
```
---
# 13. Beanstalk e EC2
Uma característica importante do Elastic Beanstalk é que ele pode utilizar **EC2 por baixo dos panos**.
Por exemplo:
```
Elastic Beanstalk
       |
       v
Auto Scaling Group
       |
       +---- EC2
       +---- EC2
       +---- EC2
```
Você não precisa administrar diretamente todas essas instâncias, mas elas continuam existindo como parte da infraestrutura do ambiente.
Isso é diferente de Fargate:
```
ECS
 |
 v
Fargate
 |
 v
Tasks
```
Você não administra as instâncias subjacentes.
---
# 14. Quando escolher cada um?
## Escolha Fargate quando:
- Sua aplicação já utiliza Docker.
- Você quer uma arquitetura baseada em containers.
- Quer evitar gerenciamento de EC2.
- Precisa executar microsserviços.
- Quer separar aplicações em containers independentes.
- Está utilizando ECS ou EKS.
- Quer escalar Tasks individualmente.
Exemplo:
```
Microservices
     |
     v
Docker
     |
     v
ECR
     |
     v
ECS
     |
     v
Fargate
```
---
## Escolha Elastic Beanstalk quando:
- Você quer fazer deployment rapidamente.
- Não quer configurar manualmente toda a infraestrutura.
- Está trabalhando com uma aplicação tradicional.
- Quer que a AWS cuide de boa parte da infraestrutura.
- Não precisa necessariamente de uma arquitetura baseada em containers.
- Quer uma solução PaaS simples.
Exemplo:
```
Java / Python / Node.js / .NET
              |
              v
       Elastic Beanstalk
              |
              v
       AWS Infrastructure
```
---
# 15. Fargate vs Beanstalk vs EC2
Uma forma excelente de entender os três é observar o nível de gerenciamento:
```
Mais gerenciamento
       |
       v
     EC2
       |
       v
Elastic Beanstalk
       |
       v
     Fargate
       |
       v
Menos gerenciamento
```
### EC2
Você gerencia muito mais:
```
EC2
├── Sistema operacional
├── Patches
├── Software
├── Capacidade
├── Instância
└── Aplicação
```
### Elastic Beanstalk
A AWS automatiza boa parte da infraestrutura:
```
Beanstalk
├── EC2
├── Auto Scaling
├── Load Balancer
└── Deployment
```
### Fargate
Você se concentra principalmente no container:
```
Fargate
└── Container
```
---
# 16. Pegadinha comum da prova SAA
Uma questão pode dizer:

> "A empresa possui uma aplicação containerizada e deseja executá-la sem precisar gerenciar servidores."
A resposta provavelmente será:
**ECS + Fargate**
Porque:
```
Container
   +
Não gerenciar servidores
   =
ECS + Fargate
```
Agora imagine:

> "A empresa deseja realizar o deployment de uma aplicação web e quer que a AWS provisione e gerencie automaticamente os recursos necessários."
Aqui **Elastic Beanstalk** pode ser a solução adequada.
---
# 17. Resumo para memorizar
### Fargate

> **"Quero executar containers sem gerenciar servidores."**
```
ECS/EKS + Fargate
       ↓
Containers
       ↓
Sem gerenciamento de EC2
```
### Elastic Beanstalk

> **"Quero fazer deploy e gerenciar minha aplicação facilmente."**
```
Application
     ↓
Elastic Beanstalk
     ↓
EC2 + Auto Scaling + Load Balancer
```
---
# 18. Regra de ouro
Para a prova AWS SAA, memorize:

> **Fargate = Containers sem servidores para gerenciar.**

> **Elastic Beanstalk = Deploy e gerenciamento simplificado de aplicações.**
E principalmente:
```
Fargate
   ↓
Compute para Containers
Beanstalk
   ↓
PaaS para Deploy de Aplicações
```
Essa distinção é a mais importante para não confundir os dois serviços.