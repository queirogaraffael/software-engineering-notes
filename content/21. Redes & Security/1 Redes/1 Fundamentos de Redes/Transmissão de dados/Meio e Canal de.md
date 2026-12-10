Para que a comunicação ocorra em uma rede, os dados precisam ser transportados de um ponto a outro. Essa jornada é feita através de um **meio de transmissão** e utilizando um **canal de comunicação**. Embora frequentemente usados de forma interligada, é importante entender a distinção entre eles.
### 1. Meios de Transmissão
O **meio de transmissão** é o ambiente físico ou a infraestrutura pela qual os dados viajam. É o suporte físico que permite a propagação dos sinais. Podemos classificá-los em:
### a) Sem Meio (Sem Fio)
Neste caso, os dados são transmitidos através de ondas eletromagnéticas que se propagam pelo ar ou vácuo.
- **Características:**
	- Não exige cabeamento físico.
	- Flexibilidade e mobilidade.
	- Suscetível a interferências eletromagnéticas, atenuação e barreiras físicas.
- **Exemplos:**
	- **Ondas de rádio:** Utilizadas em Wi-Fi, Bluetooth, rádio FM/AM, telefonia celular.
	- **Micro-ondas:** Utilizadas em enlaces de longa distância e comunicação via satélite.
	- **Infravermelho:** Utilizado em controles remotos e algumas comunicações de curta distância.
### b) Cabos (Com Fio)
Aqui, os dados são transmitidos através de um meio físico delimitado por um cabo.
- **i. Cabos Metálicos:**
	- **Princípio de Transmissão:** Utilizam impulsos elétricos para representar os dados.
	- **Características:**
		- Custo relativamente baixo.
		- Boa resistência a interferências eletromagnéticas (especialmente se blindados).
		- Distância e velocidade limitadas pela atenuação do sinal elétrico.
	- **Exemplos:**
		- **Cabo de Par Trançado (UTP/STP):** Os mais comuns em redes locais (Ethernet). Os fios são trançados em pares para reduzir a interferência.
		- **Cabo Coaxial:** Usado em TVs a cabo e redes Ethernet mais antigas (10Base2, 10Base5).
- **ii. Fibra Óptica:**
	- **Princípio de Transmissão:** Utilizam pulsos luminosos (luz) para representar os dados.
	- **Características:**
		- Altíssima largura de banda (velocidade).
		- Grandes distâncias sem necessidade de repetição de sinal.
		- Imunidade a interferências eletromagnéticas.
		- Custo inicial mais elevado que o cabeamento metálico.
	- **Exemplos:**
		- **Monofibra (Single-mode):** Para longas distâncias, como em redes metropolitanas e de longa distância.
		- **Multifibra (Multi-mode):** Para distâncias mais curtas, como em redes de campus ou dentro de data centers.
### 2. Canais de Comunicação
Enquanto o meio é o físico, o **canal de comunicação** refere-se à capacidade ou à forma como a informação é organizada e transmitida sobre esse meio. Um meio físico pode conter um ou vários canais de comunicação.
Podemos categorizar os canais de comunicação com base na forma como as frequências (ou larguras de banda) são utilizadas:
### a) Uso de Apenas Uma Frequência (Transmissão Unicanal ou Banda Base)
Neste tipo de transmissão, todo o espectro do canal é dedicado a um único sinal digital em um determinado momento.
- **Características:**
	- Toda a capacidade do meio é usada para uma única transmissão.
	- Sinal digital, sem modulação complexa.
	- Ideal para transmissões diretas e rápidas em curtas distâncias.
- **Exemplos:**
	- **Redes Ethernet tradicionais (10Base-T, 100Base-T, Gigabit Ethernet) sobre par trançado:** O cabo UTP transporta um único sinal digital em cada par de fios, ou em todos os pares no caso de Gigabit Ethernet e superior, que é um único "canal" de dados de alta velocidade. Se houver mais de uma transmissão, elas se alternam rapidamente (no caso de Half-Duplex) ou usam pares separados (no caso de Full-Duplex, como discutido na seção de Modos de Transmissão).
	- **Comunicação serial direta:** Como de um computador para uma impressora via porta serial antiga.
### b) Uso de Várias Frequências (Transmissão Multicanal ou Banda Larga)
Neste tipo de transmissão, o meio é dividido em múltiplos canais de frequência, permitindo que vários sinais sejam transmitidos simultaneamente.
- **Características:**
	- Permite a transmissão de múltiplos sinais analógicos ou digitais modulados ao mesmo tempo.
	- Técnicas de multiplexação são usadas para dividir o meio em diferentes canais de frequência.
	- Ideal para transmitir diferentes tipos de dados ou múltiplos fluxos de dados.
- **Exemplos:**
	- **TV a cabo:** Um único cabo coaxial transporta dezenas ou centenas de canais de TV diferentes, cada um em uma frequência diferente.
	- **Rádio e televisão (broadcast):** Diferentes estações transmitem em diferentes frequências através do ar.
	- **ADSL/VDSL:** A linha telefônica de cobre, que originalmente transportava apenas voz, é dividida em diferentes frequências para voz, download e upload de dados.
	- **WDM (Wavelength Division Multiplexing) em fibra óptica:** Múltiplos sinais de luz de diferentes comprimentos de onda (equivalente a diferentes frequências) são transmitidos simultaneamente por uma única fibra óptica, criando vários canais lógicos.
### Relação entre Meio e Canal
O meio é o "caminho físico", e o canal é a "estrada" lógica ou a forma como os dados são organizados e trafegam nesse caminho. Um único meio físico pode suportar múltiplos canais de comunicação, especialmente com o uso de técnicas de multiplexação, como visto na transmissão multicanal. A escolha do meio e do tipo de canal depende das necessidades de largura de banda, distância, custo e ambiente de rede.