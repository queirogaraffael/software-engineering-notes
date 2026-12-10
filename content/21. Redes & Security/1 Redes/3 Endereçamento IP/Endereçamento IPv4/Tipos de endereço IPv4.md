Existem quatro tipos principais de endereços IPv4. Eles definem como os pacotes de dados (datagramas) são entregues na rede.
---
### **1. Unicast**
O Unicast é o tipo de endereço mais comum e é geralmente o que se refere quando se diz apenas **"endereço IP"**.
- **Identificação:** Identifica apenas uma **única máquina** na rede.
- **Comunicação:** Um datagrama enviado para um endereço Unicast vai ser entregue a uma única máquina específica.
---
### **2. Broadcast**
O Broadcast é usado para comunicação de um remetente para **todos** os dispositivos em uma rede específica.
- **Identificação:** Identifica **todas as máquinas da rede**.
- **Endereço:** Por padrão, é o **último endereço IPv4** de uma rede.
- **Comunicação:** Datagramas enviados para um endereço Broadcast são transmitidos para **todas as máquinas** da rede.
- **Consideração:** O uso de mensagens de Broadcast deve ser evitado, pois pode **congestionar a rede**.
- **Exemplo de Uso:** É usado pelo protocolo **DHCP** (protocolo para a configuração automática de endereçamento IP).
---
### **3. Multicast**
O Multicast permite que uma máquina envie um único datagrama para um **grupo** de máquinas que se inscreveram para recebê-lo.
- **Identificação:** Identifica um **grupo de máquinas** da rede.
- **Endereço:** Os endereços Multicast **sempre começam com os quatro bits mais significativos colocados em 1110** (faixa $224.0.0.0/8$).
- **Comunicação:** Datagramas enviados para um endereço Multicast são transmitidos para todas as máquinas que estejam **participando do mesmo grupo**.
- **Protocolo de Gerenciamento:** Para que as máquinas entrem ou saiam de grupos Multicast, é utilizado o protocolo **IGMP** (Internet Group Management Protocol).
- **Exemplos de Uso:**
	- Protocolos de roteamento.
	- Streaming de vídeo "ao vivo" (servidores de vídeo como **IPTV** e câmeras de segurança).
---
### **4. Anycast**
O Anycast é um método onde o mesmo endereço de destino é compartilhado por múltiplos dispositivos, e o remetente acessa o mais próximo.
- **Identificação:** Permite que **mais de uma máquina utilize o mesmo endereço Unicast**.
- **Comunicação:** O cliente acessará a máquina que estiver **fisicamente mais próxima**.
- **Implementação:** Não é suportado nativamente pelo IPv4; é implementado via **BGP** (protocolo de roteamento externo).
- **Exemplo de Uso: CDN** (Content Delivery Network); servidores espalhados pelo mundo são configurados com o mesmo endereço Unicast, e o cliente acessa aquele mais próximo para maior desempenho.