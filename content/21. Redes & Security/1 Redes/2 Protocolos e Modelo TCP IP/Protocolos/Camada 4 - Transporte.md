A Camada de Transporte é responsável pela comunicação ponta a ponta entre as aplicações. Ela utiliza o conceito de **portas** para direcionar os dados ao protocolo de aplicação correto e oferece dois principais protocolos de transporte: TCP e UDP.
## O Papel das Portas
A **porta** é um número que é adicionado ao cabeçalho da PDU (Unidade de Dados de Protocolo) para identificar o protocolo de aplicação de destino. Na prática, a mensagem é entregue para a aplicação que estiver "escutando" aquela porta específica.
## Comparativo: TCP vs. UDP
|   |   |   |
|---|---|---|
|Característica|TCP (Transmission Control Protocol)|UDP (User Datagram Protocol)|
|**Conexão**|Orientado à conexão|Sem conexão|
|**Confiabilidade**|Confiável|Não confiável|
|**Nome da PDU**|Segmento TCP|Datagrama UDP|
---
## TCP (Transmission Control Protocol)
O TCP é um protocolo confiável, o que significa que ele possui recursos para garantir a entrega ordenada e confirmada dos dados.
- Os segmentos TCP são numerados.
- Há confirmação de recebimento dos segmentos.
- Os segmentos são colocados em ordem no destino.
## UDP (User Datagram Protocol)
O protocolo UDP não tem os recursos de confiabilidade do TCP. Ele é mais simples e rápido, mas não garante a entrega ou a ordem dos pacotes.
- Caso recursos como numeração e confirmação de recebimento sejam necessários, eles deverão ser implementados na própria aplicação.
- **Exemplos de protocolos de aplicação que fazem uso do UDP:**
	- DNS
	- DHCP
	- RIP
	- OSPF