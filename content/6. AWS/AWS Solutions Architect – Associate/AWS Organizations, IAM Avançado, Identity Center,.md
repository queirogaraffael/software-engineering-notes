## 1. AWS Organizations
O **AWS Organizations** permite gerenciar várias contas AWS de forma centralizada.
Em vez de administrar cada conta AWS individualmente, você pode criar uma organização e controlar configurações, políticas, custos e segurança de várias contas a partir de um único local.
### Estrutura básica
Uma organização normalmente possui:
- **Management Account**: conta principal responsável pelo gerenciamento da organização.
- **Member Accounts**: contas AWS pertencentes à organização.
- **Organizational Units (OUs)**: grupos usados para organizar as contas.
- **Service Control Policies (SCPs)**: políticas que definem quais ações podem ou não ser executadas nas contas.
Exemplo:
```
AWS Organization
│
├── Management Account
│
├── OU: Production
│   ├── Account: Production App
│   └── Account: Production Database
│
├── OU: Development
│   ├── Account: Dev
│   └── Account: Test
│
└── OU: Security
    └── Account: Security
```
### Por que usar várias contas?
Separar ambientes em diferentes contas pode melhorar:
- Segurança
- Isolamento
- Controle de custos
- Auditoria
- Gerenciamento de permissões
- Organização dos ambientes
Por exemplo:
```
Production Account
Development Account
Security Account
Logging Account
```
Isso reduz o impacto caso uma conta seja comprometida.
---
# 2. Organizational Units (OUs)
As **OUs** permitem agrupar contas AWS de acordo com alguma característica.
Exemplo:
```
Organization
│
├── Production OU
│   ├── Account A
│   └── Account B
│
└── Development OU
    ├── Account C
    └── Account D
```
Uma OU pode receber políticas que serão aplicadas às contas dentro dela.
Isso facilita o gerenciamento em larga escala.
---
# 3. Service Control Policies (SCPs)
As **SCPs** são um dos conceitos mais importantes do AWS Organizations.
Uma SCP define o **limite máximo de permissões** que uma conta pode possuir.
Ela **não concede permissões**.
Por exemplo, podemos criar uma SCP dizendo:
```
Deny:
ec2:TerminateInstances
```
Mesmo que um usuário tenha uma política IAM permitindo:
```
Allow:
ec2:TerminateInstances
```
a ação continuará sendo negada se a SCP impedir essa operação.
### Regra importante
```
SCP = Permission Guardrail
IAM Policy = Permission Grant
```
A SCP estabelece o que é possível fazer.
A política IAM determina o que o usuário, grupo ou role pode fazer dentro desse limite.
### Exemplo
```
SCP
└── Não pode usar determinada região
IAM
└── Pode criar EC2
```
Resultado:
O usuário pode criar EC2, mas não na região bloqueada pela SCP.
### SCP não é aplicada à Management Account
Um detalhe importante para provas:
**SCPs não restringem a Management Account da organização.**
Elas são aplicadas às member accounts.
---
# 4. AWS Organizations Tag Policies
As **Tag Policies** permitem padronizar o uso de tags dentro da organização.
Tags são pares:
```
Key = Environment
Value = Production
```
Exemplo:
```
Environment = Production
Project = ECommerce
Owner = Raffael
```
As Tag Policies ajudam a estabelecer padrões para essas tags.
Por exemplo, uma organização pode definir que a tag:
```
Environment
```
deve utilizar valores padronizados como:
```
Production
Development
Testing
```
### Por que usar Tag Policies?
Tags são importantes para:
- Organização
- Controle de custos
- Identificação de recursos
- Automação
- Governança
### Atenção
**Tag Policy não é a mesma coisa que SCP.**
```
SCP
→ Controla permissões e ações
Tag Policy
→ Padroniza tags
```
---
# 5. IAM Advanced Policies
As políticas IAM são documentos JSON que definem permissões.
Uma política básica possui elementos como:
```
Effect
Action
Resource
Condition
```
Exemplo conceitual:
```
Effect: Allow
Action: s3:GetObject
Resource: determinado bucket
```
Isso significa que uma identidade pode realizar uma determinada ação em determinado recurso.
---
## Effect
Pode ser:
```
Allow
Deny
```
### Allow
Permite uma ação.
### Deny
Bloqueia uma ação.
Uma regra importante do IAM é:
**Deny explícito sempre vence Allow.**
---
# 6. Condition
O elemento `Condition` permite tornar uma política mais específica.
Por exemplo:
```
Permitir acesso somente se:
aws:MultiFactorAuthPresent = true
```
Ou:
```
Permitir acesso somente de determinado IP
```
Ou:
```
Permitir acesso somente em determinada região
```
As Conditions são extremamente importantes para criar políticas mais restritivas.
---
# 7. Resource-based Policies
Uma **Resource-based Policy** é uma política anexada diretamente a um recurso.
Exemplos comuns:
- S3 Bucket Policy
- SQS Queue Policy
- SNS Topic Policy
- KMS Key Policy
Em vez de dizer:
```
"Este usuário pode acessar o recurso"
```
a política pode dizer:
```
"Este recurso permite acesso a esta identidade"
```
---
# 8. Identity-based Policy vs Resource-based Policy
Essa diferença é muito importante.
### Identity-based Policy
É anexada a uma identidade:
```
User
Group
Role
```
Exemplo:
```
IAM User
    ↓
IAM Policy
    ↓
s3:GetObject
```
### Resource-based Policy
É anexada ao recurso:
```
S3 Bucket
    ↓
Bucket Policy
    ↓
Permite acesso a determinada identidade
```
### Resumo
```
Identity-based
→ Quem pode fazer algo?
Resource-based
→ O recurso permite que quem faça algo?
```
---
# 9. Resource-based Policies vs IAM Roles
Esse é um conceito importante para entender acesso entre contas AWS.
Imagine:
```
Account A
    │
    │ precisa acessar
    ↓
Account B
    │
    └── S3 Bucket
```
Existem diferentes maneiras de permitir esse acesso.
Uma abordagem é utilizar uma **IAM Role** na Account B e permitir que uma identidade da Account A faça `AssumeRole`.
```
Account A
User
  ↓
AssumeRole
  ↓
Account B
IAM Role
  ↓
S3
```
Outra possibilidade é utilizar uma **resource-based policy** no próprio recurso.
Por exemplo:
```
Account B
S3 Bucket
   ↓
Bucket Policy
   ↓
Permite Account A
```
### Ponto importante
Nem todos os serviços AWS suportam resource-based policies da mesma maneira.
Por isso, é importante conhecer a documentação do serviço específico.
---
# 10. IAM Policy Evaluation Logic
O IAM possui uma lógica específica para decidir se uma ação será permitida.
A ideia principal é:
```
Default = Deny
```
Ou seja, por padrão, uma ação não é permitida.
Para uma ação ser executada, é necessário existir um `Allow` aplicável.
Porém:
```
Explicit Deny
        ↓
sempre vence
        ↓
Allow
```
### Exemplo
Imagine:
```
Policy A:
Allow s3:GetObject
Policy B:
Deny s3:GetObject
```
Resultado:
```
DENY
```
O `Deny` explícito vence o `Allow`.
---
# 11. Tipos de políticas que influenciam a decisão
A decisão de autorização pode envolver vários níveis de políticas.
Entre os principais:
- Identity-based policies
- Resource-based policies
- SCPs
- Permission boundaries
- Session policies
Uma forma simplificada de pensar:
```
Existe Allow?
       ↓
      Sim
       ↓
Existe Explicit Deny?
       ↓
      Sim
       ↓
     DENY
```
E mesmo que exista um `Allow` em uma política IAM, uma SCP pode impedir a ação.
---
# 12. Permission Boundaries
**Permission Boundary** é um limite máximo de permissões que uma IAM User ou IAM Role pode receber.
Ela não concede permissões por si só.
Imagine:
```
IAM Policy
→ Permite S3, EC2 e DynamoDB
Permission Boundary
→ Permite no máximo S3 e EC2
```
O resultado é que a identidade não pode utilizar DynamoDB, mesmo que exista uma política IAM permitindo.
### Diferença entre SCP e Permission Boundary
```
SCP
→ Limita permissões dentro das AWS Accounts
Permission Boundary
→ Limita permissões de uma User ou Role
```
---
# 13. AWS IAM Identity Center
O **AWS IAM Identity Center** é utilizado para gerenciamento centralizado de acesso de usuários a múltiplas contas AWS e aplicações.
Ele é especialmente útil em organizações com várias contas.
Em vez de criar usuários IAM individualmente em cada conta:
```
User
 ├── Account A
 ├── Account B
 ├── Account C
 └── Account D
```
podemos centralizar o gerenciamento:
```
IAM Identity Center
        ↓
     User
        ↓
 ┌──────┼──────┐
 ↓      ↓      ↓
Acct A Acct B Acct C
```
---
# 14. Permission Sets
No IAM Identity Center, podemos utilizar **Permission Sets** para definir quais permissões um usuário terá ao acessar uma conta AWS.
Exemplo:
```
Permission Set:
ReadOnly
```
O usuário pode receber esse Permission Set em:
```
Production Account
Development Account
Security Account
```
Outro usuário pode receber:
```
AdministratorAccess
```
em determinadas contas.
---
# 15. IAM Identity Center vs IAM Users
### IAM Users
Normalmente utilizados para identidades diretamente dentro de uma conta AWS.
### IAM Identity Center
Mais apropriado para:
- SSO
- Múltiplas contas AWS
- Gerenciamento centralizado de usuários
- Integração com provedores de identidade
- Controle centralizado de acesso
Para organizações grandes, IAM Identity Center geralmente oferece uma experiência muito melhor do que criar usuários IAM separadamente em cada conta.
---
# 16. AWS Directory Services
O **AWS Directory Service** permite utilizar serviços de diretório na AWS.
Um dos principais conceitos é o **Microsoft Active Directory**.
Isso é especialmente útil para organizações que já utilizam:
```
Microsoft Active Directory
Windows Server
Domain
Users
Groups
Policies
```
---
# 17. AWS Managed Microsoft AD
O **AWS Managed Microsoft AD** fornece um Microsoft Active Directory gerenciado pela AWS.
A AWS administra grande parte da infraestrutura do diretório.
Ele pode ser utilizado para:
- Autenticação
- Usuários
- Grupos
- Domínios
- Aplicações compatíveis com Active Directory
É uma boa escolha quando uma organização precisa de recursos reais do Microsoft Active Directory.
---
# 18. AD Connector
O **AD Connector** permite conectar a AWS a um Active Directory existente.
Conceitualmente:
```
AWS
  │
  ↓
AD Connector
  │
  ↓
Existing Active Directory
```
Ele funciona como um proxy para direcionar solicitações de autenticação para o Active Directory existente.
### Importante
O AD Connector **não é um Active Directory independente completo**.
Ele conecta aplicações AWS a um Active Directory existente.
---
# 19. Simple AD
O **Simple AD** é uma alternativa mais simples e econômica baseada em Samba.
Ele fornece funcionalidades básicas relacionadas a diretório.
É indicado quando não é necessário utilizar todos os recursos do Microsoft Active Directory.
---
# 20. Comparação dos principais Directory Services
|Serviço|Conceito|
|---|---|
|AWS Managed Microsoft AD|Active Directory completo gerenciado pela AWS|
|AD Connector|Conecta AWS a um AD existente|
|Simple AD|Diretório mais simples baseado em Samba|
Uma forma fácil de memorizar:
```
Managed Microsoft AD
→ Quero um AD gerenciado na AWS
AD Connector
→ Já tenho AD e quero conectá-lo à AWS
Simple AD
→ Quero algo simples e econômico
```
---
# 21. AWS Control Tower
O **AWS Control Tower** ajuda a criar e administrar um ambiente AWS multi-account seguindo boas práticas de governança.
Ele é especialmente útil quando uma organização possui muitas contas AWS.
O Control Tower ajuda a estabelecer:
- Governança
- Segurança
- Compliance
- Estrutura de contas
- Guardrails
- Automação
- Provisionamento de novas contas
---
# 22. Landing Zone
Um conceito importante do Control Tower é a **Landing Zone**.
Landing Zone é um ambiente AWS multi-account estruturado de acordo com boas práticas.
Ela fornece uma base organizada para a organização começar a utilizar várias contas AWS.
Um exemplo:
```
AWS Organization
│
├── Security Account
├── Log Archive Account
│
├── Production OU
│   ├── Production Account
│   └── Production Database Account
│
└── Development OU
    ├── Dev Account
    └── Test Account
```
---
# 23. Guardrails
O Control Tower utiliza controles, conhecidos como **Controls**, para ajudar a manter a governança.
Eles podem impor ou verificar regras relacionadas a:
- Segurança
- Compliance
- Configuração
- Governança
A ideia é evitar que uma conta seja configurada de maneira incompatível com as regras da organização.
---
# 24. AWS Organizations vs Control Tower
É importante não confundir os dois.
### AWS Organizations
É o serviço fundamental para:
- Criar e administrar múltiplas contas
- Criar OUs
- Utilizar SCPs
- Consolidar gerenciamento
### AWS Control Tower
É uma solução de governança que utiliza recursos como Organizations para facilitar a criação e administração de um ambiente multi-account seguindo boas práticas.
Uma maneira simples de memorizar:
```
AWS Organizations
→ Gerenciamento de múltiplas contas
AWS Control Tower
→ Governança e estruturação de múltiplas contas
```
---
# 25. Resumo para a prova AWS SAA
Os principais pontos que você deve memorizar são:
### AWS Organizations
```
Gerencia múltiplas contas AWS.
```
### Organizational Units
```
Agrupam contas dentro da organização.
```
### SCP
```
Define o limite máximo de permissões de uma conta.
Não concede permissões.
Explicit Deny vence Allow.
```
### Tag Policies
```
Padronizam tags dentro da organização.
```
### IAM Policies
```
Definem permissões para identidades e recursos.
```
### Resource-based Policy
```
Fica anexada ao recurso.
Exemplo: S3 Bucket Policy.
```
### Permission Boundary
```
Define o limite máximo de permissões de uma User ou Role.
```
### IAM Identity Center
```
SSO e gerenciamento centralizado de acesso a múltiplas contas.
```
### AWS Directory Services
```
Integração e gerenciamento de diretórios, especialmente Microsoft AD.
```
### AWS Control Tower
```
Governança e criação de uma estrutura multi-account baseada em boas práticas.
```
---
# 26. Tabela final para memorização
|Conceito|Principal finalidade|
|---|---|
|AWS Organizations|Gerenciar múltiplas contas|
|OU|Organizar contas|
|SCP|Limitar permissões das contas|
|Tag Policy|Padronizar tags|
|IAM Policy|Conceder permissões|
|Resource Policy|Permissões definidas no recurso|
|Permission Boundary|Limitar permissões de User/Role|
|IAM Identity Center|SSO e acesso centralizado|
|Managed Microsoft AD|Active Directory gerenciado|
|AD Connector|Conectar AWS a AD existente|
|Simple AD|Diretório simples|
|Control Tower|Governança multi-account|
|Landing Zone|Estrutura inicial organizada da organização|
|Guardrails/Controls|Aplicar ou verificar regras de governança|
## O que mais vale decorar para o SAA
```
SCP
→ Limita o que uma conta pode fazer.
IAM Policy
→ Concede permissões a uma identidade.
Resource-based Policy
→ Define permissões diretamente no recurso.
Permission Boundary
→ Limita as permissões máximas de uma User/Role.
IAM Identity Center
→ SSO e acesso centralizado a várias contas.
Organizations
→ Gerenciamento de múltiplas contas.
Control Tower
→ Governança e estruturação de ambiente multi-account.
```
A principal pegadinha é não confundir **SCP com IAM Policy**: a SCP **não concede acesso**; ela estabelece o limite máximo do que pode ser feito. Mesmo que uma IAM Policy permita uma ação, uma SCP com `Deny` pode impedir essa ação.