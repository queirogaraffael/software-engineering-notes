![[1. Engenharia de Software/attachments/bf3978c5-f0f4-41c7-99af-d176066eefc4/Attachments/Screenshot_2025-06-02_084554.png]]
O conceito de **barramento** em redes refere-se a um meio de comunicação compartilhado onde todos os dispositivos estão conectados a um único canal de transmissão. É uma forma de comunicação multiponto, onde o sinal enviado por um dispositivo é potencialmente recebido por todos os outros dispositivos conectados ao mesmo barramento.
### Como Funciona o Barramento
No modelo de barramento, há um único cabo (ou meio de transmissão) que percorre a rede, e cada dispositivo é conectado a esse cabo principal.
- **Comunicação Compartilhada:** Quando um dispositivo (A, B, C ou D na imagem) deseja transmitir dados, ele os envia para o barramento. Os dados viajam ao longo de todo o barramento, e todos os outros dispositivos no barramento "ouvem" o sinal. Somente o dispositivo cujo endereço de destino corresponde ao pacote de dados o processa; os outros o ignoram.
- **Acesso ao Meio:** Como o meio é compartilhado, é essencial um mecanismo de controle de acesso ao meio para evitar que múltiplos dispositivos transmitam ao mesmo tempo e causem colisões de dados (que corromperiam os sinais).
### Uso Histórico em Redes Locais
Historicamente, o barramento era amplamente utilizado em redes locais (LANs), notavelmente com **cabos coaxiais**, formando uma **topologia linear**.
- **Ethernet (10Base2 e 10Base5):** As primeiras implementações da tecnologia Ethernet utilizavam o conceito de barramento em topologias lineares.
	- **10Base2 (ThinNet):** Utilizava cabo coaxial fino e conectores BNC para conectar os computadores em série ao barramento.
	- **10Base5 (ThickNet):** Utilizava cabo coaxial grosso e transceptores para conectar os computadores.
- **Vantagens na Época:** Era relativamente simples de instalar para pequenas redes e economizava cabos em comparação com uma topologia em malha completa.
- **Desvantagens:**
	- **Ponto Único de Falha:** Uma ruptura no cabo principal ou uma conexão defeituosa em qualquer ponto do barramento poderia derrubar toda a rede.
	- **Dificuldade de Expansão:** Adicionar novos dispositivos exigia interromper a rede para fazer a conexão.
	- **Desempenho Limitado:** O meio compartilhado resultava em colisões frequentes em redes com muito tráfego ou muitos dispositivos, diminuindo o desempenho.
	- **Dificuldade de Isolamento de Falhas:** Era complicado identificar o ponto exato de uma falha.
### Aplicações Atuais do Conceito de Barramento
Embora a topologia de barramento linear tenha sido amplamente substituída por topologias em estrela em redes cabeadas devido às suas desvantagens de desempenho e resiliência, o conceito de barramento (meio compartilhado) ainda é relevante em diversos contextos:
- **Redes Wi-Fi:** As redes sem fio (Wi-Fi) utilizam um sistema semelhante ao barramento. O ar (ou espectro eletromagnético) é o meio compartilhado. Quando um dispositivo sem fio transmite, todos os outros dispositivos dentro do alcance do ponto de acesso (AP) ou do transmissor podem "ouvir" o sinal. Mecanismos como CSMA/CA (Carrier Sense Multiple Access with Collision Avoidance) são empregados para tentar minimizar as colisões, uma vez que colisões não podem ser detectadas facilmente no ar como nos cabos.
- **Barramentos Internos de Computadores:** Dentro de um computador, a comunicação entre a CPU, memória e outros componentes é feita através de barramentos (como o barramento PCI Express), onde múltiplos componentes compartilham um conjunto de linhas de comunicação.
- **Redes de Sensores Sem Fio (WSN):** Em algumas WSNs, os sensores podem operar em um modelo de barramento sem fio para transmitir dados para um nó coletor.
- **Outras Aplicações Específicas:** Conforme mencionado, há momentos específicos em que o conceito de barramento ainda é usado ou é fundamental para entender outras topologias e equipamentos de rede mais complexos. Isso será explorado em mais detalhes nas seções sobre "Topologias de Rede" (onde se discute como o barramento se encaixa na evolução das topologias) e "Equipamentos de Rede" (onde se verá como dispositivos como hubs, que operam em um princípio de barramento, foram superados por switches).
Em suma, embora a topologia de barramento linear tenha se tornado obsoleta para a maioria das LANs modernas, o princípio de um meio de comunicação compartilhado continua sendo um conceito fundamental na arquitetura de redes, especialmente em ambientes sem fio e em barramentos de sistemas internos.