Este documento reúne todo o conteúdo detalhado sobre TCP/IP, Endereçamento e Roteamento, ideal para uma revisão completa no seu Notion.
## 1. Fundamentos e a Arquitetura TCP/IP
O **TCP/IP** é o conjunto de protocolos que possibilita a comunicação na internet, dividindo o processo em quatro camadas lógicas:
|   |   |   |
|---|---|---|
|Camada|Função e Escopo|Protocolos Chave|
|**4. Aplicação**|Fornece serviços diretamente ao usuário final.|HTTP, FTP, SMTP, **DNS**, **TLS**|
|**3. Transporte**|Gerencia a comunicação lógica fim a fim, controlando a entrega de dados.|**TCP** (confiável), **UDP** (rápido)|
|**2. Internet (Rede)**|Endereçamento lógico (IP) e roteamento de pacotes entre redes.|**IPv4**, **IPv6**, ICMP, IPsec|
|**1. Acesso à Rede**|Detalhes físicos e de enlace (MAC). Lida com a entrega na rede local.|Ethernet, Wi-Fi, **ARP**|
### Protocolos de Transporte em Detalhe
- **TCP (Transmission Control Protocol):** Protocolo **confiável** (orientado à conexão). Garante entrega, ordem e controle de fluxo, sendo usado para serviços que exigem integridade (web, e-mail).
- **UDP (User Datagram Protocol):** Protocolo **simples e rápido** (não orientado à conexão). Sem garantia de entrega ou ordem, ideal para aplicações sensíveis ao tempo (streaming, jogos, VoIP).
- **Portas:** Números que identificam as aplicações em um host (Camada 3). Permitem múltiplas conexões simultâneas (Ex: 80 - HTTP, 443 - HTTPS/TLS).
---
## 2. O Domínio do Endereçamento IPv4
O IPv4 usa endereços de **32 bits** (4 octetos em decimal pontuada, ex: 192.168.1.10). A separação entre **Rede** e **Host** é definida pela **máscara de rede**.
### Endereçamento Lógico vs. Físico
|   |   |   |   |   |
|---|---|---|---|---|
|Tipo|Endereço|Camada|Função|Protocolo Auxiliar|
|**Lógico**|**IPv4** (roteável)|3|Identifica hosts em uma rede maior.|Roteamento|
|**Físico**|**MAC** (local)|2|Identifica a interface na rede local.|**ARP** (mapeia IP → MAC)|
### Tipos e Endereços Especiais
|   |   |   |
|---|---|---|
|Tipo de Endereço|Descrição|Exemplo em /24|
|**Unicast**|**Um para Um** (endereço normal do host).|192.168.1.10|
|**Broadcast**|**Um para Todos** na sub-rede (todos bits de host = 1).|192.168.1.255|
|**Multicast**|**Um para Muitos** (grupo de inscritos).|Faixa 224.0.0.0/4|
|**Anycast**|Tráfego entregue ao **host mais próximo** (vários hosts com o mesmo IP).|Uso em servidores DNS|
|**Network Address**|Endereço da **rede** (todos bits de host = 0).|192.168.1.0|
|**Loopback**|Endereço reservado para testes internos (**localhost**).|127.0.0.1 (127.0.0.0/8)|
|**Link-local**|Endereço atribuído quando DHCP falha (**APIPA**).|169.254.0.0/16|
### Subnetting, CIDR e VLSM
|   |   |
|---|---|
|Conceito|Detalhamento|
|**CIDR (/n)**|**Classless Inter-Domain Routing**. Substituiu o modelo de Classes (A, B, C). O prefixo **/n** indica quantos bits (da esquerda para a direita) pertencem à rede.|
|**Máscara**|Representação decimal do prefixo (Ex: /24→255.255.255.0). Usada para calcular o endereço de rede: Rede=IP AND Maˊscara|
|**Hosts Úteis**|Calculado por: 2(32−n)−2. O −2 é para os endereços de **Rede** e **Broadcast**.|
|**VLSM**|**Variable Length Subnet Mask**. Permite dividir um bloco maior (ex: /24) em sub-redes menores de **diferentes tamanhos** (ex: /25, /27), conforme a necessidade de hosts, otimizando o endereçamento.|
|**Máscara Coringa**|Usada em ACLs Cisco. É o **inverso** da máscara de sub-rede (Wildcard=NOT(Netmask)). Indica quais bits devem ser ignorados.|
### NAT e DHCP
|   |   |   |
|---|---|---|
|Protocolo/Técnica|Função|Tipos de NAT|
|**Público vs. Privado**|**Privados** (10.x.x.x, 172.16−31.x.x, 192.168.x.x) não são roteáveis na Internet.||
|**NAT (Tradução)**|Permite que hosts com IPs privados usem um IP público para sair para a Internet.|**Static NAT** (1:1); **Dynamic NAT** (pool de IPs); **PAT** (múltiplos hosts → 1 IP público + portas).|
|**DHCPv4**|Atribuição dinâmica de IP, Máscara, Gateway e DNS.|**Fluxo:** DISCOVER → OFFER → REQUEST → ACK.|
---
## 4. Roteamento e Segurança
O **Roteamento** é o processo de um roteador escolher o melhor caminho para o pacote IP, utilizando tabelas de rotas e métricas.
### Protocolos de Roteamento
|   |   |   |
|---|---|---|
|Protocolo|Tipo|Descrição|
|**RIP**|**Vetor de Distância** (IGP)|Simples, usa contagem de saltos como métrica, limitado em redes grandes.|
|**EIGRP**|**Híbrido** (IGP)|Protocolo proprietário Cisco. Mais eficiente, usa métricas complexas (banda, delay).|
|**OSPF**|**Estado de Enlace** (IGP)|Aberto e escalável. Usa o algoritmo de **Dijkstra** para encontrar o menor caminho.|
|**BGP**|**Gateway Exterior** (EGP)|Protocolo que conecta diferentes **Sistemas Autônomos (AS)**. Essencial para o roteamento global da Internet.|
|**Agregação de Rotas**|Técnica para juntar várias sub-redes em uma rota mais ampla (Supernetting), reduzindo o tamanho das tabelas de roteamento.|N/A|
### Protocolos de Segurança e Controle
- **ICMP (Internet Control Message Protocol):** Protocolo da Camada de Rede usado para mensagens de **controle e diagnóstico** (ex: **ping** e **traceroute**).
- **TLS (Transport Layer Security):** Criptografa comunicações em rede (HTTPS), garantindo confidencialidade.
- **IPsec:** Conjunto de protocolos que **autentica e criptografa** pacotes IP na Camada de Rede, garantindo comunicações seguras (uso comum em **VPNs**).
---
## 5. IPv6: Escalabilidade Futura
- **Endereço:** 128 bits (ex: 2001:db8::1). Criado para suportar o enorme crescimento de dispositivos.
- **Características:** Suporte nativo a mobilidade, segurança aprimorada e **autoconfiguração** (SLAAC).
- **Transição:** Técnicas como **Dual Stack** (rodar IPv4 e IPv6 simultaneamente) e **Tunneling** (encapsulamento de pacotes IPv6 dentro de IPv4).