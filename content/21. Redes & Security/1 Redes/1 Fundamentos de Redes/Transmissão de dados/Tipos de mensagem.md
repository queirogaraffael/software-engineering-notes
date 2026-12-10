![[1. Engenharia de Software/attachments/51724c48-006c-4b8b-8d3d-50eb5282353b/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/f5a86b07-48e0-4a18-bc91-196d1700ec1b/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/daab0780-9314-48a2-bc5f-7c9a548538c3/Attachments/image.png|image.png]]
Em uma rede de computadores, as mensagens podem ser enviadas de diferentes maneiras, dependendo de quantos dispositivos precisam recebê-las. Os principais tipos de mensagem são Unicast, Broadcast, Multicast e Anycast.
---
### **Unicast**
A mensagem Unicast é direcionada a um único destinatário na rede. A comunicação ocorre de um ponto para outro, como quando um computador solicita uma página da web de um servidor.
**Exemplo de Unicast:**
Na imagem, a máquina de origem envia uma mensagem especificamente para a máquina B.
---
### **Broadcast**
A mensagem Broadcast é enviada para todas as máquinas que fazem parte da mesma rede. Esse tipo de comunicação é útil quando um dispositivo precisa anunciar sua presença a todos os outros ou quando um serviço precisa ser descoberto por todos os nós da rede.
---
### **Multicast**
O Multicast é um tipo de mensagem enviada para um grupo específico de máquinas na rede, e não para todas. Dispositivos interessados em receber a mensagem se inscrevem em um grupo multicast. Isso é comumente usado em transmissões de vídeo ao vivo ou jogos online, onde múltiplos usuários precisam receber os mesmos dados simultaneamente.
**Exemplo de Multicast:**
Na ilustração, a mensagem é enviada apenas para as máquinas B, C e F, que fazem parte do mesmo grupo.
---
### **Anycast**
A mensagem Anycast é enviada para a máquina mais próxima que oferece um determinado tipo de serviço. Vários servidores podem compartilhar o mesmo endereço IP, e a rede se encarrega de rotear a solicitação para o servidor que está geograficamente ou topologicamente mais perto do remetente. Isso é frequentemente usado para balanceamento de carga e para aumentar a disponibilidade de serviços como o DNS.
**Exemplo de Anycast:**
No exemplo, os servidores B e C são idênticos e oferecem o mesmo serviço. Quando os laptops A ou D enviam uma requisição, ela é direcionada ao servidor mais próximo deles.