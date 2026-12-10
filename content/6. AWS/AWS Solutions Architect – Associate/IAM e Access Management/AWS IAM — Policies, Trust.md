## 1. O que é uma IAM Policy?
Uma **IAM Policy** é um documento JSON que define regras de acesso dentro do AWS Identity and Access Management (IAM).
De forma simplificada:
```
IAM Policy
     |
     ↓
Documento JSON
     |
     ├── Allow
     ├── Deny
     ├── Actions
     └── Resources
```
Uma policy pode determinar, por exemplo:
```
"Este usuário pode ler objetos do S3."
"Esta Role pode executar determinadas ações no EC2."
"Esta identidade não pode excluir recursos."
```
Quando falamos genericamente em **IAM Policy**, normalmente estamos falando de uma política de permissões. Porém, tecnicamente, o IAM também utiliza **Trust Policies**, que têm uma finalidade diferente.
---
# 2. Permission Policy
A **Permission Policy** responde à pergunta:

> **O que essa identidade pode fazer?**
Ela define quais ações podem ser executadas e sobre quais recursos.
Exemplo:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:GetObject",
        "s3:ListBucket"
      ],
      "Resource": "*"
    }
  ]
}
```
Nesse exemplo:
```
Effect
  ↓
Allow
Action
  ↓
s3:GetObject
s3:ListBucket
Resource
  ↓
*
```
A interpretação é:

> Permitir que a identidade execute `s3:GetObject` e `s3:ListBucket` nos recursos especificados.
Permission Policies podem estar associadas a:
- IAM Users
- IAM Groups
- IAM Roles
---
# 3. Trust Policy
A **Trust Policy** responde a uma pergunta diferente:

> **Quem pode assumir esta Role?**
Ela é associada a uma **IAM Role**.
Por exemplo:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "ec2.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```
A interpretação é:

> Permitir que o serviço EC2 assuma essa Role.
Perceba que essa policy **não concede acesso ao S3**.
Ela simplesmente estabelece uma relação de confiança:
```
EC2
  |
  | Pode assumir?
  ↓
IAM Role
  |
  ↓
Trust Policy
  |
  └── Sim, EC2 pode assumir
```
---
# 4. Trust Policy x Permission Policy
Essa é uma das diferenças mais importantes do IAM:
|Policy|Pergunta|Exemplo|
|---|---|---|
|**Trust Policy**|Quem pode assumir a Role?|EC2|
|**Permission Policy**|O que a identidade pode fazer?|`s3:GetObject`|
Uma forma fácil de memorizar:
```
TRUST POLICY
     ↓
"QUEM?"
PERMISSION POLICY
     ↓
"O QUÊ?"
```
Ou:

> **Trust = quem pode entrar?**

> **Permission = o que pode fazer depois de entrar?**
---
# 5. Exemplo completo: EC2 acessando S3
Imagine uma Role chamada:
```
EC2-S3-Role
```
Ela possui:
```
EC2-S3-Role
│
├── Trust Policy
│     └── EC2 pode assumir a Role
│
└── Permission Policy
      ├── s3:ListBucket
      └── s3:GetObject
```
O fluxo seria:
```
EC2
 │
 │ 1. Assume Role
 ↓
EC2-S3-Role
 │
 │ 2. Trust Policy
 │
 │    "EC2 pode assumir"
 ↓
Role assumida
 │
 │ 3. Permission Policy
 │
 │    "Pode acessar S3"
 ↓
S3 Bucket
```
Portanto, existem duas etapas diferentes:
### Etapa 1 — Trust
```
EC2 → IAM Role
```
A Trust Policy permite que a EC2 assuma a Role.
### Etapa 2 — Permission
```
IAM Role → S3
```
A Permission Policy permite que a Role execute determinadas ações no S3.
---
# 6. Estrutura de uma Permission Policy
Uma policy IAM geralmente possui quatro elementos importantes:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::meu-bucket/*"
    }
  ]
}
```
## Version
```json
"Version": "2012-10-17"
```
Define a versão da linguagem utilizada para escrever a policy.
---
## Effect
```json
"Effect": "Allow"
```
Define se a ação será permitida ou negada.
Os valores principais são:
```
Allow
Deny
```
---
## Action
```json
"Action": "s3:GetObject"
```
Define qual ação está sendo permitida ou negada.
Exemplos:
```
s3:GetObject
s3:PutObject
s3:DeleteObject
ec2:RunInstances
dynamodb:PutItem
```
Também podemos utilizar:
```json
"Action": "s3:*"
```
que representa várias ações do S3.
---
## Resource
```json
"Resource": "arn:aws:s3:::meu-bucket/*"
```
Define sobre qual recurso a policy se aplica.
Por exemplo:
```
arn:aws:s3:::meu-bucket
```
representa o bucket.
Enquanto:
```
arn:aws:s3:::meu-bucket/*
```
representa os objetos dentro do bucket.
Essa diferença é importante.
Por exemplo:
```
s3:ListBucket
        ↓
arn:aws:s3:::meu-bucket
```
Enquanto:
```
s3:GetObject
        ↓
arn:aws:s3:::meu-bucket/*
```
---
# 7. AWS Managed Policies
A AWS fornece várias **AWS Managed Policies** prontas.
Em vez de criar manualmente uma Permission Policy, podemos utilizar uma política gerenciada pela AWS.
Exemplos conhecidos:
```
AdministratorAccess
PowerUserAccess
ReadOnlyAccess
AWSLambdaBasicExecutionRole
```
Essas policies também são baseadas em documentos JSON.
Por exemplo, uma policy de execução básica do Lambda pode conceder permissões relacionadas ao CloudWatch Logs:
```
AWSLambdaBasicExecutionRole
        |
        ↓
Permission Policy
        |
        ├── logs:CreateLogGroup
        ├── logs:CreateLogStream
        └── logs:PutLogEvents
```
O ponto importante é:

> **Uma AWS Managed Policy não é algo diferente de uma policy JSON em termos de estrutura. Ela é uma policy gerenciada pela AWS que você pode associar às identidades.**
---
# 8. Managed Policy x Inline Policy
As Permission Policies podem ser gerenciadas de diferentes formas.
## AWS Managed Policy
Criada e mantida pela AWS.
```
AWS
 ↓
Cria e atualiza a Policy
 ↓
Você associa à identidade
```
Exemplo:
```
AdministratorAccess
```
---
## Customer Managed Policy
Criada e administrada pelo próprio cliente.
```
Você
 ↓
Cria a Policy
 ↓
Define o JSON
 ↓
Associa a User/Group/Role
```
É útil quando você precisa de permissões específicas para sua organização.
---
## Inline Policy
É uma policy diretamente incorporada a uma única identidade.
```
IAM Role
   |
   └── Inline Policy
```
Diferentemente de uma managed policy, ela não é uma policy independente que pode ser reutilizada livremente em várias identidades.
---
# 9. Visão geral
Podemos organizar tudo assim:
```
                    IAM
                     |
              ┌──────┴──────┐
              ↓             ↓
          IAM Policy     Trust Policy
              |
       Permission Policy
              |
      ┌───────┼────────┐
      ↓       ↓        ↓
     AWS   Customer   Inline
   Managed Managed    Policy
```
Para uma Role:
```
                    IAM Role
                       |
             ┌─────────┴─────────┐
             ↓                   ↓
       Trust Policy        Permission Policies
             |                   |
             ↓                   ↓
       QUEM pode              O QUE pode
       assumir?               fazer?
             |                   |
             ↓                   ↓
            EC2                 S3
```
---
# 10. Exemplo final
Imagine:
```
IAM Role: EC2-S3-Role
```
### Trust Policy
```json
{
  "Effect": "Allow",
  "Principal": {
    "Service": "ec2.amazonaws.com"
  },
  "Action": "sts:AssumeRole"
}
```
Significa:
```
EC2
 ↓
Pode assumir
 ↓
EC2-S3-Role
```
### Permission Policy
```json
{
  "Effect": "Allow",
  "Action": [
    "s3:ListBucket",
    "s3:GetObject"
  ],
  "Resource": "*"
}
```
Significa:
```
Depois de assumir a Role:
EC2
 ↓
EC2-S3-Role
 ↓
Pode executar ações no S3
```
As duas policies trabalham juntas:
```
                 EC2
                  |
                  | Quem pode assumir?
                  ↓
             Trust Policy
                  |
                  ↓
            IAM Role
                  |
                  | O que pode fazer?
                  ↓
          Permission Policy
                  |
                  ↓
                 S3
```
---
# 11. Não confunda com Bucket Policy
Existe ainda outro conceito importante:
**S3 Bucket Policy**
Ela é uma **Resource-based Policy** associada diretamente ao bucket.
Temos então:
```
Identity-based Policy
        ↓
Permission Policy
        ↓
"Esta identidade pode fazer X"
```
e:
```
Resource-based Policy
        ↓
Bucket Policy
        ↓
"Este recurso permite acesso para Y"
```
Exemplo:
```
IAM Role
   |
   | Identity-based Policy
   ↓
Pode executar s3:GetObject
```
Enquanto:
```
S3 Bucket
   |
   | Bucket Policy
   ↓
Permite acesso à determinada Role
```
Essas policies podem trabalhar juntas na avaliação das permissões do IAM.
---
# 12. Resumo para a AWS SAA
Memorize esta estrutura:
```
IAM POLICY
     |
     ├── Permission Policy
     |       ↓
     |   "O que pode fazer?"
     |
     └── Trust Policy
             ↓
         "Quem pode assumir?"
```
Para uma Role:
```
IAM Role
│
├── Trust Policy
│     └── Define quem pode assumir
│
└── Permission Policies
      └── Definem o que a Role pode fazer
```
E para lembrar dos principais componentes de uma Permission Policy:
```
Effect
   ↓
Allow / Deny
Action
   ↓
O que pode fazer?
Resource
   ↓
Em qual recurso?
Principal
   ↓
Quem?
```
Importante: `**Principal**` **é especialmente relevante em resource-based policies e Trust Policies.** Em uma identity-based permission policy comum, como uma policy anexada a um User, Group ou Role, normalmente não se especifica `Principal`.
## Regra de ouro

> **Trust Policy: QUEM pode assumir a Role?**

> **Permission Policy: O QUE a identidade pode fazer?**

> **Resource Policy: QUEM pode acessar este recurso?**