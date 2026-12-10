![[1. Engenharia de Software/attachments/1b9b6b79-96f1-4c7d-ba16-fb64a2bb3733/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/671eba2a-ec10-4ef3-9473-b59c69285af9/Attachments/image.png|image.png]]
Dois conceitos fundamentais para entender o fluxo de dados no modelo OSI são a Unidade de Dados de Protocolo (PDU) e o Ponto de Acesso ao Serviço (SAP). Eles descrevem _o quê_ é transmitido e _como_ os dados são entregues à camada correta.
---
## PDU (Protocol Data Unit)
A PDU, ou Unidade de Dados de Protocolo, é o pacote de dados que é criado em cada camada do modelo OSI. É o nome genérico para os "pacotes de dados". Dependendo da camada ou do contexto, a PDU pode receber nomes diferentes, como segmento, datagrama, quadro ou célula.
O conceito central do PDU está ligado ao encapsulamento: o PDU da camada superior é encapsulado dentro da área de dados do PDU da camada atual.

> O PDU da camada 7 (Dados) é encapsulado para formar o PDU da camada 6. Este, por sua vez, é encapsulado para formar o PDU da camada 5, e o processo continua até a camada 1.
---
## SAP (Service Access Point)
O SAP, ou Ponto de Acesso ao Serviço, atua como uma interface entre as camadas do modelo OSI6. Funciona como um sistema de endereçamento para que uma camada saiba qual protocolo da camada imediatamente superior gerou os dados.
Isso é crucial para que, no dispositivo de destino, a área de dados de uma camada seja entregue ao protocolo correto na camada imediatamente acima dela.

> O SAP garante que os dados de um navegador (que usam HTTP) sejam tratados de forma diferente dos dados de um cliente de e-mail (que usam IMAP), mesmo que ambos passem pelas mesmas camadas inferiores.
### Exemplos Práticos de SAPs
- **Camada 4**: porta.
- **Camada 3**: endereço lógico (endereço IP) e número do protocolo.
- **Camada 2**: endereço físico (endereço MAC) e EtherType.
## PDU de cada camada
No modelo OSI (Open Systems Interconnection), cada camada possui sua própria **Unidade de Dados de Protocolo (PDU - Protocol Data Unit)**, que é o formato específico dos dados transmitidos em cada nível. Aqui estão os nomes das PDUs em cada camada:
### **Camadas do Modelo OSI e suas PDUs:**
1. **Camada 7 - Aplicação**
	- **PDU: Dados (Data)**
		- Exemplos: HTTP, FTP, SMTP, DNS.
2. **Camada 6 - Apresentação**
	- **PDU: Dados (Data)**
		- Responsável por tradução, criptografia e compressão.
3. **Camada 5 - Sessão**
	- **PDU: Dados (Data)**
		- Controla diálogos e sessões entre dispositivos.
4. **Camada 4 - Transporte**
	- **PDU: Segmento (TCP) / Datagrama (UDP)**
		- TCP (Transmission Control Protocol) → **Segmento**
		- UDP (User Datagram Protocol) → **Datagrama**
5. **Camada 3 - Rede**
	- **PDU: Pacote (Packet)**
		- Exemplo: Pacotes IP (Internet Protocol).
6. **Camada 2 - Enlace de Dados (Link de Dados)**
	- **PDU: Quadro (Frame)**
		- Inclui endereços MAC (Ethernet, Wi-Fi).
7. **Camada 1 - Física**
	- **PDU: Bits (Bits)**
		- Transmissão bruta de sinais elétricos, ópticos ou radiofrequência.
### **Resumo das PDUs por Camada:**
|   |   |
|---|---|
|**Camada**|**Nome da PDU**|
|Aplicação (7)|Dados|
|Apresentação (6)|Dados|
|Sessão (5)|Dados|
|Transporte (4)|Segmento (TCP) / Datagrama (UDP)|
|Rede (3)|Pacote|
|Enlace (2)|Quadro (Frame)|
|Física (1)|Bits|
Essas PDUs representam como os dados são encapsulados e tratados em cada nível do modelo OSI durante a comunicação de rede.