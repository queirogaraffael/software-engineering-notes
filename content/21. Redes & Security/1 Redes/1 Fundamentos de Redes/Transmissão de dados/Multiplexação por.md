### 1. Introdução
A **Multiplexação por Comprimento de Onda (WDM -** _**Wavelength Division Multiplexing**_**)** é uma técnica óptica que permite transmitir múltiplos sinais de dados **simultaneamente** por uma única fibra óptica, utilizando **comprimentos de onda (cores) distintos** da luz. Cada comprimento de onda (\(\lambda\)) atua como um canal independente, multiplicando drasticamente a capacidade de transmissão. É a base das redes de alta velocidade (backbones de internet, data centers).
---
### 2. Princípio de Funcionamento
- **Luz como Portadora**: Dados são modulados em feixes de laser com \(\lambda\) específicos (ex: 1550 nm, 1310 nm).
- **Combinação (MUX)**: Um **multiplexador óptico** combina os feixes em uma única fibra.
- **Separação (DEMUX)**: No destino, um **demultiplexador** isola cada \(\lambda\) usando filtros ópticos.
- **Canais Não Interferentes**: Cada \(\lambda\) opera como um "canal virtual" independente.
_(Fluxo: Lasers → MUX → Fibra → DEMUX → Receptores)_
---
### 3. Tipos de WDM
|   |   |   |
|---|---|---|
|**Tipo**|**Espaçamento entre Canais**|**Aplicações**|
|**CWDM**<br>(_Coarse WDM_)|20 nm<br>(ex: 1270–1610 nm)|Redes metropolitanas, curta distância (até 80 km).|
|**DWDM**<br>(_Dense WDM_)|0.8 nm, 0.4 nm, ou menor<br>(ex: C-band: 1530–1565 nm)|Longa distância (transoceânica), alto capacidade (> 100 canais).|
|**FWDM**<br>(_Filter WDM_)|Personalizável|Conexões ponto-a-ponto simples.|
---
### 4. Tecnologias-Chave
|   |   |
|---|---|
|**Componente**|**Função**|
|**Multiplexador (MUX)**|Combina múltiplos \(\lambda\) em uma fibra (ex: _Arrayed Waveguide Grating_).|
|**Demultiplexador (DEMUX)**|Separa \(\lambda\) na recepção (filtros baseados em difração ou interferência).|
|**Amplificadores Ópticos**|Regeneram sinais sem conversão elétrica (ex: **EDFA** para banda C).|
|**Transponders**|Convertem sinais elétricos em ópticos e ajustam \(\lambda\).|
---
### 5. Vantagens
- **Capacidade Extrema**: DWDM suporta **> 15 Tbps** por fibra (ex: 160 canais × 100 Gbps).
- **Transparência de Protocolo**: Transporta qualquer dado (Ethernet, SDH, IP).
- **Escalabilidade**: Adição de canais sem nova infraestrutura física.
- **Longo Alcance**: Amplificadores ópticos permitem > 1.000 km sem regeneração.
---
### 6. Desafios
- **Dispersão Cromática**: Diferentes \(\lambda\) viajam em velocidades distintas → distorção.
- **Efeitos Não Lineares**: _Four-Wave Mixing (FWM)_ gera interferência entre canais.
- **Custo**: Componentes ópticos de precisão (lasers sintonizáveis, filtros DWDM).
- **Gerenciamento Térmico**: Deriva de \(\lambda\) com temperatura (exige controle ativo).
---
### 7. Aplicações Práticas
- **Backbones de Internet**: Cabos submarinos (ex: MAREA) usam DWDM para > 200 Tbps.
- **Redes 5G**: Fronthaul óptico para conectar ERBs ao núcleo.
- **Data Centers**: Interconexão de switches com CWDM/DWDM (evita sobrecarga de fibras).
- **TV a Cabo**: Transmissão simultânea de vídeo + internet + VoIP.
---
### 8. Comparação com Outras Técnicas
|   |   |   |   |
|---|---|---|---|
|**Critério**|**WDM**|**TDM**|**SDM**|
|**Recurso Utilizado**|Comprimento de onda (\(\lambda\))|Tempo|Espaço (fibras/núcleos)|
|**Capacidade Máxima**|Alta (Terabits)|Limitada por eletrônica|Muito Alta (PetaBits)|
|**Custo por Bit**|Baixo (em larga escala)|Médio|Alto (fibras multicore)|
---
### 9. Evoluções Futuras
- **SDM-WDM**: Combina divisão espacial (fibras multicore) com WDM para capacidade exaScale.
- **Coherent WDM**: Modulação complexa (QAM) + detecção coerente para > 400 Gbps por \(\lambda\).
- **L-band Expansion**: Amplificação da banda L (1565–1625 nm) para dobrar espectro utilizável.
---
### 10. Conclusão
O WDM revolucionou as comunicações ópticas ao transformar **uma única fibra** em uma "rodovia multicor", sendo indispensável para sustentar a explosão global de dados. Sua evolução para **DWDM de alto espectro** e integração com **tecnologias coerentes** garantem que continuará como pilar de redes de altíssima capacidade (6G, metaverso, IA distribuída).
---
### 11. **Multiplexação por Comprimento de Onda (WDM)**
**Analogia:** É como **luzes coloridas em uma fibra óptica**: cada cor (comprimento de onda) é um canal independente.
- Usado em **fibras ópticas**: Luzes de cores diferentes trafegam juntas pelo mesmo cabo.
    
	**Exemplo real:**
    
	- **Internet de fibra óptica**: Sua Netflix, Zoom e WhatsApp usam "cores" distintas na mesma fibra.
	- Redes de telecomunicações submarinas (transmitem terabytes por segundo!).
		- **Chave:** _Cor da luz = "Caminho luminoso"._