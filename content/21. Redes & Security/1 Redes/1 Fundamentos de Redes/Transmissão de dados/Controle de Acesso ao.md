Além dos métodos de acesso ao meio baseados em contenção (como CSMA/CD e CSMA/CA, discutidos anteriormente), existem também métodos baseados em controle ou determinação, que buscam evitar colisões por meio de regras estritas sobre quando cada dispositivo pode transmitir. Dois exemplos importantes são a Passagem de Ficha (Token Passing) e a Varredura (Polling).
### 1. Passagem de Ficha (Token Passing)
A **Passagem de Ficha (Token Passing)** é um método de acesso ao meio que garante que **não haja possibilidade de colisão**. Ele opera por meio de um controle estrito sobre quem pode transmitir a cada momento.
- **Princípio de Funcionamento:**
	- Um pequeno pacote de dados especial, chamado **ficha (token)**, circula pela rede.
	- Uma máquina só pode acessar a rede para transmitir dados quando **recebe a ficha e esta está vazia**.
	- Se a máquina tem dados para enviar, ela "pega" a ficha, anexa seus dados a ela e envia a ficha (agora "cheia") para o próximo dispositivo na sequência.
	- O dispositivo de destino copia os dados.
	- A ficha continua a circular até que o transmissor original a receba de volta, vazia, indicando que a transmissão foi bem-sucedida e que o meio está novamente livre para outra transmissão.
	- Se a máquina não tem dados para enviar quando recebe a ficha, ela simplesmente a passa adiante para a próxima.
- **Características:**
	- **Ausência de Colisões:** Como apenas o detentor da ficha pode transmitir, as colisões são eliminadas.
	- **Determinístico:** O tempo máximo que uma máquina terá que esperar para transmitir é conhecido, tornando-o adequado para aplicações sensíveis ao tempo.
	- **Sinais:** Pode ser implementado com sinais elétricos (em cabos), ópticos (em fibra óptica) ou eletromagnéticos (no ar, embora menos comum para o token clássico).
- **Uso em Redes:**
	- Era predominantemente **usado em redes com topologia em anel (Token Ring)**, como o padrão IEEE 802.5.
	- Também foi adaptado para redes de barramento (Token Bus), mas com menor popularidade.
- **Vantagens:**
	- Eficiência em alta carga de rede (sem colisões).
	- Previsibilidade no acesso ao meio.
- **Desvantagens:**
	- Complexidade de implementação.
	- Um ponto de falha na ficha (perda ou duplicação) pode parar a rede.
	- Desempenho inferior em baixa carga de rede (tempo gasto passando a ficha, mesmo que não haja dados para transmitir).
	- Foi amplamente substituído pela Ethernet devido à sua simplicidade e melhor desempenho com switches.
### 2. Varredura (Polling)
A **Varredura (Polling)** é um método de acesso ao meio que utiliza um elemento centralizado ou um acordo distribuído para controlar o acesso à rede.
- **Princípio de Funcionamento:**
	- **Com um Elemento Centralizador (Árbitro/Controlador):** O sistema mais comum de Polling envolve um dispositivo central (o "árbitro" ou "controlador") que interroga cada máquina da rede em uma sequência predefinida para verificar se ela tem dados para transmitir.
		- O árbitro determina qual será a ordem em que as máquinas poderão acessar o meio.
		- Quando uma máquina é "interrogada" e tem dados, ela os envia. Se não tiver, responde negativamente ou não responde, e o árbitro passa para a próxima máquina.
	- **Sem um Elemento Centralizador:** Se não existir um árbitro, as próprias máquinas definirão a lista de acesso ao meio e a ordem de varredura entre si, geralmente por meio de um algoritmo distribuído.
- **Características:**
	- **Controle Centralizado ou Distribuído:** Pode ser centralizado (com um árbitro) ou distribuído.
	- **Ausência de Colisões:** Elimina colisões, pois o acesso é estritamente controlado.
	- **Determinístico:** Permite controle sobre a latência máxima.
- **Uso em Redes:**
	- É **utilizado em redes Wi-Fi com QoS (Quality of Service) ativado**. Neste cenário, o **ponto de acesso (Access Point - AP) será o árbitro**. O AP pode interrogar as estações (clientes) conectadas para gerenciar e priorizar o tráfego, garantindo melhor QoS para aplicações como voz ou vídeo, que são sensíveis a atrasos.
	- Comum em ambientes industriais e sistemas SCADA, onde a comunicação precisa ser altamente controlada e determinística.
	- Historicamente usado em mainframes e terminais "burros".
- **Vantagens:**
	- Sem colisões.
	- Controle granular sobre o acesso ao meio, permitindo QoS.
	- Pode ser mais eficiente em redes com um grande número de dispositivos que transmitem dados em rajadas.
- **Desvantagens:**
	- Overhead adicional de comunicação para o polling em si.
	- Latência pode ser alta se o número de dispositivos for grande e a frequência de polling for baixa.
	- Ponto único de falha se o árbitro for centralizado.
### Resumo dos Métodos de Controle de Acesso ao Meio
|   |   |   |   |   |   |
|---|---|---|---|---|---|
|**Método**|**Característica Principal**|**Colisões?**|**Uso Principal**|**Vantagens**|**Desvantagens**|
|**CSMA/CD**|Escuta antes, detecta durante|Sim (gerencia)|Ethernet (Half-duplex, Hubs)|Simples, eficiente em baixa carga|Degrada em alta carga, complexidade|
|**CSMA/CA**|Escuta antes, tenta evitar|Não (evita)|Wi-Fi|Bom para sem fio, lida com nó oculto|Overhead, menos eficiente em alta carga|
|**Passagem de Ficha**|Ficha circula, acesso exclusivo|Não|Token Ring|Sem colisões, determinístico|Complexidade, overhead em baixa carga|
|**Varredura (Polling)**|Árbitro controla acesso|Não|Wi-Fi com QoS, sistemas industriais|Sem colisões, QoS, determinístico|Overhead, ponto de falha (árbitro)|
Estes métodos, juntamente com CSMA/CD e CSMA/CA, formam a base para como os dispositivos em uma rede compartilham o meio de transmissão de forma ordenada e eficiente.
---
Espero que este documento seja muito útil para sua página no Notion!