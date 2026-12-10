### 1. O que são Endereçamento Lógico e Endereçamento Físico?
Em uma comunicação de rede, dois tipos de endereços são cruciais para garantir que os dados cheguem ao destino correto:
|   |   |   |
|---|---|---|
|**Característica**|**Endereçamento Lógico (Endereço IP)**|**Endereçamento Físico (Endereço MAC)**|
|**Camada OSI**|Camada de Rede (Camada 3)|Camada de Enlace de Dados (Camada 2)|
|**Escopo**|Inter-redes (globalmente único)|Intra-rede (localmente único)|
|**Identifica**|Uma **conexão** de dispositivo em uma rede|Um **dispositivo** (placa de rede) em um segmento de rede|
|**Alteração**|Pode ser alterado (configurável, dinâmico)|Fixo de fábrica (geralmente não é alterado)|
|**Usado para**|Roteamento de dados entre redes diferentes|Comunicação direta entre dispositivos na mesma rede local|
---
### 2. O Processo de Roteamento e o **Salto (Hop)**
O processo de envio de dados de uma origem para um destino em uma rede pode ser dividido em **saltos (hops)**.
- **Salto (Hop):** O percurso de um ponto a outro (por exemplo, de um dispositivo de origem até o primeiro roteador, ou de um roteador para o próximo, ou do último roteador até o destino final). **A informação viaja de salto em salto.**
Em cada salto, a forma como os dados são endereçados e encapsulados muda:
- **Endereço IP de Destino:** É a identificação **lógica** do destino final (por exemplo, o servidor na **Rede 3**). Este endereço **permanece o mesmo** durante toda a jornada do pacote, do emissor ao receptor final. Ele é encapsulado no **Datagrama IP** (estrutura verde).
- **Endereço MAC de Destino:** É a identificação **física** do dispositivo no **próximo salto** (next hop). Este endereço **muda a cada salto**. Ele é encapsulado no **Quadro Ethernet** (estrutura cinza), que envolve o Datagrama IP.
---
### Exemplo de Salto:
1. Um laptop na **Rede 1** quer se comunicar com o Servidor na **Rede 3**.
2. O **Endereço IP de Destino** é o IP do Servidor (constante).
3. No primeiro salto (Laptop $\rightarrow$ Roteador 1), o **Endereço MAC de Destino** é o MAC da interface do **Roteador 1** voltada para a Rede 1.
4. No segundo salto (Roteador 1 $\rightarrow$ Roteador 2), o Roteador 1 desembrulha o datagrama e o embrulha novamente. O novo **Endereço MAC de Destino** será o MAC da interface do **Roteador 2** voltada para a Rede 2.
5. No último salto (Roteador 2 $\rightarrow$ Servidor), o **Endereço MAC de Destino** será o MAC da placa de rede do **Servidor**.
---
### 3. O Papel do **Gateway**
Em cada rede local, há um dispositivo crucial para possibilitar a comunicação com outras redes: o **Gateway**.
- **Gateway:** É o **ponto de saída de uma rede** para todas as comunicações destinadas a redes externas.
- Geralmente, o gateway é o **endereço IP do Roteador** da rede local.
- Quando um dispositivo precisa enviar dados para um destino em uma rede diferente (baseado no Endereço IP de Destino), ele envia o quadro para o **MAC Address** do seu **Gateway**. O roteador (Gateway) é quem irá lidar com o encaminhamento para o próximo salto.
---
### 4. Resolução de Endereços: **ARP/NDP**
Como o dispositivo de origem descobre o Endereço MAC do dispositivo no próximo salto (que pode ser o Gateway ou o destino final na mesma rede)?
- **Protocolo de Resolução de Endereços (ARP - Address Resolution Protocol):** Utilizado em redes IPv4.
- **Protocolo de Descoberta de Vizinhos (NDP - Neighbor Discovery Protocol):** Utilizado em redes IPv6.
Esses protocolos permitem que um dispositivo descubra o **Endereço MAC** associado a um determinado **Endereço IP** dentro do mesmo segmento de rede.
---
1. O dispositivo de origem tem o Endereço IP (lógico) do próximo salto.
2. Ele envia uma solicitação ARP/NDP no segmento de rede perguntando: "Quem tem este Endereço IP?"
3. O dispositivo com esse IP responde com seu Endereço MAC (físico).
4. O dispositivo de origem pode agora construir o Quadro Ethernet, incluindo o MAC de destino correto, e enviar o pacote.