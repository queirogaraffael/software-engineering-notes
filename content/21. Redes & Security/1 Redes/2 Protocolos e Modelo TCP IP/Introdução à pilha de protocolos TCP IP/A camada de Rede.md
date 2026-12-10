A Camada de Rede (Camada 3 da pilha TCP/IP e do Modelo OSI) é fundamental para a comunicação global. Sua principal função é permitir a **comunicação entre redes diferentes**, definindo o endereçamento lógico e o roteamento dos dados.
## O Protocolo Central: IP
O coração desta camada é o **IP (Internet Protocol)**, que é o **protocolo de comunicação entre redes** ou, simplesmente, o protocolo de rede.
- **PDU (Protocol Data Unit):** A PDU desta camada é o **Datagrama IP** (Datagrama IPv4 ou Datagrama IPv6).
    
	> Importante: Não confunda Datagrama IP com Datagrama UDP (PDU da Camada de Transporte)!
    
- **Função:** O IP encapsula o **Segmento TCP** ou o **Datagrama UDP** adicionando um **cabeçalho IP** (com os endereços lógico de origem e destino). * **Roteamento:** O Datagrama IP é a unidade que o **Roteador** utiliza para permitir a comunicação entre redes diferentes.
## O Endereçamento Lógico (IP)
O Protocolo IP utiliza um **sistema de endereçamento lógico** que é essencialmente o endereço de **software** da máquina.
|   |   |   |
|---|---|---|
|**Característica**|**Endereço Lógico (IP)**|**Endereço Físico (MAC)**|
|**Definição**|Endereçamento de **Software** (o "IP da máquina").|Endereçamento de **Hardware** (endereço MAC).|
|**Camada**|Opera na **Camada de Rede**.|Opera na **Camada de Link de Dados**.|
|**Escopo**|**Atravessa roteadores** (**Roteável**).|**Não atravessa roteadores**.|
|**Validade**|Válido de ponta a ponta na Internet.|Só vale **dentro de uma mesma rede** (ou segmento).|
### Versões do IP
O endereçamento lógico é implementado por duas versões principais do protocolo:
- **IPv4**
- **IPv6**
## Outros Protocolos e Segurança
A Camada de Rede não contém apenas o IP, mas também protocolos auxiliares cruciais para o seu funcionamento e segurança:
|   |   |   |
|---|---|---|
|**Protocolo**|**Nome Completo**|**Função**|
|**ICMP**|Internet Control Message Protocol|Usado para mensagens de **controle e erro**. É o protocolo por trás do comando **Ping**.|
|**IGMP**|Internet Group Message Protocol|Usado para **gerenciar grupos de** _**multicast**_ (transmissão de dados para múltiplos destinatários simultaneamente).|
|**IPsec**|Internet Protocol Security|Um conjunto de protocolos de **segurança** que fornecem criptografia e autenticação na camada IP.|