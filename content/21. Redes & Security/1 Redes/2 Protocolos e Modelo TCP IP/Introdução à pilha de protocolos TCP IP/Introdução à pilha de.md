A **Pilha de Protocolos TCP/IP** (Transmission Control Protocol/Internet Protocol) é o conjunto de regras e procedimentos que governam a comunicação na **Internet** e em muitas redes privadas. Ela não é um protocolo único, mas sim uma **suíte** (ou _suite_) de protocolos que trabalham juntos para garantir que os dados sejam enviados e recebidos com sucesso entre diferentes dispositivos.
---
## TCP/IP: Uma Pilha (Suite) de Protocolos
Conforme indicado, o TCP/IP é uma pilha de protocolos, o que significa que há **diversos protocolos** que podem ser usados em cada camada, dependendo da necessidade de serviço.
### O Modelo de 4 Camadas
Embora existam variações, o modelo TCP/IP é geralmente dividido em quatro camadas principais:
|   |   |   |   |
|---|---|---|---|
|**Nº**|**Camada**|**Protocolos Chave**|**Função Principal**|
|**4**|**Aplicação**|HTTP, SMTP, FTP, DNS, SSH|Interage diretamente com o software aplicativo do usuário (navegador, cliente de e-mail, etc.).|
|**3**|**Transporte**|**TCP**, **UDP**|Oferece comunicação de ponta a ponta e segmentação de dados entre processos.|
|**2**|**Rede** (ou Internet)|**IP**, ICMP, ARP|Responsável pelo endereçamento lógico e roteamento dos pacotes (datagramas) entre diferentes redes.|
|**1**|**Acesso à Rede**|Ethernet, Wi-Fi, Token Ring|Responsável pela transmissão física e acesso ao meio da rede.|
---
## Os Protocolos Chave: TCP e IP
O TCP e o IP dão nome à pilha e são, de fato, os protocolos **mais usados** nas suas respectivas camadas.
### 1. TCP (Transmission Control Protocol)
- **Camada:** Transporte
- **Função:** O TCP é o protocolo padrão para comunicação **confiável** e **orientada à conexão**.
- **Detalhes:**
	- Garante que todos os pacotes de dados cheguem ao destino e na ordem correta.
	- Controla o fluxo e lida com a retransmissão de pacotes perdidos, utilizando um _handshake_ de três vias para estabelecer a conexão.
	- É usado por serviços que exigem alta integridade de dados, como navegação web (**HTTP**), transferência de arquivos (**FTP**) e e-mail (**SMTP**).
### 2. IP (Internet Protocol)
- **Camada:** Rede (ou Internet)
- **Função:** O IP é o protocolo responsável pelo **endereçamento lógico** (endereços IP) e pelo **roteamento** dos pacotes de dados (datagramas) através da rede.
- **Detalhes:**
	- É um protocolo **não confiável** e **sem conexão** (o IP apenas tenta enviar o pacote, cabendo ao TCP garantir a entrega).
	- Ele define a estrutura de endereço que permite que roteadores em todo o mundo encaminhem pacotes ao seu destino correto.
	- As versões mais comuns são o **IPv4** e o **IPv6**.
---
## 📦 Outros Protocolos Essenciais na Pilha
Embora TCP e IP sejam centrais, há muitos **outros protocolos** que podem ser usados para diferentes finalidades:
|   |   |   |
|---|---|---|
|**Protocolo**|**Camada**|**Uso**|
|**UDP** (User Datagram Protocol)|**Transporte**|Usado quando a velocidade é mais importante que a confiabilidade (ex: streaming de vídeo/áudio, jogos, DNS). É **não confiável** e **sem conexão**.|
|**HTTP** (Hypertext Transfer Protocol)|**Aplicação**|O protocolo básico para a comunicação web.|
|**DNS** (Domain Name System)|**Aplicação**|Traduz nomes de domínio legíveis por humanos (ex: https://www.google.com/search?q=google.com) em endereços IP.|
|**ARP** (Address Resolution Protocol)|**Rede** (ou Link/Acesso à Rede)|Mapeia um endereço IP para um endereço físico (MAC) na rede local.|
|**ICMP** (Internet Control Message Protocol)|**Rede**|Usado por dispositivos de rede (como roteadores) para enviar mensagens de erro e informações operacionais (ex: o comando **Ping**).|