Gerenciar usuários no Bash envolve várias tarefas, como adicionar, remover, e modificar contas de usuário, além de gerenciar permissões e grupos. Aqui estão os comandos mais comuns para gerenciar usuários em sistemas Unix/Linux:
### 1. **Adicionar Usuários**
- `**useradd**`: Cria uma nova conta de usuário.
    
	```bash
	sudo useradd nome-do-usuario
	```
    
	Para definir um diretório home e uma shell padrão:
    
	```bash
	sudo useradd -m -s /bin/bash nome-do-usuario
	```
    
- `**adduser**`: Uma alternativa ao `useradd` que é geralmente mais amigável e pode interagir com o usuário para coletar informações.
    
	```bash
	sudo adduser nome-do-usuario
	```
    
### 2. **Definir Senha para um Usuário**
- `**passwd**`: Define ou altera a senha de um usuário.
    
	```bash
	sudo passwd nome-do-usuario
	```
    
### 3. **Remover Usuários**
- `**userdel**`: Remove uma conta de usuário.
    
	```bash
	sudo userdel nome-do-usuario
	```
    
	Para remover o diretório home do usuário junto com a conta:
    
	```bash
	sudo userdel -r nome-do-usuario
	```
    
### 4. **Modificar Usuários**
- `**usermod**`: Modifica a conta de um usuário existente. Algumas opções úteis incluem:
	- Adicionar o usuário a um grupo:
        
		```bash
		sudo usermod -aG nome-do-grupo nome-do-usuario
		```
        
	- Alterar o diretório home do usuário:
        
		```bash
		sudo usermod -d /novo/diretorio/home nome-do-usuario
		```
        
	- Alterar a shell padrão do usuário:
        
		```bash
		sudo usermod -s /bin/zsh nome-do-usuario
		```
        
### 5. **Gerenciar Grupos**
- `**groupadd**`: Cria um novo grupo.
    
	```bash
	sudo groupadd nome-do-grupo
	```
    
- `**groupdel**`: Remove um grupo.
    
	```bash
	sudo groupdel nome-do-grupo
	```
    
- `**usermod -aG**`: Adiciona um usuário a um grupo existente.
    
	```bash
	sudo usermod -aG nome-do-grupo nome-do-usuario
	```
    
- `**gpasswd**`: Adiciona ou remove usuários de um grupo.
    
	```bash
	sudo gpasswd -a nome-do-usuario nome-do-grupo
	```
    
### 6. **Listar Usuários e Grupos**
- `**cat /etc/passwd**`: Lista todos os usuários do sistema e suas informações básicas.
    
	```bash
	cat /etc/passwd
	```
    
- `**cat /etc/group**`: Lista todos os grupos e os usuários associados.
    
	```bash
	cat /etc/group
	```
    
- `**getent passwd**`: Lista todos os usuários, incluindo aqueles em diretórios LDAP.
    
	```bash
	getent passwd
	```
    
- `**getent group**`: Lista todos os grupos.
    
	```bash
	getent group
	```
    
### 7. **Verificar a Conta de Usuário Atual**
- `**whoami**`: Mostra o nome de usuário da conta atualmente logada.
    
	```bash
	whoami
	```
    
- `**id**`: Mostra o UID (identificador do usuário) e os GIDs (identificadores dos grupos) do usuário atual.
    
	```bash
	id
	```
    
### 8. **Gerenciar Permissões de Arquivos e Diretórios**
- `**chmod**`: Altera as permissões de arquivos e diretórios.
    
	```bash
	chmod 755 arquivo.txt
	```
    
- `**chown**`: Altera o proprietário e o grupo de arquivos e diretórios.
    
	```bash
	chown nome-do-usuario:nome-do-grupo arquivo.txt
	```
    
- `**chgrp**`: Altera o grupo de arquivos e diretórios.
    
	```bash
	chgrp nome-do-grupo arquivo.txt
	```
    
Esses comandos fornecem uma base sólida para gerenciar usuários e grupos em sistemas Unix/Linux. Se você precisar de mais detalhes sobre qualquer comando ou situação específica, é só perguntar!