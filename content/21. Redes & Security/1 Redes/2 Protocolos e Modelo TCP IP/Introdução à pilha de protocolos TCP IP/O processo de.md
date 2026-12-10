![[1. Engenharia de Software/attachments/43d46130-d025-4a25-b545-f4f770a1f6d7/Attachments/image.png|image.png]]
Com certeza! Aqui está o documento focado no **Processo de Desencapsulamento**, que explica como os dados são processados nas camadas da pilha TCP/IP (ou Modelo OSI) ao chegarem ao destino.
---
# O Processo de Desencapsulamento
O **Desencapsulamento** é o processo inverso ao do envio de dados, onde cada camada no dispositivo de destino remove o cabeçalho de sua respectiva PDU (Protocol Data Unit) e passa os dados restantes para a camada superior, até que a mensagem original seja recuperada pela aplicação.
O processo ocorre na ordem inversa, de baixo para cima (Física $\rightarrow$ Link de Dados $\rightarrow$ Rede $\rightarrow$ Transporte $\rightarrow$ Aplicação).
## 1. Camada Física (1)
O processo começa quando os bits chegam ao dispositivo através do **Meio** físico.
- Os **bits** (10101010) são **demodulados e decodificados** pelo _hardware_ da placa de rede.
- Os bits são remontados e passados como um **Quadro** para a Camada Link de Dados.
## 2. Camada Link de Dados (2)
Esta camada processa o **Quadro** recebido.
- O cabeçalho do Quadro é inspecionado. Ele contém informações cruciais, como o **endereço MAC de destino**.
- O cabeçalho do Quadro também informa qual é o **protocolo de rede de destino** (ex: **IPv4** ou **IPv6**), permitindo que os dados sejam passados corretamente para a Camada de Rede.
- O cabeçalho do Quadro é removido, restando o **Datagrama IP**.
## 3. Camada de Rede (3)
A Camada de Rede processa o **Datagrama IP**.
- O Datagrama IP (ex: **Datagrama IPv4**) é verificado para garantir que o endereço IP de destino seja o do hospedeiro (host).
- O cabeçalho IP contém a informação sobre **qual é o protocolo de destino** na Camada de Transporte (ex: **TCP, UDP, ICMP** ou **IGMP**).
- O cabeçalho IP é removido, restando o **Segmento TCP** ou o **Datagrama UDP**.
## 4. Camada de Transporte (4)
Esta camada lida com o **Segmento TCP** ou o **Datagrama UDP**, desmultiplexando os dados para a aplicação correta.
### A. TCP (Transmission Control Protocol)
- **Orientado à Conexão e Confiável:** O TCP é responsável por **colocar os segmentos recebidos em ordem**. Ele também lida com retransmissão de pacotes perdidos (caso a camada superior não tenha feito).
- **Porta de Destino:** O cabeçalho do Segmento TCP contém a **Porta de destino**, que identifica o processo da aplicação que deve receber os dados.
### B. UDP (User Datagram Protocol)
- **Sem Conexão e Não Confiável:** No UDP, a **verificação se os dados estão em ordem e não foram perdidos deverá ser feita pela aplicação**, pois o UDP não oferece esses serviços.
- **Porta de Destino:** Assim como o TCP, usa a Porta de Destino para identificar a aplicação.
## 5. Camada de Aplicação (5)
É o estágio final do desencapsulamento.
- O protocolo de transporte (TCP/UDP) entrega a **Mensagem** à aplicação de destino, que está "**escutando**" a porta de destino específica.
- A **Mensagem** é processada pelo software do usuário final (ex: seu navegador processa um arquivo HTML via HTTP).
---
### Visão Geral das PDUs no Desencapsulamento
|   |   |   |   |
|---|---|---|---|
|**Camada**|**PDU Recebida**|**Ação**|**PDU Resultante**|
|**Aplicação**|Mensagem|Processada pelo software|(Dados do Usuário)|
|**Transporte**|Segmento TCP / Datagrama UDP|Desmultiplexa pela porta de destino|Mensagem|
|**Rede**|Datagrama IP|Remove cabeçalho IP (checa o protocolo de transporte)|Segmento TCP / Datagrama UDP|
|**Link de Dados**|Quadro|Remove cabeçalho do quadro (checa o protocolo de rede)|Datagrama IP|
|**Física**|Bits|Decodifica e remontagem|Quadro|