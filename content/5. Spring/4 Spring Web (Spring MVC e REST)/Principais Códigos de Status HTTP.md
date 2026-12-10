Os **códigos de status HTTP** são mensagens que indicam o resultado de uma requisição feita a um servidor. Eles são divididos em **5 classes**, cada uma com seu significado.
---
## Classe 100 – Informativo
- **100 Continue** → O servidor recebeu a requisição inicial e o cliente deve continuar com o envio.
---
## Classe 200 – Sucesso
- **200 OK** → Requisição bem-sucedida.
- **201 Created** → Novo recurso criado com sucesso.
- **204 No Content** → Requisição bem-sucedida, mas sem retorno no corpo da resposta.
---
## Classe 300 – Redirecionamento
- **301 Moved Permanently** → O recurso foi movido permanentemente para outra URL.
- **302 Found** → Redirecionamento temporário.
- **304 Not Modified** → O recurso não foi modificado (pode usar o cache).
---
## Classe 400 – Erro do Cliente
- **400 Bad Request** → Requisição inválida ou malformada.
- **401 Unauthorized** → Necessário autenticação.
- **403 Forbidden** → Acesso negado, mesmo com autenticação.
- **404 Not Found** → O recurso solicitado não foi encontrado.
- **409 Conflict** → Conflito no estado atual do recurso (ex.: tentativa de criar um registro duplicado).
---
## Classe 500 – Erro do Servidor
- **500 Internal Server Error** → Erro genérico no servidor.
- **502 Bad Gateway** → O servidor recebeu uma resposta inválida de outro servidor.
- **503 Service Unavailable** → O servidor está temporariamente fora do ar ou sobrecarregado.
- **504 Gateway Timeout** → Tempo de resposta esgotado ao esperar outro servidor.
---
Esses são os **principais códigos de status HTTP** que você vai encontrar na prática em **APIs, aplicações web e microserviços**.