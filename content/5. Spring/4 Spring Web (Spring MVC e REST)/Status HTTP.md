Aqui estão os principais códigos de status HTTP, organizados por categorias:
### **1xx - Informational (Informativo)**
- **100 Continue**: O cliente pode continuar com a solicitação.
- **101 Switching Protocols**: O servidor está mudando para o protocolo solicitado pelo cliente.
### **2xx - Success (Sucesso)**
- **200 OK**: A solicitação foi bem-sucedida.
- **201 Created**: A solicitação foi bem-sucedida e um novo recurso foi criado.
- **202 Accepted**: A solicitação foi aceita para processamento, mas não foi concluída.
- **204 No Content**: A solicitação foi bem-sucedida, mas não há conteúdo para retornar.
### **3xx - Redirection (Redirecionamento)**
- **301 Moved Permanently**: O recurso foi movido permanentemente para uma nova URL.
- **302 Found**: O recurso foi encontrado em outra URL temporariamente.
- **304 Not Modified**: O recurso não foi modificado desde a última solicitação.
- **307 Temporary Redirect**: O recurso está temporariamente disponível em outra URL.
- **308 Permanent Redirect**: O recurso foi movido permanentemente para uma nova URL, de forma que o método de requisição não muda.
### **4xx - Client Error (Erro do Cliente)**
- **400 Bad Request**: A solicitação está incorreta ou malformada.
- **401 Unauthorized**: A autenticação é necessária para acessar o recurso.
- **403 Forbidden**: O acesso ao recurso é proibido, mesmo com autenticação.
- **404 Not Found**: O recurso solicitado não foi encontrado.
- **405 Method Not Allowed**: O método HTTP usado não é permitido para o recurso.
- **408 Request Timeout**: O servidor expirou o tempo de espera pela solicitação do cliente.
- **409 Conflict**: Conflito na solicitação, geralmente devido a uma atualização simultânea de recursos.
- **429 Too Many Requests**: O cliente enviou muitas solicitações em um curto período de tempo.
### **5xx - Server Error (Erro do Servidor)**
- **500 Internal Server Error**: O servidor encontrou um erro inesperado.
- **501 Not Implemented**: O servidor não possui suporte para a funcionalidade solicitada.
- **502 Bad Gateway**: O servidor recebeu uma resposta inválida de um servidor upstream.
- **503 Service Unavailable**: O servidor está temporariamente indisponível.
- **504 Gateway Timeout**: O servidor não recebeu uma resposta a tempo do servidor upstream.
- **505 HTTP Version Not Supported**: A versão HTTP usada na solicitação não é suportada pelo servidor.
Esses são os principais status HTTP que você encontrará com frequência ao desenvolver e depurar aplicações web.