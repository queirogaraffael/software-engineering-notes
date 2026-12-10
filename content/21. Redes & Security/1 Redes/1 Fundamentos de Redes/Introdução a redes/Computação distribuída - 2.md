![[1. Engenharia de Software/attachments/9062785c-cc82-49a7-bc52-285dcf39ae5d/Attachments/Screenshot_2025-05-19_123047.png]]
![[1. Engenharia de Software/attachments/347639e3-dd21-4579-b2a3-939e167ad204/Attachments/Screenshot_2025-05-19_125847.png]]
![[1. Engenharia de Software/attachments/98799a09-9cde-4205-8a7c-7df9ab9c7e40/Attachments/Screenshot_2025-05-19_125953.png]]
A **computação distribuída** envolve sistemas em que recursos e tarefas são divididos entre múltiplos dispositivos ou serviços interconectados. Na arquitetura **front-end/back-end**, essa divisão é aplicada para separar a camada de interação com o usuário (_front-end_) da camada de processamento e armazenamento de dados (_back-end_). Esse modelo é essencial em aplicações modernas, como sites, apps móveis e sistemas corporativos, garantindo escalabilidade, segurança e desempenho.
---
### **1. Definições Fundamentais**
### a) **Front-End (Cliente):**
- **Função:** Interface que interage diretamente com o usuário.
- **Responsabilidades:**
	- Exibir dados (ex.: páginas web, apps móveis).
	- Coletar entradas do usuário (ex.: formulários, cliques).
	- Gerenciar a experiência do usuário (UI/UX).
- **Tecnologias:** HTML/CSS, JavaScript, React, Angular, Flutter.
### b) **Back-End (Servidor/Distribuído):**
- **Função:** Processar requisições, executar lógica de negócios e armazenar dados.
- **Responsabilidades:**
	- Gerenciar bancos de dados.
	- Autenticar usuários.
	- Realizar cálculos complexos.
- **Tecnologias:** Node.js, Python (Django/Flask), Java, APIs REST, microserviços.
### c) **Comunicação:**
- **Protocolos:** HTTP/HTTPS, WebSocket.
- **Formatos de Dados:** JSON, XML.
---
### **2. Como Funciona em Ambientes Distribuídos**
Em sistemas distribuídos, o **back-end** geralmente opera em múltiplos servidores ou serviços em nuvem, enquanto o **front-end** pode ser executado em dispositivos variados (PCs, smartphones, IoT).
### Exemplo de Fluxo:
1. **Requisição do Front-End:** Um usuário acessa um site de e-commerce (front-end).
2. **Processamento no Back-End:**
	- O servidor verifica o estoque no banco de dados.
	- Um microsserviço calcula o frete.
	- Outro serviço processa o pagamento via API de terceiros.
3. **Resposta ao Front-End:** O site exibe o resultado final ao usuário.
---
### **3. Vantagens da Separação Front-End/Back-End**
1. **Escalabilidade:**
	- O back-end pode ser expandido com servidores adicionais ou serviços em nuvem (ex.: AWS Lambda).
	- O front-end pode ser otimizado para diferentes dispositivos.
2. **Segurança:**
	- Dados sensíveis (ex.: senhas) são processados apenas no back-end.
	- Firewalls e gateways protegem o back-end de ataques diretos.
3. **Manutenção Simplificada:**
	- Atualizações no back-end não afetam a interface do usuário.
	- Equipes podem trabalhar em paralelo (desenvolvedores front-end e back-end).
---
### **4. Casos de Uso em Computação Distribuída**
### a) **Aplicações Web:**
- **Front-End:** Navegador exibe uma interface React.
- **Back-End:** Serviços em nuvem (ex.: Firebase, AWS EC2) gerenciam autenticação e banco de dados.
### b) **Apps Móveis:**
- **Front-End:** App iOS/Android consome uma API.
- **Back-End:** Microsserviços em Kubernetes processam dados em tempo real.
### c) **Sistemas Corporativos:**
- **Front-End:** Dashboards em Tableau ou Power BI.
- **Back-End:** Clusters Hadoop ou bancos de dados distribuídos (ex.: Cassandra).
---
### **5. Desafios na Integração Front-End/Back-End**
1. **Latência:** Comunicação entre camadas pode causar atrasos, especialmente em redes globais.
2. **Versionamento:** Alterações no back-end podem quebrar o front-end (ex.: mudanças em APIs).
3. **Consistência de Dados:** Garantir que todas as partes do sistema distribuído tenham a mesma visão dos dados.
4. **Segurança:** Proteger APIs contra ataques (ex.: DDoS, injeção SQL).
---
### **6. Tecnologias que Facilitam a Integração**
- **APIs REST/GraphQL:** Padronizam a comunicação entre front-end e back-end.
- **Contêineres e Orchestradores:** Docker e Kubernetes simplificam o deploy de back-ends distribuídos.
- **Serverless:** Plataformas como AWS Lambda executam código back-end sem gerenciar servidores.
- **CDNs (Redes de Entrega de Conteúdo):** Otimizam a entrega de assets front-end (ex.: Cloudflare).
---
### **7. Comparação com Outros Modelos**
|   |   |   |
|---|---|---|
|**Critério**|**Front-End/Back-End**|**Cliente-Servidor Tradicional**|
|**Escopo**|Foco na divisão de responsabilidades|Foco na centralização de recursos|
|**Complexidade**|Alta (integração de microsserviços)|Moderada (servidor único)|
|**Flexibilidade**|Alta (tecnologias independentes)|Baixa (acoplamento maior)|
---
### **8. Tendências Futuras**
- **Edge Computing:** Processamento back-end mais próximo do front-end (ex.: servidores em CDNs).
- **WebAssembly (Wasm):** Execução de código back-end no navegador (front-end mais poderoso).
- **JAMstack:** Arquitetura moderna que combina JavaScript, APIs e Markup para sites estáticos com back-end dinâmico.
---
### **Conclusão**
A arquitetura **front-end/back-end** é um pilar da computação distribuída, permitindo que sistemas complexos sejam eficientes, seguros e adaptáveis. Enquanto o front-end cuida da experiência do usuário, o back-end distribuído garante processamento robusto e escalável. Com o avanço de tecnologias como microsserviços e serverless, essa divisão continuará evoluindo, suportando demandas cada vez mais dinâmicas da era digital.