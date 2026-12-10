A velocidade de uma conexão de rede, na prática, raramente atinge o valor máximo teórico. A taxa de transferência real que um usuário experimenta é chamada de **throughput** ou **vazão**. Diversos fatores podem influenciar e reduzir essa taxa.
---
### **Fatores Relacionados à Infraestrutura e ao Meio Físico**
- **Links Lentos no Caminho:** A velocidade geral da conexão é limitada pelo elo mais fraco. A existência de links ou enlaces (conexões entre redes) mais lentos no caminho entre a origem e o destino pode funcionar como um gargalo, limitando o throughput.
- **Qualidade do Sinal:** A integridade do sinal físico pode ser degradada por vários motivos, incluindo:
	- **Atenuação do sinal:** A perda de força do sinal ao longo da distância.
	- **Obstáculos:** Barreiras físicas como paredes, especialmente no caso de redes Wi-Fi.
	- **Interferência:** Sinais de outras fontes (outras redes Wi-Fi, micro-ondas, etc.) que podem corromper a comunicação.
	- **Eco:** Reflexões do sinal que podem interferir com o sinal original.
- **Tipo de Conexão:** A natureza da conexão de internet impacta o desempenho. Conexões caseiras, por exemplo, geralmente não são adequadas para hospedar sites de alto tráfego devido a taxas de upload mais baixas e menor robustez em comparação com links dedicados.
---
### **Fatores Relacionados a Protocolos e ao Funcionamento da Rede**
- **Overhead de Protocolos:**
	- **Encapsulamento:** Os dados são divididos em pacotes, que incluem cabeçalhos e rodapés com informações de controle. Esse "overhead" consome parte da largura de banda que não é usada para os dados do usuário.
	- **Pacotes de Controle:** Além dos pacotes de dados, a rede utiliza pacotes de controle para gerenciar a conexão, os quais também consomem banda.
- **Retransmissões de Pacotes:** Se um pacote é perdido ou chega corrompido, o protocolo solicita seu reenvio. Essas retransmissões consomem tempo e largura de banda, diminuindo o throughput efetivo.
- **Método de Contenção:** Em redes compartilhadas como o Wi-Fi, os dispositivos "competem" pelo direito de transmitir. Esse método de contenção pode causar atrasos enquanto um dispositivo espera sua vez.
- **Operação de "Melhor Esforço":** A maioria das redes, incluindo a internet, opera em um modelo de "melhor esforço" (_best effort_), no qual não há garantia de entrega ou de desempenho, o que leva a flutuações na taxa de transferência.