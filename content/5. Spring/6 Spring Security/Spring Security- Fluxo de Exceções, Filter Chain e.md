## Visão Geral
Um dos pontos mais importantes para entender o funcionamento do Spring Security é saber **em que momento uma exceção acontece durante o ciclo de vida de uma requisição**.
Embora todas as requisições passem pelo Spring Security, **nem todas as exceções são tratadas pelo** `**@ControllerAdvice**` **(**`**GlobalExceptionHandler**`**)**.
Isso ocorre porque existem **duas camadas diferentes** no processamento de uma requisição:
1. **Filter Chain (Spring Security)**
2. **Spring MVC (DispatcherServlet → Controllers → Services)**
Cada uma possui seu próprio mecanismo de tratamento de erros.
---
# Fluxo Simplificado da Requisição
```
Cliente
   │
   ▼
HTTP Request
   │
   ▼
Filter Chain (Spring Security)
   │
   ├── Security Filters
   │       │
   │       ├── JWT Filter
   │       ├── Authentication Filters
   │       ├── Authorization Filters
   │       ▼
   │    Pode lançar exceções
   │
   ▼
DispatcherServlet
   │
   ▼
Controller
   │
   ▼
Service
   │
   ▼
Repository
```
O ponto mais importante é:
- Antes do `DispatcherServlet` existe a **Filter Chain**.
- O `@ControllerAdvice` só existe **depois** do `DispatcherServlet`.
---
# Onde o GlobalExceptionHandler NÃO Atua
## Exceções dentro dos Filtros
Quando uma requisição chega à aplicação com um JWT, por exemplo:
```
GET /api/users/me
Authorization: Bearer eyJhbGciOi...
```
o primeiro componente que irá processá-la será a **Filter Chain**.
Durante essa etapa podem ocorrer erros como:
- JWT expirado
- JWT inválido
- JWT malformado
- Token ausente
- Token com assinatura inválida
Exemplo:
```
Cliente
    │
    ▼
SecurityFilter
    │
    ├── valida JWT
    │
    └── lança TokenValidationException
```
Neste momento a requisição **nem chegou ao Controller**.
Consequentemente:
- o `DispatcherServlet` ainda não foi executado;
- o `@ControllerAdvice` ainda não existe naquele fluxo;
- o `GlobalExceptionHandler` nunca recebe essa exceção.
---
## Por que isso acontece?
O `@ControllerAdvice` faz parte da infraestrutura do Spring MVC.
Já os filtros pertencem ao Spring Security e executam **antes** do MVC.
Visualmente:
```
Request
↓
Filter Chain
    ↓
    Exceção
↓
DispatcherServlet
↓
@Controller
↓
@ControllerAdvice
```
Como a exceção aconteceu antes do DispatcherServlet, ela nunca alcança o `@ControllerAdvice`.
---
# Quem trata essas exceções?
O próprio Spring Security possui mecanismos específicos.
## AuthenticationEntryPoint
Responsável por responder quando o usuário **não está autenticado**.
Normalmente retorna:
```
401 Unauthorized
```
Exemplos:
- Token expirado
- Token inexistente
- Token inválido
---
## AccessDeniedHandler
Responsável por responder quando:
- o usuário está autenticado;
- porém não possui autorização para acessar determinado recurso.
Normalmente retorna:
```
403 Forbidden
```
Exemplo:
```
Usuário autenticado
        │
        ▼
ROLE_USER
acessa
/admin
↓
403 Forbidden
```
---
# O Papel do SecurityFilter
Em muitos projetos com JWT existe um filtro personalizado semelhante a:
```java
SecurityFilter
```
Ele normalmente faz:
1. Extrai o token.
2. Valida o JWT.
3. Autentica o usuário.
4. Coloca a autenticação no `SecurityContext`.
Caso ocorra uma exceção, é comum existir algo como:
```java
try {
    ...
}
catch (TokenValidationException e) {
    SecurityContextHolder.clearContext();
}
```
Após limpar o contexto, o Spring Security entende que não existe um usuário autenticado e delega a resposta ao `AuthenticationEntryPoint`.
---
# Onde o GlobalExceptionHandler Funciona
Agora existe outro cenário.
Suponha um endpoint de login:
```
POST /api/auth/login
```
Nesse caso a requisição chega normalmente ao Controller.
Exemplo:
```
Cliente
↓
Filter Chain
↓
DispatcherServlet
↓
LoginController
↓
AuthService
↓
AuthenticationManager.authenticate(...)
```
A autenticação é feita manualmente dentro do serviço.
Exemplo:
```java
public TokenRefreshResponseDTO login(UserLoginDTO data) {
    var auth = authenticationManager.authenticate(
        new UsernamePasswordAuthenticationToken(
            data.getEmail(),
            data.getPassword()
        )
    );
    ...
}
```
É essa chamada:
```java
authenticationManager.authenticate(...)
```
que pode lançar exceções como:
- `BadCredentialsException`
- `DisabledException`
- `LockedException`
---
# Por que o GlobalExceptionHandler captura essas exceções?
Porque agora a execução já está dentro da camada MVC.
Fluxo:
```
Request
↓
Filter Chain
↓
DispatcherServlet
↓
Controller
↓
Service
↓
AuthenticationManager.authenticate()
↓
BadCredentialsException
↓
@ControllerAdvice
↓
Resposta HTTP
```
Como a exceção foi lançada dentro do Controller/Service, ela sobe normalmente pela pilha de chamadas do Java até chegar ao `@ControllerAdvice`.
---
# Exceções Comuns no Login
## BadCredentialsException
Senha incorreta ou credenciais inválidas.
Resposta comum:
```
401 Unauthorized
```
---
## DisabledException
Usuário existe, porém está desabilitado.
Exemplo:
```
Usuário
enabled = false
```
Resposta:
```
403 Forbidden
```
ou outra estratégia definida pela aplicação.
---
## LockedException
Conta bloqueada.
Exemplo:
```
Conta bloqueada após muitas tentativas de login.
```
---
# Comparação Entre os Dois Cenários
|Característica|Filter Chain|Controller/Service|
|---|---|---|
|Executa antes do DispatcherServlet|Sim|Não|
|Passa pelo Spring MVC|Não|Sim|
|`@ControllerAdvice` captura?|Não|Sim|
|Tratamento padrão|`AuthenticationEntryPoint` / `AccessDeniedHandler`|`GlobalExceptionHandler`|
|Exemplo|JWT inválido|Login com senha incorreta|
---
# Fluxo 1 — JWT Inválido
```
Cliente
↓
SecurityFilter
↓
TokenValidationException
↓
AuthenticationEntryPoint
↓
401 Unauthorized
```
O Controller nunca é executado.
---
# Fluxo 2 — Login
```
Cliente
↓
Filter Chain
↓
DispatcherServlet
↓
LoginController
↓
AuthService
↓
AuthenticationManager
↓
BadCredentialsException
↓
GlobalExceptionHandler
↓
401 Unauthorized
```
Neste caso o `@ControllerAdvice` participa normalmente.
---
# Regra Prática
Sempre faça a seguinte pergunta:

> **A exceção ocorreu antes ou depois do DispatcherServlet?**
- **Antes do DispatcherServlet (Filter Chain)** → O `@ControllerAdvice` **não** irá capturá-la.
- **Depois do DispatcherServlet (Controller, Service, AuthenticationManager, etc.)** → O `@ControllerAdvice` **capturará** a exceção normalmente.
---
# Conclusão
O tratamento de exceções no Spring Security depende diretamente da camada onde elas são geradas.
- Exceções lançadas durante a autenticação realizada pelos **filtros do Spring Security** (como validação de JWT) acontecem antes do Spring MVC e são tratadas por componentes específicos, como `AuthenticationEntryPoint` e `AccessDeniedHandler`.
- Exceções lançadas durante operações executadas **dentro de Controllers ou Services**, como chamadas ao `AuthenticationManager.authenticate(...)`, já fazem parte do fluxo do Spring MVC e podem ser tratadas normalmente pelo `@ControllerAdvice` (`GlobalExceptionHandler`).
Entender essa separação entre **Filter Chain** e **Spring MVC** é essencial para implementar corretamente a autenticação, autorização e o tratamento de erros em aplicações Spring Boot com Spring Security.