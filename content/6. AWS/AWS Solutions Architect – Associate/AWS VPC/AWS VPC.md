## 1. O que é Amazon VPC?
**Amazon VPC (Virtual Private Cloud)** permite criar uma rede virtual isolada dentro da AWS.
Com uma VPC, você controla:
- Faixas de IP.
- Subnets.
- Rotas.
- Acesso à Internet.
- Comunicação entre recursos.
- Regras de firewall.
- Conexão com outras redes.
- Comunicação com serviços AWS.
Uma arquitetura comum é:
```
VPC
├── Public Subnet
│   └── EC2
│
├── Private Subnet
│   └── EC2
│
├── Internet Gateway
├── NAT Gateway
└── Route Tables
```
---
# 2. CIDR
**CIDR (Classless Inter-Domain Routing)** define uma faixa de endereços IP.
Exemplo:
```
10.0.0.0/16
```
O `/16` determina quantos bits representam a parte da rede.
Uma VPC pode, por exemplo, utilizar:
```
10.0.0.0/16
```
E suas subnets podem ser divididas:
```
10.0.1.0/24
10.0.2.0/24
10.0.3.0/24
```
Assim:
```
VPC: 10.0.0.0/16
├── Public Subnet: 10.0.1.0/24
├── Public Subnet: 10.0.2.0/24
└── Private Subnet: 10.0.3.0/24
```
### Regra importante
Quanto **menor** o número depois da `/`, maior é a quantidade de IPs disponíveis.
```
/16 → muitos IPs
/24 → menos IPs
/28 → poucos IPs
```
---
# 3. IP Público vs IP Privado
## Private IP
É utilizado para comunicação dentro de redes privadas.
Exemplos de ranges privados:
```
10.0.0.0/8
172.16.0.0/12
192.168.0.0/16
```
Uma EC2 dentro de uma subnet privada pode possuir:
```
10.0.1.10
```
Esse IP não é diretamente acessível pela Internet.
## Public IP
É utilizado para comunicação com a Internet.
Uma EC2 pode possuir:
```
Private IP → 10.0.1.10
Public IP  → 54.x.x.x
```
O acesso à Internet depende também de componentes como:
- Internet Gateway.
- Route Table.
- Security Group.
- Network ACL.
---
# 4. Default VPC
Toda conta AWS normalmente possui uma **Default VPC** em cada região.
Ela já vem configurada com elementos básicos, como:
- VPC.
- Subnets.
- Internet Gateway.
- Route Tables.
- Rotas para Internet.
Isso permite lançar uma EC2 rapidamente sem precisar construir toda a rede do zero.
Em ambientes profissionais, normalmente é comum criar uma arquitetura de VPC planejada de acordo com os requisitos da aplicação.
---
# 5. VPC
A VPC representa a **rede virtual** dentro da AWS.
Exemplo:
```
VPC
CIDR: 10.0.0.0/16
```
Dentro dela podemos criar:
```
Subnets
Route Tables
Internet Gateway
NAT Gateway
Security Groups
Network ACLs
VPC Endpoints
```
A VPC é **regional**.
Uma VPC pertence a uma única região, mas pode possuir subnets em diferentes Availability Zones.
---
# 6. Subnets
Uma **Subnet** é uma divisão da VPC.
Exemplo:
```
VPC: 10.0.0.0/16
Subnet A: 10.0.1.0/24
Subnet B: 10.0.2.0/24
Subnet C: 10.0.3.0/24
```
Subnets são associadas a uma **Availability Zone específica**.
Por exemplo:
```
Region: us-east-1
AZ: us-east-1a
└── Subnet A
AZ: us-east-1b
└── Subnet B
```
## Public Subnet
Uma subnet é considerada pública quando possui uma rota para um **Internet Gateway**.
```
EC2
 ↓
Public Subnet
 ↓
Route Table
 ↓
Internet Gateway
 ↓
Internet
```
## Private Subnet
Não possui rota direta para o Internet Gateway.
```
EC2
 ↓
Private Subnet
 ↓
NAT Gateway
 ↓
Internet Gateway
 ↓
Internet
```
---
# 7. Internet Gateway
O **Internet Gateway (IGW)** permite comunicação entre uma VPC e a Internet.
Exemplo:
```
Internet
    |
Internet Gateway
    |
Route Table
    |
Public Subnet
    |
EC2
```
Para uma subnet ser pública, a Route Table precisa ter uma rota semelhante a:
```
0.0.0.0/0 → Internet Gateway
```
O Internet Gateway é:
- Altamente disponível.
- Gerenciado pela AWS.
- Escalável.
- Associado à VPC.
---
# 8. Route Tables
A **Route Table** determina para onde o tráfego deve ser encaminhado.
Exemplo:
```
Destination       Target
10.0.0.0/16       local
0.0.0.0/0         igw-xxxxx
```
Significa:
```
10.0.0.0/16 → tráfego interno da VPC
0.0.0.0/0   → todo o restante → Internet Gateway
```
Uma arquitetura pode ter diferentes Route Tables:
```
Public Route Table
0.0.0.0/0 → Internet Gateway
Private Route Table
0.0.0.0/0 → NAT Gateway
```
---
# 9. Bastion Host
Um **Bastion Host** é uma máquina localizada em uma subnet pública usada para acessar recursos localizados em subnets privadas.
Exemplo:
```
Internet
   |
   v
Bastion Host
Public Subnet
   |
   v
Private Subnet
   |
   v
Private EC2
```
Isso permite evitar que a EC2 privada tenha acesso SSH diretamente pela Internet.
O Bastion Host deve ser extremamente restrito, permitindo acesso somente de IPs autorizados.
---
# 10. NAT Instance
Uma **NAT Instance** permite que recursos de uma subnet privada acessem a Internet sem serem diretamente acessíveis pela Internet.
Exemplo:
```
Private EC2
    |
    v
NAT Instance
    |
    v
Internet Gateway
    |
    v
Internet
```
A comunicação é principalmente para **saída**.
A Internet não consegue iniciar diretamente uma conexão com a EC2 privada através da NAT.
Atualmente, o **NAT Gateway** é normalmente preferido em relação à NAT Instance por ser um serviço gerenciado.
---
# 11. NAT Gateway
O **NAT Gateway** permite que recursos em subnets privadas acessem a Internet.
Exemplo:
```
Private EC2
     |
     v
Private Route Table
     |
     v
NAT Gateway
     |
     v
Internet Gateway
     |
     v
Internet
```
A EC2 privada pode:
```
Private EC2 → Internet
```
Mas a Internet não consegue iniciar diretamente uma conexão com a EC2 privada através do NAT Gateway.
### NAT Gateway precisa estar em subnet pública
Arquitetura:
```
Public Subnet
└── NAT Gateway
       |
       v
Internet Gateway
Private Subnet
└── EC2
       |
       v
NAT Gateway
```
---
# 12. Regional NAT Gateway
Um NAT Gateway é criado em uma **Availability Zone**.
Para alta disponibilidade, é recomendado utilizar NAT Gateways em múltiplas AZs.
Exemplo:
```
AZ-A
Public Subnet
└── NAT Gateway A
      ↑
Private Subnet A
AZ-B
Public Subnet
└── NAT Gateway B
      ↑
Private Subnet B
```
Isso evita que uma falha em uma AZ interrompa a saída para a Internet de toda a arquitetura.
---
# 13. Security Groups
**Security Group (SG)** funciona como um firewall virtual associado a recursos, como EC2.
Características importantes:
- Atua no nível da instância/interface de rede.
- É **stateful**.
- Possui regras de entrada e saída.
- Não possui regras de negação explícitas.
- O tráfego permitido na entrada tem o retorno automaticamente permitido.
Exemplo:
```
Inbound
TCP 22 → somente IP administrativo
TCP 80 → Internet
TCP 443 → Internet
```
---
# 14. Network ACL
**Network ACL (NACL)** é outro mecanismo de controle de tráfego.
Diferentemente do Security Group, o NACL:
- Atua no nível da subnet.
- É **stateless**.
- Possui regras de entrada e saída.
- Permite regras ALLOW e DENY.
- As regras são avaliadas em ordem numérica.
Exemplo:
```
Rule 100 → ALLOW
Rule 200 → DENY
```
A primeira regra aplicável é utilizada.
## Security Group vs NACL
|Característica|Security Group|NACL|
|---|---|---|
|Nível|Instância/ENI|Subnet|
|Stateful|Sim|Não|
|Allow|Sim|Sim|
|Deny explícito|Não|Sim|
|Regras|Sem ordem relevante|Avaliadas por ordem|
|Principal uso|Firewall dos recursos|Firewall da subnet|
Para a prova SAA, uma distinção muito importante é:
**SG = Stateful**
**NACL = Stateless**
---
# 15. VPC Peering
**VPC Peering** permite conectar duas VPCs diretamente.
Exemplo:
```
VPC A
10.0.0.0/16
     |
     | VPC Peering
     |
VPC B
10.1.0.0/16
```
Os recursos podem se comunicar utilizando IPs privados.
As VPCs podem estar:
- Na mesma região.
- Em regiões diferentes.
- Em contas AWS diferentes.
### Importante
VPC Peering **não é transitivo**.
Se:
```
VPC A ↔ VPC B
VPC B ↔ VPC C
```
Isso não significa:
```
VPC A ↔ VPC C
```
---
# 16. VPC Endpoints
VPC Endpoints permitem acessar serviços AWS de maneira privada, sem precisar passar pela Internet.
Exemplo:
```
EC2 Private Subnet
       |
       v
VPC Endpoint
       |
       v
Amazon S3
```
Isso pode evitar:
```
NAT Gateway
Internet Gateway
Internet pública
```
É especialmente importante para acessar serviços AWS a partir de subnets privadas.
---
# 17. Gateway Endpoint
Existem dois tipos principais de endpoints que você deve conhecer.
### Gateway Endpoint
Usado principalmente para:
- Amazon S3
- DynamoDB
Exemplo:
```
Private EC2
     |
     v
Gateway Endpoint
     |
     v
S3
```
Não existe cobrança adicional pelo uso do Gateway Endpoint.
---
# 18. Interface Endpoint
É baseado em **AWS PrivateLink** e utiliza interfaces de rede privadas.
Pode ser usado para vários serviços AWS e serviços de terceiros.
Exemplo:
```
Private EC2
     |
     v
ENI / Interface Endpoint
     |
     v
AWS Service
```
Em geral, envolve cobrança pelo endpoint e pelo processamento de dados.
---
# 19. VPC Flow Logs
**VPC Flow Logs** registram informações sobre o tráfego de rede.
Podem ser utilizados para investigar:
- Conexões aceitas.
- Conexões rejeitadas.
- Problemas de rede.
- Problemas de Security Groups.
- Problemas de NACL.
- Tentativas de acesso.
Podem enviar logs para serviços como:
- CloudWatch Logs.
- Amazon S3.
Uma arquitetura comum:
```
VPC
 |
VPC Flow Logs
 |
S3 / CloudWatch Logs
 |
Athena
```
O **Athena** pode ser usado para consultar os logs armazenados no S3 usando SQL.
---
# 20. Site-to-Site VPN
A **AWS Site-to-Site VPN** conecta uma rede on-premises à VPC através de uma conexão VPN criptografada pela Internet.
Exemplo:
```
Data Center
    |
Customer Gateway
    |
Internet
    |
VPN
    |
Virtual Private Gateway
    |
VPC
```
É útil quando uma empresa precisa conectar sua infraestrutura local à AWS.
---
# 21. Customer Gateway
O **Customer Gateway (CGW)** representa o dispositivo ou software da rede on-premises que participa da VPN.
Pode ser:
- Firewall.
- Router.
- Appliance de rede.
A conexão ocorre entre:
```
Customer Gateway
        |
        | VPN
        |
Virtual Private Gateway
```
---
# 22. Virtual Private Gateway
O **Virtual Private Gateway (VGW)** é o componente da AWS associado à VPC para estabelecer uma Site-to-Site VPN tradicional.
Arquitetura:
```
On-Premises
    |
Customer Gateway
    |
VPN
    |
Virtual Private Gateway
    |
VPC
```
---
# 23. Direct Connect
**AWS Direct Connect** fornece uma conexão de rede dedicada entre o ambiente on-premises e a AWS.
Diferente da VPN:
```
VPN
→ utiliza Internet
Direct Connect
→ conexão dedicada
```
Benefícios:
- Maior previsibilidade de rede.
- Menor variabilidade de latência.
- Conexão privada/dedicada.
- Pode reduzir custos de transferência em determinados cenários.
É utilizado principalmente em ambientes corporativos que precisam de conectividade híbrida robusta.
---
# 24. Direct Connect Gateway
O **Direct Connect Gateway (DXGW)** permite conectar uma conexão Direct Connect a múltiplas VPCs em diferentes regiões, dependendo da arquitetura utilizada.
Exemplo conceitual:
```
On-Premises
      |
Direct Connect
      |
Direct Connect Gateway
      |
 ┌────┴────┐
 VPC A    VPC B
```
---
# 25. Direct Connect + Site-to-Site VPN
É possível combinar:
```
Direct Connect
+
Site-to-Site VPN
```
Isso pode ser utilizado para criar uma arquitetura mais resiliente.
Por exemplo:
```
                 ┌── Direct Connect ──┐
On-Premises ─────┤                     ├── AWS
                 └──── VPN Backup ─────┘
```
Se uma conexão falhar, outra pode atuar como caminho alternativo.
---
# 26. Transit Gateway
O **AWS Transit Gateway** funciona como um roteador central para conectar várias redes.
Sem Transit Gateway:
```
VPC A ↔ VPC B
VPC A ↔ VPC C
VPC B ↔ VPC C
...
```
A quantidade de conexões pode crescer rapidamente.
Com Transit Gateway:
```
             VPC A
               |
VPC B ── Transit Gateway ── VPC C
               |
             VPC D
```
Pode conectar:
- VPCs.
- VPNs.
- Direct Connect.
- Redes corporativas.
É uma solução muito importante para arquiteturas com várias VPCs.
---
# 27. VPC Traffic Mirroring
**VPC Traffic Mirroring** permite copiar o tráfego de rede de uma ENI para uma ferramenta de análise.
Exemplo:
```
EC2
 |
ENI
 |
Traffic Mirroring
 |
Security/Monitoring Appliance
```
Pode ser utilizado para:
- Inspeção de tráfego.
- Análise de segurança.
- Troubleshooting.
- Monitoramento de rede.
---
# 28. IPv6 na VPC
A AWS também suporta IPv6.
Um endereço IPv6 possui **128 bits**, enquanto IPv4 possui **32 bits**.
Exemplo:
```
IPv4:
10.0.1.10
IPv6:
2001:db8:1234:5678::1
```
Uma característica importante é que IPv6 possui uma quantidade extremamente grande de endereços.
---
# 29. IPv6 e Private Subnets
Um ponto importante para a prova:
**IPv6 não utiliza NAT Gateway da mesma forma que IPv4.**
Quando recursos IPv6 precisam acessar a Internet somente para saída, podemos utilizar um:
**Egress-Only Internet Gateway.**
---
# 30. Egress-Only Internet Gateway
O **Egress-Only Internet Gateway (EIGW)** permite que recursos IPv6 iniciem conexões para a Internet, mas impede que a Internet inicie conexões diretamente com esses recursos.
Exemplo:
```
EC2 IPv6
   |
   v
Egress-Only Internet Gateway
   |
   v
Internet
```
É conceitualmente semelhante ao objetivo de saída do NAT Gateway, mas é específico para **IPv6**.
---
# 31. Custos de Networking na AWS
Networking na AWS possui diversos componentes que podem gerar custos.
Alguns pontos importantes:
- NAT Gateway possui cobrança por hora e processamento de dados.
- Data Transfer pode gerar custos.
- VPC Peering pode gerar custos de transferência.
- Transit Gateway possui custos.
- Interface VPC Endpoints possuem custos.
- Direct Connect possui custos associados.
- Network Firewall possui custos.
Um ponto muito importante para arquitetura:
**NAT Gateway pode se tornar caro quando grandes quantidades de dados passam por ele.**
Por isso, VPC Endpoints podem ser interessantes para acessar determinados serviços AWS diretamente.
---
# 32. AWS Network Firewall
O **AWS Network Firewall** é um firewall de rede gerenciado para VPC.
Pode fornecer recursos como:
- Filtragem de tráfego.
- Controle de acesso.
- Inspeção de tráfego.
- Proteção contra ameaças.
- Regras de firewall mais avançadas.
Ele é diferente de:
```
Security Group
NACL
```
porque é voltado para uma camada de inspeção e controle de rede mais avançada.
---
# 33. Arquitetura típica de uma VPC
Uma arquitetura comum para uma aplicação web pode ser:
```
                         INTERNET
                             |
                             v
                    Internet Gateway
                             |
              ┌──────────────┴──────────────┐
              |                             |
        Public Subnet A               Public Subnet B
              |                             |
             ALB                           ALB
              |                             |
              └──────────────┬──────────────┘
                             |
                   Private Subnets
                    |             |
                   EC2           EC2
                    |             |
                    └──────┬──────┘
                           |
                      NAT Gateway
                           |
                    Internet Gateway
```
Uma arquitetura mais completa poderia ter:
```
                        Internet
                           |
                    Internet Gateway
                           |
                ┌──────────┴──────────┐
                |                     |
          Public Subnet A       Public Subnet B
                |                     |
              ALB                   ALB
                |                     |
        Private Subnet A       Private Subnet B
                |                     |
               EC2                   EC2
                |                     |
                └─────────┬───────────┘
                          |
                     Database
```
O banco de dados normalmente fica em **subnets privadas**, sem acesso direto à Internet.
---
# 34. Conceitos que você precisa memorizar para a SAA
|Conceito|Principal função|
|---|---|
|VPC|Rede virtual na AWS|
|CIDR|Define faixa de IP|
|Subnet|Segmentação da VPC|
|Public Subnet|Subnet com rota para IGW|
|Private Subnet|Sem acesso direto ao IGW|
|Internet Gateway|Comunicação com Internet|
|Route Table|Determina caminhos do tráfego|
|NAT Gateway|Saída da subnet privada para Internet|
|Bastion Host|Acesso administrativo a recursos privados|
|Security Group|Firewall stateful por recurso/ENI|
|NACL|Firewall stateless por subnet|
|VPC Peering|Conecta duas VPCs|
|VPC Endpoint|Acesso privado a serviços|
|Flow Logs|Registro de tráfego de rede|
|Site-to-Site VPN|Conecta on-premises à AWS via VPN|
|Customer Gateway|Representa o lado on-premises da VPN|
|Virtual Private Gateway|Endpoint VPN tradicional na AWS|
|Direct Connect|Conexão dedicada com AWS|
|Transit Gateway|Hub central para várias redes|
|Traffic Mirroring|Copia tráfego para análise|
|Egress-Only IGW|Saída IPv6 para Internet|
|Network Firewall|Firewall de rede gerenciado|
---
# 35. Diferenças fundamentais para a prova
### Internet Gateway vs NAT Gateway
```
Internet Gateway
→ Comunicação da VPC com a Internet
→ Usado por recursos públicos
NAT Gateway
→ Permite saída para Internet de recursos privados
→ Não permite conexões iniciadas pela Internet
→ Fica em Public Subnet
```
### Security Group vs NACL
```
Security Group
→ Stateful
→ Nível de recurso/ENI
→ Apenas Allow
NACL
→ Stateless
→ Nível de subnet
→ Allow + Deny
→ Ordem das regras importa
```
### VPC Peering vs Transit Gateway
```
VPC Peering
→ Conecta VPCs diretamente
→ Não é transitivo
Transit Gateway
→ Hub central
→ Conecta muitas VPCs e redes
→ Ideal para arquiteturas grandes
```
### VPN vs Direct Connect
```
VPN
→ Internet
→ Criptografada
→ Mais rápida de implementar
Direct Connect
→ Conexão dedicada
→ Mais previsibilidade
→ Muito utilizado em ambientes corporativos
```
### NAT Gateway vs VPC Endpoint
```
NAT Gateway
→ Acesso de recursos privados à Internet
VPC Endpoint
→ Acesso privado a determinados serviços
→ Evita passar pela Internet/NAT
```
### IPv4 vs IPv6
```
IPv4
→ Pode utilizar NAT Gateway
IPv6
→ Não precisa de NAT para obter endereços
→ Egress-Only Internet Gateway para saída somente
```
---
# 36. Resumo mental da VPC
Para memorizar a arquitetura, pense nesta sequência:
```
VPC
 |
 +-- CIDR
 |
 +-- Subnets
 |     |
 |     +-- Public
 |     +-- Private
 |
 +-- Route Tables
 |
 +-- Internet Gateway
 |
 +-- NAT Gateway
 |
 +-- Security Groups
 |
 +-- NACL
 |
 +-- VPC Endpoints
 |
 +-- VPC Peering
 |
 +-- Flow Logs
 |
 +-- VPN
 |
 +-- Direct Connect
 |
 +-- Transit Gateway
 |
 +-- IPv6
 |
 +-- Network Firewall
```
**Ideia central:** a VPC é a base de networking da AWS. Você define **a faixa de IP (CIDR)**, divide a rede em **subnets**, controla o caminho do tráfego com **Route Tables**, fornece acesso à Internet através do **Internet Gateway**, permite saída de recursos privados através do **NAT Gateway**, controla acesso com **Security Groups/NACLs** e conecta a VPC a outras redes usando **Peering, VPN, Direct Connect ou Transit Gateway**.