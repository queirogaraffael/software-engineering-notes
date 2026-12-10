Este documento aprofunda os conceitos de Web Services, Arquitetura de APIs, com foco nas tecnologias **SOAP** e **REST**, a estrutura de identificação de recursos (URI, URL, URN) e introduz os conceitos e características da linguagem **JavaScript** e **NodeJS**.
---
## Web Services e APIs
### O que são Web Services?
Web Services são aplicações de software que se comunicam através de uma rede (como a internet) usando padrões abertos, geralmente em um ambiente de Arquitetura Orientada a Serviços (**SOA** - _Software Oriented Architecture_).
### O que são APIs?
Uma **API** (_Application Programming Interface_) é um conjunto de regras que define como dois softwares devem se comunicar. No contexto Web, uma API permite que um cliente envie uma `HTTP request` a um servidor e receba uma `HTTP response`.
### Comparação: Web Service vs. API
|   |   |   |
|---|---|---|
|**Característica**|**Web Service**|**API**|
|**Rede**|Requer rede para conectar aplicações.|Pode ou não requerer rede.|
|**Protocolo/Arquitetura**|Mais comumente segue o protocolo **SOAP**, resultando em uma arquitetura mais pesada (_code heavy_).|Vários tipos de APIs, com opções de arquitetura mais leves e variados protocolos.|
|**Transferência de Dados**|Geralmente apenas **XML**.|Suporta **XML ou JSON**.|
|**Protocolo de Transporte**|Apenas HTTP.|HTTP ou HTTPS.|
---
## Tecnologias de Web Services: SOAP vs. REST
### SOAP (Simple Object Access Protocol)
- É um **Protocolo**.
- É orientado a **Função (**_**Function driven**_**)**.
- Funciona apenas com **XML**.
- Requer mais _bandwidth_ (largura de banda).
- Suporta protocolos HTTP e SMTP.
- Possui regras mais estritas a seguir.
### REST (Representational State Transfer)
- É um **Estilo de Arquitetura**.
	- Foi originado por **Roy Thomas Fielding**, um dos autores do HTTP.
- É orientado a **Dados (**_**Data driven**_**)** (Recursos).
- Funciona em diferentes formatos de dados, como **HTML, JSON, XML** e texto simples.
- Requer largura de banda mínima.
- Requer apenas o protocolo **HTTP**.
- É mais fácil para os desenvolvedores.
---
## Restrições Arquiteturais REST (Princípios de Design)
Para que uma API seja considerada RESTful, ela deve aderir às seguintes restrições:
1. **Cliente-Servidor:** Separação de responsabilidades.
2. **Stateless (Ausência de Estado):**
	- Cada solicitação é **independente**.
	- O servidor **não armazena informações de estado** (como sessão ou login) entre as requisições.
3. **Cacheable (Cacheabilidade):** Respostas das requisições podem ser armazenadas em cache para melhorar o desempenho.
4. **Uniform Interface (Interface Uniforme):** Todos os recursos seguem uma interface consistente, definida por:
	- **Identificação de recursos:** Cada recurso é identificado por uma URI única.
	- **Manipulação de recursos por meio de representações:** Uso semântico dos **Métodos HTTP**:
		- `GET`: Recupera um recurso.
		- `POST`: Cria um novo recurso.
		- `PUT`: Atualiza um recurso existente (Idempotente).
		- `DELETE`: Remove um recurso (Idempotente).
	- **Mensagens autodescritivas:** Uso de tipos MIME para informar o formato do conteúdo.
	- **Hipermídia como o motor do estado do aplicativo (HATEOAS):** Inclusão de _links_ navegáveis na resposta para indicar as ações possíveis, dispensando conhecimento prévio profundo da API.
5. **Layered System (Sistema em Camadas):** Permite o uso de camadas intermediárias (_middlewares_, _proxies_) entre o cliente e o servidor.
---
## Identificadores de Recursos
- **Recurso:** Na REST, tudo é considerado um recurso (usuário, produto).
- **URI (Uniform Resource Identifier):** Um identificador uniforme de recurso (termo mais abrangente).
- **URL (Uniform Resource Locator):** Localizador de recurso uniforme. Define a **localização** do recurso.
- **URN (Uniform Resource Name):** Nome de recurso uniforme. Define o **nome** do recurso.
---
## Códigos de Respostas HTTP
O Servidor responde com um código de _status_ de três dígitos para comunicar o resultado da solicitação:
|   |   |   |
|---|---|---|
|**Código**|**Categoria**|**Exemplo**|
|**1XX**|INFORMATIVO|`100 Continue`|
|**2XX**|SUCESSO|`200 OK`, `**201 Created**`|
|**3XX**|REDIRECIONAMENTO|`301 Moved Permanently`|
|**4XX**|ERRO DO CLIENTE|`400 Bad Request`, `**404 Not Found**`|
|**5XX**|ERRO DO SERVIDOR|`500 Internal Server Error`|
---
## JavaScript e NodeJS
### JavaScript
- É uma linguagem _mainstream_, padronizada pela ECMA International (ECMAScript).
- É uma linguagem **dinamicamente tipada**.
- Variáveis são declaradas usando `const` (imutável), `let` (variável de bloco) ou `var` (escopo de função).
### Conceitos de Programação em JS
- **Objetos:** Coleções de pares `chave: valor`.
- **Arrays:** Listas de valores, usadas para implementar **Fila (FIFO)** com `push()` e `shift()` e **Pilha (LIFO)** com `push()` e `pop()`.
- **Promises:** Usadas para lidar com operações **assíncronas**. Uma `Promise` pode estar em `pending`, `settled` (`fulfill` com `.then()` ou `reject` com `.catch()`).
---
## Exercícios
### Exercícios Teóricos
### 1. Cite uma arquitetura WEB diferente da cliente-servidor. Quais as vantagens e desvantagens em relação a cliente-servidor?
- **Arquitetura Diferente:** Arquitetura **P2P (**_**Peer-to-Peer**_**)**.
[![](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcSqnal9u1wERQz5pr9kFb9zGdP20bgKak4iWHehvnIOONSGLvtFLNymXmaVrTt7NTHAYIBwziibRc2fb8GXKcC07g0aILUenKaDdoDtIxWdEIg2u4s)](https://encrypted-tbn0.gstatic.com/licensed-image?q=tbn:ANd9GcSqnal9u1wERQz5pr9kFb9zGdP20bgKak4iWHehvnIOONSGLvtFLNymXmaVrTt7NTHAYIBwziibRc2fb8GXKcC07g0aILUenKaDdoDtIxWdEIg2u4s)
Shutterstock
- **Vantagens do P2P sobre Cliente-Servidor:** Resiliência, robustez e escalabilidade por distribuição de carga.
- **Desvantagens do P2P em relação a Cliente-Servidor:** Maior dificuldade em segurança, autenticidade e gerenciamento centralizado.
### Exercícios de Múltipla Escolha (Concurso)
### 2. Ano: 2023 - São métodos HTTP comumente utilizados por APIs RESTful, EXCETO:
A. PUSH
B. DELETE
C. PUT
D. GET
E. POST
**Resposta Correta: A - PUSH.**
---
### 3. Ano: 2023 - Um analista deseja fazer uma requisição HTTP de busca, usando query parameters, em uma API REST. O caminho da API de processos em que será realizada a busca é `http://MPEPB123/processos`. Utilizando o método GET, para requisitar o número de processo 0001842672017 (parâmetro numeroProc) e o número de OAB do advogado 28H418 (parâmetro numeroOABAdv), ele deve utilizar:
A. http://MPEPB123/processos?numeroProc=0001842672017&numeroOABAdv=28H418
B. http://MPEPB123/processos numeroProc=0001842672017, numeroOABAdv=28H418
C. http://MPEPB123/processos/$numeroProc=0001842672017&numeroOABAdv=28H418
D. http://MPEPB123/processos numeroProc=0001842672017 & numeroOABAdv=28H418
E. http://MPEPB123/processos/{"numeroProc":"0001842672017","numeroOABAdv":"28H418"}
**Resposta Correta: A -** `http://MPEPB123/processos?numeroProc=0001842672017&numeroOABAdv=28H418`
---
### 4. Ano: 2023 - Web services RESTful são tipicamente usados com HTTP e JSON. No contexto do HTTP, conforme especificação, assinale a alternativa que contém somente métodos idempotentes.
A. GET e DELETE.
B. GET e POST.
C. POST e PUT.
D. HEAD e POST.
E. DELETE e PATCH.
**Resposta Correta: A - GET e DELETE.**
---
### 5. Ano: 2023 - No REST, uma requisição HTTP é equivalente a uma chamada de um **_** em um objeto residente no **_**. Assinale a alternativa que preenche correta e respectivamente as lacunas.
A. banco de dados/cliente
B. método / servidor
C. programa externo /processador
D. recurso/transmissor
E. direcionador/código fonte
**Resposta Correta: B - método / servidor.**
---
### 6. Ano: 2023 - No contexto de web services, dentre as características a seguir, aquela que viola uma das restrições impostas pelo estilo arquitetural REST (Representational State Transfer) é:
A. o uso de XML na troca de requisições e respostas, no lugar de JSON.
B. a possibilidade de clientes ou intermediários na comunicação realizarem cache de respostas, quando estas se definirem como cacheable.
C. o uso de outro protocolo, que não o HTTP, para troca de mensagens.
D. a possibilidade de um cliente solicitar a exclusão de um recurso no servidor.
E. o armazenamento no servidor, entre requisições, de informações de contexto do cliente ou estado de sessão.
**Resposta Correta: E - o armazenamento no servidor, entre requisições, de informações de contexto do cliente ou estado de sessão.**
---
### 7. Ano: 2023 - REST funciona por meio de métodos HTTP que permitem criar; atualizar; deletar; e, consultar dados. O método HTTP responsável por ser o mecanismo usado por um cliente para verificar a existência de um recurso e descobrir metadados sobre ele, não recuperando dados do recurso, é:
A. GET.
B. JSON.
C. HEAD.
D. PATCH.
E. OPTIONS.
**Resposta Correta: C - HEAD.**
---
### 8. Ano: 2023 - Julgue os itens a seguir, acerca de API e REST.
I. Uma application programming interface (API) define as regras que necessitam ser seguidas para se comunicar com outros sistemas de software, podendo ser utilizada para compartilhar recursos e fornecer serviços da Web.
II. Na representational state transfer (REST), a ausência de estado refere-se ao método de comunicação, no qual o servidor completa cada solicitação do cliente, independentemente de todas as solicitações anteriores.
III. Em uma API RESTful o envio da mesma solicitação PUT várias vezes em um serviço da Web RESTful é equivalente a uma única invocação de solicitação.
Assinale a opção correta.
A. Nenhum item está certo.
B. Apenas o item I está certo.
C. Apenas o item II está certo.
D. Apenas o item III está certo.
E. Todos os itens estão certos.
**Resposta Correta: E - Todos os itens estão certos.**
---
### 9. Ano: 2023 - São consideradas características do REST, EXCETO:
A. Armazena informações de estado entre troca de mensagens.
B. O identificador de recurso é o caminho URI (ou URL) onde o serviço se encontra.
C. Serviços compartilham um contrato uniforme e este contrato é definido por meio de métodos HTTP.
D. Tem baixa sobrecarga de comunicação em relação ao SOAP por receber e transmitir mensagens no formato JSON.
E. Trabalha com o conceito de contrato uniforme (uniform contract), não sendo necessário definir contratos individuais para cada Web service.
**Resposta Correta: A - Armazena informações de estado entre troca de mensagens.**
---
### 10. Ano: 2023 - A resposta do servidor da API RESTful contém um código de status de três dígitos que comunica o sucesso ou a falha da solicitação. O código 201 indica:
A. que o servidor não pode processar uma solicitação incorreta.
B. recurso não encontrado.
C. resposta de êxito do método POST.
D. que o cliente não tem direitos de acesso ao recurso.
E. que a URI do recurso requerido foi mudada temporariamente.
**Resposta Correta: C - resposta de êxito do método POST. (201 Created é usado para indicar que um recurso foi criado com sucesso).**
---
### 11. Ano: 2022 - REST e SOAP são duas abordagens diferentes de transmissão de dados online... Assinale a alternativa correta em relação ao assunto.
A. Todas as mensagens SOAP são codificadas utilizando a formatação CSV.
B. Quando uma solicitação de dados é enviada a uma API REST, ela sempre é realizada por meio do protocolo de transferência de arquivos FTP (File Transfer Protocol).
C. O SOAP pode ser usado em combinação com vários outros protocolos; no entanto, as únicas ligações definidas no protocolo descrevem como usar SOAP em combinação com os protocolos HTTP e TCP.
D. SOAP é um protocolo leve para troca de informações em um ambiente centralizado utilizando o protocolo de transferência de arquivos FTP (File Transfer Protocol).
E. SOAP é um protocolo baseado em XML para troca de informações em um ambiente distribuído. É utilizado para troca de mensagens entre aplicativos distribuídos pela rede. Estes aplicativos, ou "Web services", possuem uma interface de acesso simples e bem definida.
**Resposta Correta: E - SOAP é um protocolo baseado em XML para troca de informações em um ambiente distribuído. É utilizado para troca de mensagens entre aplicativos distribuídos pela rede. Estes aplicativos, ou "Web services", possuem uma interface de acesso simples e bem definida.**
---
### 12. Ano: 2022 - Em um serviço RESTful, todos os métodos são identificados pela mesma URL, sendo cada método acionado por uma porta específica.
C. Certo
E. Errado
**Resposta Correta: E - Errado. (O método é acionado pelo verbo HTTP: GET, POST, PUT, etc., não por portas diferentes.)**
---
Posso ajudar a implementar os exercícios de JavaScript ou pesquisar sobre empresas que usam sistemas distribuídos?