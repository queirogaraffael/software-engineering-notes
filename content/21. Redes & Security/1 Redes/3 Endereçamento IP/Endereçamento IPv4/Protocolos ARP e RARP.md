Este documento detalha os protocolos utilizados para a resolução de endereços em redes, focando no **ARP (Address Resolution Protocol)** e seu predecessor obsoleto, o **RARP (Reverse Address Resolution Protocol)**, e seus equivalentes no IPv6.
---
### 1. O que são Resolução de Endereços?
A comunicação em uma rede local requer o uso de dois tipos de endereços:
1. **Endereço Lógico (Endereço IP):** Usado na Camada de Rede (Camada 3) para identificar a conexão de forma global e permitir o roteamento.
2. **Endereço Físico (Endereço MAC):** Usado na Camada de Enlace de Dados (Camada 2) para identificar a placa de rede em um segmento local (salto - _hop_).
A Resolução de Endereços é o processo de mapear um endereço para o outro.
---
### 2. ARP (Address Resolution Protocol)
O ARP é o protocolo fundamental para o funcionamento do endereçamento em redes IPv4.
- **Nome Completo:** Address Resolution Protocol.
- **Função: Sabemos o endereço lógico (IP), queremos saber o endereço físico (MAC)**.
- **Contexto de Uso:** É usado por um dispositivo para descobrir o endereço MAC de outro dispositivo no mesmo segmento de rede, seja ele o destino final ou o **Gateway** (roteador) da rede.
- **Mecanismo:** O dispositivo envia uma mensagem de solicitação (ARP Request) em _broadcast_ (para todos na rede) contendo o IP desejado. O dispositivo que possui aquele IP responde com seu endereço MAC (ARP Reply) em _unicast_.
---
### 3. RARP (Reverse Address Resolution Protocol)
O RARP foi um protocolo com a função inversa ao ARP, mas que hoje é obsoleto.
- **Nome Completo:** Reverse Address Resolution Protocol.
- **Função: Sabemos o endereço físico (MAC), queremos saber o endereço lógico (IP)**.
- **Contexto de Uso Histórico:** Era usado por estações de trabalho _diskless_ (sem disco) ou novos dispositivos que não tinham um Endereço IP configurado. Eles conheciam apenas seu próprio MAC e precisavam de um servidor para fornecer um IP.
- **Status Atual:** O **RARP não é mais usado**. Suas funcionalidades foram substituídas pelo protocolo **DHCP** (Dynamic Host Configuration Protocol).
---
### 4. IPv6 e os Protocolos de Descoberta
Os protocolos ARP e RARP são exclusivos do protocolo **IPv4**.
No **IPv6**, as funcionalidades de resolução de endereços são realizadas pelo:
- **NDP (Neighbor Discovery Protocol):** O NDP substitui as funcionalidades do ARP. Ele é usado para:
	- Mapear endereços IPv6 para endereços MAC.
	- Descobrir roteadores (gateways) na rede.
	- Descobrir prefixos de rede.
O equivalente à função histórica do RARP (obter um IP conhecendo o MAC) no IPv6 é feito pelo **DHCPv6** (DHCP for IPv6) ou através do mecanismo de **configuração automática de endereços** _**stateless**_ (SLAAC - Stateless Address AutoConfiguration).
---
### 5. Resumo Comparativo
|   |   |   |   |   |
|---|---|---|---|---|
|**Protocolo**|**Camada**|**Versão do IP**|**Finalidade**|**Status**|
|**ARP**|Enlace (2) / Rede (3)|IPv4|IP $\rightarrow$ MAC (Resolução direta)|**Em uso**|
|**RARP**|Enlace (2) / Rede (3)|IPv4|MAC $\rightarrow$ IP (Resolução inversa)|**Obsoleto** (Substituído por DHCP)|
|**NDP**|Rede (3)|IPv6|IP $\rightarrow$ MAC e outras funções de vizinhança|**Em uso**|