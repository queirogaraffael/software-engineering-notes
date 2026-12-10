Em arquitetura de redes, os protocolos e serviços podem ser classificados de acordo com duas características importantes e distintas: se são **orientados à conexão** e se são **confiáveis**.
---
### **1. Orientação à Conexão**
A orientação à conexão refere-se a se é necessário ou não estabelecer uma sessão lógica antes de iniciar a troca de dados.
### **Protocolos Orientados à Conexão**
Neste modelo, uma conexão lógica, ou sessão, é criada entre a origem e o destino antes que os dados sejam enviados. Esse processo de abertura de conexão é frequentemente chamado de
_handshake_ ("aperto de mão").
**Características:**
- A entrega dos pacotes de dados é feita em ordem.
- Apresentam maior complexidade e, consequentemente, um "overhead" (sobrecarga) maior.
- **Exemplos:** O protocolo TCP e as arquiteturas ATM e Frame Relay são orientadas à conexão.
### **Protocolos Sem Conexão (Não Orientados à Conexão)**
Também chamados de _connectionless_, neste modelo não é criada nenhuma sessão antes do envio dos dados. Os pacotes são simplesmente enviados para o destino.
**Características:**
- Os pacotes de dados podem ser entregues fora de ordem.
- Possuem menor complexidade e menor "overhead".
- **Exemplos:** Os protocolos UDP e IP, e as arquiteturas Ethernet e Wi-Fi são exemplos de tecnologias sem conexão.
---
### **2. Confiabilidade**
A confiabilidade diz respeito à existência de um mecanismo de confirmação de entrega dos dados.
- **Confiável:** Há um mecanismo de confirmação da entrega dos dados. Isso adiciona uma maior complexidade (maior overhead) ao processo.
	- **Exemplos:** Protocolo TCP e arquitetura Wi-Fi.
- **Não Confiável:** Não há confirmação de entrega dos dados, o que resulta em menor complexidade (menor overhead).
	- **Exemplos:** Protocolos UDP e IP, e as arquiteturas Ethernet, ATM e Frame Relay.
---
### **Atenção: Não Confunda Conexão com Confiabilidade**
É muito importante não confundir os dois conceitos. Muitas pessoas assumem incorretamente que um serviço orientado à conexão é sempre confiável, e que um serviço sem conexão é sempre não confiável.
A existência de tecnologias que quebram essa regra prova que a associação não é direta.
- **Exemplo de Sem Conexão e Confiável:** A arquitetura **Wi-Fi (IEEE 802.11)** é um sistema sem conexão, mas que possui um mecanismo de confirmação, sendo, portanto, confiável.
- **Exemplos de Orientado à Conexão e Não Confiável:** As arquiteturas **ATM** e **Frame Relay** são orientadas à conexão, mas não possuem confirmação de entrega, sendo, portanto, não confiáveis.