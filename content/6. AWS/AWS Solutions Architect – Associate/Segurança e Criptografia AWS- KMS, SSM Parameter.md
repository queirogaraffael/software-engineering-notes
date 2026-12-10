## 1. AWS Security — Visão Geral
A segurança na AWS segue o modelo de **Shared Responsibility Model (Modelo de Responsabilidade Compartilhada)**:
- **AWS é responsável pela segurança da infraestrutura da nuvem**:
	- Datacenters
	- Hardware
	- Rede física
	- Regiões e Availability Zones
	- Infraestrutura global
- **O cliente é responsável pela segurança dentro da nuvem**:
	- IAM
	- Senhas e credenciais
	- Configuração de Security Groups
	- Dados
	- Criptografia
	- Sistema operacional das EC2
	- Configuração dos serviços utilizados
A AWS fornece diversos serviços para proteger dados, aplicações, identidades e infraestrutura.
---
# 2. Encryption 101
**Encryption (Criptografia)** transforma dados legíveis em dados codificados, que só podem ser recuperados por quem possui a chave adequada.
Existem dois conceitos principais:
### Encryption at Rest
Protege dados que estão **armazenados**.
Exemplos:
- S3
- EBS
- RDS
- DynamoDB
- EFS
### Encryption in Transit
Protege dados enquanto estão **trafegando pela rede**.
Normalmente utiliza:
- TLS
- HTTPS
- SSL/TLS certificates
Exemplo:
```
Usuário
   |
 HTTPS/TLS
   |
Load Balancer
   |
Aplicação
```
### Symmetric Encryption
A mesma chave é utilizada para:
- Criptografar
- Descriptografar
É muito eficiente para grandes volumes de dados.
### Asymmetric Encryption
Utiliza um par de chaves:
- Public Key
- Private Key
É comum em certificados digitais e comunicação segura.
---
# 3. AWS KMS — Key Management Service
O **AWS KMS** é o serviço utilizado para criar e gerenciar **chaves criptográficas**.
Ele é muito importante para proteger dados armazenados em serviços AWS.
Com KMS podemos:
- Criar chaves
- Controlar acesso às chaves usando IAM
- Rotacionar chaves
- Auditar utilização das chaves
- Criptografar e descriptografar dados
- Integrar com diversos serviços AWS
Exemplos de serviços que podem utilizar KMS:
- S3
- EBS
- RDS
- Lambda
- Secrets Manager
- SSM Parameter Store
### KMS Key
Uma KMS Key pode ser utilizada para proteger dados diretamente ou, mais frequentemente, para proteger outras chaves utilizadas para criptografar os dados.
---
# 4. KMS Multi-Region Keys
As **Multi-Region Keys** permitem possuir chaves relacionadas em diferentes AWS Regions.
Isso é útil para aplicações que precisam operar em múltiplas regiões.
Exemplo:
```
Region A
KMS Multi-Region Key
        |
        | replicação
        v
Region B
KMS Multi-Region Key
```
As chaves relacionadas podem ser utilizadas para criptografar/descriptografar dados em diferentes regiões.
### Quando utilizar?
Principalmente em:
- Aplicações Multi-Region
- Disaster Recovery
- Dados replicados entre regiões
- Aplicações globais
Importante: Multi-Region Keys **não significam que os dados são automaticamente replicados entre regiões**. A funcionalidade está relacionada às chaves criptográficas.
---
# 5. S3 Replication com Encryption
O S3 permite replicar objetos entre buckets, inclusive entre diferentes regiões.
Quando os objetos são criptografados, é necessário considerar o tipo de criptografia utilizado e as permissões necessárias para que o S3 consiga realizar a replicação.
Exemplo:
```
S3 Bucket A
Region A
    |
    | Replication
    v
S3 Bucket B
Region B
```
Isso é importante em cenários de:
- Disaster Recovery
- Alta disponibilidade
- Compliance
- Backup
- Aplicações Multi-Region
---
# 6. Encrypted AMI Sharing
Uma **AMI (Amazon Machine Image)** pode ser compartilhada com outras AWS Accounts.
Porém, quando a AMI utiliza volumes EBS criptografados com KMS, existem permissões adicionais envolvidas.
O processo normalmente envolve:
```
Conta A
AMI criptografada
      |
      | Compartilhamento
      v
Conta B
```
A conta que recebe a AMI precisa conseguir utilizar a chave KMS responsável pela criptografia.
### Ponto importante para SAA
Compartilhar uma AMI criptografada não significa apenas compartilhar a AMI.
É necessário considerar:
- Permissões da AMI
- Permissões do snapshot EBS
- Permissões da KMS Key
---
# 7. SSM Parameter Store
O **AWS Systems Manager Parameter Store** permite armazenar configurações e parâmetros de forma centralizada.
Pode armazenar:
- URLs
- Configurações
- IDs
- Senhas
- API Keys
- Tokens
- Outros valores sensíveis
Exemplo:
```
/application/database/url
/application/database/username
/application/database/password
```
Uma aplicação pode buscar esses valores em tempo de execução, evitando colocar informações diretamente no código.
### Tipos de parâmetros
Pode-se utilizar parâmetros:
- String
- StringList
- SecureString
O **SecureString** permite utilizar KMS para proteger informações sensíveis.
### Vantagens
- Centralização de configurações
- Integração com IAM
- Integração com KMS
- Versionamento de parâmetros
- Evita hardcode de informações sensíveis
---
# 8. AWS Secrets Manager
O **AWS Secrets Manager** foi desenvolvido especificamente para armazenar e gerenciar **segredos**.
Exemplos:
- Senhas de banco
- API Keys
- Tokens
- Credenciais
- Secrets de aplicações
Uma grande vantagem é o **automatic rotation**.
Por exemplo:
```
Application
     |
     v
Secrets Manager
     |
     v
Database
```
O Secrets Manager pode trabalhar junto com serviços como:
- RDS
- Lambda
- IAM
- KMS
### Secrets Manager vs Parameter Store
|Característica|Parameter Store|Secrets Manager|
|---|---|---|
|Configurações|Excelente|Sim|
|Secrets|Sim|Excelente|
|SecureString|Sim|Sim|
|KMS|Sim|Sim|
|Rotação automática|Limitada/depende do cenário|Sim|
|Gerenciamento específico de secrets|Básico|Mais completo|
### Regra prática
Use:
**Parameter Store** → parâmetros e configurações.
**Secrets Manager** → secrets que precisam de gerenciamento e, especialmente, rotação automática.
---
# 9. AWS Certificate Manager — ACM
O **AWS Certificate Manager (ACM)** permite provisionar e gerenciar certificados SSL/TLS.
É utilizado principalmente para habilitar:
```
HTTPS
```
Exemplo:
```
Client
   |
 HTTPS
   |
ALB
   |
Application
```
O certificado pode ser associado a serviços como:
- Application Load Balancer
- CloudFront
- API Gateway
### Benefícios
- HTTPS
- Criptografia em trânsito
- Gerenciamento simplificado de certificados
- Renovação automática para certificados gerenciados pelo ACM
### Ponto importante
Para aplicações web, o ACM é frequentemente associado ao **Application Load Balancer** ou ao **CloudFront**.
---
# 10. AWS CloudHSM
O **AWS CloudHSM** fornece módulos de segurança de hardware (**Hardware Security Modules**).
Ele permite que a organização tenha controle mais direto sobre as chaves criptográficas dentro de um HSM dedicado.
Diferentemente do KMS, o CloudHSM fornece maior controle sobre a infraestrutura criptográfica.
### CloudHSM é útil quando:
- Existem requisitos rigorosos de compliance
- É necessário controle direto das chaves
- A aplicação exige HSM dedicado
- Existem requisitos criptográficos específicos
### KMS vs CloudHSM
**KMS:**
- Serviço gerenciado
- Mais simples
- Integração fácil com serviços AWS
- AWS gerencia grande parte da infraestrutura
**CloudHSM:**
- HSM dedicado
- Maior controle
- Mais complexo
- Indicado para necessidades específicas de segurança e compliance
---
# 11. AWS WAF — Web Application Firewall
O **AWS WAF** protege aplicações web contra ataques comuns na camada de aplicação.
Ele funciona principalmente na **camada 7 (HTTP/HTTPS)**.
Pode ser utilizado para controlar requisições HTTP/HTTPS.
Exemplo:
```
Internet
   |
   v
AWS WAF
   |
   v
ALB / CloudFront / API Gateway
   |
   v
Application
```
Pode bloquear ou permitir tráfego com base em regras.
Exemplos:
- IP address
- HTTP headers
- HTTP methods
- URL
- Query strings
- País
- Padrões de requisição
### Proteção contra ataques
Pode ajudar contra:
- SQL Injection
- Cross-Site Scripting (XSS)
- Requests maliciosos
- Bots
- IPs específicos
- Padrões de tráfego suspeitos
### Ponto importante
**WAF protege aplicações web contra ataques na camada de aplicação.**
Ele não é a principal solução para DDoS volumétrico.
---
# 12. AWS Shield — DDoS Protection
O **AWS Shield** fornece proteção contra ataques **DDoS (Distributed Denial of Service)**.
Existem duas versões principais:
### Shield Standard
Proteção automática incluída para determinados serviços AWS.
Protege contra ataques comuns de rede e transporte.
### Shield Advanced
Proteção mais avançada contra DDoS.
Oferece recursos adicionais, como:
- Proteção avançada
- Monitoramento
- Detecção mais sofisticada
- Maior suporte
- Proteção para aplicações críticas
### WAF vs Shield
**WAF:**
Protege contra ataques de aplicação, como SQL Injection e XSS.
**Shield:**
Protege principalmente contra ataques DDoS.
Eles podem ser utilizados juntos.
---
# 13. AWS Firewall Manager
O **AWS Firewall Manager** permite administrar políticas de segurança de forma centralizada em uma organização AWS.
É especialmente útil quando existem:
- Várias AWS Accounts
- AWS Organizations
- Muitas VPCs
- Muitas aplicações
Em vez de configurar regras individualmente em cada conta, o Firewall Manager permite aplicar políticas centralizadas.
Pode ajudar a gerenciar:
- WAF
- Shield Advanced
- Security Groups
- Network Firewall
- Outros controles de segurança
Exemplo:
```
AWS Organization
       |
       v
Firewall Manager
   /    |    \
  v     v     v
Account Account Account
```
---
# 14. DDoS Protection Best Practices
Para proteger aplicações contra DDoS, é importante utilizar uma arquitetura distribuída e serviços AWS apropriados.
Algumas práticas importantes:
### CloudFront
Distribui conteúdo globalmente e absorve parte do tráfego antes de chegar à infraestrutura de origem.
### Route 53
Possui infraestrutura global e altamente distribuída.
### AWS Shield
Protege contra ataques DDoS.
### AWS WAF
Filtra requisições maliciosas na camada de aplicação.
### Auto Scaling
Permite aumentar a capacidade computacional quando a demanda cresce.
### Load Balancer
Distribui o tráfego entre múltiplas instâncias.
Uma arquitetura típica:
```
Users
  |
  v
Route 53
  |
  v
CloudFront
  |
  v
AWS WAF
  |
  v
ALB
  |
  v
Auto Scaling Group
  |
  +--- EC2
  +--- EC2
  +--- EC2
```
O objetivo é criar uma aplicação:
- Distribuída
- Escalável
- Resiliente
- Protegida contra tráfego malicioso
---
# 15. Amazon GuardDuty
O **Amazon GuardDuty** é um serviço de **detecção de ameaças**.
Ele analisa diferentes fontes de dados AWS para identificar atividades potencialmente maliciosas.
Pode detectar situações como:
- Credenciais comprometidas
- Comunicação com IPs maliciosos
- Atividades suspeitas
- Comportamentos anormais
- Possíveis ataques
O GuardDuty não é simplesmente um firewall.
Ele funciona principalmente como um serviço de **threat detection**.
### Palavra-chave
**GuardDuty = Threat Detection**
---
# 16. Amazon Inspector
O **Amazon Inspector** é utilizado para encontrar **vulnerabilidades** em workloads.
Ele pode analisar recursos como:
- EC2
- Containers
- Lambda
O objetivo é identificar vulnerabilidades e riscos de segurança.
Exemplos:
- Vulnerabilidades de software
- Pacotes desatualizados
- Vulnerabilidades conhecidas
- Problemas de segurança em workloads
### Palavra-chave
**Inspector = Vulnerability Management**
---
# 17. Amazon Macie
O **Amazon Macie** é um serviço de segurança focado principalmente em **dados armazenados no Amazon S3**.
Ele utiliza machine learning e padrões para descobrir e classificar informações sensíveis.
Pode ajudar a encontrar:
- Dados pessoais
- Informações financeiras
- Informações confidenciais
- PII (Personally Identifiable Information)
Exemplo:
```
S3 Bucket
   |
   v
Amazon Macie
   |
   v
Sensitive Data Detection
```
### Palavra-chave
**Macie = Sensitive Data Discovery**
---
# 18. GuardDuty vs Inspector vs Macie
Essa diferença é muito importante para provas da AWS:
|Serviço|Principal função|
|---|---|
|**GuardDuty**|Detectar ameaças|
|**Inspector**|Encontrar vulnerabilidades|
|**Macie**|Descobrir dados sensíveis|
|**WAF**|Filtrar/proteger aplicações web|
|**Shield**|Proteção contra DDoS|
|**KMS**|Gerenciar chaves de criptografia|
|**Secrets Manager**|Gerenciar secrets|
|**Parameter Store**|Armazenar parâmetros/configurações|
|**ACM**|Gerenciar certificados SSL/TLS|
|**CloudHSM**|HSM dedicado e controle avançado de chaves|
|**Firewall Manager**|Gerenciar políticas de segurança centralmente|
---
# 19. Resumo para a prova SAA
Memorize principalmente estas associações:
```
KMS
→ Gerenciamento de chaves criptográficas
Parameter Store
→ Configurações e parâmetros
Secrets Manager
→ Secrets + rotação automática
ACM
→ Certificados SSL/TLS
CloudHSM
→ HSM dedicado + maior controle criptográfico
WAF
→ Proteção de aplicações web
Shield
→ Proteção contra DDoS
Firewall Manager
→ Gerenciamento centralizado de regras/políticas
GuardDuty
→ Detecção de ameaças
Inspector
→ Vulnerabilidades
Macie
→ Dados sensíveis no S3
```
## Principais diferenças que você deve saber
### Encryption at Rest vs In Transit
```
At Rest
→ Dados armazenados
→ S3, EBS, RDS etc.
In Transit
→ Dados trafegando
→ HTTPS / TLS
```
### WAF vs Shield
```
WAF
→ Ataques de aplicação
→ SQL Injection, XSS, regras HTTP
Shield
→ DDoS
→ Ataques de disponibilidade/volume
```
### GuardDuty vs Inspector vs Macie
```
GuardDuty
→ "Existe uma ameaça acontecendo?"
Inspector
→ "Existe uma vulnerabilidade no workload?"
Macie
→ "Existe informação sensível armazenada?"
```
### KMS vs CloudHSM
```
KMS
→ Serviço gerenciado de chaves
→ Mais simples
→ Integração com serviços AWS
CloudHSM
→ HSM dedicado
→ Maior controle
→ Mais complexo
→ Requisitos específicos de segurança/compliance
```
### Parameter Store vs Secrets Manager
```
Parameter Store
→ Configurações e parâmetros
→ SecureString para informações sensíveis
Secrets Manager
→ Secrets
→ Rotação automática
→ Gerenciamento especializado
```
# Resumo final
A seção de **AWS Security** apresenta os principais mecanismos utilizados para proteger uma infraestrutura AWS.
A parte de **Encryption** concentra-se em proteger dados em repouso e em trânsito. O **KMS** gerencia chaves criptográficas, enquanto o **CloudHSM** oferece HSMs dedicados para cenários que exigem maior controle.
Para informações sensíveis, temos o **Parameter Store** e o **Secrets Manager**. Para HTTPS e certificados TLS, temos o **ACM**.
Na proteção de aplicações, o **WAF** filtra tráfego HTTP/HTTPS e o **Shield** fornece proteção contra DDoS. O **Firewall Manager** permite administrar essas políticas de segurança de maneira centralizada em múltiplas contas.
Por fim, os serviços de detecção e análise possuem funções diferentes:
- **GuardDuty** → detecta ameaças.
- **Inspector** → identifica vulnerabilidades.
- **Macie** → identifica dados sensíveis.
Essas diferenças são especialmente importantes para a prova **AWS Certified Solutions Architect – Associate**, porque questões frequentemente descrevem um problema e pedem qual serviço AWS é mais apropriado para resolvê-lo.
[[Visão Geral de Serverless na Perspectiva de um Arquiteto de Soluções]]