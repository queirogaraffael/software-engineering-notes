O intuito do gateway estar no Keycloak é para centralizar a **segurança** de toda a sua aplicação. O gateway funciona como um **ponto de controle de acesso único** para todos os seus microserviços.
Veja como isso funciona na prática:
1. **O Gateway como um Posto de Segurança:** Toda requisição de um cliente, antes de chegar a qualquer microserviço, passa primeiro pelo seu **gateway**. O papel do gateway é verificar se a requisição é válida e segura.
2. **Validação de Tokens:** A configuração do Keycloak no gateway (`issuer-uri`) diz ao Spring Security: "Quando você receber um token de segurança (JWT), use este endereço do Keycloak para verificar se o token é autêntico." O gateway busca a chave pública do Keycloak e usa-a para validar a assinatura do token.
3. **Filtragem de Requisições:** Se o token for válido, o gateway considera que o usuário já foi autenticado. Ele então permite que a requisição prossiga para o microserviço correto (como `msclientes` ou `mscartoes`). Se o token estiver faltando, for inválido ou tiver expirado, o gateway simplesmente **bloqueia a requisição**, impedindo que ela chegue aos seus microserviços.
---
### Por que isso é tão importante?
Sem o gateway fazendo essa validação, cada um dos seus microserviços (como `msclientes` e `mscartoes`) teria que implementar e gerenciar a própria lógica de segurança, o que seria repetitivo e mais propenso a erros.
Ao delegar a segurança para o gateway, você simplifica seus microserviços. Eles podem se concentrar em suas funcionalidades de negócio, confiando que qualquer requisição que chegue até eles já foi autenticada e validada pelo gateway.
Em essência, o **gateway atua como a primeira linha de defesa**, garantindo que apenas usuários autenticados e com tokens válidos possam acessar seus microserviços.