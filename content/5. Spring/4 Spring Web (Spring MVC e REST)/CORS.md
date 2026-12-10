CORS significa **Cross-Origin Resource Sharing** (Compartilhamento de Recursos entre Origens Diferentes).
É um mecanismo de segurança implementado pelos navegadores para **controlar quais domínios (origens) podem acessar recursos de uma API**.
### Contexto
- Quando você abre um site no navegador, ele tem uma "origem" (definida pelo **protocolo + domínio + porta**).
    
	Exemplo:
    
	- `https://meusite.com:443` é uma origem.
	- `http://localhost:3000` é outra origem.
- Por padrão, um site **só pode fazer requisições AJAX/fetch para a mesma origem**. Isso evita que páginas maliciosas no navegador acessem dados sensíveis de outro domínio sem permissão.
### O papel do CORS
CORS permite que uma API declare explicitamente quais origens têm permissão para acessá-la, enviando **cabeçalhos HTTP especiais** na resposta.
Os principais são:
- `Access-Control-Allow-Origin`: define quais domínios podem acessar ( para todos, ou um domínio específico).
- `Access-Control-Allow-Methods`: lista de métodos permitidos (`GET, POST, PUT, DELETE, ...`).
- `Access-Control-Allow-Headers`: define quais cabeçalhos customizados podem ser usados.
### Exemplo
Se uma API em `https://api.meusite.com` quiser permitir acesso de uma aplicação em `https://frontend.com`, a resposta da API teria:
```
Access-Control-Allow-Origin: https://frontend.com
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type
```
### Resumindo:
- **Sem CORS**: o navegador bloqueia requisições vindas de outra origem.
- **Com CORS configurado**: a API informa quais origens podem acessá-la de forma segura.
Isso vale principalmente para **requisições feitas em navegadores**. Em ferramentas como `curl` ou no backend, o CORS não interfere.