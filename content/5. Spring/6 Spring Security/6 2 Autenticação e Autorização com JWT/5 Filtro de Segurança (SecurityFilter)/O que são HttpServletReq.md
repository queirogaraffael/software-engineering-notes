### O que são `HttpServletRequest`, `HttpServletResponse` e `FilterChain`?
Esses são objetos fundamentais no mundo do Java para lidar com requisições e  
respostas HTTP em aplicações web. Vamos entender cada um deles:
1. `**HttpServletRequest request**`:
	- Representa a **requisição HTTP** que chegou ao servidor.
	- Ele contém todas as informações enviadas pelo cliente (navegador, aplicativo móvel, etc.), como:
		- Cabeçalhos (headers).
		- Parâmetros (query parameters ou form data).
		- Método HTTP (GET, POST, PUT, DELETE, etc.).
		- Corpo da requisição (body).
	- No contexto do filtro, você pode usar o `request` para extrair informações, como o token JWT do cabeçalho `Authorization`.
2. `**HttpServletResponse response**`:
	- Representa a **resposta HTTP** que será enviada de volta ao cliente.
	- Ele permite que você:
		- Defina o status da resposta (por exemplo, `200 OK`, `401 Unauthorized`, `404 Not Found`).
		- Adicione cabeçalhos à resposta.
		- Envie dados no corpo da resposta (por exemplo, JSON, HTML, etc.).
	- No contexto do filtro, você pode usar o `response` para enviar uma resposta de erro caso o token JWT seja inválido.
3. `**FilterChain filterChain**`:
	- Representa a **cadeia de filtros** que a requisição precisa passar antes de chegar ao controlador (endpoint) da aplicação.
	- Cada filtro na cadeia pode processar a requisição antes de passá-la para o próximo filtro ou para o controlador.
	- O método `filterChain.doFilter(request, response)` é usado para **passar a requisição para o próximo filtro ou para o controlador**.
---
### O que faz `filterChain.doFilter(request, response)`?
Essa linha de código é **essencial** para o funcionamento do filtro. Ela faz o seguinte:
1. **Passa a requisição para o próximo filtro**:
	- Se houver outros filtros configurados na aplicação, a requisição será passada para o próximo filtro na cadeia.
	- Cada filtro pode fazer seu próprio processamento antes de passar a requisição adiante.
2. **Passa a requisição para o controlador**:
	- Se não houver mais filtros na cadeia, a requisição é passada para o **controlador** (endpoint) que deve processá-la.
	- O controlador é o responsável por gerar a resposta final que será enviada ao cliente.
3. **Garante o fluxo normal da requisição**:
	- Se você não chamar `filterChain.doFilter(request, response)`, a requisição **não será processada** e o cliente não receberá uma resposta.
	- Isso é útil se você quiser **interromper o fluxo** da requisição (por exemplo, se o token JWT for inválido e você quiser enviar uma resposta de erro diretamente do filtro).
---
### Exemplo de Uso no Filtro
No contexto do filtro `SecurityFilter`, o `filterChain.doFilter(request, response)` é chamado **após o processamento do token JWT**. Veja o fluxo:
1. O filtro verifica se o token JWT é válido.
2. Se o token for válido, o usuário é autenticado no Spring Security.
3. O filtro chama `filterChain.doFilter(request, response)` para passar a requisição adiante (para o próximo filtro ou para o controlador).
4. Se o token for inválido, o filtro pode **não chamar** `filterChain.doFilter(request, response)` e, em vez disso, enviar uma resposta de erro diretamente (por exemplo, `401 Unauthorized`).
---
### Resumo
- `**HttpServletRequest request**`: Contém as informações da requisição HTTP (cabeçalhos, parâmetros, corpo, etc.).
- `**HttpServletResponse response**`: Permite configurar a resposta HTTP que será enviada ao cliente.
- `**FilterChain filterChain**`: Representa a cadeia de filtros que a requisição precisa passar.
- `**filterChain.doFilter(request, response)**`: Passa a requisição para o próximo filtro ou para o controlador, garantindo o fluxo normal da aplicação.