Este documento resume os tópicos abordados no encontro sobre a criação de serviços WEB com REST, focado em conceitos fundamentais de sistemas distribuídos e arquitetura web.
---
### Tópicos Abordados
Os principais temas tratados incluem:
- Introdução aos sistemas distribuídos
- O que é a Web
- Arquitetura Cliente-Servidor
- Backend x Frontend
- Protocolo HTTP
- Resolução de exercícios teóricos
---
### A Evolução da Web (Histórico)
A Web passou por diferentes estágios de evolução, definidos pela forma como o conteúdo é gerado e consumido:
|   |   |   |
|---|---|---|
|**Versão**|**Característica Principal**|**Exemplos de Dados (1996 - 2016)**|
|**Web 1.0**|"The mostly read-only Web" (Predominantemente de somente leitura)|250.000 sites, 45 milhões de usuários globais|
|**Web 2.0**|"The wildly read-write Web" (Web altamente de leitura-escrita)|80.000.000 sites, mais de 1 bilhão de usuários globais|
|**Web 3.0**|"The wildly write-read Web" (Web altamente de escrita-leitura)|800.000.000 sites, mais de 8 bilhões de usuários globais|
A partir da Web 2.0, houve uma ascensão no **conteúdo gerado pelo usuário** e na **inteligência coletiva**.
---
### Aplicações WEB vs. Aplicações Desktop
Uma **Aplicação WEB** é aquela que executa no Browser e não precisa de instalação em cada máquina, o que facilita sua atualização.
|   |   |   |
|---|---|---|
|**Característica**|**Aplicação WEB**|**Aplicação Desktop**|
|**Execução**|Em um browser|Diretamente no sistema operacional|
|**Instalação**|Não é necessário instalar em cada computador|É necessário instalar em cada computador|
|**Atualização**|Fácil de atualizar|Difícil de atualizar|
As Aplicações WEB apresentam características como atualização contínua, navegação personalizada, replicabilidade, usabilidade, compatibilidade e divisão de responsabilidades.
---
### Arquitetura Cliente-Servidor
Esta arquitetura básica da Web é baseada na comunicação entre o **Client** e o **Server** através de requisições e respostas HTTP.
- **HTTP Request (Requisição HTTP):** Enviada do Cliente para o Servidor.
- **HTTP Response (Resposta HTTP):** Enviada do Servidor para o Cliente.
### Frontend e Backend
- **Frontend (Cliente):** É o lado que o usuário interage, como navegadores (Chrome, Edge, Firefox, Safari, Opera).
	- **Tecnologias de Exemplo:** React JS, HTML, CSS, React Native, Flutter.
- **Backend (Servidor):** É a parte que processa a lógica de negócio e interage com o banco de dados.
	- **Tecnologias de Exemplo:** Spring Boot, Node.js, MongoDB, MySQL.
---
### Protocolo HTTP
O HTTP (HyperText Transfer Protocol) gerencia as solicitações da arquitetura cliente/servidor.
- **Métodos HTTP:** GET, POST, DELETE, PUT.
- **URL:** Identifica o recurso (ex: `/surveys/123`).
- **JSON:** Formato comum para a mensagem de corpo (Body message) trocada.
### HTTP vs HTTPS
- **HTTP (Normal):** Conexão insegura, utiliza a porta 80.
- **HTTPS (Seguro):** Conexão criptografada, utiliza a porta 443 e requer um Certificado SSL.
---
### Camadas de uma Aplicação
As aplicações são divididas em três níveis de responsabilidade:
1. **Nível de Interface do Usuário:** Contém tudo que é necessário para interagir com o usuário (ex: a tela, softwares de interação).
2. **Nível de Processamento:** Contém as aplicações e a funcionalidade central (ex: gerador de consultas, algoritmo de ordenação).
3. **Nível de Dados:** Formado pelos programas que mantêm os dados persistentes (ex: Banco de dados com páginas web).
---
### Sistemas Distribuídos
Um sistema distribuído é uma coleção de programas de computador que utilizam recursos em vários pontos de computação para atingir um objetivo comum. O principal objetivo é **remover gargalos ou pontos centrais de falha**.
- **Conexão:** Utilizam redes de área ampla (WAN) ou a internet para conectar computadores em locais geograficamente distintos.
- **Vantagens:** A distribuição geográfica permite a escalabilidade global, melhorando a resiliência e a redundância.
### Escalonamento
- **Escalonamento Vertical (**_**Scaling up**_**):** Aumentar a capacidade de um único nó.
- **Escalonamento Horizontal (**_**Scaling out**_**):** Adicionar mais nós ou servidores ao sistema (o caminho mais comum em sistemas distribuídos).
### Sistemas Distribuídos vs. Sistemas Multicomputador
|   |   |   |
|---|---|---|
|**Característica**|**Sistemas Distribuídos**|**Sistemas Multicomputador**|
|**Acoplamento**|**Baixo Acoplamento:** Cada item é considerado independente e não extremamente essencial. Se um nó cair, os outros atendem as requisições.|**Alto Acoplamento:** Cada item é essencial. Se um nó cair, as tarefas serão prejudicadas.|
|**Escopo**|Geralmente utilizam a internet/WAN para conectar nós geograficamente dispersos.|Geralmente os computadores estão próximos, conectados à mesma LAN.|
|**Escalabilidade**|Tendem a ser mais escaláveis, permitindo adicionar novos componentes sem alterar a arquitetura.|Podem ter limitações de escalabilidade.|
|**Comunicação**|Envolve coordenação de serviços, sincronização e gestão de recursos dispersos.|Frequentemente para sincronização e compartilhamento de carga de trabalho.|