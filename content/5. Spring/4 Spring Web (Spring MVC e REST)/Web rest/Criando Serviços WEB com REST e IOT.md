Este documento de Notion foi criado com base no material didático dos Encontros 2 e 3 da disciplina "Criando serviços WEB com REST e IOT".
---
### Tópicos Abordados
- Web Services: definição e importância
- Tecnologias de Web Services: SOAP vs. REST
- O que são APIs (Application Programming Interfaces)
- JSON (JavaScript Object Notation)
- Componentes de endereço: URL, URN e URI
- Métodos HTTP e Status Codes
- Introdução a Javascript e NodeJS
---
### O que são Web Services?
Web Services são componentes de software que utilizam padrões abertos (como HTTP, XML, JSON) para permitir que diferentes aplicações em sistemas distribuídos se comuniquem entre si pela web.
- **Finalidade:** Permitem que um sistema se comunique e use funcionalidades de outros sistemas (ex: um sistema Java se comunica com um sistema .NET ou PHP).
- **Arquitetura SOA (Service Oriented Architecture):** Web Services são um pilar da Arquitetura Orientada a Serviços (SOA), que busca quebrar grandes aplicações monolíticas em serviços menores e independentes (microsserviços).
---
### API vs. Web Service
Embora frequentemente usados como sinônimos, existe uma distinção:
|   |   |   |
|---|---|---|
|**Característica**|**Web Service**|**API (Interface de Programação de Aplicativos)**|
|**Definição**|Um tipo de API que se comunica usando protocolos de rede (HTTP) e formatos de dados como XML, SOAP ou JSON.|Um conjunto de regras e protocolos que permite que um software se comunique com outro. É uma interface.|
|**Protocolo**|Geralmente utiliza HTTP.|Pode utilizar qualquer protocolo (HTTP, SMTP, TCP/IP, etc.).|
|**Abrangência**|É sempre uma API.|Nem toda API é um Web Service.|
|**Restrições**|Exige comunicação via rede.|Pode ser local ou via rede.|
**Em resumo: Web Services são APIs, mas APIs não são necessariamente Web Services.**
---
### Padrões de Web Services: SOAP vs. REST
Existem dois modelos principais para construir Web Services:
### 1. SOAP (Simple Object Access Protocol)
- **Comunicação:** Baseado em **XML**.
- **Protocolo:** Depende de protocolos de aplicação (ex: HTTP, SMTP, TCP).
- **Contrato:** Requer um "contrato" formal (WSDL - Web Services Description Language) para a comunicação.
- **Características:** Mais seguro, mais rígido, mais pesado (por causa do XML) e mais lento.
- **Uso:** Ambiente corporativo tradicional, onde segurança e transações formais são críticas.
### 2. REST (Representational State Transfer)
- **Comunicação:** Baseado em **JSON** (predominantemente) ou XML.
- **Protocolo:** Utiliza exclusivamente **HTTP**.
- **Contrato:** Não requer WSDL. É mais flexível e sem estado (_stateless_).
- **Características:** Mais leve, mais simples, mais rápido e mais escalável.
- **Uso:** Web services modernos, APIs públicas, aplicações mobile.
|   |   |   |
|---|---|---|
|**Característica**|**SOAP**|**REST**|
|**Formato de Dados**|XML|JSON, XML, Texto|
|**Protocolo**|Qualquer um (HTTP, SMTP, etc.)|Apenas HTTP|
|**WSDL**|Sim (obrigatório)|Não|
|**Velocidade**|Mais lento|Mais rápido|
|**Flexibilidade**|Menor (mais rígido)|Maior (mais flexível)|
|**Estado**|Pode ter estado (_stateful_)|Sem estado (_stateless_)|
---
### JSON (JavaScript Object Notation)
JSON é um formato de dados leve, textual e independente de linguagem, usado para a troca de dados entre um cliente e um servidor.
- **Estrutura:** Utiliza pares de **chave: valor**, semelhante a objetos JavaScript.
- **Exemplo:**JSON
    
	`{ "nome": "Bruno", "idade": 25, "hobbies": ["programar", "jogar"], "ativo": true }`
    
---
### Componentes de Endereçamento
Para acessar recursos na Web, são utilizados identificadores e localizadores:
|   |   |   |
|---|---|---|
|**Componente**|**Definição**|**Exemplo**|
|**URI** (Uniform Resource Identifier)|**Identifica** um recurso, seja por nome, local ou ambos. É o termo genérico.|`http://example.com/artigos/123?versao=beta`|
|**URL** (Uniform Resource Locator)|**Localiza** um recurso e especifica como acessá-lo. É o subconjunto do URI.|`http://example.com/artigos/123`|
|**URN** (Uniform Resource Name)|**Nomeia** um recurso de forma única e persistente, independentemente de sua localização. É o subconjunto do URI.|`urn:isbn:0451450523`|
---
### Métodos HTTP (Verbos REST)
Os métodos HTTP definem a ação desejada a ser realizada sobre um recurso identificado pela URL. Eles correspondem às operações básicas de CRUD (Create, Read, Update, Delete) em um sistema REST.
|   |   |   |
|---|---|---|
|**Método HTTP**|**Operação CRUD**|**Descrição**|
|**GET**|Read|Solicita a representação de um recurso específico. **Não altera** o servidor.|
|**POST**|Create|Envia dados para o servidor, geralmente criando um **novo recurso**.|
|**PUT**|Update|**Atualiza** um recurso existente. Envia o recurso completo.|
|**PATCH**|Update (Parcial)|**Atualiza** parcialmente um recurso existente.|
|**DELETE**|Delete|**Remove** um recurso específico do servidor.|
---
### Códigos de Status HTTP
O Servidor responde com um código de três dígitos para indicar o resultado da requisição HTTP do Cliente.
|   |   |   |   |
|---|---|---|---|
|**Categoria**|**Faixa**|**Descrição**|**Exemplos Comuns**|
|**1xx**|Informativo|A requisição foi recebida e o processo continua.|`100 Continue`|
|**2xx**|Sucesso|Ação solicitada foi recebida, compreendida e aceita.|`200 OK`, `201 Created`, `204 No Content`|
|**3xx**|Redirecionamento|Mais ações precisam ser tomadas para completar a requisição.|`301 Moved Permanently`|
|**4xx**|Erro do Cliente|Ocorreu um erro por parte do cliente.|`400 Bad Request`, `401 Unauthorized`, `404 Not Found`, `403 Forbidden`|
|**5xx**|Erro do Servidor|O servidor falhou ao cumprir uma requisição aparentemente válida.|`500 Internal Server Error`, `503 Service Unavailable`|
---
### Introdução ao Desenvolvimento WEB
### Javascript e NodeJS
- **Javascript:** Linguagem de programação **client-side** (executa no navegador). É fundamental para a interatividade e dinâmica do Frontend.
- **Node.js:** É um **ambiente de execução** (runtime) que permite que o Javascript seja executado no **server-side** (Backend), fora do navegador.
	- **Vantagem:** Utilizar a mesma linguagem (Javascript) tanto no Frontend quanto no Backend (Full Stack JS).
### NPM (Node Package Manager)
- É o gerenciador de pacotes padrão do Node.js.
- Utilizado para instalar, compartilhar e gerenciar dependências de código (bibliotecas e frameworks) em projetos Node.js.
---
### Rotas (Routes) e Servidores
- **Rotas (Routes):** São os _endpoints_ (pontos finais) que definem como um aplicativo responde a uma determinada requisição HTTP (método e URL).
	- Exemplo: Uma aplicação pode ter uma rota **GET** em `/users` para buscar todos os usuários.
- **Servidor Web:** É o software que recebe as requisições HTTP do cliente, processa-as e envia a resposta HTTP de volta.
	- Em Node.js, frameworks como **Express** são usados para configurar o servidor e as rotas.