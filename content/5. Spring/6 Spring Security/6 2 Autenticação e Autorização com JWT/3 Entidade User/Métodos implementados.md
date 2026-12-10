### 1. **getAuthorities()**
- **Propósito:** Retorna as autoridades (ou "roles") associadas ao usuário.
- **Implementação:**
	- Se o `UserRole` do usuário for `ADMIN`, ele terá duas autoridades: `ROLE_ADMIN` e `ROLE_USER`.
	- Caso contrário, apenas `ROLE_USER`.
- Isso é útil para controlar o acesso a recursos baseados nos papéis do usuário.
### 2. **getUsername()**
- **Propósito:** Retorna o nome de usuário utilizado para autenticação.
- **Implementação:** Usa o campo `login` como o identificador único do usuário.
### 3. **isAccountNonExpired()**
- **Propósito:** Indica se a conta do usuário está expirada.
- **Implementação:** Retorna `true`, ou seja, a conta nunca expira.
- **Personalização:** Em sistemas mais complexos, você poderia verificar se o usuário tem uma data de expiração definida.
### 4. **isAccountNonLocked()**
- **Propósito:** Indica se a conta do usuário está bloqueada.
- **Implementação:** Retorna `true`, ou seja, a conta nunca é bloqueada.
- **Personalização:** Poderia ser adaptado para verificar se a conta foi bloqueada por tentativa de login mal-sucedida, por exemplo.
### 5. **isCredentialsNonExpired()**
- **Propósito:** Indica se as credenciais (senha) do usuário estão expiradas.
- **Implementação:** Retorna `true`, ou seja, as credenciais nunca expiram.
- **Personalização:** Poderia ser utilizado para impor políticas de troca de senha após um período.
### 6. **isEnabled()**
- **Propósito:** Indica se a conta do usuário está habilitada.
- **Implementação:** Retorna `true`, ou seja, a conta está sempre habilitada.
- **Personalização:** Pode ser configurado para verificar se o usuário foi desativado no banco de dados.
---
### **O que mais podemos personalizar?**
Se o sistema exige controles mais detalhados, como expiração de contas, bloqueio por tentativas de login ou desativação de usuários, esses métodos podem ser ajustados para refletir informações do banco de dados ou lógica de negócios.
### **Por que implementar UserDetails?**
Essa interface é essencial para integrar com o Spring Security, que utiliza esses métodos para:
- Identificar o usuário (`getUsername()`).
- Validar credenciais e permissões (`getAuthorities()`).
- Verificar o status da conta (`isAccountNonExpired()`, `isAccountNonLocked()`, etc.).