![[1. Engenharia de Software/attachments/54a04a5a-6aff-4b15-a5cf-27a2ab17abc6/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/07ce4d35-c2a2-4d3f-817d-224cd8ecc5cd/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/2c3a7e1b-e5f6-427c-bb52-0803adfd420f/Attachments/image.png|image.png]]
A topologia em estrela é uma das configurações de rede mais comuns, na qual todos os dispositivos (computadores, impressoras, etc.) são conectados a um dispositivo central, conhecido como **concentrador**. Este concentrador pode ser um **hub** ou um **switch**.
A aparência física da rede é a de uma estrela, com os dispositivos irradiando a partir do ponto central.
---
### **O Papel do Concentrador: Hub vs. Switch**
O comportamento da rede em estrela muda drasticamente dependendo do tipo de concentrador utilizado.
### **Usando um Hub (Topologia Lógica em Barramento)**
Quando o dispositivo central é um hub, a rede se comporta de maneira diferente de sua aparência física.
- **Camada de Operação:** O hub opera na **Camada 1 (Física)** do modelo OSI.
- **Comportamento Lógico:** Embora a conexão seja fisicamente em estrela, a topologia lógica é a de um **barramento (ou linear)**.
- **Transmissão de Dados:** Os quadros que chegam a uma porta do hub são simplesmente retransmitidos para **todas as outras portas**.
- **Domínio de Colisão:** Toda a rede funciona como um **único domínio de colisão e de broadcast**. Se dois dispositivos transmitirem ao mesmo tempo, ocorrerá uma colisão.
### **Usando um Switch (Topologia Lógica em Estrela)**
O uso de um switch como concentrador é a abordagem moderna e muito mais eficiente.
- **Camada de Operação:** O switch opera na **Camada 2 (Link de Dados)** do modelo OSI.
- **Comportamento Lógico:** A topologia lógica corresponde à topologia física em estrela.
- **Transmissão de Dados:** O switch é inteligente. Ele aprende o endereço físico (MAC) de cada dispositivo conectado às suas portas e envia os quadros **apenas para a porta de destino específica**.
- **Domínio de Colisão:** Cada porta de um switch é um domínio de colisão separado. Isso **elimina as colisões** e melhora drasticamente o desempenho da rede. Os domínios de broadcast também são separados.
---
### **Vantagens e Desvantagens**
### **Vantagens**
- **Facilidade de Instalação e Manutenção:** Adicionar ou remover um dispositivo é simples e não afeta o resto da rede.
- **Isolamento de Falhas:** Se um cabo falhar, apenas o dispositivo conectado a ele perde a conexão. A rede continua funcionando.
- **Alto Desempenho (com Switch):** Como os switches eliminam colisões e direcionam o tráfego de forma inteligente, o desempenho é muito superior ao de uma rede com hub.
### **Desvantagens**
- **Ponto Central de Falha:** Se o concentrador central (hub ou switch) falhar, toda a rede fica inoperante.
- **Custo:** Requer mais metragem de cabo do que uma topologia em barramento e o custo do concentrador central.
---
### **Uso Atual**
A topologia em estrela utilizando switches é o padrão de fato para praticamente todas as redes locais (LANs) modernas, devido à sua confiabilidade, desempenho e facilidade de gerenciamento.