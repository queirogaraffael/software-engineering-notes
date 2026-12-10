A Camada Link de Dados (Camada 2 do Modelo OSI) faz parte da camada de **Acesso à Rede** na pilha TCP/IP. Ela é responsável pela **transferência confiável de dados entre dispositivos diretamente conectados** (nós) na mesma rede local.
## PDU e Unidades de Transmissão
A PDU (Protocol Data Unit) nesta camada tem nomes e formatos que dependem da tecnologia de rede sendo utilizada.
- **PDU:** A PDU pode ser chamada de:
	- **Quadro** (_Frame_): Possui **tamanho variável**. (Usado em redes Ethernet e Wi-Fi).
	- **Célula** (_Cell_): Possui **tamanho fixo**. (Usado em tecnologias como ATM).
- **Encapsulamento:** O **Datagrama IP** (recebido da Camada de Rede) é encapsulado, tornando-se a **Área de Dados** do Quadro. O Quadro adiciona seu próprio **Cabeçalho do Quadro** (que inclui os endereços físicos). * **MTU (Maximum Transmission Unit):** É o tamanho máximo, em bytes, que um Quadro pode ter em uma determinada tecnologia de rede.
## Endereçamento Físico (MAC)
Nesta camada, o endereçamento utilizado é o **endereço físico**, que é um identificador único gravado no hardware (como na placa de rede).
- **MAC (Media Access Control):** Em redes como **Ethernet** e **Wi-Fi**, o endereço físico é chamado de **endereço MAC**.
- **Escopo:** O endereço físico só é relevante para a comunicação dentro de uma **mesma rede local** (não é roteável).
## Controle de Acesso ao Meio
Uma função crucial desta camada é o **Controle de acesso ao meio** (MAC, que também se refere ao subnível da camada), que define como os dispositivos compartilham o meio físico de transmissão (cabo ou ar) sem interferir uns nos outros.
- **Contenção:** Em redes Ethernet, utiliza-se um mecanismo baseado em contenção (onde os nós competem pelo acesso).
- **CSMA/CD:** Em redes **Ethernet**, esse mecanismo é tipicamente o **CSMA/CD** (Carrier Sense Multiple Access with Collision Detection), que detecta e gerencia colisões. (Em Wi-Fi, utiliza-se CSMA/CA, com _Collision Avoidance_).
---
### Fluxo de Dados na Pilha (Revisão)
O processo de encapsulamento mostra a PDU de cada camada na ordem da transmissão:
1. **Mensagem** (Camada de Aplicação)
2. **Segmento TCP** ou **Datagrama UDP** (Camada de Transporte)
3. **Datagrama IP** (Camada de Rede)
4. **Quadro** (Camada Link de Dados)