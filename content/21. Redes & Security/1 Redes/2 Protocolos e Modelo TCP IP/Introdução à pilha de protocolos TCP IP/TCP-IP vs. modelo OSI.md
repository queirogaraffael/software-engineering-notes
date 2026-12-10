![[1. Engenharia de Software/attachments/2e4faf3d-484b-44d3-a8fe-fae74ef128bc/Attachments/Screenshot_2025-11-09_125326.png]]
![[1. Engenharia de Software/attachments/1d5a73a0-08c2-4be4-8e21-80b9974bdec5/Attachments/Screenshot_2025-11-09_125316.png]]
![[1. Engenharia de Software/attachments/dd44fe1e-bfc5-4ec3-b12b-a619d2607cf9/Attachments/Screenshot_2025-11-09_125307.png]]
TCP/IP vs. Modelo OSI: Uma Visão Geral das Camadas
Os modelos **TCP/IP** (Transmission Control Protocol/Internet Protocol) e **OSI** (Open Systems Interconnection) são estruturas conceituais fundamentais que descrevem as funções de comunicação de uma rede de computadores, dividindo-as em camadas. Embora tenham o mesmo objetivo, eles possuem diferenças em sua estrutura e abordagem, com o TCP/IP sendo o modelo prático usado na internet.
---
## Estrutura de Camadas
O principal ponto de divergência é a contagem e agregação das camadas. O **Modelo OSI** é um modelo teórico de **7 camadas**, enquanto o **Modelo TCP/IP** é um modelo prático comumentamente descrito em **4 ou 5 camadas**.
### Modelo OSI (7 Camadas)
|   |   |   |   |
|---|---|---|---|
|**Nº**|**Camada (Português)**|**Camada (Inglês)**|**Função Principal**|
|**7**|**Aplicação**|Application|Oferece serviços para o usuário final, como e-mail e navegadores.|
|**6**|**Apresentação**|Presentation|Formatação de dados, compressão e **criptografia**.|
|**5**|**Sessão**|Session|Gerenciamento de conexões (sessões) entre as aplicações.|
|**4**|**Transporte**|Transport|Oferece comunicação de ponta a ponta (entre processos), controle de fluxo e erro.|
|**3**|**Rede**|Network|Roteamento e endereçamento lógico (IP) de pacotes entre redes.|
|**2**|**Link de Dados**|Data Link|Transferência de dados confiável entre nós da mesma rede (endereço MAC).|
|**1**|**Física**|Physical|Transmissão de bits brutos pelo meio físico.|
### Modelo TCP/IP (4 Camadas - Mais Comum)
|   |   |   |   |
|---|---|---|---|
|**Camada (Português)**|**Camada (Inglês)**|**Camadas Correlatas no OSI**|**Função Principal**|
|**Aplicação**|Application|Aplicação, Apresentação e Sessão (7, 6, 5)|Interação com o usuário e agregação de funções superiores do OSI.|
|**Transporte**|Transport|Transporte (4)|Comunicação de ponta a ponta (TCP, UDP).|
|**Rede**|Internet/Network|Rede (3)|Roteamento de pacotes (IP) e interconexão de redes.|
|**Acesso à Rede**|Network Access/Link|Link de Dados e Física (2, 1)|Gerenciamento de hardware e transmissão física.|
---
## Correspondência e Detalhes Específicos
As imagens fornecidas destacam os seguintes pontos de correlação entre os modelos:
### 1. Camada de Rede (ou Internet)
- A camada de **Rede** do TCP/IP (muitas vezes chamada de **Internet**) corresponde à camada de **Rede (3)** do Modelo OSI.
- O termo "Internet" aqui se refere a "**entre redes**" (_inter + net_), e não à rede mundial de computadores como um todo, mas sim à funcionalidade de interconectar diferentes redes por meio de roteamento.
### 2. Camadas de Hardware
- As camadas mais baixas do modelo TCP/IP, como a de **Interface com a rede** (Divisão original) ou a combinação de **Link de dados** e **Física** (Divisão moderna, como a de Tanenbaum e Comer), correspondem às camadas de **Link de Dados (2)** e **Física (1)** do OSI.
- Essa camada lida com as **camadas de hardware**, definidas pela arquitetura de rede em uso, como **Ethernet, Wi-Fi**, ATM, ou Frame Relay.
### 3. Camada de Segurança (TLS)
- A camada de **Aplicação** no modelo TCP/IP engloba as responsabilidades das camadas de Aplicação, Apresentação e Sessão do OSI.
- **TLS** (**T**ransport **L**ayer **S**ecurity - Segurança da Camada de Transporte), que substituiu o **SSL** (Secure Socket Layer), atua como uma **camada de criptografia** a nível de Aplicação no modelo TCP/IP (ou entre a Aplicação e a Transporte), correspondendo, em função, às camadas de Apresentação (6) e Sessão (5) do OSI.
---
## Principais Diferenças
|   |   |   |
|---|---|---|
|**Característica**|**Modelo OSI**|**Modelo TCP/IP**|
|**Abordagem**|Teórico e de Referência|Prático e Baseado em Protocolos|
|**Camadas**|7 camadas (separação clara de funções)|4 ou 5 camadas (combinação de funções)|
|**Origem**|Desenvolvido pela ISO (Organização Internacional de Normalização) após o TCP/IP|Criado pela ARPANET, precursor da internet|
|**Uso Atual**|Usado como ferramenta conceitual e educacional|Usado como o padrão **de fato** para a Internet|
|**Robustez**|Mais flexível (independente de protocolo)|Menos flexível, mas mais direto à implementação|
O modelo TCP/IP é a implementação mais conhecida e utilizada, simplificando o modelo OSI ao agrupar as funções de suas camadas superiores (Sessão, Apresentação e Aplicação) em uma única **Camada de Aplicação** e as duas camadas inferiores (Física e Link de Dados) em uma **Camada de Acesso à Rede**.