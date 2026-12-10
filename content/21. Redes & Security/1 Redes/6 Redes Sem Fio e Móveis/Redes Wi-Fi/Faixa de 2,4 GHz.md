![[1. Engenharia de Software/attachments/743cd614-e6bc-41fb-9315-3f746cfebcb1/Attachments/Screenshot_2025-07-09_110242.png]]
![[1. Engenharia de Software/attachments/07069a88-07ca-4706-ac84-b48c9516e304/Attachments/image.png|image.png]]
A faixa de 2,4 GHz é um espectro de frequência do tipo ISM (Industrial, Scientific and Medical) que vai de 2.400 MHz a 2.483,5 MHz1. Ela é dividida em 13 canais, cada um com 5 MHz de largura. No Brasil, todos os 13 canais estão disponíveis para uso, diferentemente de países como EUA e Canadá, onde os canais 12 e 13 não podem ser utilizados.
---
### **Canais Sem Sobreposição**
A principal característica da faixa de 2,4 GHz é a sobreposição de canais, que causa interferência entre redes próximas. Para um bom desempenho, é crucial utilizar canais que não se sobreponham.
### **Canais de 20 MHz**
Existem apenas três canais de 20 MHz que não se sobrepõem:
**1, 6 e 11**. Este é o esquema de mercado mais adotado e recomendado para evitar interferência.
Fisicamente, no Brasil, seria possível usar o esquema de canais 1, 5, 9 e 13. No entanto, essa configuração não é recomendada por três motivos: não haveria separação suficiente entre os canais para evitar interferência, muitos equipamentos não suportam o canal 13, e o esquema 1-6-11 é o padrão de mercado.
### **Canais de 40 MHz**
É tecnicamente possível utilizar canais de 40 MHz na faixa de 2,4 GHz, havendo duas combinações sem sobreposição (usando os canais 3 e 11). No entanto, essa configuração **não é recomendada** devido à alta saturação e interferência já existentes nesta faixa de frequência.
---
### **Dicas Práticas de Configuração**
Na prática, ao configurar uma rede Wi-Fi de 2,4 GHz, você deve sempre escolher o canal menos congestionado dentre os disponíveis. Isso pode ser feito de duas maneiras:
1. **Manualmente:** Utilizando um aplicativo analisador de espectro, como o Wifi Analyzer, para identificar qual dos canais (1, 6 ou 11) está mais livre na sua localidade.
2. **Automaticamente:** Configurando o seu ponto de acesso sem fio para selecionar o canal menos congestionado de forma automática, caso o equipamento ofereça essa funcionalidade.