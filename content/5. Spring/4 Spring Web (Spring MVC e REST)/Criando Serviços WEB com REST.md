Este documento abrange conceitos fundamentais sobre sistemas distribuídos, a Web, arquitetura Cliente-Servidor, distinção entre Backend e Frontend, e o protocolo HTTP.
---
## Introdução à Web e seu Histórico
### O que é a Web?
A Web (World Wide Web) é um sistema interligado globalmente.
### Histórico da Web
A evolução da Web pode ser categorizada em três fases principais:
- **Web 1.0 (1996): "The mostly read-only Web"**.
	- Tinha cerca de 250.000 sites e 45 milhões de usuários globais.
	- O conteúdo era predominantemente publicado.
- **Web 2.0 (2006): "The wildly read-write Web"**.
	- Atingiu 80.000.000 sites e mais de 1 bilhão de usuários globais.
	- Havia um equilíbrio entre conteúdo publicado e conteúdo gerado pelo usuário (inteligência coletiva).
- **Web 3.0 (2016): "The wildly write-read Web"**.
	- Registrou 800.000.000 sites e mais de 8 bilhões de usuários globais.
	- O foco se intensificou no conteúdo gerado pelo usuário (inteligência coletiva).
---
## Aplicações Web
### O que é uma Aplicação WEB?
Uma aplicação Web é uma aplicação que **executa em um** _**browser**_ (navegador).
### Comparação: Aplicação WEB vs. Aplicação Desktop
|   |   |   |
|---|---|---|
|**Característica**|**Aplicação WEB**|**Aplicação Desktop**|
|**Execução**|Executa em um _browser_|Executa diretamente no sistema operacional|
|**Instalação**|Não é necessário instalar em cada computador que será usada|É necessário instalar em cada computador|
|**Atualização**|Fácil de atualizar|Difícil de atualizar|
### Principais Características das Aplicações WEB
- Atualização contínua.
- Navegação personalizada.
- Replicabilidade.
- Usabilidade.
- Compatibilidade.
- Divisão de responsabilidades e papéis.
---
## 🗄️ Arquitetura Cliente-Servidor e Protocolos
### Arquitetura Cliente-Servidor
Nesta arquitetura, o **Cliente** envia uma **HTTP request** (solicitação HTTP) ao **Server**, que por sua vez envia uma **HTTP response** (resposta HTTP) de volta.
### Frontend vs. Backend
- **Frontend (Cliente):** É a parte do sistema com a qual o usuário interage.
- **Backend (Servidor):** É a parte que processa a solicitação e interage com o banco de dados.
### Protocolo HTTP (HyperText Transfer Protocol)
É um protocolo de rede que gerencia solicitações em uma arquitetura cliente/servidor formada por clientes, servidores e recursos.
- As solicitações HTTP (Requisições) utilizam métodos (GET, POST, DELETE, PUT) e URLs para interagir com recursos.
- **JSON** (JavaScript Object Notation) é um formato comum para o corpo da mensagem, usado para representar os dados da requisição/resposta.
### HTTP vs. HTTPS
- **HTTP:** Usa uma **conexão insegura** (porta 80).
- **HTTPS:** Usa uma **conexão criptografada** (porta 443).
	- Adiciona uma **camada adicional de segurança**.
	- A informação é **criptografada** antes de ser enviada.
	- Requer um **Certificado SSL**.
---
## Camadas de uma Aplicação
As aplicações são frequentemente divididas em três níveis (camadas):
1. **Nível de Interface do Usuário:** Contém o necessário para interagir com o usuário.
2. **Nível de Processamento:** Contém as aplicações (funcionalidade central), como o núcleo de um Sistema de busca.
3. **Nível de Dados:** Formado pelos programas que mantêm os dados, que são persistentes.
---
## Sistemas Distribuídos
### Definição
Um sistema distribuído é uma coleção de programas de computador que utilizam recursos computacionais em **vários pontos centrais de computação diferentes** para atingir um objetivo comum e compartilhado.
- **Objetivo:** Visam remover gargalos ou pontos centrais de falha de um sistema.
- **Conexão:** Utilizam redes de área ampla (WAN) ou a internet para conectar computadores e servidores em locais geograficamente distintos.
- **Resiliência:** A distribuição geográfica pode melhorar a resiliência e a redundância; se um _data center_ falhar, outros podem continuar fornecendo serviços.
### Sistemas Distribuídos vs. Sistemas Multicomputador
|   |   |   |
|---|---|---|
|**Característica**|**Sistemas Distribuídos**|**Sistemas Multicomputador**|
|**Acoplamento**|**Baixo acoplamento:** Cada item trabalha e é considerado de forma independente; se um nó cair, outros podem atender às requisições.|**Alto acoplamento:** Cada item é essencial; se um nó cair, as tarefas serão prejudicadas.|
|**Localização Comum**|Computadores em diferentes locais geográficos (WAN/Internet).|Computadores geralmente em uma mesma instalação ou locais próximos (LAN).|
|**Escalabilidade**|Mais escaláveis, pois permitem adicionar novos componentes sem alterar significativamente a arquitetura existente.|Podem ter limitações de escalabilidade.|

> OBS: Nem todo conjunto de computadores interligados entre si pode ser considerado um sistema distribuído.
### Escalabilidade (Scaling)
- **Escalonamento Vertical (**_**Scaling up**_**):** Aumentar a capacidade de um único servidor.
- **Escalonamento Horizontal (**_**Scaling out**_**):** Adicionar mais servidores para distribuir a carga.
---
## Exercícios e Respostas
### Exercícios Teóricos
### 1. O que é um sistema distribuído?
Um sistema distribuído é uma coleção de programas de computador que utilizam recursos computacionais em vários pontos centrais de computação diferentes para atingir um objetivo comum e compartilhado. Eles visam remover gargalos ou pontos centrais de falha de um sistema.
### 2. Qual a necessidade de se usar (um sistema distribuído)?
A necessidade de usar um sistema distribuído surge principalmente para:
- **Remover pontos centrais de falha (Resiliência):** Se um _data center_ falhar, outros podem continuar a fornecer serviços sem interrupção.
- **Escalabilidade Global:** Atender a uma base de usuários distribuída e proporcionar recursos sob demanda.
- **Baixo Acoplamento:** As partes do sistema trabalham de forma independente.
- **Melhor Desempenho:** Gerenciar a latência e garantir que as aplicações funcionem eficientemente.
### 3. Em qual ou quais componentes da arquitetura Cliente servidor este conceito pode ser implementado?
O conceito de sistema distribuído é tipicamente implementado no lado do **Servidor (Backend)**, que pode ser composto por múltiplos servidores de aplicação e bancos de dados distribuídos.
### 4. Cite três vantagens de usar aplicações WEB
Três vantagens de usar aplicações WEB são:
1. **Fácil de atualizar:** A aplicação é fácil de ser atualizada, pois a mudança é feita em um único local (servidor).
2. **Não requer instalação no cliente:** Não é necessário instalar a aplicação em cada computador que será usada.
3. **Atualização contínua:** Permitem um ciclo de desenvolvimento e melhoria constante.
### 5. Associe as colunas (HTTP, HTTPS, Internet, Intranet)
|   |   |
|---|---|
|**Número**|**Definição**|
|**3**|Conjunto de redes de computadores interligadas a nível global que utilizam protocolos padrão para permitir a comunicação entre si (Internet).|
|**1**|Protocolo de rede usada na internet para distribuição e colaboração de dados entre um navegador da web (cliente) e um site (servidor) (HTTP).|
|**4**|Conjunto de redes de computadores privadas, geralmente mantida por empresa ou organização, restrita a um grupo específico de pessoas (Intranet).|
|**2**|Protocolo de rede que utiliza uma conexão com camada adicional de segurança ao se comunicar com o servidor, onde a informação é criptografada antes de ser enviada (HTTPS).|
A sequência correta é **3, 1, 4 e 2**.
### 6. Múltipla Escolha (Sistemas Distribuídos)
Com relação aos sistemas distribuídos, as afirmativas corretas são:
- **II. Estão mais suscetíveis a problemas de atrasos e perda de informações.**
- **III. A complexidade dos algoritmos de comunicação aumenta pois há pluralidade de redes e sistemas operacionais envolvidos.**
A opção correta é **D - II e III, apenas.**
---
## Exercícios de Estudo de Caso (Banco)
### Cenário
Um banco quer construir três sistemas internos: **Caixas Eletrônicos**, **Central Interna (uso restrito)** e **Sistema de Cliente (consulta de transações)**.
### Que tipo de aplicação você utilizaria para cada caso citado anteriormente?
1. **Caixas Eletrônicos (ATM):** Aplicação **Desktop** (Requer acesso direto a periféricos e alta segurança no hardware).
2. **Central Interna (Uso Restrito):** Aplicação **Web** (Intranet) (Facilmente atualizável e acessível em múltiplos dispositivos dentro da rede privada).
3. **Sistema de Cliente (Consulta de Transações):** Aplicação **Web** (Internet) ou **Mobile** (Acessível de qualquer lugar, fácil manutenção).
### É possível implementar um sistema distribuído para solucionar todo o problema citado?
**Sim.** O coração do sistema (o Servidor e o Banco de Dados que gerenciam as transações) deve ser implementado como um **Sistema Distribuído** para garantir alta disponibilidade, resiliência e escalabilidade.
### Baseado nas respostas da questão anterior, responda:
a. Quantos tipos diferentes de aplicações cliente esse sistema tem?
O sistema tem três tipos de aplicações cliente: Desktop, Web/Intranet e Web/Internet (ou Mobile).
b. Suponha que em alguns horários do dia o número de acessos ao banco triplica. Uma aplicação com um único servidor (máquina) é suficiente para atender a demanda de acessos? Porque?
Não, não é suficiente. Um único servidor criaria um gargalo de desempenho e um ponto único de falha, incapaz de suportar a carga triplicada de acessos.
c. Como melhorar o desempenho desse sistema? (desenhe a arquitetura)
O desempenho deve ser melhorado através do Escalonamento Horizontal (Scaling out), implementando uma arquitetura de Sistema Distribuído com:
- **Load Balancer (Balanceador de Carga):** Para distribuir as requisições recebidas.
- **Múltiplos Servidores de Aplicação:** Trabalhando em paralelo.
- **Bancos de Dados Replicados e Distribuídos:** Para garantir redundância e resiliência dos dados.