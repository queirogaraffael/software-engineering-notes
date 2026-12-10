![[1. Engenharia de Software/attachments/517cc859-fea9-460b-b3fa-be5425b6901b/Attachments/Untitled.png|Untitled.png]]
  
### Criando uma Database
```sql
CREATE DETABASE carros;
USE carros;
CREATE TABLE marcas(
	id INT NOT NULL AUTO_INCREMENT,
	nome_marca VARCHAR(255) NOT NULL, 
	origem VARCHAR(255) NOT NULL,
	PRIMARY KEY(id)
);
```
### Apagando uma Database
```sql
DROP DATABASE teste;
```
### Atualizando colunas dentro de uma tabela
```sql
USE carros;
CREATE TABLE marcas(
	id INT NOT NULL AUTO_INCREMENT,
	nome_marca VARCHAR(255) NOT NULL, 
	origem VARCHAR(255) NOT NULL,
	PRIMARY KEY(id)
);
ALTER TABLE marcas ADD origem VARCHAR(255) -> atualiza no raiozinho com 1
```
### Criando a tabela de inventário
```sql
USE carros;
CREATE TABLE marcas(
	id INT NOT NULL AUTO_INCREMENT,
	nome_marca VARCHAR(255) NOT NULL, 
	origem VARCHAR(255) NOT NULL,
	PRIMARY KEY(id)
);
CREATE TABLE inventario (
	id INT NOT NULL AUTO_INCREMENT,
	modelo VARCHAR(255) NOT NULL,
	transmissao VARCHAR(255) NOT NULL,
	motor VARCHAR(255) NOT NULL,
	combustivel VARCHAR(255) NOT NULL,
	marcas_id INT NOT NULL, -> criou uma coluna para associar a outra tabela
	PRIMARY KEY(id),
	FOREIGN KEY(marcas_id) REFERENCES marcas(id)
);
```
### Criando a tabela de clientes
```sql
CREATE TABLE clientes(
	ind INT NOT NULL AUTO_INCREMENT,
	nome VARCHAR(255) NOT NULL,
	sobrenome VARCHAR(255) NOT NULL,
	endereco VARCHAR(255) NOT NULL,
	PRIMARY KEY(id)
);
```
  
- sql date types
### Inserindo dados nas tabelas
```sql
CREATE TABLE clientes(
	id INT NOT NULL AUTO_INCREMENT, -> OPCIONAL COLOCAR
	nome VARCHAR(255) NOT NULL,
	sobrenome VARCHAR(255) NOT NULL,
	endereco VARCHAR(255) NOT NULL,
	PRIMARY KEY(ID)
);
INSERT INTO clientes(nome, sobrenome, endereco) 
VALUES 
	('Andre', 'iacono', 'Rua 1'),
	('Raffael', 'queiroga', 'Rua 2');
```
  
- Clica em cima da tabela e aperta Truncate pra restaurar a tabela
### Inserindo dados
```sql
INSERT INTO Clientes (nome, sobrenome, endereco)
VALUES
	('Andre', 'Iacono', 'Rua 1'), 
	('Marcos', 'Souza', 'Rua 2'),
	('Ana', 'Silva', 'Rua 3'),
	('Daniela', 'Pires', 'Rua 4'),
	('Eduardo', 'Carvalho', 'Rua 5');
INSERT INTO marcas(nome_marca, origem)
VALUES
	('BMW', 'Alemanha'),
	('Fiat', 'Italia'),
	('Mercedes-Benz', 'Alemanha'),
	('Renault', 'Franca'),
	('Jaguar', 'Inglaterra');
INSERT INTO inventario(
	modelo,
	transmissao,
	motor,
	combustivel,
	marcas_id
)
VALUES
	('BMW 218', 'Automatica', '2.0', 'Gasolina', 1),
	('XE 2.0D', 'Manual', '2.0', 'Diesel', 5);
	
```
### Deletando dados de uma tabela
```sql
DELETE FROM EMPREGADOS
WHERE CODIGO = 125 
# Sem o WHERE é excluida toda a tabela
TRUNCATE TABLE <tabela>;
```
### Alteração de registros
```sql
UPDATE cadfun SET SALARIO = 2300.56 WHERE CODFUN = 7;
UPDATE cadfun SET SALARIO = SALARIO * 1.10;
```
### Adicionando uma nova coluna
```sql
ALTER TABLE marcas ADD origem VARCHAR(255) -> atualiza no raiozinho com 1
```
IS NULL - Verifica se um campo está vazio.  
BETWEEN - Verifica se um valor está dentro de um intervalo.  
IN - Verifica se um valor esté em um conjunto de valores.  
LIKE - Busca valores semelhantes.