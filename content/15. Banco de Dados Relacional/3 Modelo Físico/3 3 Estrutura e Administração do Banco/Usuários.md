- Ambientes de produção não usa o usuário ROOT
![[1. Engenharia de Software/attachments/e223057e-3041-437d-a6e4-c26bbf373a3e/Attachments/Untitled.png|Untitled.png]]
  
### Visualizando a DB de usuários
```sql
USE mysql;
SELECT * FROM user
```
### Criando usuário
```sql
CREATE USER ana IDENTIFIED BY '1212';
CREATE USER joao@localhost IDENTIFIED BY '1212';
CREATE USER priscila@andreiacono.com IDENTIFIED BY '1212';
```
- [lOCALHOST](http://localhost/) → IP
### Removendo usuários
```sql
DROP USER priscila@andreiacono.com;
```
### Recuperando a senha de um usuário
```sql
SET PASSWORD FOR joao@localhost = '4444'
```
### Aplicando privilégios a usuários
```sql
SHOW GRANTS FOR ana;
```
```sql
GRANT SELECT, INSERT, UPDATE, DELETE
ON sakila.*
TO ana;
```
![[1. Engenharia de Software/attachments/b7b04062-90cf-4ed7-abd7-842bf996b419/Attachments/Untitled.png|Untitled.png]]
```sql
GRANT ALL
ON sakila.*
TO ana;
```
```sql
GRANT ALL
ON *.*
TO joao@localhost;
```
![[1. Engenharia de Software/attachments/83729ce6-b6cf-4ff0-8a0a-52ffe08514ad/Attachments/Untitled.png|Untitled.png]]
### Removendo privilégios a usuários
```sql
REMOVE UPDATE
ON sakila.*
FROM priscila
```