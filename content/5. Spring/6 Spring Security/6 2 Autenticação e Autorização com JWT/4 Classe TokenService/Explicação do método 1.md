Esse método é responsável por **validar um token JWT** e extrair o assunto (subject) do token, que geralmente é o identificador do usuário (como o login ou ID). Se o token for inválido (por exemplo,  
se estiver expirado ou com uma assinatura incorreta), o método retorna  
uma string vazia (`""`).
### Explicação Detalhada
1. **Algoritmo de Verificação (**`**Algorithm.HMAC256(secret)**`**)**:
	- Assim como no método `generateToken`, o método `validateToken` usa o algoritmo **HMAC256** para verificar a assinatura do token.
	- A `secret` é a mesma chave secreta usada para assinar o token no método `generateToken`. Ela é necessária para validar a assinatura do token.
2. **Configuração e Verificação do Token (**`**JWT.require(algorithm)**`**)**:
	- O método `JWT.require(algorithm)` configura um verificador de token com o algoritmo definido.
	- `**.withIssuer("auth-api")**`: Define que o token deve ter sido emitido por `"auth-api"`. Se o token tiver um emissor diferente, a validação falhará.
	- `**.build()**`: Constrói o verificador de token com as configurações definidas.
	- `**.verify(token)**`: Verifica o token passado como parâmetro. Essa verificação inclui:
		- Verificar a assinatura do token (usando a chave secreta e o algoritmo HMAC256).
		- Verificar se o token não está expirado (com base na data de expiração contida no token).
		- Verificar se o emissor do token corresponde ao esperado (`"auth-api"`).
	- `**.getSubject()**`: Se o token for válido, extrai o assunto (subject) do token, que geralmente é o login ou ID do usuário.
3. **Tratamento de Exceções**:
	- Se o token for inválido (por exemplo, se a assinatura estiver incorreta, o token estiver expirado ou o emissor não corresponder), uma exceção `JWTVerificationException` será lançada.
	- O método captura essa exceção e retorna uma string vazia (`""`), indicando que o token é inválido.
### Exemplo de Uso
Suponha que você tenha um token JWT válido:
Copy
```
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJhdXRoLWFwaSIsInN1YiI6ImpvaG5fZG9lIiwiZXhwIjoxNjMwMjIwMDAwfQ.1q2w3e4r5t6y7u8i9o0p
```
Quando você chama o método `validateToken` com esse token, ele faz o seguinte:
1. Verifica se o token foi emitido por `"auth-api"`.
2. Verifica se o token não está expirado.
3. Verifica se a assinatura do token é válida (usando a chave secreta `secret`).
4. Se todas as verificações passarem, extrai o assunto (`subject`) do token, que é `"john_doe"` (o login do usuário).
5. Retorna o assunto (`"john_doe"`).
Se o token for inválido (por exemplo, se estiver expirado ou com uma assinatura incorreta), o método retorna uma string vazia (`""`).
### Fluxo de Validação
1. **Token Válido**:
	- Entrada: `token = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJhdXRoLWFwaSIsInN1YiI6ImpvaG5fZG9lIiwiZXhwIjoxNjMwMjIwMDAwfQ.1q2w3e4r5t6y7u8i9o0p"`
	- Saída: `"john_doe"` (o assunto do token).
2. **Token Inválido**:
	- Entrada: `token = "token_invalido"`
	- Saída: `""` (string vazia, indicando que o token é inválido).
### Resumo
- O método `validateToken` verifica se um token JWT é válido.
- Ele usa a mesma chave secreta (`secret`) e o mesmo algoritmo (`HMAC256`) usados para gerar o token.
- Se o token for válido, o método retorna o assunto (`subject`) do token, que geralmente é o login ou ID do usuário.
- Se o token for inválido (por exemplo, se estiver expirado ou com uma assinatura incorreta), o método retorna uma string vazia (`""`).
Esse método é essencial em sistemas de autenticação baseados em JWT, pois permite verificar a autenticidade e a validade dos tokens recebidos nas requisições.