![[1. Engenharia de Software/attachments/5d09b5bd-3971-481b-8630-f8c4b88e584f/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/03600328-20ae-47b9-bb94-cdaceacc672c/Attachments/Screenshot_2025-07-15_101710.png]]
Modulação é o processo de converter dados digitais (sequências de 0s e 1s) em um sinal analógico para transmissão. Uma das técnicas utilizadas para isso é a **Modulação por Amplitude de Pulso (PAM - Pulse Amplitude Modulation)**, que converte os níveis lógicos em diferentes níveis de tensão.
O número que acompanha a sigla PAM (ex: PAM2, PAM4) indica a quantidade de níveis de tensão utilizados na modulação.
---
### **Modulação PAM2 (2 Níveis de Tensão)**
Na modulação PAM2, cada bit de dado é convertido em um de dois possíveis níveis de tensão. Neste esquema, **1 bit a ser transmitido equivale a 1 elemento sinalizador (símbolo)**.
- **Exemplo:**
	- `0` = -5 V
	- `1` = +5 V
---
### **Modulação PAM4 (4 Níveis de Tensão)**
A modulação PAM4 utiliza quatro níveis de tensão para representar os dados. Isso permite transmitir mais informações em cada elemento sinalizador. Neste esquema, **2 bits a serem transmitidos equivalem a 1 elemento sinalizador (símbolo)**.
- **Exemplo:**
	- `00` = -5 V
	- `01` = -2,5 V
	- `10` = +2,5 V
	- `11` = +5 V
---
### **Comparativo de Níveis de Tensão**
Quanto maior o número do esquema PAM, mais níveis de tensão são utilizados. A principal vantagem de usar mais níveis é a capacidade de transmitir mais bits por símbolo, aumentando a taxa de transferência de dados.