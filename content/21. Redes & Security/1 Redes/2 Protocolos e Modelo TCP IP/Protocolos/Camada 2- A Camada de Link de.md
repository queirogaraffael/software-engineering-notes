![[1. Engenharia de Software/attachments/28fef0aa-d726-48e5-b02d-86c634ffdc7b/Attachments/image.png|image.png]]
A Camada de Link de Dados, ou Camada 2 do modelo OSI, é responsável por permitir a conexão entre máquinas que estão localizadas na mesma rede local. Equipamentos como os **switches** operam nesta camada.
---
### **Unidade de Dados (PDU): Quadro e Célula**
A unidade de dados de protocolo (PDU) da Camada 2 é chamada de **quadro (frame)** ou **célula (cell)**.
- **Quadro:** Possui um tamanho variável.
- **Célula:** Possui um tamanho fixo.
Conforme o processo de encapsulamento, o quadro da Camada 2 envolve o datagrama IP recebido da Camada 3 (Rede).
O tamanho máximo da área de dados de um quadro é definido pelo **MTU (Maximum Transmission Unit)**.
---
### **Endereçamento Físico (Endereço MAC)**
A Camada 2 utiliza um **endereço físico**, também conhecido como **endereço MAC** ou endereço de hardware, para identificar os dispositivos na rede.
- Este endereço é usado apenas para comunicação dentro de uma mesma rede local.
- O nome "endereço MAC" é utilizado nas arquiteturas Ethernet e Wi-Fi; outras tecnologias podem usar nomes diferentes para o endereço físico.
---
### **Tecnologias Comuns: Ethernet vs. Wi-Fi**
Ethernet (redes cabeadas) e Wi-Fi (redes sem fio) são as tecnologias mais comuns da Camada 2. Elas compartilham algumas características, mas possuem diferenças importantes.
### **Subcamadas**
Ambas as tecnologias são divididas em duas subcamadas: LLC e MAC.
- **LLC (Logical Link Control):** É comum a ambas, definida pelo padrão **IEEE 802.2**.
- **MAC (Media Access Control):** É diferente para cada uma.
	- Ethernet utiliza o padrão **IEEE 802.3**.
	- Wi-Fi utiliza o padrão **IEEE 802.11**.
### **Características de Funcionamento**
|   |   |   |
|---|---|---|
|Característica|Ethernet|Wi-Fi|
|**Conexão**|Sem conexão|Sem conexão|
|**Integridade**|com CRC|com CRC|
|**Confiabilidade**|**Não confiável**|**Confiável**|
A principal diferença reside na confiabilidade. O Wi-Fi é considerado confiável nesta camada porque, se o receptor não confirmar o recebimento de um quadro, este será retransmitido. O Ethernet não possui esse mecanismo de confirmação e retransmissão.