### **Diferença entre Hash e Criptografia**
- **Hash:** transforma um valor em uma sequência única (ex: SHA-256, BCrypt) e é **irreversível** — não dá para "desfazer" o hash para voltar à senha original.
- **Criptografia:** transforma um valor em algo embaralhado, mas pode ser **revertido** com uma chave específica.
Para senhas, usamos **hashes**, porque mesmo quem tem acesso ao banco não deve conseguir recuperar as senhas reais.
---
### **Como funciona no Spring Security + JWT**
1. **Cadastro do Usuário**
	- O usuário digita a senha no cadastro.
	- O Spring Security usa um encoder, como o **BCryptPasswordEncoder**, para gerar o **hash da senha**.
	- Exemplo:
        
		```java
		@Bean
		public PasswordEncoder passwordEncoder() {
		    return new BCryptPasswordEncoder();
		}
		```
        
		```java
		String senhaHash = passwordEncoder.encode("minhaSenha123");
		```
        
	- Esse `senhaHash` (ex: `$2a$10$Abc123...`) é salvo no banco no campo da senha.
---
1. **Login do Usuário**
	- O usuário informa email/login + senha.
	- O Spring busca o **hash da senha** do banco referente ao email informado.
	- Com o método `passwordEncoder.matches(senhaDigitada, senhaHashBanco)`, o Spring verifica se a senha digitada, ao ser hasheada, corresponde ao hash do banco.
---
1. **Geração do JWT**
	- Se a senha for válida, o Spring gera um **JWT Token** assinado com uma **chave secreta**.
	- O token é retornado ao cliente, que o usará para autenticar as próximas requisições.
---
### **Resumo**
|Etapa|Senha|Ação|
|---|---|---|
|Cadastro|senha pura|gera hash com BCrypt → salva no banco|
|Login|senha pura|compara com hash do banco|
|Pós-login|-|gera JWT com dados do usuário (sem senha!)|
---
### **Importante**
- **Nunca** guarde senha em texto puro ou criptografada de forma reversível.
- O JWT não guarda a senha, apenas dados como o **id do usuário, roles, etc**.