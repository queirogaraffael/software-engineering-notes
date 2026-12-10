![[1. Engenharia de Software/attachments/df06e74b-4d5c-4e30-b049-6966ec2e2562/Attachments/image.png|image.png]]
A Camada de Transporte é a quarta camada da pilha TCP/IP (quarta do modelo OSI) e é implementada pelo **Sistema Operacional** do hospedeiro (host). Sua principal responsabilidade é fornecer a **comunicação de ponta a ponta** entre processos de aplicação nos dispositivos finais.
## Funcionamento e PDU
A camada de Transporte recebe a **Mensagem** da Camada de Aplicação e a divide em unidades menores para transmissão.
- **PDU (Protocol Data Unit):** A PDU desta camada é o **Segmento** (no TCP) ou o **Datagrama** (no UDP).
- **Segmentação:** O processo de divisão da **Mensagem** em pacotes menores (Segmentos ou Datagramas) ocorre nesta camada.
## Os Protocolos de Transporte: TCP vs. UDP
Esta camada é dominada por dois protocolos principais que oferecem serviços de qualidade de serviço (QoS) muito distintos:
|   |   |   |
|---|---|---|
|**Característica**|**TCP (Transmission Control Protocol)**|**UDP (User Datagram Protocol)**|
|**PDU**|**Segmento TCP**|**Datagrama UDP**|
|**Confiabilidade**|**Confiável** (Garante a entrega e ordem)|**Não Confiável** (Não garante entrega ou ordem)|
|**Conexão**|**Orientado à Conexão** (Requer _handshake_ inicial)|**Sem Conexão** (Não estabelece conexão prévia)|
|**Complexidade**|**Maior complexidade** (Maior _overhead_ para controle de fluxo e erro)|**Mais simples e ágil** (Mínimo _overhead_)|
|**Uso**|Aplicações que exigem integridade: **HTTP, FTP, E-mail** (SMTP/IMAP/POP3), SSH.|Aplicações de tempo real: **Streaming, Videoconferência, Voz sobre IP (VoIP), Jogos online, DNS, DHCP.**|
---
## Camada de Segurança (TLS)
O **TLS (Transport Layer Security)**, apesar de ter a palavra "Transport" no nome e atuar logo acima desta camada, é considerado uma **camada de criptografia a nível de aplicação** na arquitetura TCP/IP, que substituiu o SSL (Secure Socket Layer).
- **Função:** Garante a segurança, criptografando os dados **antes** que sejam entregues ao TCP/UDP.
- **Correlação com OSI:** Funcionalmente, ele assume as responsabilidades das camadas de **Apresentação (6)** e **Sessão (5)** do Modelo OSI.
---
## Contexto da Pilha TCP/IP
É importante lembrar que esta camada trabalha em conjunto com as demais:
- **Acima (Aplicação):** Recebe as **Mensagens** dos protocolos de aplicação (HTTP, DNS, etc.).
- **Abaixo (Rede/Internet):** Após a segmentação, os pacotes são passados para a Camada de Rede (ou **Internet**, que significa "**entre redes**" – _inter + net_), onde o Protocolo IP adicionará o endereçamento lógico para roteamento.
- **Base (Hardware):** As camadas de Link de dados e Física são definidas pela **arquitetura de rede sendo usada** (**Ethernet, Wi-Fi**, ATM, Frame Relay, etc.).