## 1. Docker — Introdução
[![](https://images.openai.com/static-rsc-4/cjEaM3YVuYdATratG_63qoszKJqiD7gwnjrsJxlCn_YQFtyTYAkPxcAgGDRYyvERjfXSu9GjdmETowE1Nmk8-M9ygWRXzmhWVFoy90Knxp35A_YH2iofNwl5wK1pVhL_1EF30wdegm4-uyxjQEQY6uORb0pPf0n6wCHOGSMORSmCl8fvzHevV40EwB_RRPq0?purpose=fullsize)](https://images.openai.com/static-rsc-4/cjEaM3YVuYdATratG_63qoszKJqiD7gwnjrsJxlCn_YQFtyTYAkPxcAgGDRYyvERjfXSu9GjdmETowE1Nmk8-M9ygWRXzmhWVFoy90Knxp35A_YH2iofNwl5wK1pVhL_1EF30wdegm4-uyxjQEQY6uORb0pPf0n6wCHOGSMORSmCl8fvzHevV40EwB_RRPq0?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/NngKK0feE_dV3KssZlwVQrDMQ-OKy032THblts-9vuApudwntB0vOLn6VtxQ4es7D-RZIAo9YtqrXE-hsoGNy8gckpBIe9XiVBQb3pUNqYv1DOgSCz1jU0c9tBDZRgqhexpKHXT9CNh2u2tMQQOgwUbuDvF6_jQdYsC71Vp8sdghqp7ByYyH6JFZVKg0jJfQ?purpose=fullsize)](https://images.openai.com/static-rsc-4/NngKK0feE_dV3KssZlwVQrDMQ-OKy032THblts-9vuApudwntB0vOLn6VtxQ4es7D-RZIAo9YtqrXE-hsoGNy8gckpBIe9XiVBQb3pUNqYv1DOgSCz1jU0c9tBDZRgqhexpKHXT9CNh2u2tMQQOgwUbuDvF6_jQdYsC71Vp8sdghqp7ByYyH6JFZVKg0jJfQ?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/fBe66pqEJ2_dkPZRFyS_kXpwf6CeeUhqphdG4XpDrRYPJK4YOj6aymAjy2-K-NB6BusXJ62tRgATcy1FNG_ziir1qQMUaH9BFpch-X3NfiQlhBqedeFayUq3sIBIS5UL90HB3I7zOKbVioReuS7xx0bg7poSV-G5iVtzKiF6NZTaQE-1Hno2C6bPZgRMsffQ?purpose=fullsize)](https://images.openai.com/static-rsc-4/fBe66pqEJ2_dkPZRFyS_kXpwf6CeeUhqphdG4XpDrRYPJK4YOj6aymAjy2-K-NB6BusXJ62tRgATcy1FNG_ziir1qQMUaH9BFpch-X3NfiQlhBqedeFayUq3sIBIS5UL90HB3I7zOKbVioReuS7xx0bg7poSV-G5iVtzKiF6NZTaQE-1Hno2C6bPZgRMsffQ?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/-giyms3ZBN-J_AllYHWQTFMYgm2vQ6MCmas3TrUIjR3DUVZ-jAZvxkMtH8hjuLmedoMdcwZAt6PVqOowihROUPLYgF2LjWV3z1Mmq-1MNO5irsxTMPEqywkWCDKsGDbLPguXuC1nDzEXGoHCT54ErYMLILPd1oO1XAk1iZuCj-MjQH0kZKL0GIyziUysslls?purpose=fullsize)](https://images.openai.com/static-rsc-4/-giyms3ZBN-J_AllYHWQTFMYgm2vQ6MCmas3TrUIjR3DUVZ-jAZvxkMtH8hjuLmedoMdcwZAt6PVqOowihROUPLYgF2LjWV3z1Mmq-1MNO5irsxTMPEqywkWCDKsGDbLPguXuC1nDzEXGoHCT54ErYMLILPd1oO1XAk1iZuCj-MjQH0kZKL0GIyziUysslls?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/VuU1LbkaNOZzt4jszIRh4Eei1BbPJb4AHDBkWSSvRfT-XpTXw6G1QT1T-hKX2ZSrYxKUwMBUCXdDiFBL9ETQxdvIVQ1yPr0AVwNlcEgK1VO8Ro9qsrM3KHq35XEcfr02YkwaooDU3kBB9QrFd__u4YyfGsPN-v4xClmcxN_r068J-MvI5M09PC-Zh8iQzp1S?purpose=fullsize)](https://images.openai.com/static-rsc-4/VuU1LbkaNOZzt4jszIRh4Eei1BbPJb4AHDBkWSSvRfT-XpTXw6G1QT1T-hKX2ZSrYxKUwMBUCXdDiFBL9ETQxdvIVQ1yPr0AVwNlcEgK1VO8Ro9qsrM3KHq35XEcfr02YkwaooDU3kBB9QrFd__u4YyfGsPN-v4xClmcxN_r068J-MvI5M09PC-Zh8iQzp1S?purpose=fullsize)
O **Docker** é uma plataforma utilizada para empacotar e executar aplicações dentro de **containers**.
Um container reúne:
- Código da aplicação
- Dependências
- Bibliotecas
- Configurações necessárias para execução
A principal vantagem é garantir que a aplicação tenha um ambiente consistente em diferentes máquinas.
### Container vs Máquina Virtual
Uma máquina virtual normalmente possui:
```
Servidor físico
   └── Hypervisor
        ├── VM 1 → Sistema Operacional → Aplicação
        └── VM 2 → Sistema Operacional → Aplicação
```
Containers compartilham o kernel do sistema operacional:
```
Servidor
   └── Docker
        ├── Container → Aplicação
        ├── Container → Aplicação
        └── Container → Aplicação
```
Por isso, containers geralmente são:
- Mais leves
- Mais rápidos para iniciar
- Mais eficientes em recursos
- Muito úteis para microsserviços
### Docker Image
Uma **Docker Image** é um pacote imutável que contém tudo o que é necessário para criar um container.
Exemplo:
```
Java Application
      +
JDK
      +
Dependências
      +
Configurações
      ↓
Docker Image
      ↓
Container
```
Uma imagem pode ser usada para criar vários containers.
---
# 2. Amazon ECS
O **Amazon ECS (Elastic Container Service)** é o serviço da AWS utilizado para **executar e gerenciar containers Docker**.
A ideia principal é:
```
Docker Image
      ↓
ECS
      ↓
Containers em execução
```
O ECS elimina a necessidade de você gerenciar manualmente diversos aspectos da execução dos containers.
---
# 3. ECS Cluster
Um **ECS Cluster** é um agrupamento lógico de recursos onde os containers podem ser executados.
Por exemplo:
```
ECS Cluster
│
├── Service: API
│     ├── Container
│     ├── Container
│     └── Container
│
└── Service: Worker
      ├── Container
      └── Container
```
O cluster pode utilizar diferentes formas de infraestrutura para executar os containers.
As duas principais são:
- **ECS com EC2**
- **ECS com Fargate**
---
# 4. ECS com EC2
Nesse modelo, você é responsável pelas instâncias EC2 que executam os containers.
```
ECS
 │
 └── EC2
      ├── Container
      ├── Container
      └── Container
```
Você precisa administrar:
- Instâncias EC2
- Capacidade computacional
- Atualizações
- Sistema operacional
- Escalabilidade das instâncias
A vantagem é ter mais controle sobre a infraestrutura.
---
# 5. ECS com Fargate
O **AWS Fargate** permite executar containers sem precisar administrar servidores EC2.
```
ECS
 │
 └── Fargate
      ├── Container
      ├── Container
      └── Container
```
A AWS cuida da infraestrutura subjacente.
Você se concentra principalmente em:
- Container
- CPU
- Memória
- Rede
- Configurações da aplicação
Essa é uma abordagem **serverless para containers**.
### ECS EC2 vs Fargate
|ECS com EC2|ECS com Fargate|
|---|---|
|Você gerencia EC2|AWS gerencia servidores|
|Mais controle|Menos gerenciamento|
|Precisa administrar capacidade|Capacidade gerenciada pela AWS|
|Pode ser mais complexo|Mais simples operacionalmente|
|Pode ser interessante para cargas específicas|Excelente para aplicações containerizadas sem gestão de servidores|
---
# 6. ECS Task Definition
A **Task Definition** define como um container deve ser executado no ECS.
Ela funciona como uma espécie de "receita" do container.
Pode especificar:
- Imagem Docker
- CPU
- Memória
- Portas
- Variáveis de ambiente
- IAM Role
- Configurações de rede
- Volumes
- Logs
Exemplo conceitual:
```
Task Definition
Container:
    Image: minha-api:v1
    CPU: 512
    Memory: 1024 MB
    Port: 8080
```
A partir dessa definição, o ECS pode executar uma ou mais **Tasks**.
---
# 7. ECS Task
Uma **Task** é uma execução concreta de uma Task Definition.
Por exemplo:
```
Task Definition
      ↓
     ECS
      ↓
Task 1
Task 2
Task 3
```
Se você configurar o serviço para manter 3 Tasks, o ECS tentará manter 3 instâncias da aplicação em execução.
---
# 8. ECS Service
O **ECS Service** é responsável por manter uma quantidade desejada de Tasks em execução.
Por exemplo:
```
Desired Count = 3
ECS Service
    │
    ├── Task 1
    ├── Task 2
    └── Task 3
```
Se uma Task falhar:
```
Task 1 → falhou
ECS
 ↓
detecta problema
 ↓
cria nova Task
 ↓
Task 4
```
O objetivo é manter a quantidade desejada de Tasks disponíveis.
Isso é especialmente importante para aplicações de alta disponibilidade.
---
# 9. ECS e Load Balancer
O ECS pode trabalhar em conjunto com o **Elastic Load Balancing**, principalmente o **Application Load Balancer (ALB)**.
Uma arquitetura comum:
```
Usuário
   ↓
ALB
   ↓
Target Group
   ↓
ECS Service
   ↓
┌───────────────┐
│ Task 1        │
│ Container     │
└───────────────┘
┌───────────────┐
│ Task 2        │
│ Container     │
└───────────────┘
┌───────────────┐
│ Task 3        │
│ Container     │
└───────────────┘
```
O ALB distribui as requisições entre as Tasks disponíveis.
Isso permite:
- Alta disponibilidade
- Distribuição de tráfego
- Health checks
- Escalabilidade horizontal
---
# 10. ECS Auto Scaling
O ECS pode aumentar ou diminuir automaticamente a quantidade de Tasks.
Imagine:
```
Pouco tráfego
↓
2 Tasks
Muito tráfego
↓
5 Tasks
```
Quando a demanda diminui:
```
5 Tasks
↓
Demanda diminui
↓
2 Tasks
```
O objetivo é adaptar a capacidade à demanda.
### Target Tracking
Uma estratégia comum é definir uma métrica-alvo.
Por exemplo:
```
CPU média desejada = 50%
```
Se a utilização aumentar significativamente:
```
CPU = 80%
↓
ECS aumenta Tasks
↓
CPU média diminui
```
Se a utilização cair:
```
CPU = 20%
↓
ECS reduz Tasks
```
---
# 11. ECS — Arquitetura típica
Uma arquitetura bastante comum é:
```
                    Internet
                       │
                       ↓
                      ALB
                       │
                 Target Group
                       │
                       ↓
                  ECS Service
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
       Task 1       Task 2       Task 3
          │            │            │
          └────────────┼────────────┘
                       ↓
                  Application
```
Por trás disso, podemos ter:
```
ECS
 ├── Fargate
 │
 ├── ECR
 │
 ├── ALB
 │
 ├── CloudWatch
 │
 └── IAM
```
---
# 12. Amazon ECR
O **Amazon ECR (Elastic Container Registry)** é o serviço da AWS utilizado para **armazenar Docker Images**.
Ele funciona como um registry de containers.
Podemos pensar:
```
Docker Image
      ↓
Amazon ECR
      ↓
ECS / EKS
      ↓
Container
```
Por exemplo, você desenvolve uma aplicação Java:
```
Spring Boot
    ↓
Dockerfile
    ↓
Docker Image
    ↓
ECR
    ↓
ECS
    ↓
Container executando
```
O ECR é integrado aos serviços da AWS e pode armazenar imagens privadas.
---
# 13. ECR Repository
Dentro do ECR, você possui **repositories** para armazenar imagens.
Exemplo:
```
ECR
│
└── Repository: minha-api
      │
      ├── minha-api:v1
      ├── minha-api:v2
      └── minha-api:v3
```
Isso permite versionar diferentes versões da aplicação.
---
# 14. Amazon EKS
[![](https://images.openai.com/static-rsc-4/DwBhoHJLM-M-xqD2bJgRAOSxlWWRyX5giERpOM_CKdR5iBLXpvjEad7VNv3zJJuDy2R_4r0aSgNbsUSwSSUX8BG0-wGcfdcsCIMESvmmDFh8MgLpmJ02bMOjwspDDaZS62dTz_mPE0xGntA7D6F0Rf9HvyoTo1qmTMyAWsskAQ3DNkVuKlc2TqwSfJpfl_Ea?purpose=fullsize)](https://images.openai.com/static-rsc-4/DwBhoHJLM-M-xqD2bJgRAOSxlWWRyX5giERpOM_CKdR5iBLXpvjEad7VNv3zJJuDy2R_4r0aSgNbsUSwSSUX8BG0-wGcfdcsCIMESvmmDFh8MgLpmJ02bMOjwspDDaZS62dTz_mPE0xGntA7D6F0Rf9HvyoTo1qmTMyAWsskAQ3DNkVuKlc2TqwSfJpfl_Ea?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/qqbwQAzIgQKbEqzLyrninLhakv-he-CB6DK0qy-VV-IaaKje7SB_C5SVSFFPTox87FFomH1On9cUEjC8cWhIChT3JccywhZjVksYkPWxLgCULEzKtcpQ-LevgwY81woVJ0TCkO26cQGz8xGuMwScS8HDy2uPahjU5Z8afo1Arut5yS3lC5IpnV3USw07qJP3?purpose=fullsize)](https://images.openai.com/static-rsc-4/qqbwQAzIgQKbEqzLyrninLhakv-he-CB6DK0qy-VV-IaaKje7SB_C5SVSFFPTox87FFomH1On9cUEjC8cWhIChT3JccywhZjVksYkPWxLgCULEzKtcpQ-LevgwY81woVJ0TCkO26cQGz8xGuMwScS8HDy2uPahjU5Z8afo1Arut5yS3lC5IpnV3USw07qJP3?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/j707bhvXH3oHCqlsIqfWuGk09Nuwg7sEIJVBZlHODBhBQU0IdjDH_kSxrvIklE9lBrbxH7ubFSMG3ukjQUS2Qa9GSD4G5DbmP19w7Y_UasddKEAwpp4YO38xgXFGSZRimjsiE3m4veUGLVBGI6cBzHuiY4gYkfccQnWz2IMK6J0Ntuw_V5tFeBJc-ww-5xZQ?purpose=fullsize)](https://images.openai.com/static-rsc-4/j707bhvXH3oHCqlsIqfWuGk09Nuwg7sEIJVBZlHODBhBQU0IdjDH_kSxrvIklE9lBrbxH7ubFSMG3ukjQUS2Qa9GSD4G5DbmP19w7Y_UasddKEAwpp4YO38xgXFGSZRimjsiE3m4veUGLVBGI6cBzHuiY4gYkfccQnWz2IMK6J0Ntuw_V5tFeBJc-ww-5xZQ?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/2RDtPKvAvBxouZvIAaiONR7b-b-XxDoZRO0Kgz71cdfDoPfBlaHLZKhdVOd9ERMpHqnCN0llBMyK_ns_lCgs0fUGSJL0Ao1s0Q2EkPAeoAADkqGdjVi-CyWMeiXRmGd5QPv1v9KfVy7kn5FIzPt2VP0p7twb0oicaFmuk-pZlGb1mGEzmAmyANif7p2V7of0?purpose=fullsize)](https://images.openai.com/static-rsc-4/2RDtPKvAvBxouZvIAaiONR7b-b-XxDoZRO0Kgz71cdfDoPfBlaHLZKhdVOd9ERMpHqnCN0llBMyK_ns_lCgs0fUGSJL0Ao1s0Q2EkPAeoAADkqGdjVi-CyWMeiXRmGd5QPv1v9KfVy7kn5FIzPt2VP0p7twb0oicaFmuk-pZlGb1mGEzmAmyANif7p2V7of0?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/15je6oUCA86YkDskdFjAcFNBM0d1ZrnfT5MCPplkkUIIJ3Cte9AbM1Z98NX6ZyS_YliVKyIP2tdsi6cZu3-n11uE5X3zilcEtjHEE8o24H8QFTX5K4RA1QK-kSCxiAEKbGwwSMjRqhYLfzLaffF9amt4n5gWDJ9LlBVLMqI68ldZLUIDpsKQ0tk3qDtR0mNo?purpose=fullsize)](https://images.openai.com/static-rsc-4/15je6oUCA86YkDskdFjAcFNBM0d1ZrnfT5MCPplkkUIIJ3Cte9AbM1Z98NX6ZyS_YliVKyIP2tdsi6cZu3-n11uE5X3zilcEtjHEE8o24H8QFTX5K4RA1QK-kSCxiAEKbGwwSMjRqhYLfzLaffF9amt4n5gWDJ9LlBVLMqI68ldZLUIDpsKQ0tk3qDtR0mNo?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/XmdxHYZFsYmSundw7DZtXol9dPViakOyDL6IpzQrjVpsrfG4MYDTDcAn2aup5yA6mR1b0C0xvLtXm4DvVmvPvvKnu5gx57JOMRaqMd4NpeQ_kJ4S1c0dKveHXqC_SmRPPvuxvQshqLYBYewAe3gxG3OrLHnfZlNRa4F0BYjOXzirgHO_DSgK335suhKE78Pg?purpose=fullsize)](https://images.openai.com/static-rsc-4/XmdxHYZFsYmSundw7DZtXol9dPViakOyDL6IpzQrjVpsrfG4MYDTDcAn2aup5yA6mR1b0C0xvLtXm4DvVmvPvvKnu5gx57JOMRaqMd4NpeQ_kJ4S1c0dKveHXqC_SmRPPvuxvQshqLYBYewAe3gxG3OrLHnfZlNRa4F0BYjOXzirgHO_DSgK335suhKE78Pg?purpose=fullsize)
O **Amazon EKS (Elastic Kubernetes Service)** é o serviço da AWS para executar **Kubernetes**.
Aqui existe uma diferença importante:
```
ECS → serviço de containers próprio da AWS
EKS → Kubernetes gerenciado pela AWS
```
Kubernetes é uma plataforma de **orquestração de containers**.
Ele pode administrar:
- Containers
- Pods
- Deployments
- Services
- Networking
- Scaling
- Health checks
- Rollouts
- Recuperação de workloads
---
# 15. Kubernetes
O Kubernetes organiza aplicações containerizadas dentro de um **cluster**.
Uma representação simplificada:
```
Kubernetes Cluster
│
├── Node
│    ├── Pod
│    │    └── Container
│    │
│    └── Pod
│         └── Container
│
└── Node
     ├── Pod
     │    └── Container
     │
     └── Pod
          └── Container
```
### Pod
O **Pod** é a menor unidade implantável do Kubernetes.
Normalmente, um Pod contém um container da aplicação, embora possa conter mais de um container.
```
Pod
 └── Container
      └── Aplicação
```
---
# 16. EKS vs ECS
Essa é uma diferença muito importante para a prova SAA:
|ECS|EKS|
|---|---|
|Serviço de containers da AWS|Kubernetes gerenciado|
|Tecnologia própria da AWS|Kubernetes|
|Mais simples para workloads AWS|Mais flexível/ecossistema Kubernetes|
|Integração muito forte com AWS|Compatível com ferramentas Kubernetes|
|Menor complexidade operacional|Maior complexidade|
|Pode utilizar Fargate|Pode utilizar Fargate|
Uma maneira simples de memorizar:
**ECS = AWS Container Orchestration**
**EKS = AWS Kubernetes**
---
# 17. ECS vs EKS vs ECR
Não confunda esses três serviços:
```
                 ECR
                  │
             Armazena
           Docker Images
                  │
        ┌─────────┴─────────┐
        ↓                   ↓
       ECS                  EKS
        │                   │
   Executa containers   Executa containers
```
### ECR
Responsável por **armazenar imagens**.
### ECS
Responsável por **orquestrar/executar containers** usando o serviço de containers da AWS.
### EKS
Responsável por **executar Kubernetes na AWS**.
---
# 18. Arquitetura completa
Imagine uma aplicação Spring Boot containerizada:
```
Desenvolvedor
     │
     ↓
Dockerfile
     │
     ↓
Docker Image
     │
     ↓
Amazon ECR
     │
     ↓
Amazon ECS
     │
     ↓
ECS Service
     │
     ↓
Fargate
     │
     ├── Task 1
     ├── Task 2
     └── Task 3
     │
     ↓
Application Load Balancer
     │
     ↓
Usuários
```
O fluxo seria:
1. Você desenvolve a aplicação.
2. Cria uma Docker Image.
3. Envia a imagem para o **ECR**.
4. O **ECS** utiliza essa imagem.
5. O ECS executa Tasks.
6. O **Fargate** fornece a infraestrutura para executar essas Tasks.
7. O **ALB** distribui o tráfego.
8. O ECS Auto Scaling aumenta ou reduz o número de Tasks conforme a demanda.
---
# 19. Conceitos que você precisa memorizar para a SAA
|Conceito|O que significa|
|---|---|
|**Docker**|Tecnologia para criar e executar containers|
|**Container**|Ambiente isolado onde a aplicação é executada|
|**Docker Image**|Pacote utilizado para criar containers|
|**ECR**|Armazena Docker Images|
|**ECS**|Serviço AWS para orquestração de containers|
|**ECS Cluster**|Agrupamento lógico de recursos para executar Tasks|
|**Task Definition**|Define como uma Task deve ser executada|
|**Task**|Execução de uma Task Definition|
|**ECS Service**|Mantém Tasks desejadas em execução|
|**Fargate**|Executa containers sem você gerenciar servidores|
|**ECS Auto Scaling**|Ajusta automaticamente a quantidade de Tasks|
|**EKS**|Kubernetes gerenciado pela AWS|
|**Pod**|Unidade básica de execução no Kubernetes|
|**ALB + ECS**|Distribui tráfego entre Tasks|
## Resumo mental
Para guardar tudo de forma simples:
```
Docker
   ↓
Cria a imagem
ECR
   ↓
Guarda a imagem
ECS / EKS
   ↓
Orquestra os containers
Fargate
   ↓
Executa containers sem gerenciar servidores
ALB
   ↓
Distribui o tráfego
Auto Scaling
   ↓
Aumenta/diminui containers conforme demanda
```
A principal distinção para sua prova é: **ECR guarda as imagens; ECS e EKS executam/orquestram containers; Fargate fornece uma forma serverless de executar os containers.**