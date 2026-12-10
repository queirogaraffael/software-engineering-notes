## 1. Domínio e Subdomínio
Um **domínio** é o nome principal utilizado para identificar um site ou serviço na internet.
Exemplo:
```
meusite.com
```
A partir desse domínio, podemos criar diferentes **subdomínios**:
```
www.meusite.com
api.meusite.com
mail.meusite.com
```
Podemos visualizar essa estrutura assim:
```
                 meusite.com
                      |
          ┌───────────┼───────────┐
          ↓           ↓           ↓
         www         api         mail
          |           |           |
          ↓           ↓           ↓
         ALB         ALB      Mail Server
```
### Estrutura de um domínio
Considere:
```
api.meusite.com
```
Temos:
```
api       .      meusite      .      com
│                 │                  │
Subdomínio       Domínio            TLD
```
- `api` → subdomínio
- `meusite` → nome do domínio
- `com` → TLD (Top-Level Domain)
O mesmo conceito se aplica a:
```
www.meusite.com
mail.meusite.com
```
Importante: `www` também é tecnicamente um **subdomínio**, embora seja frequentemente utilizado como endereço principal de um site.
---
# 2. O que é uma Hosted Zone?
Uma **Hosted Zone** no Amazon Route 53 é o local onde ficam armazenadas as informações DNS de um domínio.
Por exemplo:
```
Hosted Zone: meusite.com
```
Dentro dessa Hosted Zone podemos ter vários registros:
```
meusite.com
│
├── www.meusite.com  → ALB
├── api.meusite.com  → ALB
└── mail.meusite.com → Mail Server
```
Portanto, **não precisamos criar uma Hosted Zone separada para cada subdomínio**.
Uma única Hosted Zone para:
```
meusite.com
```
pode gerenciar:
```
www.meusite.com
api.meusite.com
mail.meusite.com
```
---
# 3. O que é um DNS Record?
Um **DNS Record** é uma regra que informa ao DNS o que deve acontecer quando alguém consulta determinado nome.
Por exemplo:
```
api.meusite.com → ALB
```
Ou:
```
www.meusite.com → ALB
```
Podemos imaginar a Hosted Zone como uma tabela:
|Nome|Tipo|Destino|
|---|---|---|
|`meusite.com`|A|IP/recurso|
|`www.meusite.com`|A/AAAA/ALIAS|ALB|
|`api.meusite.com`|A/ALIAS|ALB|
|`mail.meusite.com`|MX|Mail Server|
A Hosted Zone contém esses registros e o Route 53 utiliza essas informações para responder às consultas DNS.
---
# 4. O que são Name Servers (NS)?
Os **Name Servers** são servidores DNS autoritativos responsáveis por responder às consultas relacionadas ao domínio.
Imagine que alguém pergunte:
```
Onde está api.meusite.com?
```
O sistema DNS precisa descobrir:

> "Qual servidor possui autoridade sobre `meusite.com`?"
Os **Name Servers** são responsáveis por essa parte da hierarquia DNS.
Uma Hosted Zone do Route 53 normalmente recebe vários Name Servers, por exemplo:
```
ns-123.awsdns-45.com
ns-456.awsdns-78.net
ns-789.awsdns-12.org
ns-012.awsdns-34.co.uk
```
Esses servidores são operados pela AWS e são **autoritativos** para a Hosted Zone correspondente.
---
# 5. Relação entre Hosted Zone e Name Servers
Essa é uma das relações mais importantes para entender:
```
             Route 53
                |
                ↓
       Hosted Zone: meusite.com
                |
       ┌────────┴─────────┐
       ↓                  ↓
Name Servers          DNS Records
       |                  |
       |            api.meusite.com
       |                  ↓
       |                 ALB
       |
       └── "Sou autoritativo
           para meusite.com"
```
Podemos pensar assim:

> **Hosted Zone = local onde ficam as regras DNS.**

> **Name Servers = servidores que respondem às consultas usando essas regras.**
---
# 6. Por que existem vários Name Servers?
O Route 53 fornece múltiplos Name Servers para aumentar a **disponibilidade e a redundância** do DNS.
Por exemplo:
```
                meusite.com
                     |
       ┌─────────────┼─────────────┐
       ↓             ↓             ↓
      NS1           NS2           NS3       NS4
       |             |             |         |
       └─────────────┴─────────────┴─────────┘
                     |
              DNS Information
```
Se um servidor não estiver disponível, outros servidores autoritativos podem responder às consultas.
Para a prova AWS SAA, é importante associar múltiplos Name Servers à ideia de:
- Alta disponibilidade
- Redundância
- DNS autoritativo
---
# 7. Domain Registrar x Route 53
Outro conceito importante é diferenciar **registro do domínio** de **gerenciamento DNS**.
Imagine que você comprou:
```
meusite.com
```
de um Domain Registrar.
Depois, você criou no Route 53:
```
Hosted Zone
meusite.com
```
O Route 53 fornece os Name Servers:
```
ns-123.awsdns-45.com
ns-456.awsdns-78.net
ns-789.awsdns-12.org
ns-012.awsdns-34.co.uk
```
É necessário configurar o domínio para utilizar esses Name Servers como servidores autoritativos.
Assim, o sistema DNS sabe:
```
meusite.com
      |
      ↓
Name Servers da AWS
      |
      ↓
Hosted Zone do Route 53
      |
      ↓
DNS Records
```
A partir daí, as consultas DNS referentes ao domínio podem ser respondidas pelo Route 53.
---
# 8. Exemplo completo
Imagine que temos:
```
meusite.com
```
E queremos disponibilizar uma API.
Criamos:
```
api.meusite.com
```
No Route 53 podemos ter:
```
Hosted Zone: meusite.com
```
Dentro dela:
```
api.meusite.com
        |
        ↓
      ALIAS
        |
        ↓
       ALB
        |
        ↓
   Application
```
Quando um usuário acessa:
```
https://api.meusite.com
```
o DNS precisa descobrir onde está esse endereço.
De forma simplificada:
```
Usuário
   |
   | "Onde está api.meusite.com?"
   ↓
DNS Resolver
   |
   | "Quem é responsável por meusite.com?"
   ↓
Name Servers
   |
   | "Nós somos autoritativos."
   ↓
Route 53 Hosted Zone
   |
   | api.meusite.com → ALB
   ↓
ALB
   |
   ↓
Aplicação
```
---
# 9. Diferença entre os principais conceitos
|Conceito|Função|
|---|---|
|**Domain**|Nome do domínio, como `meusite.com`|
|**Subdomain**|Nome derivado do domínio, como `api.meusite.com`|
|**Hosted Zone**|Área onde o Route 53 gerencia os registros DNS|
|**DNS Record**|Regra que associa um nome DNS a um destino|
|**Name Server (NS)**|Servidor autoritativo que responde pelas informações DNS|
|**Registrar**|Serviço responsável pelo registro/gestão do domínio|
---
# 10. Mentalidade para a AWS SAA
Uma forma simples de memorizar:
```
DOMAIN
   ↓
meusite.com
   ↓
HOSTED ZONE
   ↓
Contém os DNS RECORDS
   ↓
┌────────────────────────────┐
│ www.meusite.com → ALB      │
│ api.meusite.com → ALB      │
│ mail.meusite.com → Mail    │
└────────────────────────────┘
```
Enquanto os **Name Servers** fazem parte da infraestrutura DNS que responde autoritativamente por esse domínio:
```
Name Servers
      ↓
"Somos responsáveis por meusite.com"
      ↓
Hosted Zone
      ↓
DNS Records
      ↓
Destino
```
## 11. Resumo para memorizar

> **Domain:** `meusite.com`

> **Subdomain:** `api.meusite.com`

> **Hosted Zone:** área do Route 53 que contém os registros DNS do domínio.

> **DNS Record:** regra que define para onde um nome DNS aponta.

> **Name Server:** servidor DNS autoritativo responsável por responder pelas informações do domínio.

> **Registrar:** serviço utilizado para registrar e administrar o domínio.
### Frase-chave para a prova
**Hosted Zone contém os registros DNS; Name Servers são os servidores autoritativos que respondem pelas informações DNS do domínio.**