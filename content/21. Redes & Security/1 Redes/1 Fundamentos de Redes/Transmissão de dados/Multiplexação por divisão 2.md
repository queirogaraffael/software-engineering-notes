### 1. Introdução
A **Multiplexação por Divisão de Tempo (TDM -** _**Time Division Multiplexing**_**)** é uma técnica que permite a transmissão de múltiplos sinais **em um único canal físico**, alocando a cada sinal um _intervalo de tempo exclusivo_ (**time slot**). Diferente da FDM (divisão por frequência) e da SDM (divisão espacial), a TDM explora a dimensão **temporal** para compartilhar o meio de comunicação. É amplamente usada em redes telefônicas, redes ópticas (GPON) e sistemas digitais.
---
### 2. Princípio de Funcionamento
- **Canal Único**: Todos os sinais compartilham a mesma largura de banda ou frequência.
- **Time Slots**: O tempo total é dividido em intervalos fixos e repetitivos (**frames**). Cada sinal ocupa um _slot_ específico em cada frame.
- **Sincronização**: Transmissor e receptor devem estar sincronizados para identificar o início de cada frame/slot.
### 3. Tipos de TDM
### a) **TDM Síncrono**
- **Time Slots Fixos**: Cada sinal recebe um slot pré-definido, mesmo sem dados para transmitir.
- **Ineficiência**: Slots vazios desperdiçam capacidade.
- **Aplicações**: Redes telefônicas tradicionais (ex: PDH, E1/T1).
### b) **TDM Estatístico (StatTDM)**
- **Alocação Dinâmica**: Slots são atribuídos apenas a sinais com dados ativos.
- **Eficiência**: Maximiza o uso do canal.
- **Aplicações**: Redes de computadores (ATM, Frame Relay).
---
### 4. Etapas da Multiplexação TDM
1. **Amostragem**: Sinais analógicos são digitalizados (ex: PCM para voz).
2. **Armazenamento**: Dados são guardados em buffers.
3. **Enquadramento**: Dados de diferentes fontes são organizados em _frames_.
4. **Transmissão**: Frames são enviados sequencialmente.
5. **Demultiplexação**: Receptor extrai os slots e reconstroi os sinais originais.
---
### 5. Padrões Clássicos
|   |   |   |   |
|---|---|---|---|
|**Sistema**|**Taxa de Transmissão**|**Canais Voz**|**Aplicação**|
|**T1**|1.544 Mbps|24|Norte América/Japão|
|**E1**|2.048 Mbps|32|Europa/América Latina|
|**SDH/STM-1**|155.52 Mbps|2.112|Redes ópticas|
---
### 6. Vantagens e Desafios
|   |   |
|---|---|
|**Vantagens**|**Desafios**|
|**Simplicidade**: Fácil implementação.|**Sincronização crítica**: Requer relógios precisos.|
|**Baixa latência**: Previsibilidade temporal.|**Ineficiência no síncrono**: Slots fixos geram desperdício.|
|**Imunidade a interferência**: Não sofre _crosstalk_.|**Falhas em assíncrono**: Perda de sincronismo corrompe dados.|
---
### 7. Aplicações Modernas
- **Redes Ópticas (GPON/OTN)**: Combina TDM com WDM para entrega de fibra residencial.
- **Redes Celulares (2G/3G)**: Uso em backhaul para agregar tráfego de múltiplas estações.
- **Sistemas Industriais (Profibus, TDMoIP)**: Comunicação determinística em tempo real.
- **Vídeo Digital (SDI)**: Transmissão de múltiplos streams de áudio/vídeo em broadcast.
---
### 8. TDM vs. Outras Técnicas
|   |   |   |   |
|---|---|---|---|
|**Característica**|**TDM**|**FDM**|**SDM**|
|**Recurso compartilhado**|Tempo|Frequência|Espaço físico|
|**Eficiência**|Média (síncrono)|Baixa (_guard bands_)|Alta (paralelismo)|
|**Complexidade**|Baixa/Média|Média|Alta|
|**Exemplo**|Telefonia E1|Rádio FM|Fibra multicore|
---
### 9. Conclusão
A TDM foi **fundamental para a revolução digital** do século XX, especialmente em redes telefônicas, e mantém relevância em aplicações que exigem **controle preciso de tempo** (redes ópticas, sistemas industriais). Apesar da ascensão de técnicas como **OFDM** (mais eficiente em espectro) e **SDM** (mais escalável), a TDM permanece como solução robusta para cenários onde a **previsibilidade temporal** é prioritária. Sua evolução para versões estatísticas (_StatTDM_) e integração com tecnologias ópticas (**OTN**) garantem sua sobrevivência na era 5G/6G.
### 10. **Multiplexação por Divisão de Tempo (TDM)**
**Analogia:** É como um **relógio com intervalos marcados**: cada sinal fala em seu "turno".
- O canal é dividido em **micro-espaços de tempo** (timeslots). Cada dado usa sua "janela" exclusiva.
    
	**Exemplo real:**
    
	- Telefonia fixa antiga: Várias ligações compartilhavam o mesmo fio, cada uma em seu tempo.
	- Transmissão de dados em redes industriais (ex: TDM em redes ópticas).
        
		**Chave:** _Tempo = "Vez" para cada sinal._