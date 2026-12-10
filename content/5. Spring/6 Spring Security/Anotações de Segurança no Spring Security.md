### Introdução
O Spring Security oferece anotações que permitem aplicar regras de segurança diretamente em métodos de controladores e serviços. Para que essas anotações funcionem corretamente, é **obrigatório habilitá-las explicitamente** na configuração do projeto.
---
## Habilitando a Segurança Baseada em Métodos
### Spring Security 6+ (Spring Boot 3)
Adicione a anotação:
```java
@Configuration
@EnableMethodSecurity
public class SecurityConfigurations {
    // configuração de segurança aqui
}
```
### Spring Security 5.x (Spring Boot 2.x)
Use:
```java
@Configuration
@EnableGlobalMethodSecurity(prePostEnabled = true, securedEnabled = true)
public class SecurityConfigurations {
    // configuração de segurança aqui
}
```
---
## Anotações Disponíveis
### `@PreAuthorize`
Executa a verificação **antes** da execução do método. Usada para verificar permissões com base nas authorities do usuário autenticado.
```java
@PreAuthorize("hasRole('ADMIN')")
public void metodoRestrito() { ... }
```
### Exemplos:
```java
@PreAuthorize("hasAuthority('ROLE_USER')")
@PreAuthorize("hasAnyRole('ADMIN', 'MODERATOR')")
@PreAuthorize("\#id == authentication.principal.id") // expressão SpEL
```
---
### `@PostAuthorize`
Executa a verificação **após** a execução do método. Útil para verificar o resultado da execução.
```java
@PostAuthorize("returnObject.owner == authentication.name")
public Document buscarDocumento(Long id) {
    return documentoRepository.findById(id);
}
```
---
### `@Secured`
Alternativa mais simples a `@PreAuthorize`, mas com menos flexibilidade.
```java
@Secured("ROLE_ADMIN")
public void metodoRestrito() { ... }
```

> Só aceita nomes de roles e não permite expressões complexas com SpEL.
---
### `@RolesAllowed`
Anotação padrão do JSR-250 (Java EE). Equivalente a `@Secured`.
```java
@RolesAllowed("ROLE_ADMIN")
public void metodoRestrito() { ... }
```
---
## Observações Importantes
- As roles devem sempre vir com o prefixo `**ROLE_**` quando usadas como `GrantedAuthority`.
	- Ou seja, `hasRole("ADMIN")` verifica `ROLE_ADMIN`.
- As expressões de segurança são baseadas em **SpEL (Spring Expression Language)**.
- Se `@EnableMethodSecurity` ou `@EnableGlobalMethodSecurity` não estiver presente, **nenhuma dessas anotações terá efeito.**
---
## Dica de Debug
Para verificar as roles atribuídas ao usuário:
```java
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
System.out.println(auth.getAuthorities());
```
---
## Conclusão
As anotações como `@PreAuthorize`, `@Secured` e `@RolesAllowed` são extremamente úteis para proteger seu backend declarativamente. No entanto, **sem habilitar explicitamente o suporte a elas**, o Spring **não as aplica**, o que pode gerar falhas graves de segurança.