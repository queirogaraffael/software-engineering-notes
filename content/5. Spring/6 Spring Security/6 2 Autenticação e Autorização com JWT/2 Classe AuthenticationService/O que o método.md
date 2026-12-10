O `UserDetails` que o método `loadUserByUsername` retorna é uma interface do Spring Security que representa os **detalhes do usuário** necessário para autenticação e autorização no sistema.
Essa interface contém as informações essenciais sobre o usuário, como:
- **Username (login):** Nome de usuário utilizado para autenticação.
- **Password (senha):** A senha do usuário (normalmente em formato criptografado).
- **Authorities:** As permissões ou roles do usuário, usadas para determinar o que ele pode acessar no sistema.
- **Account Status:** Indicadores de status, como:
	- Se a conta está expirada.
	- Se as credenciais estão expiradas.
	- Se a conta está bloqueada.
	- Se a conta está habilitada.
### Estrutura básica da interface `UserDetails`
```java
public interface UserDetails {
    String getUsername();                     // Retorna o nome do usuário.
    String getPassword();                     // Retorna a senha do usuário.
    Collection<? extends GrantedAuthority> getAuthorities(); // Retorna as permissões (roles).
    boolean isAccountNonExpired();           // Indica se a conta está expirada.
    boolean isAccountNonLocked();            // Indica se a conta está bloqueada.
    boolean isCredentialsNonExpired();       // Indica se as credenciais estão expiradas.
    boolean isEnabled();                     // Indica se o usuário está habilitado.
}
```
  
No seu caso, o `repository.findByLogin(username)` deve retornar uma entidade que contém essas informações (geralmente, uma classe do tipo `User`), que deve implementar a interface `UserDetails` ou ser adaptada para tal.
### Exemplo de implementação de um `User` que implementa `UserDetails`:
  
```java
@Entity
public class User implements UserDetails {
    
    private String username;
    private String password;
    private boolean enabled;
    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority("ROLE_USER")); // Exemplo de role.
    }
    @Override
    public String getPassword() {
        return password;
    }
    @Override
    public String getUsername() {
        return username;
    }
    @Override
    public boolean isAccountNonExpired() {
        return true; // Pode adicionar lógica para expiração da conta.
    }
    @Override
    public boolean isAccountNonLocked() {
        return true; // Pode adicionar lógica para bloqueio da conta.
    }
    @Override
    public boolean isCredentialsNonExpired() {
        return true; // Pode adicionar lógica para expiração da credencial.
    }
    @Override
    public boolean isEnabled() {
        return enabled; // Define se o usuário está habilitado.
    }
}
```
  
O `**UserDetails**` é uma representação de um usuário no contexto do Spring Security. Ele encapsula as informações que o Spring Security precisa para autenticar e autorizar o usuário, como login, senha, e permissões. Se você usar sua própria entidade (como `User`), ela deve implementar essa interface ou ser adaptada por meio de um conversor.