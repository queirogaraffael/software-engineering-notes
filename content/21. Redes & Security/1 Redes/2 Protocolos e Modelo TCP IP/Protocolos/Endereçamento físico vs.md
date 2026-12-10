![[1. Engenharia de Software/attachments/f846e0c3-5f7e-4442-870d-23028979a9a5/Attachments/Screenshot_2025-07-02_093721.png]]
![[1. Engenharia de Software/attachments/dc6c0607-72a4-413d-ae43-6010fd9f959b/Attachments/Screenshot_2025-07-02_093731.png]]
Em redes de computadores, a comunicação entre dispositivos depende de dois tipos fundamentais de endereçamento: o **físico** e o **lógico**. Cada um opera em uma camada diferente do modelo de rede e tem uma função específica para garantir que os dados cheguem do ponto A ao ponto B.
---
## Tabela Comparativa
|   |   |   |
|---|---|---|
|Característica|Endereço Físico (Endereço MAC)|Endereço Lógico (Endereço IP)|
|**Tipo**|Endereço de hardware|Endereço de software|
|**Dependência**|Arquitetura da rede (Ethernet, Wi-Fi)|Pilha de protocolos (TCP/IP)|
|**Camada OSI**|Camada 2 (Enlace)|Camada 3 (Rede)|
|**Unidade de Dados**|Usado por **quadros** (frames)|Usado por **datagramas IP** (packets)|
|**Alcance**|Funciona apenas na **mesma rede local (LAN)**|Atravessa **redes diferentes (WAN)**|
|**Roteamento**|Não é roteável|É roteável|
|**Origem**|Gerado pela porta/interface de rede|Definido via software (manual ou DHCP)|
|**Equipamento**|**Switch**|**Roteador**|
---
## Endereço fisico (endereço mac)
O endereço físico, mais conhecido como endereço MAC (Media Access Control), é um identificador único gravado na interface de rede do dispositivo pelo fabricante. Ele é usado para a entrega de dados dentro de uma mesma rede local.
- **Endereço de hardware**: Fixo e atrelado à placa de rede.
- **Camada 2**: Opera na camada de Enlace do modelo OSI.
- **Usado por quadros**: A unidade de dados na camada 2 é o quadro, e ele carrega o endereço MAC de origem e destino.
- **Comunicação Local**: Quando um dispositivo (Máquina A) quer enviar dados para outro na mesma rede (Máquina B), ele usa o endereço MAC da máquina de destino para endereçar o quadro. O switch é o equipamento responsável por encaminhar o quadro para a porta correta com base no MAC de destino.

> Quando a Máquina A envia um dado para a Máquina B (na mesma rede), o quadro (camada 2) é endereçado com o Endereço MAC da máquina de destino (B).
---
## Endereço lógico (endereço ip)
O endereço lógico, ou endereço IP (Internet Protocol), é um identificador configurado por software que localiza um dispositivo em uma rede. Diferente do MAC, o IP não é fixo e pode mudar dependendo da rede à qual o dispositivo está conectado. ==Sua principal função é permitir a comunicação entre redes distintas.==
- **Endereço de software**: Atribuído ao dispositivo lógica e temporariamente.
- **Camada 3**: Opera na camada de Rede do modelo OSI.
- **Usado por datagramas IP**: A unidade de dados na camada 3 é o datagrama (ou pacote), que contém o endereço IP de origem e destino.
- **Comunicação entre Redes**: Quando um dispositivo precisa se comunicar com outro em uma rede diferente (ex: acessar um servidor na internet), o endereço IP é essencial.
### Como funciona na prática?
O datagrama IP, que contém o endereço IP do destino final, é encapsulado dentro de um quadro.
1. **O Datagrama IP (pacote laranja)**: Ele é criado na origem e seu conteúdo não muda. Ele sempre contém o **endereço IP da máquina de destino final**.

> O datagrama IP (camada 3) mantém o Endereço IP da máquina de destino final durante todo o percurso entre redes.
1. **O Quadro (pacote cinza)**: Ele é usado para o transporte "salto a salto" entre roteadores. O endereço MAC de destino no quadro muda a cada vez que o pacote passa por um roteador. Inicialmente, o quadro é endereçado ao primeiro roteador. Esse roteador, ao receber o pacote, cria um novo quadro para enviá-lo ao próximo roteador, e assim por diante.

> O quadro (camada 2) que carrega o datagrama é endereçado com o Endereço MAC do próximo roteador (Roteador 1) para que o pacote possa sair da rede local.
Em resumo, o **endereço IP** funciona como o endereço completo em uma carta (destinatário final), enquanto o **endereço MAC** funciona como a indicação do próximo carteiro ou agência postal que levará a carta um passo mais perto de seu destino.