![[1. Engenharia de Software/attachments/f0d95203-9d26-42a5-9d32-1f7321230a0f/Attachments/Screenshot_from_2026-01-17_15-31-18.png]]
Diferente da VPN via cliente (User-to-Site), a **AWS Site-to-Site VPN** cria um túnel seguro e permanente conectando uma rede inteira de um datacenter ou escritório local diretamente à sua **VPC (Virtual Private Cloud)** na AWS.
---
## Arquitetura e Componentes
Com base no diagrama de infraestrutura, a conexão envolve componentes específicos em ambas as extremidades:
### No Lado da AWS (Nuvem)
- **VPC:** Rede virtual com CIDR `10.0.0.0/16`.
- **VGW (Virtual Private Gateway):** É o ponto de terminação da VPN no lado da AWS que concentra os túneis vindos da empresa.
- **Subnets:** Organizadas por Zonas de Disponibilidade (AZs), como `us-west-2a` e `us-west-2b`, contendo recursos privados protegidos por **NACLs** (Network Access Control Lists).
### No Lado do Cliente (On-premises)
- **CGW (Customer Gateway):** Dispositivo físico ou software de firewall (como um firewall Palo Alto mencionado no diagrama) localizado na sede da empresa.
- **Rede Interna:** Computadores da empresa que acessam a AWS como se estivessem na mesma rede local.
---
## Roteamento e Conectividade
A conexão Site-to-Site suporta dois métodos principais de roteamento para direcionar o tráfego entre a empresa e a nuvem:
1. **Roteamento Estático (Static Route):** O administrador define manualmente as rotas. É simples, mas menos flexível a mudanças na rede.
2. **Roteamento Dinâmico (BGP):** Utiliza o protocolo **BGP** (Border Gateway Protocol) para trocar informações de rotas automaticamente entre o VGW e o CGW, garantindo maior resiliência.
---
## Segurança e Controle
Para garantir que apenas o tráfego autorizado circule, a arquitetura utiliza múltiplas camadas de proteção:
- **Túnel IPsec:** O tráfego viaja criptografado pela internet pública.
- **NACL (Stateless):** Conforme o diagrama, as sub-redes utilizam listas de controle de acesso que exigem regras específicas para tráfego de entrada e saída (Stateless).
- **Security Groups (Stateful):** Protegem as instâncias individuais dentro das sub-redes.
---
## Diferenças Principais: Client VPN x Site-to-Site
|   |   |   |
|---|---|---|
|**Característica**|**Client VPN (User-to-Site)**|**Site-to-Site VPN**|
|**Ponto de Conexão**|Computador individual (Win/Mac/Linux)|Firewall/Roteador da Empresa (CGW)|
|**Protocolo**|OpenVPN / TLS|IPsec / BGP|
|**Uso Principal**|Home office e acesso remoto|Conexão permanente entre escritórios e nuvem|
|**Escalabilidade**|Por número de usuários conectados|Por túnel (conecta a rede inteira)|
---
## Dicas de Implementação (Mais informações)
- **Alta Disponibilidade:** A AWS fornece dois túneis por conexão Site-to-Site. É recomendável configurar ambos no seu roteador local para failover automático.
- **Monitoramento:** Use o **CloudWatch** para monitorar o status do túnel (UP/DOWN) e o volume de dados transferidos.
- **Transit Gateway:** Se você tiver muitas VPCs para conectar à sua empresa, considere usar um AWS Transit Gateway para centralizar as conexões VPN.