![[1. Engenharia de Software/attachments/9ccb6fbf-002f-4536-9039-dd005cc79f1d/Attachments/Screenshot_from_2026-01-17_15-26-31.png]]
A **AWS Client VPN** é um serviço gerenciado que permite o acesso seguro a recursos da AWS e redes locais de qualquer lugar, utilizando um cliente de VPN baseado em software.
---
## Arquitetura da Solução
Conforme o diagrama de rede, a conexão estabelece um túnel seguro entre o dispositivo do usuário e a infraestrutura da nuvem AWS.
### Componentes Principais:
- **VPC (Virtual Private Cloud):** No exemplo, a rede possui o CIDR `10.0.0.0/16`.
- **Subnets (Sub-redes):**
	- **Sub-1:** Localizada na Availability Zone (AZ) `us-west-2a` com CIDR `10.0.1.0/24`.
	- **Sub-2 (Private):** Localizada na AZ `us-west-2b` com CIDR `10.0.2.0/24`.
- **VPN Endpoint:** O ponto de terminação dentro da VPC que recebe a conexão vinda da Internet.
---
## Protocolos e Segurança
A conexão é protegida por padrões modernos de criptografia:
- **Protocolo de Túnel:** Utiliza **OpenVPN**.
- **Criptografia:** Utiliza camadas **SSL/TLS** através da porta padrão **443**.
- **Compatibilidade:** O cliente pode ser instalado em sistemas **Windows, macOS e Linux**.
---
## Fluxo da Conexão e Roteamento
1. **Início:** O cliente na Internet (com um IP de rede local, ex: `10.5.0.0`) inicia a conexão.
2. **Túnel:** É criado um túnel criptografado em direção ao **VPN Endpoint**.
3. **SNAT (Source NAT):** Para permitir a comunicação interna, o tráfego que entra na VPC pode passar por um processo de tradução de endereço (SNAT).
4. **Acesso:** Uma vez conectado, o cliente recebe rotas (ex: rota para `10.0.0.0/16`) que permitem alcançar os recursos nas sub-redes privadas.
---
## Considerações Adicionais (Mais informações)
- **Autenticação:** A AWS suporta autenticação via certificados mútuos, Active Directory (AD) ou autenticação baseada em SAML (Single Sign-On).
- **Split Tunneling:** É possível configurar se todo o tráfego do usuário passa pela VPN ou apenas o tráfego destinado à AWS (mantendo a navegação comum via internet local).
- **Monitoramento:** O tráfego e as conexões podem ser monitorados através do **CloudWatch Logs**, permitindo auditoria de quem acessou a rede e quando.