Em uma comunicação via **HTTP**, a informação é transmitida em duas partes principais: **headers** e **body**. Entender a função de cada uma é fundamental para trabalhar com APIs e desenvolvimento web.
---
### O Que São Headers?
Pense nos **headers** como os **metadados** de uma mensagem. Eles contêm informações **sobre** a requisição ou a resposta, mas não o conteúdo principal em si. São como o envelope de uma carta, onde você anota o endereço do remetente e do destinatário, tipo de correio, etc.
### Headers Típicos e Suas Funções
- **Sobre o conteúdo (body):**
	- **Content-Type:** Diz o tipo de dado que está no body (por exemplo, `application/json`, `text/html`, `image/jpeg`).
	- **Content-Length:** Informa o tamanho do body em bytes.
	- **Content-Encoding:** Indica se o body foi comprimido (`gzip`, `br`).
- **Sobre cache e validade:**
	- **Cache-Control:** Controla como o cliente e caches intermediários devem armazenar a resposta.
	- **ETag, Last-Modified:** Usados para verificar se o conteúdo de uma URL foi alterado.
- **Sobre segurança e controle:**
	- **Authorization:** Envia credenciais para o servidor (como tokens de autenticação).
	- **Cookie, Set-Cookie:** Gerenciam os cookies no navegador.
	- **Access-Control-Allow-*:** Permite o controle de requisições de origens diferentes (CORS).
- **Sobre a conexão:**
	- **Host:** O domínio do servidor para o qual a requisição é enviada.
	- **User-Agent:** Identifica o cliente que faz a requisição (navegador, app, etc.).
---
### O Que É o Body?
O **body** (ou payload) é a parte que carrega o dado **real** da requisição ou resposta. É o conteúdo principal, como o texto dentro da carta.
O body pode ser um arquivo HTML, um objeto JSON, um formulário de dados, uma imagem ou qualquer outro tipo de informação.
---
### Headers na Prática: Fluxo de Requisição e Resposta
Em uma comunicação HTTP, o fluxo sempre inclui headers, tanto do cliente para o servidor quanto do servidor para o cliente.
1. **Requisição (Cliente → Servidor):** O cliente envia a requisição com seus próprios headers e, opcionalmente, um body.
	- _Exemplo:_ Um navegador faz um `GET` para uma página, enviando headers como `Host` e `User-Agent`.
	- _Exemplo:_ Um formulário de login faz um `POST`, enviando headers como `Content-Type` e `Content-Length`, além de um body com os dados de login.
2. **Resposta (Servidor → Cliente):** O servidor processa a requisição e responde com um **código de status** (como `200 OK`, `404 Not Found`), **headers da resposta** e, opcionalmente, um **body**.
### Exemplo de Resposta Real
Imagine que você acessou uma API que retorna dados em JSON. A resposta pode se parecer com isso:
`HTTP/1.1 200 OK Content-Type: application/json Cache-Control: no-cache Set-Cookie: sessionId=abc123; HttpOnly; Secure { "message": "Olá, mundo!" }`
Neste exemplo, o **body** é `{"message": "Olá, mundo!"}`, e os **headers** (`Content-Type`, `Cache-Control`, `Set-Cookie`) são os metadados que descrevem como o cliente deve tratar essa resposta.
Em resumo, o **body** transporta o conteúdo, e os **headers** explicam o que ele é e como deve ser usado.