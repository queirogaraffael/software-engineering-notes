![[1. Engenharia de Software/attachments/002b4f61-4b41-4f6b-bd60-88bf266c26c2/Attachments/Screenshot_2025-05-19_122627.png]]
![[1. Engenharia de Software/attachments/d791f1d0-07ca-4c61-bb09-861960449a91/Attachments/Screenshot_2025-05-19_122918.png]]
![[1. Engenharia de Software/attachments/f68e1012-f200-4777-9cda-0d25a61816bf/Attachments/Screenshot_2025-05-19_123156.png]]
A **computação distribuída** refere-se a sistemas onde tarefas são divididas entre múltiplos dispositivos interconectados. Um dos modelos mais comuns é a **arquitetura cliente-servidor**, na qual aplicações **cliente** solicitam recursos ou serviços a aplicações **servidoras**, centralizadas ou distribuídas. Esse modelo é amplamente utilizado em redes locais e na internet, garantindo eficiência, segurança e escalabilidade.
---
### **1. Classificação de Software: Cliente e Servidor**
- **Aplicação Servidora:**
    
	Oferece recursos ou serviços específicos (ex.: armazenamento, processamento, autenticação).
    
	- **Exemplos:**
		- Servidores web: _Apache HTTP_, _nginx_, _IIS_ (hosting de sites).
		- Servidores de banco de dados: _MySQL Server_, _Microsoft SQL Server_.
		- Servidores de autenticação: _RADIUS_, _Kerberos_.
- **Aplicação Cliente:**
    
	Solicita e consome os recursos fornecidos pelo servidor.
    
	- **Exemplos:**
		- Navegadores web (Chrome, Firefox) conectando-se a servidores web.
		- Aplicativos móveis que acessam APIs de serviços em nuvem.
---
### **2. Funcionamento do Modelo Cliente-Servidor**
1. **Requisição:** O cliente envia uma solicitação ao servidor (ex.: carregar uma página web).
2. **Processamento:** O servidor executa a ação necessária (ex.: buscar dados no banco).
3. **Resposta:** O servidor retorna o resultado ao cliente (ex.: exibir a página no navegador).
**Características:**
- **Centralização:** Controle de recursos em um ou mais servidores.
- **Hierarquia clara:** Papéis definidos entre cliente (consumidor) e servidor (provedor).
---
### **3. Tipos de Serviços em Redes Cliente-Servidor**
### a) **Servidor Web**
- Hospeda sites e aplicações web.
- **Exemplos:** Apache HTTP Server, Microsoft IIS.
### b) **Servidor de Autenticação**
- Gerencia acesso de usuários a recursos da rede.
- **Exemplo:** _Active Directory_ (Microsoft) para autenticação em redes corporativas.
### c) **Serviço de Diretório**
- Armazena informações sobre usuários, dispositivos e permissões na rede.
- **Funcionalidade:**
	- Define quem pode acessar arquivos, pastas ou aplicações.
	- Usa protocolos como _LDAP_ (Lightweight Directory Access Protocol).
- **Exemplos:** _OpenLDAP_, _Novell eDirectory_.
---
### **4. Comparação: Cliente-Servidor vs. Ponto a Ponto (P2P)**
|   |   |   |
|---|---|---|
|**Critério**|**Cliente-Servidor**|**Ponto a Ponto (P2P)**|
|**Estrutura**|Hierárquica (servidor central)|Descentralizada (todos são iguais)|
|**Escalabilidade**|Limitada pelo servidor|Alta (recursos distribuídos)|
|**Segurança**|Centralizada e mais controlada|Menos controlada (depende dos peers)|
|**Exemplo**|Bancos online, redes corporativas|Torrents, Bitcoin|
---
### **5. Vantagens do Modelo Cliente-Servidor**
- **Segurança:** Controle centralizado de acesso e dados.
- **Gerenciamento simplificado:** Atualizações e backups são feitos no servidor.
- **Performance:** Servidores dedicados garantem alta disponibilidade.
---
### **6. Desvantagens**
- **Ponto único de falha:** Se o servidor cair, os clientes ficam inoperantes.
- **Custos:** Manutenção de servidores pode ser cara.
- **Latência:** Dependência da conexão com o servidor central.
---
### **7. Aplicações Reais**
- **Serviços de streaming:** Netflix (servidor) envia vídeos para dispositivos (clientes).
- **Redes corporativas:** Funcionários acessam arquivos via servidor de arquivos.
- **E-commerce:** Plataformas como Amazon usam servidores para processar pedidos.
---
### **8. Serviço de Diretório em Detalhe**
- **Função:**
	- Armazena informações hierárquicas (ex.: usuários, grupos, políticas de acesso).
	- Define permissões (ex.: leitura/escrita em pastas, acesso a impressoras).
- **Exemplo prático:**
	- Uma empresa usa _Active Directory_ para garantir que apenas funcionários autorizados acessem dados financeiros.
---
### **Conclusão**
O modelo **cliente-servidor** é a base da maioria das redes modernas, equilibrando eficiência e segurança. Enquanto sistemas ponto a ponto são ideais para cenários descentralizados, a arquitetura cliente-servidor domina ambientes que exigem controle e confiabilidade, como corporações, bancos e serviços web. A evolução de tecnologias como _serviços de diretório_ e _autenticação centralizada_ reforça sua relevância na era da computação distribuída.