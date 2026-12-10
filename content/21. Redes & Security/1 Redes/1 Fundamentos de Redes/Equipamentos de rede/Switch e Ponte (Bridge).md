![[1. Engenharia de Software/attachments/6368e2c9-4e61-43a1-b1c2-71757e6a2093/Attachments/image.png|image.png]]
Switches e pontes (bridges) são equipamentos de rede inteligentes que operam na **Camada 2 (Link de dados)** do modelo OSI. A principal função desses dispositivos é conectar diferentes segmentos de uma mesma rede local. Um switch pode ser considerado uma "ponte com múltiplas portas".
Diferentemente de um hub, que cria uma conexão em barramento compartilhado, um switch estabelece conexões ponto a ponto com cada dispositivo conectado a ele.
---
### **Gerenciamento de Domínios**
A principal vantagem de um switch sobre um hub está na forma como ele gerencia o tráfego e os domínios da rede.
- **Domínios de Colisão:** Cada conexão feita por um switch cria seu próprio domínio de colisão. Isso significa que colisões de dados são eliminadas, pois cada porta pode enviar e receber dados de forma independente, sem interferir com as outras.
- **Domínio de Broadcast:** Por padrão, todas as portas de um switch pertencem ao mesmo domínio de broadcast. Isso significa que mensagens de broadcast serão enviadas para todos os dispositivos conectados ao switch. Para segmentar um domínio de broadcast, é necessário o uso de **Redes Virtuais (VLANs)**.
---
### **Comportamento de Encaminhamento de Quadros**
Um switch aprende os endereços MAC dos dispositivos conectados a cada uma de suas portas e usa essa informação para encaminhar os quadros (frames) de forma eficiente, enviando-os apenas para a porta de destino correta. No entanto, existem exceções a essa regra.
- **Inundação (Flooding):** Quando um switch recebe um quadro destinado a um endereço MAC que ele ainda não conhece, ele opera de forma semelhante a um hub, replicando o quadro para todas as suas portas no processo de **inundação (flooding)**.
- **Mensagens de Broadcast:** Por definição, mensagens de broadcast são aquelas direcionadas a todas as máquinas da rede. O switch encaminha essas mensagens para todas as suas portas, operando momentaneamente como um hub.
---
### **Comunicação Full-Duplex**
Como cada porta de um switch é um domínio de colisão isolado, os dispositivos podem operar em modo **full-duplex**. Isso permite que um dispositivo envie e receba dados simultaneamente, o que não é possível em redes baseadas em hubs.