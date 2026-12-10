**O método será chamado para toda requisição HTTP**, independentemente de o usuário já estar autenticado ou não. Isso acontece porque o filtro (`SecurityFilter`) é configurado para interceptar **todas as requisições** que chegam à aplicação. Vamos explicar isso em detalhes:
---
### Como funciona o filtro?
1. **Interceptação de todas as requisições**:
	- O filtro `SecurityFilter` estende a classe `OncePerRequestFilter`, que garante que ele seja executado **uma vez por requisição**.
	- Isso significa que, para **cada requisição HTTP** (seja um GET, POST, PUT, DELETE, etc.), o método `doFilterInternal` será chamado.
2. **Verificação do token JWT**:
	- O filtro verifica se a requisição contém um token JWT no cabeçalho `Authorization`.
	- Se o token existir, ele é validado e o usuário é autenticado novamente,  
		mesmo que já tenha sido autenticado em uma requisição anterior.
3. **Autenticação contínua**:
	- O Spring Security **não mantém o estado de autenticação entre requisições**. Isso significa que, para cada requisição, o usuário precisa ser autenticado novamente.
	- O filtro usa o token JWT para autenticar o usuário em cada requisição,  
		garantindo que ele ainda tenha permissão para acessar o recurso  
		solicitado.
---
### Por que o filtro é chamado sempre?
1. **Stateless (Sem estado)**:
	- A autenticação baseada em JWT é **stateless**, ou seja, o servidor não mantém nenhum estado sobre o usuário entre  
		requisições. Em vez disso, toda a informação necessária para autenticar o usuário está contida no próprio token JWT.
	- Por isso, o token precisa ser validado em **cada requisição**.
2. **Segurança**:
	- Validar o token em cada requisição garante que o usuário ainda está autenticado e que o token não expirou ou foi revogado.
	- Isso também protege contra ataques onde um token pode ser roubado e usado por outra pessoa.
3. **Flexibilidade**:
	- Como o token JWT contém todas as informações necessárias (como o login do  
		usuário e suas permissões), o servidor não precisa consultar o banco de  
		dados ou manter sessões ativas.
---
### Exemplo de Fluxo
Vamos supor que o usuário faça duas requisições seguidas:
### Primeira Requisição:
1. O usuário envia uma requisição com o token JWT no cabeçalho `Authorization`.
2. O filtro valida o token, busca o usuário no banco de dados e autentica o usuário no Spring Security.
3. A requisição é processada, e o usuário recebe a resposta.
### Segunda Requisição:
1. O usuário envia outra requisição com o mesmo token JWT.
2. O filtro **valida o token novamente**, mesmo que o usuário já tenha sido autenticado na primeira requisição.
3. A requisição é processada, e o usuário recebe a resposta.
---
### E se o token for inválido ou expirado?
- Se o token for inválido (por exemplo, se estiver expirado ou com uma assinatura incorreta), o método `validateToken` retornará uma string vazia (`""`).
- Nesse caso, o filtro **não autentica o usuário**, e o `SecurityContextHolder` não terá um usuário autenticado.
- Dependendo da configuração do Spring Security, o acesso ao recurso solicitado pode ser negado, e o usuário receberá um erro `401 Unauthorized`.
---
### Resumo
- **Sim, o filtro é chamado para toda requisição HTTP**, mesmo que o usuário já tenha sido autenticado anteriormente.
- Isso acontece porque a autenticação baseada em JWT é **stateless**, e o token precisa ser validado em cada requisição para garantir a segurança e a integridade do sistema.
- O filtro verifica o token, autentica o usuário e permite que a requisição continue seu fluxo normal.