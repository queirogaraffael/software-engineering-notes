### Adicionando uma/multiplas linha a tabela
```sql
USE sakila;
INSERT INTO language
VALUES 
	(DEFAULT, ‘portuguese’, ‘2008-02-10 05:02;19’),
	(DEFAULT, ‘spanish’, ‘2008-02-10 05:02;19’),
	(DEFAULT, ‘polish’, ‘2008-02-10 05:02;19’);
\#inserir em multiplas tabelas é so repetir o insert
```
### Copiar uma tabela completa
```sql
USE sakila;
CREATE TABLE paymente_backup AS
SELECT * FROM payment;
```
### Atualizando um valor
```sql
USE sakila;
UPDATE payment
SET amount = 15.99
WHERE payment_id = 1;
```
### Deletando um valor
```sql
USE sakila;
DELETE FROM payment
WHERE payment_id = 16049;
```