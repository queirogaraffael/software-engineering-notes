A forma mais fácil de entender é pensar **quem pode iniciar a comunicação**.
|Internet Gateway (IGW)|NAT Gateway|
|---|---|
|Permite comunicação entre a VPC e a Internet.|Permite que instâncias privadas acessem a Internet sem ficarem acessíveis pela Internet.|
|Usado em sub-redes públicas.|Usado por sub-redes privadas.|
|Tráfego de entrada e saída.|Apenas tráfego de saída (e as respostas correspondentes).|
|A instância precisa ter um IP público ou Elastic IP.|As instâncias permanecem sem IP público.|
---
# Internet Gateway (IGW)
O **Internet Gateway** é o componente que conecta uma **VPC à Internet**.
Ele não faz NAT, não traduz endereços e não controla acesso. Ele apenas fornece um caminho entre a Internet e os recursos da VPC.
### Exemplo
Imagine uma aplicação web.
```
Usuário
    │
Internet
    │
Internet Gateway
    │
Public Subnet
    │
EC2 (IP Público)
```
A EC2 possui:
- IP público
- Rota para o Internet Gateway
Então qualquer pessoa pode acessar:
```
https://meusite.com
```
Da mesma forma, essa EC2 também consegue acessar:
```
google.com
api.stripe.com
github.com
```
Porque existe comunicação nos dois sentidos.
---
# NAT Gateway
O NAT Gateway serve para outro cenário.
Imagine um servidor de aplicação.
Ele precisa:
- baixar atualizações
- acessar APIs externas
- instalar dependências
Mas ninguém na Internet deve conseguir acessá-lo.
Então ele fica em uma **sub-rede privada**.
Como não possui IP público, ele não consegue sair diretamente para a Internet.
É aí que entra o NAT Gateway.
```
EC2 Privada
      │
Private Subnet
      │
NAT Gateway
      │
Internet Gateway
      │
Internet
```
Fluxo:
1. EC2 faz uma requisição para:
```
https://api.github.com
```
1. O NAT Gateway troca o IP privado por seu próprio IP público.
2. A Internet responde ao NAT.
3. O NAT devolve a resposta para a EC2.
A EC2 nunca recebe um IP público.
---
# Por que a Internet não consegue acessar a EC2 privada?
Porque o NAT Gateway **não aceita conexões iniciadas pela Internet**.
Ele apenas mantém o estado das conexões iniciadas pelas instâncias privadas.
Ou seja:
```
EC2 → Internet
```
Funciona.
Mas:
```
Internet → EC2
```
Não funciona.
---
# Exemplo prático
Imagine três servidores.
```
Public Subnet
EC2 Web
IP Público
```
```
Private Subnet
EC2 API
Sem IP Público
EC2 Banco
Sem IP Público
```
A arquitetura seria:
```
Internet
      │
Internet Gateway
      │
-------------------------
│ Public Subnet         │
│                       │
│ EC2 Web               │
│ NAT Gateway           │
-------------------------
          │
-------------------------
│ Private Subnet        │
│                       │
│ EC2 API              │
│ EC2 Database         │
-------------------------
```
### Quem pode acessar a Internet?
**EC2 Web**
Sim.
Possui IP público.
Passa pelo Internet Gateway.
---
**EC2 API**
Sim.
Sai através do NAT Gateway.
Não pode receber conexões da Internet.
---
**Banco**
Também pode sair pelo NAT Gateway (por exemplo, para baixar atualizações do sistema operacional).
Mas ninguém consegue acessá-lo diretamente da Internet.
---
# Rotas típicas
## Sub-rede pública
Tabela de rotas:
```
0.0.0.0/0
    ↓
Internet Gateway
```
A instância precisa de:
- IP público
- Security Group permitindo o tráfego desejado
---
## Sub-rede privada
Tabela de rotas:
```
0.0.0.0/0
      ↓
NAT Gateway
```
O NAT Gateway, por sua vez, está em uma **sub-rede pública**, cuja tabela de rotas aponta para o Internet Gateway.
---
# Analogia
Imagine um prédio empresarial.
**Internet Gateway**
É a porta principal do prédio.
As pessoas podem:
- entrar
- sair
Se você trabalha na recepção (sub-rede pública), qualquer visitante pode falar com você.
---
**NAT Gateway**
É como um mensageiro.
Os funcionários dos escritórios internos (sub-redes privadas) entregam uma carta ao mensageiro.
O mensageiro sai do prédio, entrega a carta e traz a resposta.
Mas um desconhecido não pode entrar no prédio e pedir para falar diretamente com um funcionário interno.
---
# Quando usar cada um?
Use **Internet Gateway** quando um recurso precisa ser **acessível pela Internet**, por exemplo:
- Servidores Web
- Application Load Balancer público
- Bastion Host
- NAT Gateway (ele próprio precisa estar em uma sub-rede pública)
Use **NAT Gateway** quando recursos em **sub-redes privadas** precisam apenas **iniciar conexões para a Internet**, por exemplo:
- Servidores de aplicação
- Workers
- Instâncias ECS/EC2 privadas
- Instâncias que baixam atualizações
- Aplicações que consomem APIs externas
## Resumo
|Característica|Internet Gateway|NAT Gateway|
|---|---|---|
|Conecta a VPC à Internet|Sim|Indiretamente (via IGW)|
|Requer IP público na instância|Sim|Não|
|Permite conexões iniciadas da Internet|Sim|Não|
|Permite saída para a Internet|Sim|Sim|
|Fica em sub-rede pública|É anexado à VPC (não fica em uma sub-rede)|Sim|
|Principal uso|Tornar recursos públicos|Dar acesso à Internet para recursos privados|
A diferença fundamental é que o **Internet Gateway fornece conectividade direta entre a VPC e a Internet**, enquanto o **NAT Gateway fornece apenas acesso de saída para recursos privados**, preservando-os inacessíveis a conexões iniciadas da Internet.