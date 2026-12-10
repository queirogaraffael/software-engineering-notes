O Protocolo de Internet versão 4 (IPv4) é o protocolo fundamental da Camada de Rede (Camada 3) que permite a identificação e o roteamento de pacotes de dados através da internet.
---
### 1. Estrutura e Formato do Endereço IPv4
- **Tamanho:** Um endereço IPv4 possui **32 bits**.
- Formato: É comumente representado na notação decimal pontilhada (dotted-decimal notation), dividida em quatro campos de 8 bits (octetos) separados por pontos:
    
	$$\text{a.b.c.d}$$
    
- **Valores:** Cada octeto pode ter um valor que varia de **0 a 255**.
---
- Número de Endereços Teoricamente Disponíveis: Como o endereço tem 32 bits, o número total de endereços possíveis é $2^{32}$.
    
	$$2^{32} = 4.294.967.296 \text{ (aproximadamente 4,3 bilhões)}$$
    
---
### 2. Partes do Endereço IPv4
O endereço IPv4 é logicamente dividido em duas partes principais, definidas pelo mecanismo de subnetting (máscara de sub-rede):
1. **Identificação da Rede (Network ID):** Usada para identificar a rede específica à qual o dispositivo pertence. Roteadores usam essa parte para tomar decisões de roteamento.
2. **Identificação da Máquina (**_**Host ID**_**):** Usada para identificar o dispositivo (_host_) dentro daquela rede específica.
---
- **Roteamento (Conexão entre Redes):** A função de um **roteador** é conectar **redes diferentes**. Uma interface do roteador (que possui um endereço IP) é conectada a uma rede, e outra interface (com um IP diferente) é conectada à próxima rede. Isso permite que pacotes de uma rede sejam encaminhados para outra.
---
### 3. Comparação: IPv4 vs. IPv6
O IPv4, apesar de ser o padrão por muito tempo, apresenta limitações no número de endereços, o que levou ao desenvolvimento do seu sucessor, o IPv6:
|   |   |   |
|---|---|---|
|**Característica**|**Endereçamento IPv4**|**Endereçamento IPv6**|
|**Tamanho**|32 bits|128 bits|
|**Número de Endereços**|$\approx 4,3$ bilhões|$\approx 3,4 \times 10^{38}$|
|**Protocolos de Resolução**|ARP e RARP (obsoleto)|NDP|
---
### 4. Protocolos Auxiliares no IPv4
Para que o IPv4 funcione, protocolos auxiliares são necessários para mapear endereços lógicos (IP) para endereços físicos (MAC) na rede local:
- **ARP (Address Resolution Protocol):**
	- **Função:** Sabendo o **endereço lógico (IP)**, busca o **endereço físico (MAC)**.
	- **Contexto:** Essencial para a comunicação em um único segmento de rede ou para encontrar o Gateway.
- **RARP (Reverse Address Resolution Protocol):**
	- **Função:** Sabendo o **endereço físico (MAC)**, busca o **endereço lógico (IP)**.
	- **Status: Importante: O RARP não é mais usado; suas funcionalidades foram substituídas pelo protocolo DHCP (Dynamic Host Configuration Protocol)**.
- **IPv6:** Os protocolos ARP e RARP **só existem no IPv4**. No IPv6, as funcionalidades do ARP são efetuadas pelo protocolo **NDP (Neighbor Discovery Protocol)**.