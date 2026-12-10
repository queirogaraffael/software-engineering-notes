![[1. Engenharia de Software/attachments/84aefec5-e3b0-428c-be04-dc7745e66b1e/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/c742cedc-ada2-4b56-b164-b5a10046dc52/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/90c28c6d-10eb-4326-8967-b9f46d0e89eb/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/da8e2dd2-08b7-431a-80fc-cdd4759316de/Attachments/image.png|image.png]]
  
O TCP/IP é um conjunto de protocolos de comunicação que define como os dados devem ser empacotados, endereçados, transmitidos, roteados e recebidos. É o modelo padrão usado para a internet e a maioria das redes de computadores.
## Modelo TCP/IP vs. Modelo OSI
![[1. Engenharia de Software/attachments/6923a249-74fb-4c71-a922-95020414eaab/Attachments/image.png|image.png]]
O modelo TCP/IP é frequentemente comparado ao modelo OSI, mas possui menos camadas. Existem duas representações comuns do modelo TCP/IP.
- **Representação tradicional (RFC 1122 e 1123)**: Possui 4 camadas.
- **Representação moderna (A. Tanenbaum, D. Comer)**: Possui 5 camadas, sendo mais parecida com o modelo OSI.
A camada "Rede" no modelo TCP/IP também é chamada de camada "Internet". 3
## Encapsulamento no TCP/IP
![[1. Engenharia de Software/attachments/7bebc70a-ac3c-456f-a499-572ac1b075fa/Attachments/image.png|image.png]]
O processo de encapsulamento no TCP/IP envolve a adição de cabeçalhos em cada camada para formar as PDUs (Unidades de Dados de Protocolo) específicas.
1. **Aplicação**: Os dados do aplicativo formam uma **Mensagem**.
2. **Transporte**: A mensagem é encapsulada para se tornar um **Segmento TCP** ou **Datagrama UDP**.
3. **Rede**: O segmento/datagrama da camada de transporte é encapsulado para formar um **Datagrama IP**.
4. **Link de dados**: O datagrama IP é encapsulado para formar um **Quadro**.
### Identificadores em Cada Camada
Para que o desencapsulamento funcione corretamente no destino, cada camada usa identificadores específicos (SAPs - Pontos de Acesso ao Serviço) em seus cabeçalhos.
- **Camada de Transporte**: Utiliza o **número de porta de origem e de destino** no cabeçalho para identificar qual protocolo de aplicação (ex: HTTP, FTP) deve receber os dados.
- **Camada de Link de Dados**: Utiliza o campo **EtherType** no cabeçalho do quadro para indicar qual protocolo de rede está sendo transportado (ex: IPv4, IPv6 ou ICMP).
## Subcamadas em Tecnologias Específicas
As camadas inferiores do modelo (Link de Dados e Física) são detalhadas de maneiras diferentes dependendo da tecnologia de rede, como Ethernet e Wi-Fi.
### Ethernet
![[1. Engenharia de Software/attachments/907f6c47-2b9d-4192-bcb6-f97673f730bf/Attachments/image.png|image.png]]
- **Camada de Link de Dados (Enlace)**: É dividida em duas subcamadas:
	- **LLC (Logical Link Control, IEEE 802.2)**: Responsável pelo controle do link lógico. 9999
	- **MAC (Medium Access Control, IEEE 802.3)**: Responsável pelo controle de acesso ao meio. 10101010
- **Camada Física**: Corresponde à camada Física da Ethernet.
### Wi-Fi
![[1. Engenharia de Software/attachments/e49e87be-ae28-493b-afba-b9275dc43477/Attachments/image.png|image.png]]
- **Camada de Link de Dados (Enlace)**: Também é dividida em LLC e MAC.
	- **LLC (Logical Link Control, IEEE 802.2)**: Controle do link lógico.
	- **MAC (Medium Access Control, IEEE 802.11)**: Controle de acesso ao meio.
- **Camada Física**: É dividida em duas subcamadas:
	- **PLCP (Physical Layer Convergence Procedure)**: Procedimento de convergência da camada física.
	- **PMD (Physical Medium Dependent)**: Dependente do meio físico.