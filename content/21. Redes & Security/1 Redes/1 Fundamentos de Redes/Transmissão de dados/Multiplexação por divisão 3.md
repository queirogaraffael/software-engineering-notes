### 1. Introdução
A **Multiplexação por Divisão Espacial (SDM -** _**Spatial Division Multiplexing**_**)** é uma técnica avançada de comunicação que permite a transmissão simultânea de múltiplos fluxos de dados **utilizando dimensões espaciais distintas**. Ao contrário de métodos tradicionais (como FDM ou TDM), que compartilham recursos em frequência ou tempo, a SDM explora a **localização física** de antenas, fibras ópticas ou caminhos de propagação para aumentar a capacidade total do canal.
---
### 2. Conceito Básico
A SDM baseia-se em um princípio fundamental:

> "Canais de comunicação independentes podem coexistir no mesmo meio físico, desde que estejam separados espacialmente."
Isso é alcançado por meio de:
- **Antenas múltiplas** (arrays) em sistemas sem fio.
- **Núcleos de fibra independentes** em cabos ópticos.
- **Feixes de luz direcionais** em espaços livres (LiFi, comunicações ópticas).
---
### 3. Como Funciona
### a) **Sistemas Sem Fio (ex: MIMO Massivo)**
- **Múltiplas Antenas Transmissoras/Receptoras** são organizadas em arrays.
- Cada par de antenas (TX-RX) forma um **canal espacial independente**.
- Sinais são separados por **diferenças de fase/direção** (formação de feixe - _beamforming_).
- **Exemplo**: Um roteador 4x4 MIMO usa 4 antenas para transmitir 4 fluxos paralelos no mesmo espectro de frequência.
### b) **Fibras Ópticas (ex: Multicore Fibers)**
- Cabos contêm **vários núcleos** (cores) paralelos em uma única fibra.
- Cada núcleo age como um **canal de luz independente**.
- Dados são transmitidos simultaneamente em cada núcleo sem interferência.
- **Exemplo**: Uma fibra com 7 núcleos multiplica por 7 a capacidade de transmissão.
### c) **Comunicações Ópticas em Espaço Livre**
- Feixes de laser são direcionados por **espelhos controlados**.
- Cada feixe segue um **caminho espacial único** até o receptor.
---
### 4. Tecnologias Associadas
|   |   |
|---|---|
|Tecnologia|Função na SDM|
|**MIMO** (_Multiple Input Multiple Output_)|Habilita múltiplos fluxos via antenas.|
|**Beamforming**|Focaliza sinais em direções específicas.|
|**Óptica Adaptativa**|Compensa distorções em fibras multicore.|
|**OAM** (_Orbital Angular Momentum_)|Codifica dados no momento angular da luz.|
---
### 5. Aplicações Práticas
- **Redes 5G/6G**: MIMO massivo em estações-base para alta capacidade.
- **Data Centers**: Fibras multicore para backbone de alta velocidade (>100 Tbps).
- **Comunicações Submarinas**: Aumento da capacidade de cabos transoceânicos.
- **Wi-Fi 6/7**: Roteadores com múltiplas antenas para evitar congestionamento.
- **Satélites**: Feixes direcionais para comunicação ponto-a-ponto.
---
### 6. Vantagens
- **Aumento exponencial da capacidade**: Adiciona dimensões físicas ao canal.
- **Eficiência espectral**: Não requer banda adicional de frequência.
- **Robustez**: Redundância espacial melhora a confiabilidade.
- **Baixa latência**: Transmissões paralelas aceleram o throughput.
### 7. Desafios
- **Complexidade**: Processamento de sinais avançado para separar fluxos.
- **Interferência**: Crosstalk entre núcleos (fibras) ou feixes.
- **Custo**: Hardware especializado (antenas, fibras multicore).
- **Alinhamento preciso**: Crítico para sistemas ópticos de espaço livre.
---
### 8. Conclusão
A SDM revoluciona as comunicações ao transformar o **espaço físico** em um recurso ativo. Seu uso em **MIMO** (sem fio) e **fibras multicore** (óptica) já impulsiona redes de última geração, oferecendo soluções escaláveis para a explosão global de dados. À medida que tecnologias como _inteligência artificial_ e _óptica integrada_ evoluem, a SDM continuará sendo um pilar para a infraestrutura de comunicação do futuro.
### 9. Analogia
**Analogia:** É como construir **várias pistas separadas em uma rodovia**.
- Cada "pista" (cabo, fibra ou antena) carrega um sinal diferente.
- **Exemplo real:**
	- Cabos de rede com vários fios internos (cada um para um tipo de dado).
	- Roteadores com múltiplas antenas (cada uma transmite um sinal independente).
		- **Chave:** _Espaço físico = Caminhos separados._