Uma requisição HTTP é a forma como o cliente (navegador, aplicativo, etc.) se comunica com um servidor para solicitar ou enviar informações. Toda requisição é composta, principalmente, por duas partes: **os headers (cabeçalhos)** e o **body (corpo)**.
---
### Headers (Cabeçalhos)
Os headers são **metadados** sobre a requisição. Eles não são o conteúdo principal, mas carregam informações importantes para o servidor entender e processar o pedido. Pense neles como o "envelope" da sua carta.
Alguns exemplos de headers enviados pelo **cliente**:
- `**Content-Type**`: Indica o formato do corpo da requisição, como `application/json` ou `text/html`.
- `**Authorization**`: Usado para enviar credenciais de autenticação, como um token (`Bearer token`).
- `**User-Agent**`: Identifica o software que fez a requisição (ex: Chrome, Firefox, Postman).
- `**Accept**`: Informa ao servidor quais tipos de formato a resposta é aceitável para o cliente.
- `**Cookie**`: Envia dados de cookies armazenados no cliente.
### Exemplo de uma Requisição HTTP POST com Headers e Body:
`POST /api/usuarios HTTP/1.1 Host: exemplo.com Content-Type: application/json Authorization: Bearer 123456789 User-Agent: PostmanRuntime/7.32.2 { "nome": "Raffael", "email": "raffael@exemplo.com" }`
---
### Body (Corpo)
O body é o **conteúdo** da mensagem. Ele contém os dados que o cliente quer enviar para o servidor. É usado em requisições que modificam dados no servidor, como `POST` e `PUT`.
No exemplo acima, o `body` é o objeto JSON com os dados do usuário.
---
### O Caso Especial: O Header `Location`
Ao contrário dos headers acima, o `Location` não é enviado na requisição do cliente. Ele é um header de **resposta**, enviado de volta pelo **servidor**.
Ele é usado para informar ao cliente onde encontrar um novo recurso ou para qual URL ele deve ser redirecionado.
### 1. Redirecionamento (HTTP 3xx)
O servidor envia o header `Location` quando quer que o cliente navegue para outra URL.
- **Resposta do Servidor:**
    
	`HTTP/1.1 302 Found Location: https://exemplo.com/nova-pagina`
    
- **O que o Cliente Faz:** O cliente (por exemplo, um navegador) lê o header `Location` e automaticamente faz uma nova requisição para a URL indicada.
### 2. Criação de Recurso (HTTP 201 Created)
Quando um recurso (como um novo usuário ou um post) é criado com sucesso, o servidor pode usar o header `Location` para informar ao cliente a URL exata do recurso recém-criado.
- **Resposta do Servidor:**
    
	`HTTP/1.1 201 Created Location: https://exemplo.com/usuarios/123`
    
- **O que o Cliente Faz:** O cliente agora sabe onde pode acessar o recurso recém-criado para consultá-lo ou modificá-lo no futuro.
---
### Resumo Rápido
|   |   |   |   |
|---|---|---|---|
||Headers (Ex: Content-Type, Authorization)|Body (Conteúdo da mensagem)|Location Header|
|**Tipo de dado**|Metadados|Dados da mensagem|Metadados (Redirecionamento/URL)|
|**Quem envia?**|**Cliente** (na requisição)|**Cliente** (na requisição)|**Servidor** (na resposta)|