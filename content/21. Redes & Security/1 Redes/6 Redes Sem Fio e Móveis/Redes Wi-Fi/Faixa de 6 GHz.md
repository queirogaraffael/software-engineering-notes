A faixa de 6 GHz é um espectro de frequência relativamente novo para o uso em redes Wi-Fi, trazendo mais espaço e canais para a comunicação sem fio.
---
### **Espectro e Canais**
A regulamentação da faixa de 6 GHz varia de acordo com o país. No Brasil, o padrão adotado é o norte-americano, que compreende as frequências de **5.925 MHz a 7.125 MHz**1. Este espectro é dividido em quatro faixas U-NII (Unlicensed National Information Infrastructure), definidas pela FCC dos EUA:
- **U-NII-5:** 5.925 MHz a 6.425 MHz
- **U-NII-6:** 6.425 MHz a 6.525 MHz
- **U-NII-7:** 6.525 MHz a 6.875 MHz
- **U-NII-8:** 6.875 MHz a 7.125 MHz
### **Capacidade de Canais**
Essa ampla faixa de frequência permite um grande número de canais sem sobreposição, o que reduz a interferência e aumenta o desempenho:
- **59 canais** de 20 MHz
- **29 canais** de 40 MHz
- **14 canais** de 80 MHz
- **7 canais** de 160 MHz
- **3 canais** de 320 MHz
_Nota: A disponibilidade prática de canais depende do modelo do ponto de acesso sem fio._
### **Numeração e PSC**
Diferentemente da faixa de 5 GHz, a numeração dos canais na faixa de 6 GHz recomeça do 114. Isso resulta em canais com a mesma numeração que os das faixas de 2,4 GHz e 5 GHz. Os canais continuam sendo numerados em divisões de 5 MHz.
Alguns canais são designados como **PSC (Preferred Scanning Channels)**. Eles têm preferência quando os dispositivos buscam por canais disponíveis e também servem como o canal primário quando canais menores são unidos para formar canais mais largos.
---
### **Classes de Equipamentos**
Existem três classes de equipamentos para a faixa de 6 GHz18:
1. **Standard Power (SP):**
	- Projetado para uso externo, oferece maior potência de transmissão.
	- Necessita de um sistema de Coordenação Automática de Frequência (AFC) para não gerar interferência com outros sistemas que usam a mesma faixa. Esse sistema ainda não foi implementado no Brasil.
2. **Low Power Indoor (LPI):**
	- É o tipo mais comum, restrito a ambientes internos.
	- Possui várias restrições: a antena deve ser presa permanentemente ao equipamento, não pode ser conectado a baterias, não pode ter estrutura à prova de intempéries e seu uso é proibido em veículos como carros, trens e aeronaves (com uma pequena exceção para voos acima de 10.000 pés na faixa U-NII-5).
3. **Very Low Power (VLP):**
	- Pode ser utilizado tanto em ambientes internos quanto externos.
	- Utiliza uma potência de transmissão muito baixa para evitar problemas de interferência.
	- Possui as mesmas restrições dos equipamentos LPI.
---
### **Potência vs. Ruído em Canais Largos**
Um desafio técnico é que, cada vez que a largura de um canal é dobrada (de 20 MHz para 40 MHz, por exemplo), o nível de ruído também dobra. Isso pode fazer com que, em certas situações, o uso de um canal mais largo não traga aumento de desempenho ou até o piore.
Para mitigar este problema, os equipamentos das classes
**LPI** e **VLP** podem dobrar sua potência de transmissão toda vez que a largura do canal é dobrada. Graças a essa capacidade, esses equipamentos, mesmo com potência base mais baixa, oferecem na prática um maior desempenho em canais mais largos (acima de 20 MHz).
---
### **Formação de Canais de 240 MHz e 320 MHz**
O padrão IEEE 802.11be (Wi-Fi 7) suporta, em teoria, canais de 240 MHz, que podem ser formados de maneira contígua ou não (por exemplo, 160 MHz + 80 MHz)31. No entanto, ainda não está claro como esse esquema funcionará na prática. Os canais de 320 MHz são formados pela união de dois canais de 160 MHz.