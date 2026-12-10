Além das topologias cabeadas clássicas (barramento, anel, estrela), as redes podem ser estruturadas de maneiras mais flexíveis, como as topologias sem fio, ou combinando diferentes modelos, o que resulta em uma topologia híbrida.
---
### **Topologias Sem Fio (Wireless)**
As topologias sem fio descrevem como os dispositivos se conectam sem o uso de cabos, geralmente através de Wi-Fi, Bluetooth ou outras tecnologias de rádio.
### **Modo Infraestrutura**
Este é o modo mais comum para redes Wi-Fi. Nele, todos os dispositivos sem fio (clientes, como notebooks e smartphones) se conectam a um ponto de acesso central (Access Point - AP), que por sua vez está, geralmente, conectado a uma rede cabeada.
- **Funcionamento:** É funcionalmente análogo a uma **topologia em estrela**, com o Access Point atuando como o concentrador central.
### **Modo Ad-Hoc (Ponto a Ponto)**
Em uma rede ad-hoc, os dispositivos se conectam diretamente uns aos outros, sem a necessidade de um ponto de acesso central.
- **Funcionamento:** Cria uma rede ponto a ponto (peer-to-peer) entre os dispositivos. É ideal para situações temporárias, como a partilha rápida de ficheiros entre dois notebooks.
### **Rede Mesh Sem Fio (Wireless Mesh)**
Uma rede mesh é uma topologia mais avançada, composta por um roteador principal e múltiplos "nós" ou "satélites" espalhados pela área de cobertura.
- **Funcionamento:** Os nós se comunicam entre si, além de se comunicarem com os dispositivos clientes. Isso cria múltiplos caminhos redundantes para os dados, tornando a rede altamente resiliente e oferecendo uma cobertura mais uniforme. Se um nó falhar, o tráfego é automaticamente redirecionado por outro caminho.
---
### **Topologia Híbrida**
Uma topologia híbrida é simplesmente uma rede que combina duas ou mais topologias básicas. Esta é a abordagem mais comum em redes de médio e grande porte, pois permite aproveitar as vantagens de diferentes modelos para atender a necessidades específicas.
### **Exemplos Comuns de Topologias Híbridas**
- **Estrela-Barramento (Star-Bus):** Esta é a configuração da **topologia em árvore**. Múltiplas redes em estrela são conectadas através de um barramento (cabo backbone) principal. Por exemplo, cada andar de um prédio pode ter sua própria rede em estrela (com um switch central), e todos os andares são interligados por um cabo principal.
- **Estrela-Anel (Star-Ring):** Neste modelo, várias redes em estrela são conectadas umas às outras para formar um anel. O anel geralmente funciona como um backbone de alta velocidade e com redundância, conectando os switches centrais de cada rede em estrela.