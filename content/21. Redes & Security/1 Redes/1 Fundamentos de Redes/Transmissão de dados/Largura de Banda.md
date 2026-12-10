A largura de banda, em seu conceito fundamental, define a taxa de transferência máxima teórica de um canal de comunicação.
É importante distinguir a largura de banda teórica da taxa de transferência real. A taxa de transferência efetivamente obtida na prática é chamada de **throughput** ou **vazão**.
---
### Largura de Banda em Redes Digitais
Em contextos de redes digitais, a largura de banda é comumente expressa em bits por segundo (bit/s) ou Bytes por segundo (B/s).
- **Em bit por segundo (bit/s):** Refere-se ao número de bits que podem ser transmitidos por vez ou por ciclo de clock.
	- Fórmula:
        
		Largura de banda=nbit/s
        
- **Em Byte por segundo (B/s):** Refere-se ao número de bytes que podem ser transmitidos por vez ou por ciclo de clock.
	- Fórmula:
        
		Largura de banda=nB/s 4
        
### **Conversões**
Como 1 Byte é composto por 8 bits, as conversões são feitas da seguinte forma:
- **bit/s para B/s:** Para converter de bit/s para B/s, divide-se o valor por 85.
	- nbit/s/8=xB/s 6
- **B/s para bit/s:** Para converter de B/s para bit/s, multiplica-se o valor por 87.
	- xB/scdot8=nb˜it/s 8
---
### Largura de Banda em Sistemas de Comunicação (Hertz)
Em sistemas de comunicação que utilizam ondas de rádio, como o Wi-Fi, a largura de banda também se refere à largura do canal no espectro de frequência, medida em **Hertz (Hz)**.
### **Relação entre Hertz (Hz) e bit/s**
A quantidade de bits por segundo (bit/s) que se pode transmitir em um canal com uma certa largura de banda em Hertz (Hz) depende da **técnica de modulação** utilizada. A modulação define quantos bits podem ser codificados em cada "elemento sinalizador" transmitido.
Por exemplo, para um mesmo canal de 100 MHz:
- Com uma **modulação 1:1** (1 bit por elemento sinalizador), a taxa de transferência é de 100 Mbit/s.
- Com uma **modulação 2:1** (2 bits por elemento sinalizador), a taxa de transferência dobra para 200 Mbit/s.