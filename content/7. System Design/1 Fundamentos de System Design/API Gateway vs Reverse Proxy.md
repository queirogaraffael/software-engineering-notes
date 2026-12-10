# 11. API Gateway vs Reverse Proxy
## Reverse Proxy
Fica na frente dos servidores.
Responsável por:
- Load Balancing
- SSL
- Cache
- Compressão
Exemplos:
- Nginx
- HAProxy
---
## API Gateway
Também fica na frente das APIs.
Mas possui funções adicionais:
- autenticação
- autorização
- rate limiting
- logging
- transformação
- versionamento
- roteamento
Exemplos:
- Kong
- AWS API Gateway
- Apigee
---
Resumo
Reverse Proxy → infraestrutura.
API Gateway → gerenciamento de APIs.