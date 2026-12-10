O modo Full-Duplex (FDX) representa a forma mais eficiente de comunicação em redes, permitindo que os dispositivos transmitam e recebam dados **simultaneamente**. Ao contrário do Half-Duplex, onde a comunicação se alterna, no Full-Duplex não há necessidade de esperar que o outro lado termine sua transmissão para iniciar a sua.
### Como Funciona o Full-Duplex?
![[1. Engenharia de Software/attachments/32040655-33d3-4fa6-b8eb-2e26d7ccf9f3/Attachments/Screenshot_2025-06-02_080548.png]]
![[1. Engenharia de Software/attachments/074a5efd-068e-4d38-b8f4-8a03539ea36d/Attachments/Screenshot_2025-06-02_080615.png]]
Existem duas abordagens principais para implementar a comunicação Full-Duplex:
### 1. Dois Canais Simplex Independentes
![[1. Engenharia de Software/attachments/e6766ff3-d283-4491-9127-87a44da087c3/Attachments/Screenshot_2025-06-02_080653.png]]
Esta é a forma mais comum e intuitiva de implementar o Full-Duplex. Ela consiste em utilizar **dois canais Simplex separados**, um dedicado para transmissão (Tx) e outro para recepção (Rx).
- **Ilustração:** Imagine o dispositivo A enviando dados para B por um "caminho" exclusivo de transmissão, enquanto B envia dados para A por um "caminho" exclusivo de recepção, e ambos os processos ocorrem ao mesmo tempo.
	- `A <--- (Recepção) --- B`
	- `A --- (Transmissão) ---> B`
- **Exemplos práticos de uso com dois canais Simplex:**
	- **Fibras ópticas com duas fibras:** A implementação mais comum de fibra óptica utiliza duas fibras: uma para o tráfego de saída e outra para o tráfego de entrada, permitindo a comunicação simultânea.
	- **Par trançado (UTP) em redes Fast Ethernet (100 Mbit/s) de forma opcional:** Embora o Fast Ethernet possa operar em Half-duplex, ele pode ser configurado para operar em Full-duplex utilizando dois pares de fios dentro do cabo UTP, um para transmissão e outro para recepção. Isso evita colisões e aumenta a largura de banda efetiva.
		- **Exemplo visual:** Em um cabo de rede UTP para Fast Ethernet, normalmente são utilizados dois pares de fios: um par para transmitir (por exemplo, laranja/laranja-branco) e outro par para receber (por exemplo, verde/verde-branco).
### 2. Um Canal Bidirecional com Sistemas de Multiplexação
Em alguns casos, a comunicação Full-Duplex pode ser realizada sobre **um único canal bidirecional** através do uso de **sistemas de multiplexação**. A multiplexação permite a divisão de um canal físico em múltiplos canais lógicos, permitindo que mais de uma transmissão ocorra simultaneamente.
- **Ilustração:** Neste cenário, o mesmo canal físico entre A e B é utilizado para transmitir e receber ao mesmo tempo, graças a técnicas que organizam o fluxo de dados.
	- `A <--- (Tx e Rx simultâneos) ---> B`
- **Exemplos práticos de multiplexação para Full-Duplex:**
	- **WDM (Wavelength Division Multiplexing - Multiplexação por Divisão de Comprimento de Onda):** Esta é uma tecnologia chave em fibras ópticas que permite o envio de múltiplos sinais de dados simultaneamente em uma única fibra, cada um utilizando um comprimento de onda de luz diferente (ou seja, uma cor diferente). Para Full-Duplex, pode-se usar um comprimento de onda para a transmissão e outro para a recepção no mesmo cabo de fibra.
	- **TDM (Time Division Multiplexing - Multiplexação por Divisão de Tempo) e FDM (Frequency Division Multiplexing - Multiplexação por Divisão de Frequência):** Embora não explicitamente mostrados, esses são outros exemplos de multiplexação que podem ser usados para alcançar a comunicação Full-Duplex, dividindo o tempo ou a frequência do canal entre transmissão e recepção.
### Full-Duplex "Híbrido"
Existe também uma abordagem que combina elementos de ambos os conceitos, sendo amplamente utilizada em tecnologias mais avançadas:
- **Par trançado a partir de 1 Gbit/s (Gigabit Ethernet) e superiores:** Redes Gigabit Ethernet (1 Gbit/s) e velocidades superiores que utilizam cabos de par trançado (como Cat5e, Cat6, etc.) alcançam Full-Duplex utilizando **todos os quatro pares de fios** do cabo simultaneamente para transmitir e receber. Isso é possível através de técnicas de cancelamento de eco e processamento de sinal avançado que permitem que dados sejam enviados e recebidos sobre os mesmos pares de fios ao mesmo tempo.
	- **Exemplo visual:** Em Gigabit Ethernet, cada um dos quatro pares de fios dentro do cabo UTP é usado bidirecionalmente para transmissão e recepção, permitindo que a largura de banda seja significativamente maior.
- **Telefonia fixa:** A comunicação telefônica tradicional é um exemplo clássico de Full-Duplex.
### Vantagens do Full-Duplex:
- **Maior Velocidade Efetiva:** A comunicação simultânea dobra a capacidade de transmissão de dados em comparação com o Half-duplex.
- **Sem Colisões:** Em redes como Ethernet, o Full-duplex elimina o problema de colisões de dados, tornando a comunicação mais eficiente e confiável.
- **Melhor Desempenho:** Ideal para aplicações que exigem alta largura de banda e baixa latência, como streaming de vídeo, jogos online e videoconferências.
O modo Full-Duplex é o padrão na maioria das redes modernas devido à sua eficiência e capacidade de maximizar o desempenho da comunicação.