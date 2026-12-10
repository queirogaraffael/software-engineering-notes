### 1. Introdução
A **Multiplexação por Divisão de Código (CDM -** _**Code Division Multiplexing**_**)** é uma técnica que permite a transmissão simultânea de múltiplos sinais **em uma mesma faixa de frequência e no mesmo intervalo de tempo**, utilizando **códigos únicos** para separar cada canal. Diferente de TDM (tempo), FDM (frequência) ou SDM (espaço), o CDM explora propriedades matemáticas de ortogonalidade ou pseudo-ortogonalidade para isolar sinais. É a base de tecnologias como **CDMA** em redes celulares e **GPS**.
---
### 2. Princípio Fundamental
- **Codificação Única**: Cada transmissor usa um **código binário exclusivo** (ex: sequência _PN - Pseudo-Noise_) para "espalhar" seu sinal.
- **Ortogonalidade**: Códigos são projetados para terem **correlação cruzada próxima de zero**. Isso permite que o receptor isole um sinal específico ao aplicar o código correto.
- **Espalhamento Espectral**: O sinal original é multiplicado por um código de alta taxa (_chip rate_), ocupando uma banda larga.
### 3. Como Funciona
### **Transmissão**:
1. **Codificação**: Cada bit de dados é multiplicado por uma sequência de chips (ex: código de 64 chips por bit).
2. **Combinação**: Sinais de todos os usuários são somados e transmitidos no mesmo espectro.
### **Recepção (Decodificação)**:
1. **Correlação**: O receptor multiplica o sinal recebido pela cópia do código do usuário alvo.
2. **Integração**: O resultado é integrado ao longo do período do bit.
3. **Decisão**: Sinais de outros usuários aparecem como ruído e são filtrados.
_(Diagrama: Sinal combinado → Multiplicação pelo código → Recuperação dos dados)_
---
### 4. Tecnologias-Chave
|   |   |
|---|---|
|**Conceito**|**Função no CDM**|
|**Sequências PN**|Códigos pseudo-aleatórios (ex: Código Gold).|
|**Códigos Walsh-Hadamard**|Sequências ortogonais usadas em CDMA (ex: IS-95).|
|**Ganho de Processamento**|Razão entre _chip rate_ e _bit rate_ (protege contra interferência).|
---
### 5. Vantagens
- **Rejeição a Interferências**: Sinais não correlacionados são tratados como ruído.
- **Privacidade**: Dificuldade de decodificar sem o código correto.
- **Capacidade Flexível**: Adição de usuários sem realocação de tempo/frequência.
- **Funciona em** _**Multipath**_: Resistente a desvanecimento seletivo (usado em GPS).
---
### 6. Desafios
- **Complexidade de Sincronização**: Requer sincronismo preciso entre transmissor/receptor.
- **Problema de "Near-Far"**: Usuários próximos ao receptor podem afogar sinais distantes.
- **Limite de Códigos Ortogonais**: Número máximo de usuários depende do comprimento do código.
---
### 7. Aplicações Práticas
- **Telefonia Móvel**: Padrões **CDMA** (IS-95, CDMA2000) para redes 2G/3G.
- **Sistema de Posicionamento Global (GPS)**: Cada satélite usa um código único (C/A, P(Y)).
- **Wi-Fi**: Técnicas derivadas (DSSS) em padrões 802.11b.
- **RFID**: Identificação simultânea de múltiplas tags.
- **Comunicações Militares**: Resistência a interferência intencional (_jamming_).
---
### 8. CDM vs. Outras Técnicas
|   |   |   |   |
|---|---|---|---|
|**Critério**|**CDM**|**TDM**|**OFDM**|
|**Recurso Compartilhado**|Código|Tempo|Frequência|
|**Eficiência**|Alta (com códigos longos)|Média|Alta|
|**Robustez**|Excelente contra ruído|Baixa contra _multipath_|Alta contra _multipath_|
|**Sincronização**|Crítica|Crítica|Moderada|
---
### 9. Evolução: Do CDMA ao 5G
- **CDMA Clássico**: Base para 3G (UMTS).
- **WCDMA (Wideband CDMA)**: Expande largura de banda para maior capacidade (3G+).
- **5G NR**: Substitui CDMA por **OFDMA** (mais eficiente para MIMO massivo), mas mantém princípios de espalhamento espectral em cenários específicos.
---
### 10. Conclusão
O CDM revolucionou as comunicações sem fio ao permitir **acesso múltiplo robusto e seguro** em ambientes hostis. Sua aplicação em **GPS** e **redes CDMA** demonstrou sua eficácia em combinar capacidade, imunidade a interferências e privacidade. Apesar de menos dominante no 5G, seus princípios continuam influentes em tecnologias de espalhamento espectral e comunicações críticas.
---
### 11. **Multiplexação por Divisão de Código (CDM)**
**Analogia:** É como uma **festa com pessoas falando idiomas diferentes**: todos conversam ao mesmo tempo, mas você só entende quem fala _sua língua_.
- Cada sinal recebe um **código único** (como uma "assinatura"). O receptor usa o código para filtrar o sinal certo.
    
	**Exemplo real:**
    
	- **Celulares 3G**: Várias ligações usam a mesma frequência ao mesmo tempo, cada uma com seu código.
	- GPS: Satélites transmitem na mesma frequência, mas códigos diferentes separam os sinais.
        
		**Chave:** _Código = "Senha" para decifrar o sinal._