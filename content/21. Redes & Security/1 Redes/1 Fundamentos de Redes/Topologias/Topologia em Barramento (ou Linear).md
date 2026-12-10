![[1. Engenharia de Software/attachments/2c129b56-5f7b-42cb-9be6-64dacd96e784/Attachments/image.png|image.png]]
A topologia em barramento, ou linear, é uma configuração de rede na qual todas as máquinas são conectadas a um único cabo central, que funciona como a "espinha dorsal" da rede. Este cabo principal é o barramento.
A imagem abaixo ilustra essa arquitetura, onde múltiplos computadores compartilham o mesmo meio físico de transmissão.
---
### **Características de Funcionamento**
O uso de um cabo compartilhado por todos os dispositivos define as principais características de funcionamento desta topologia.
- **Domínio de Colisão e Broadcast Único:** Como o mesmo cabeamento é usado para conectar todas as máquinas, a rede inteira constitui um único domínio de colisão e um único domínio de broadcast. Isso significa que:
	- Qualquer mensagem enviada, seja ela unicast ou broadcast, trafega por todo o cabo e é "ouvida" por todos os dispositivos.
	- Se dois dispositivos tentarem transmitir ao mesmo tempo, ocorrerá uma **colisão**, e os dados de ambas as transmissões serão corrompidos.
- **Contenção:** Para gerenciar o acesso ao meio compartilhado e tentar evitar colisões, as redes em barramento utilizam um método de **contenção**. O exemplo mais clássico é o CSMA/CD (Carrier Sense Multiple Access with Collision Detection), onde cada dispositivo "escuta" o cabo antes de transmitir. Se o cabo estiver livre, ele envia os dados. Se estiver ocupado, ele aguarda.
---
### **Vantagens e Desvantagens**
### **Vantagens**
- **Baixo Custo:** É uma topologia economicamente viável, pois utiliza menos cabos do que outras configurações, como a topologia em estrela.
- **Simplicidade:** A instalação é relativamente simples e direta para redes pequenas.
### **Desvantagens**
- **Degradação de Performance:** O desempenho da rede diminui à medida que mais dispositivos são adicionados, pois a probabilidade de colisões aumenta.
- **Dificuldade de Diagnóstico:** Se houver uma falha no cabo principal, toda a rede para de funcionar. Isolar e encontrar o local exato do problema pode ser difícil.
- **Segurança:** Como todos os pacotes são transmitidos por todo o barramento, é fácil para qualquer dispositivo na rede interceptar todo o tráfego.
---
### **Uso Atual**
Devido às suas desvantagens de desempenho e confiabilidade, a topologia em barramento física é hoje considerada obsoleta para redes locais (LANs) e foi amplamente substituída pela topologia em estrela, que utiliza switches para eliminar colisões.