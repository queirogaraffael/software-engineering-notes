Essa classe é uma **configuração de segurança** para uma aplicação Spring Boot, e ela define como a autenticação e a autorização devem funcionar. Vamos detalhar cada parte:
---
### Anotações da Classe
1. `**@Configuration**`:
	- Indica que essa classe é uma **classe de configuração** do Spring. Ela contém métodos que definem beans (componentes gerenciados pelo Spring).
2. `**@EnableWebSecurity**`:
	- Habilita a configuração de segurança personalizada para a aplicação. Essa  
		anotação é necessária para que o Spring Security funcione corretamente.
---
### Atributos da Classe
1. `**@Autowired SecurityFilter securityFilter**`:
	- Injeta o filtro de segurança (`SecurityFilter`) que criamos anteriormente. Esse filtro será adicionado à cadeia de filtros do Spring Security.
---
### Método Principal: `securityFilterChain`
Esse método configura a cadeia de filtros de segurança (`SecurityFilterChain`) que será aplicada a todas as requisições HTTP.
### Passo a Passo:
1. **Desabilita o CSRF**:
	- `csrf(csrf -> csrf.disable())`: Desabilita a proteção CSRF (Cross-Site Request Forgery). Isso é comum em APIs RESTful que usam autenticação stateless (como JWT), pois o CSRF  
		não é necessário nesses casos.
2. **Configura a política de sessão**:
	- `sessionManagement(session -> session.sessionCreationPolicy(SessionCreationPolicy.STATELESS))`: Define que a aplicação não deve criar sessões (`STATELESS`). Isso é essencial para APIs que usam JWT, pois a autenticação é baseada em tokens, não em sessões.
3. **Configura as regras de autorização**:
	- `authorizeHttpRequests(authorize -> authorize ...)`: Define quais requisições são permitidas e quais exigem autenticação.
		- `.requestMatchers(HttpMethod.POST, "/auth/login").permitAll()`: Permite que qualquer pessoa acesse o endpoint de login (`POST /auth/login`) sem autenticação.
		- `.requestMatchers(HttpMethod.POST, "/auth/register").permitAll()`: Permite que qualquer pessoa acesse o endpoint de registro (`POST /auth/register`) sem autenticação.
		- `.requestMatchers(HttpMethod.POST, "/product").hasRole("ADMIN")`: Exige que o usuário tenha a role `ADMIN` para acessar o endpoint de criação de produtos (`POST /product`).
		- `.anyRequest().authenticated()`: Exige autenticação para qualquer outra requisição que não tenha sido explicitamente permitida.
4. **Adiciona o filtro personalizado**:
	- `.addFilterBefore(securityFilter, UsernamePasswordAuthenticationFilter.class)`: Adiciona o filtro `SecurityFilter` antes do filtro padrão de autenticação do Spring Security (`UsernamePasswordAuthenticationFilter`). Isso garante que o token JWT seja validado antes de qualquer outra autenticação.
5. **Constrói a cadeia de filtros**:
	- `.build()`: Finaliza a configuração e retorna a cadeia de filtros (`SecurityFilterChain`).
---
### Método: `authenticationManager`
Esse método expõe o `AuthenticationManager` como um bean gerenciado pelo Spring.
1. `**@Bean**`:
	- Indica que o método retorna um bean gerenciado pelo Spring.
2. `**AuthenticationManager**`:
	- É o componente responsável por autenticar usuários (por exemplo, verificar se o login e a senha estão corretos).
	- Ele é usado internamente pelo Spring Security para processar a autenticação.
3. `**AuthenticationConfiguration**`:
	- É uma classe de configuração do Spring Security que fornece o `AuthenticationManager`.
---
### Método: `passwordEncoder`
Esse método define o algoritmo de codificação de senhas que será usado na aplicação.
1. `**@Bean**`:
	- Indica que o método retorna um bean gerenciado pelo Spring.
2. `**BCryptPasswordEncoder**`:
	- É um algoritmo de hash seguro para codificar senhas. Ele é amplamente usado porque é resistente a ataques de força bruta.
---
### Resumo da Classe
- **O que faz?**:
	- Configura a segurança da aplicação, definindo regras de autenticação e autorização.
	- Adiciona um filtro personalizado para validar tokens JWT.
	- Expõe o `AuthenticationManager` e o `PasswordEncoder` como beans gerenciados pelo Spring.
- **Regras de Autorização**:
	- Permite acesso público aos endpoints de login e registro.
	- Exige autenticação para acessar qualquer outro endpoint.
	- Exige a role `ADMIN` para criar produtos.
- **Configurações Adicionais**:
	- Desabilita o CSRF (não necessário para APIs stateless).
	- Define a política de sessão como `STATELESS` (usando JWT para autenticação).
---
### Exemplo de Funcionamento
1. **Requisição para** `**/auth/login**`:
	- Qualquer pessoa pode acessar sem autenticação.
	- O usuário envia suas credenciais (login e senha) e recebe um token JWT.
2. **Requisição para** `**/product**`:
	- O usuário precisa enviar o token JWT no cabeçalho `Authorization`.
	- O filtro `SecurityFilter` valida o token.
	- Se o token for válido e o usuário tiver a role `ADMIN`, a requisição é processada.
	- Caso contrário, o acesso é negado.
3. **Requisição para qualquer outro endpoint**:
	- O usuário precisa enviar o token JWT no cabeçalho `Authorization`.
	- O filtro `SecurityFilter` valida o token.
	- Se o token for válido, a requisição é processada.
	- Caso contrário, o acesso é negado.
---
### Por que isso é importante?
Essa configuração é essencial para garantir que a aplicação seja segura e que apenas usuários autenticados e autorizados possam acessar determinados recursos. Ela também permite que a autenticação seja feita de forma stateless (usando JWT), o que é ideal para APIs RESTful.
  
  
[[O que é Cross-Site Request Forgery]]
[[Qual role do endpoint que não foi explicitado]]