O espaço de endereçamento IPv4 é dividido entre endereços que podem circular livremente pela internet global (públicos) e aqueles destinados apenas a redes internas (privados).
---
## Endereços Privados (RFC 1918)
Os endereços privados são usados em redes locais (LAN), como sua casa ou escritório. Eles não são roteáveis na internet pública, o que proporciona uma camada inicial de segurança e economiza o estoque limitado de IPs globais.
### Faixas Reservadas para Redes Privadas
|   |   |   |   |
|---|---|---|---|
|**Faixa (CIDR)**|**Endereço Inicial**|**Endereço Final**|**Classe Original**|
|**10.0.0.0/8**|10.0.0.0|10.255.255.255|Classe A|
|**172.16.0.0/12**|172.16.0.0|172.31.255.255|Classe B|
|**192.168.0.0/16**|192.168.0.0|192.168.255.255|Classe C|
---
## NAT (Network Address Translation)
Como os endereços privados não funcionam na internet, utilizamos o **NAT (Tradução de Endereços de Rede)**.
- **Função:** O NAT permite que múltiplos dispositivos em uma rede local (com IPs privados) compartilhem um único endereço IP público para acessar a internet.
- **Segurança:** Ao usar NAT, as máquinas internas ficam "escondidas". Tornar uma máquina diretamente "visível" na internet sem necessidade pode diminuir drasticamente a segurança da rede.
---
## Endereços Públicos e Governança
Os endereços públicos são únicos em todo o mundo e são gerenciados por entidades internacionais para garantir que não haja duplicidade.
### Estrutura de Hierarquia (IANA e RIRs)
A **IANA** (Internet Assigned Numbers Authority) coordena o estoque global de IPs e os distribui para os **Registros de Internet Regionais (RIRs)**:
- **AFRINIC:** África.
- **APNIC:** Ásia e Pacífico.
- **ARIN:** América do Norte e partes do Caribe.
- **LACNIC:** América Latina e Caribe (incluindo o Brasil).
- **RIPE NCC:** Europa, Oriente Médio e Ásia Central.
---
## Outros Endereços Especiais (Resumo)
Além dos privados, existem outras faixas com funções técnicas específicas:
- **0.0.0.0/8:** Indica a rede local ou "qualquer rede".
- **127.0.0.0/8:** Endereçamento de **Realimentação (Loopback)**; aponta para a própria máquina.
- **169.254.0.0/16: APIPA/Zeroconf**; usado quando a máquina não consegue obter um IP via DHCP.
- **192.88.99.0/24:** Conversão de redes IPv6 para IPv4.
- **198.18.0.0/15:** Destinado a equipamentos de teste de rede.
- **224.0.0.0/4:** Reservado para tráfego **Multicast** (Antiga Classe D).