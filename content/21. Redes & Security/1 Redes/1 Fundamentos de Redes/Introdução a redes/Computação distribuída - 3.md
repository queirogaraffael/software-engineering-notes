A **computação distribuída** envolve sistemas onde tarefas são executadas por múltiplos dispositivos interconectados, colaborando para um objetivo comum. As **redes ponto a ponto (P2P)** são um modelo distribuído em que todos os dispositivos (ou "nós") têm papéis equivalentes, agindo tanto como clientes quanto servidores. Esse modelo é amplamente utilizado em ambientes **SOHO (Small Office/Home Office)** e em redes de compartilhamento de arquivos na internet, oferecendo flexibilidade e descentralização.
---
### **1. Características das Redes P2P**
- **Descentralização:** Não há servidor central; todos os nós são autônomos.
- **Autogerenciamento:** Cada máquina configura suas próprias **senhas, permissões** e recursos compartilhados.
- **Escalabilidade:** Adicionar novos nós não requer infraestrutura complexa.
- **Armazenamento Distribuído:** Arquivos são fragmentados e armazenados em múltiplos nós (ex.: redes de torrent).
---
### **2. Aplicações Comuns**
### a) **Ambientes SOHO (Small Office/Home Office)**
- **Uso:** Compartilhamento de impressoras, arquivos ou internet em pequenos escritórios ou residências.
- **Exemplo:** Uma rede doméstica onde PCs e dispositivos IoT compartilham dados diretamente.
### b) **Compartilhamento de Arquivos na Internet**
- **Plataformas:** Torrent, eMule, eDonkey.
- **Funcionamento:**
	- Arquivos são divididos em partes e distribuídos entre os nós.
	- Cada usuário baixa e compartilha fragmentos simultaneamente.
### c) **Armazenamento Distribuído**
- **Conceito:** Dados são replicados em vários nós para garantir disponibilidade e redundância.
- **Exemplo:** Sistemas como **IPFS (InterPlanetary File System)** ou redes blockchain (ex.: Storj).
---
### **3. Vantagens das Redes P2P**
1. **Custo Reduzido:** Elimina a necessidade de servidores caros.
2. **Resiliência:** Sem ponto único de falha; a rede sobrevive mesmo se alguns nós caírem.
3. **Escalabilidade Simples:** Novos nós podem ser adicionados sem restrições.
4. **Eficiência em Grande Escala:** Tráfego distribuído reduz congestionamento.
---
### **4. Desvantagens**
1. **Segurança Limitada:** Ausência de servidor de autenticação centralizado aumenta riscos de acesso não autorizado.
2. **Complexidade de Gerenciamento:** Configurar permissões individualmente em cada máquina é trabalhoso.
3. **Desempenho Variável:** Depende da capacidade e disponibilidade dos nós participantes.
4. **Legalidade Ambígua:** Usada frequentemente para pirataria, apesar de ter aplicações legítimas.
---
### **5. Redes P2P vs. Cliente-Servidor**
|   |   |   |
|---|---|---|
|**Critério**|**Redes P2P**|**Cliente-Servidor**|
|**Estrutura**|Descentralizada|Hierárquica (servidor central)|
|**Segurança**|Menos controlada (configuração local)|Centralizada e auditável|
|**Custo**|Baixo (sem servidor dedicado)|Alto (infraestrutura de servidor)|
|**Exemplo**|Torrent, Bitcoin|Google Drive, Bancos Online|
---
### **6. Casos de Uso Além do Compartilhamento de Arquivos**
- **Streaming P2P:** Plataformas como **Popcorn Time** usam P2P para transmitir vídeos sem servidores centrais.
- **Blockchain:** Redes como **Bitcoin** e **Ethereum** operam em P2P para validar transações descentralizadamente.
- **Comunicação:** Apps como **Skype (antigo)** usavam P2P para chamadas de voz/vídeo.
---
### **7. Desafios Técnicos**
- **Balanceamento de Carga:** Distribuir tarefas igualmente entre nós pode ser complexo.
- **Consistência de Dados:** Garantir que todos os nós tenham a mesma versão de um arquivo.
- **Privacidade:** Dados trafegam diretamente entre usuários, exigindo criptografia robusta.
---
### **8. Configuração em Ambientes SOHO**
- **Passos Básicos:**
	1. Definir quais pastas ou dispositivos serão compartilhados.
	2. Configurar permissões de acesso em cada máquina (ex.: leitura/escrita).
	3. Utilizar protocolos como **SMB (Windows)** ou **NFS (Linux)** para compartilhamento.
- **Ferramentas:**
	- Windows: Grupo Doméstico (descontinuado), compartilhamento de rede simples.
	- Software: **Resilio Sync**, **Syncthing** para sincronização P2P.
---
### **Conclusão**
As redes **P2P** são uma solução versátil para ambientes que valorizam descentralização e custo-benefício, como **SOHO** e compartilhamento de arquivos em larga escala. Apesar dos desafios de segurança e gerenciamento, sua capacidade de distribuir recursos sem depender de infraestrutura centralizada as torna relevantes em aplicações modernas, desde _streaming_ até criptomoedas. Enquanto modelos cliente-servidor dominam cenários corporativos, as redes P2P continuam a evoluir, equilibrando liberdade e eficiência na era digital.