A Camada Física (Camada 1 do Modelo OSI) é a camada mais baixa da pilha de protocolos. Ela lida com a **transmissão real dos bits brutos** através do meio físico de comunicação.
## Função e Definição
Esta camada tem a responsabilidade de garantir que o sinal seja transmitido de um dispositivo para o outro.
- **Definição:** O funcionamento da Camada Física é **definido pelo hardware da máquina** e depende diretamente da **arquitetura de rede sendo usada** (como Ethernet, Wi-Fi, Fibra Ótica, etc.).
- **PDU:** A unidade de dados (PDU) desta camada são os **Bits**.
## Processamento de Dados
A Camada Física recebe o **Quadro** (ou Célula) da Camada Link de Dados e o prepara para envio:
- **Codificação e Modulação:** A Camada Física **codifica e modula o quadro (ou célula)** para que ele possa ser enviado ao meio físico. * **Codificação:** Define como os _bits_ (0s e 1s) são representados (ex: por níveis de tensão elétrica em um cabo).
	- **Modulação:** Converte os dados digitais em sinais analógicos (ex: ondas de rádio no Wi-Fi) para transmissão.
## Elementos Chave
A Camada Física abrange especificações para:
1. **Meios de Transmissão:** Define as características do meio físico (cabos de cobre, fibra ótica, rádio frequência).
2. **Taxas de Dados:** Determina a velocidade de transmissão dos bits (ex: 100 Mbps, 1 Gbps, 10 Gbps).
3. **Topologia Física:** Especifica o arranjo físico dos dispositivos de rede.
4. **Hardware:** Componentes como placas de rede, repetidores, cabos e conectores atuam primariamente nesta camada.
Esta camada encerra o processo de encapsulamento e inicia o processo inverso (desencapsulamento) no destino.