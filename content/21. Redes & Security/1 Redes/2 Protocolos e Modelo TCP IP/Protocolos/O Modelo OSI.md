![[1. Engenharia de Software/attachments/c5d88cc0-32a8-4650-9e61-c0b1b0219205/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/a47b114b-41d6-485c-b273-31c6f9de0b06/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/2231350e-764d-41fe-94a0-d90f1fc6122f/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/c4b989b9-3977-4f7f-9b0a-c409191d5485/Attachments/image.png|image.png]]
O Modelo de Referência OSI (Open Systems Interconnection) é um modelo conceitual que padroniza as funções de um sistema de comunicação ou de rede em sete camadas de abstração. 1 Cada camada serve à camada acima dela e é servida pela camada abaixo.
---
## As Sete Camadas do Modelo OSI
O modelo é dividido em sete camadas, cada uma com uma função específica no processo de comunicação em rede.
- **7 - Aplicação**: É a camada mais próxima do usuário. Fornece os protocolos que permitem que os aplicativos acessem os serviços de rede, como navegadores e e-mail.
- **6 - Apresentação**: Garante que os dados sejam apresentados em um formato que o dispositivo receptor possa entender. É responsável pela tradução, compressão e criptografia dos dados.
- **5 - Sessão**: Permite que duas aplicações em computadores diferentes estabeleçam, gerenciem e terminem uma conexão, chamada de sessão.
- **4 - Transporte**: Esta camada é responsável pelo transporte dos dados, garantindo a entrega confiável e ordenada dos pacotes.
- **3 - Rede**: É responsável pelo endereçamento lógico e pelo roteamento dos pacotes através da rede.
- **2 - Link de dados**: Também chamada de "Enlace de dados" ou "Enlace", esta camada cuida do endereçamento físico e do controle de acesso ao meio.
- **1 - Física**: Define as especificações elétricas e físicas dos dispositivos. Trata da transmissão e recepção dos bits brutos através do meio físico (cabos, fibra ótica, rádio).
---
## Encapsulamento e Desencapsulamento
Para que os dados viajem pela rede, eles passam por um processo chamado **encapsulamento** na origem e **desencapsulamento** no destino.
### Encapsulamento (Origem)
No dispositivo transmissor, os dados descem pelas camadas. Cada camada adiciona suas próprias informações de controle (cabeçalhos) aos dados recebidos da camada superior.
1. O processo começa com os dados do aplicativo na camada de Aplicação.
2. Conforme os dados descem, as camadas de Apresentação, Sessão, Transporte, Rede e Link de Dados adicionam seus respectivos cabeçalhos.
3. O resultado final é um "pacote de dados" que é enviado pela camada Física através do meio de rede.

> Os dados originais são encapsulados com informações de controle (cabeçalhos) de cada camada, formando um pacote final.
Do ponto de vista de uma camada inferior, como a de Transporte, todos os dados recebidos das camadas superiores (Sessão, Apresentação e Aplicação) são simplesmente "dados". A camada de Transporte então adiciona seu próprio cabeçalho para criar um segmento.

> A camada de Transporte recebe os dados das camadas superiores e os encapsula com seu próprio cabeçalho.
### Desencapsulamento (Destino)
No dispositivo receptor, ocorre o processo inverso. O pacote de dados sobe pelas camadas e cada uma delas remove o cabeçalho correspondente, lendo as informações de controle e passando o restante para a camada superior, até que os dados originais cheguem ao aplicativo de destino.