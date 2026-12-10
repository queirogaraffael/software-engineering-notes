Essa classe é um **filtro de segurança** usado em aplicações Spring Boot para processar requisições HTTP e garantir que o usuário esteja autenticado antes de acessar recursos protegidos.
---
### O que essa classe faz?
Essa classe é um **filtro** que intercepta todas as requisições HTTP antes que elas cheguem aos  
controladores (endpoints) da aplicação. Ela verifica se o usuário está autenticado por meio de um **token JWT** enviado no cabeçalho da requisição. Se o token for válido, o filtro autentica o  
usuário no sistema. Caso contrário, a requisição é processada normalmente, mas o usuário não estará autenticado.
---
### Anotações e Herança
1. `**@Component**`:
	- Essa anotação marca a classe como um **componente gerenciado pelo Spring**. Isso significa que o Spring vai criar uma instância dessa classe e gerenciá-la automaticamente.
2. `**OncePerRequestFilter**`:
	- Essa classe é uma implementação de filtro do Spring que garante que o filtro seja executado **apenas uma vez por requisição**. Ela é usada para criar filtros personalizados.
---
### Atributos da Classe
1. `**TokenService tokenService**`:
	- Um serviço injetado (`@Autowired`) que contém a lógica para validar tokens JWT.
2. `**UserRepository userRepository**`:
	- Um repositório injetado (`@Autowired`) que permite buscar informações do usuário no banco de dados.
---
### Método Principal: `doFilterInternal`
Esse método é o coração do filtro. Ele é chamado automaticamente pelo Spring para cada requisição HTTP.
### Passo a Passo:
1. **Recupera o token JWT da requisição**:
	- O método `recoverToken(request)` é chamado para extrair o token do cabeçalho `Authorization` da requisição.
	- O token é enviado no formato `Bearer <token>`, então o método remove o prefixo `"Bearer "` para obter apenas o token.
2. **Valida o token**:
	- Se o token existir, ele é validado usando o `tokenService.validateToken(token)`.
	- O método `validateToken` retorna o **login do usuário** (ou uma string vazia se o token for inválido).
3. **Busca o usuário no banco de dados**:
	- Se o token for válido, o login do usuário é usado para buscar suas informações no banco de dados através do `userRepository.findByLogin(login)`.
4. **Autentica o usuário no Spring Security**:
	- Um objeto `UsernamePasswordAuthenticationToken` é criado com as informações do usuário e suas permissões (`authorities`).
	- Esse objeto é armazenado no `SecurityContextHolder`, que é o local onde o Spring Security guarda as informações de autenticação do usuário durante a requisição.
5. **Continua o processamento da requisição**:
	- O método `filterChain.doFilter(request, response)` é chamado para permitir que a requisição continue seu fluxo normal (por exemplo, chegar ao controlador).
---
### Método Auxiliar: `recoverToken`
Esse método é responsável por extrair o token JWT do cabeçalho da requisição.
### Passo a Passo:
1. **Obtém o cabeçalho** `**Authorization**`:
	- O cabeçalho `Authorization` é onde o token JWT é enviado pelo cliente (normalmente no formato `Bearer <token>`).
2. **Remove o prefixo** `**"Bearer "**`:
	- O método `replace("Bearer ", "")` remove o prefixo `"Bearer "` para deixar apenas o token.
3. **Retorna o token**:
	- Se o cabeçalho `Authorization` não existir, o método retorna `null`.
---
### Exemplo de Funcionamento
### Requisição HTTP:
- **Cabeçalho**:
    
	```
	Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
	```
    
### Fluxo do Filtro:
1. O filtro extrai o token do cabeçalho (`recoverToken`).
2. O token é validado (`tokenService.validateToken`).
3. Se o token for válido, o usuário é buscado no banco de dados (`userRepository.findByLogin`).
4. O usuário é autenticado no Spring Security (`UsernamePasswordAuthenticationToken`).
5. A requisição continua para o controlador.
---
### Resumo da Classe
- **Objetivo**: Verificar se o usuário está autenticado por meio de um token JWT.
- **Funcionamento**:
	1. Extrai o token do cabeçalho da requisição.
	2. Valida o token.
	3. Busca o usuário no banco de dados.
	4. Autentica o usuário no Spring Security.
	5. Permite que a requisição continue.
- **Caso o token seja inválido**: A requisição é processada normalmente, mas o usuário não estará autenticado.
---
### Por que isso é importante?
Esse filtro é essencial para garantir que apenas usuários autenticados possam acessar recursos protegidos da aplicação. Ele atua como um **porteiro** que verifica se o usuário tem permissão para entrar. Se o token JWT for válido, o porteiro deixa o usuário passar. Caso contrário, o acesso é  
negado.