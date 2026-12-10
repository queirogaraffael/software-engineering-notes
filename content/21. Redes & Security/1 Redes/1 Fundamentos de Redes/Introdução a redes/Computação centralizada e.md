![[1. Engenharia de Software/attachments/f89e7743-54c0-46c5-885c-45ee578e62ec/Attachments/Screenshot_2025-05-19_121241.png]]
A **computação centralizada** é um modelo em que todo o processamento de dados e execução de aplicações ocorre em um **sistema central** (como um mainframe ou servidor poderoso), enquanto os dispositivos conectados a ele, chamados de **terminais**, são responsáveis apenas pela entrada e saída de informações. Esse modelo foi predominante antes da popularização dos computadores pessoais e ainda é usado em contextos específicos.
---
### **1. Processador Central (Mainframe/Servidor)**
**Definição:**
É o "cérebro" do sistema, onde todos os cálculos, armazenamento de dados e execução de aplicativos acontecem. Os terminais não têm capacidade de processamento próprio e dependem totalmente desse recurso central.
**Características:**
- **Alta capacidade:** Processamento potente para lidar com múltiplos usuários simultaneamente.
- **Centralização de dados:** Toda a informação é armazenada e gerenciada em um único local.
- **Segurança:** Controle centralizado reduz riscos de acesso não autorizado.
**Exemplos históricos:**
- Mainframes IBM (décadas de 1960-1980).
- Sistemas bancários antigos (transações processadas em um único servidor).
---
### **2. Terminais Burros (Dumb Terminals)**
**Definição:**
Dispositivos simples que apenas **exibem informações** e **capturam comandos do usuário** (via teclado/mouse), sem capacidade de processamento ou armazenamento local. Toda a lógica é executada no processador central.
**Características:**
- **Dependência total:** Não funcionam sem conexão com o sistema central.
- **Custo reduzido:** São mais baratos que computadores completos.
- **Manutenção simplificada:** Atualizações são feitas apenas no servidor.
**Exemplos de uso:**
- Caixas de supermercado antigos (conectados a um servidor central).
- Terminais de check-in em aeroportos (décadas de 1990-2000).
---
### **Comparação com Computação Distribuída**
|   |   |   |
|---|---|---|
|**Critério**|**Computação Centralizada**|**Computação Distribuída**|
|**Processamento**|Centralizado (mainframe)|Dividido entre múltiplos dispositivos|
|**Autonomia**|Terminais dependentes|Dispositivos independentes|
|**Custo**|Alto no servidor, baixo nos terminais|Custo distribuído entre dispositivos|
|**Exemplo**|Sistemas bancários antigos|Redes modernas (cloud computing)|
---
### **Vantagens da Computação Centralizada**
1. **Controle total:** Facilidade de gerenciamento e auditoria.
2. **Segurança reforçada:** Dados não estão dispersos em vários dispositivos.
3. **Performance estável:** Recursos dedicados para tarefas críticas.
---
### **Desvantagens**
1. **Ponto único de falha:** Se o servidor cair, todo o sistema para.
2. **Escalabilidade limitada:** Adicionar usuários exige upgrades caros no servidor.
3. **Latência:** Terminais remotos podem ter lentidão dependendo da conexão.
---
### **Serviço de Terminal Moderno**
Embora os "terminais burros" tradicionais sejam raros hoje, o conceito evoluiu para:
- **Terminal Services/VDI (Virtual Desktop Infrastructure):** Usuários acessam ambientes virtuais hospedados em servidores (ex.: Microsoft Remote Desktop, Citrix).
- **Aplicações web:** Navegadores atuam como "terminais" para serviços em nuvem (ex.: Google Workspace).
---
### **Conclusão**
A computação centralizada foi fundamental para a era pré-internet, oferecendo controle e segurança em ambientes corporativos. Embora a tendência atual seja a distribuição de recursos (como na nuvem), o legado desse modelo persiste em serviços modernos de virtualização e aplicações centralizadas.