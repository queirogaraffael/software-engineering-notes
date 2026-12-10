### 1. Introdução
A **Multiplexação por Divisão de Frequência (FDM)** e sua evolução, a **Multiplexação por Divisão de Frequência Ortogonal (OFDM)**, são técnicas fundamentais para compartilhar um meio de comunicação entre múltiplos usuários ou sinais. Enquanto o **FDM** divide o espectro de frequência em faixas fixas, o **OFDM** usa subportadoras ortogonais para maximizar a eficiência espectral. Ambas são pilares de tecnologias como rádio AM/FM, TV digital, 4G/5G e Wi-Fi.
---
### 2. Conceitos Fundamentais
### a) **FDM (Frequency Division Multiplexing)**
- Divide o espectro total em **canais de frequência não sobrepostos**.
- Cada sinal ocupa uma **faixa específica (banda)** separada por _guard bands_ (faixas de guarda) para evitar interferência.
- **Exemplo clássico**: Rádio FM (cada estação em 88–108 MHz com faixas de 200 kHz).
### b) **OFDM (Orthogonal Frequency Division Multiplexing)**
- Divide o sinal em **centenas/subportadoras ortogonais** justapostas.
- Elimina _guard bands_: Subportadoras se sobrepõem sem interferência graças à **ortogonalidade matemática**.
- **Exemplo**: 5G usa até 3300 subportadoras em um único canal.
### 3. Como Funcionam
### **FDM**
1. Modulação: Cada sinal é modulado em uma portadora diferente (ex: AM, FM).
2. Combinação: Sinais modulados são somados e transmitidos.
3. Separação: Filtros no receptor isolam cada canal.
### **OFDM**
1. **Serial-to-Parallel**: O fluxo de dados é dividido em \(N\) subfluxos.
2. **Modulação**: Cada subfluxo modula uma subportadora (ex: QPSK, 16-QAM).
3. **Transformada Inversa de Fourier (IFFT)**: Converte sinais para o domínio do tempo.
4. **Recepção**: FFT no receptor reconstroi os dados originais.
---
### 4. Vantagens e Desvantagens
|   |   |   |
|---|---|---|
|**Critério**|**FDM**|**OFDM**|
|**Eficiência Espectral**|Baixa (perda com _guard bands_)|Alta (subportadoras justapostas)|
|**Robustez**|Vulnerável a desvanecimento seletivo|Resiste a interferência multicaminho|
|**Complexidade**|Simples (filtros analógicos)|Alta (processamento digital com FFT/IFFT)|
|**Custo**|Baixo|Alto (requer DSP avançado)|
---
### 5. Aplicações Práticas
- **FDM**:
	- Sistemas de rádio AM/FM e TV analógica.
	- Telefonia tradicional (canais de 4 kHz em cabos tronco).
- **OFDM**:
	- **Wi-Fi** (padrões 802.11a/g/n/ac/ax).
	- **4G/LTE** e **5G NR** (transmissão de dados móveis).
	- **TV Digital** (DVB-T, ISDB-T).
	- **PLC** (_Power Line Communications_).
---
### 6. Desafios Técnicos
### **FDM**
- **Desperdício de espectro** devido às _guard bands_.
- **Sensibilidade a não linearidades** de amplificadores.
### **OFDM**
- **Alta relação pico-médio (PAPR)**: Exige amplificadores lineares caros.
- **Sincronização precisa**: Necessidade de _timing_ exato entre transmissor/receptor.
- **Sensibilidade à deriva Doppler** (em altas velocidades).
---
### 7. Por que OFDM superou o FDM?
- **Eficiência espectral**: Até 50% maior que FDM.
- **Resistência a interferências**: Lida melhor com _multipath fading_.
- **Escalabilidade**: Adapta-se a canais de largura variável (ex: 5G usa de 1.4 MHz a 400 MHz).
- **Flexibilidade**: Alocação dinâmica de subportadoras para usuários (OFDMA em 5G/Wi-Fi 6).
---
### 8. Conclusão
Enquanto o **FDM** foi essencial para comunicações analógicas do século XX, o **OFDM** tornou-se a espinha dorsal das redes digitais modernas. Sua capacidade de combinar alta eficiência, robustez em ambientes complexos e adaptabilidade explica sua adoção massiva em **5G**, **Wi-Fi 6/7** e **TV digital**. À medida que demandamos mais dados e menor latência, o OFDM continua evoluindo (ex: filtro-bank OFDM para 6G), mantendo-se como tecnologia crítica.
### **9. Multiplexação por Divisão de Frequência (FDM e OFDM)**
**Analogia:** É como **estações de rádio FM** – cada uma usa uma "faixa" diferente do espectro.
- **FDM:** Divide o canal em **faixas fixas de frequência** (ex: rádio AM/FM, TV analógica).
- **OFDM:** Divide em **micro-faixas** que se sobrepõem (mais eficiente!). Usado em Wi-Fi, 4G/5G.
    
	**Exemplo real:**
    
	- Wi-Fi: Seu celular e notebook usam frequências diferentes no mesmo roteador.
	- Cabo de TV a cabo: Canais de esporte, filme e notícia trafegam juntos por frequências distintas.
        
		**Chave:** _Frequência = "Canal" no rádio._