### Aplicando funções básicas
```sql
USE sakila;
SELECT
	MAX(amount) AS Maior,
	MIN(amount) AS Menor,
	AVG(amount) AS ‘Media de Valores’
FROM payment;
```
### Utilizando COUNT and SUM
```sql
USE sakila;
SELECT 
	MAX(amount) AS Maior, 
	MIN(amount) AS Menor,
	AVG(amount) AS ‘Media de Valores’,
	SUM(amount) AS ‘Total de Vendas’
	COUNT(amount) AS ‘Numero de Vendas’
FROM payment
WHERE staff_id = 1;
```
### Agruprando os clientes
```sql
SELECT
customer_id, (→ indica qual o cliente e juntando tudo indicado quanto ele gastou)
SUM(amount) AS total
FROM payment
GROUP BY customer_id
ORDER BY total DESC
```
### Ordenando clientes e HAVING
```sql
SELECT 
	cus.customer_id,
	cus.first_name,
	cus.last_name,
	SUM(amount) AS total
FROM payment pay
JOIN customer cus USING(customer_id) → USING é utilizado como referencia para as duas tabelas
GROUP BY customer_id
ORDER BY total DESC
```
```sql
GROUP BY customer_id
HAVING total ≥ 150 AND Comprass ≥ 35
ORDER BY total DESC
```
### Importando um Database
  

> Download sakila database for mysql
## Using
  
O comando `USING` em SQL é usado em junções (`JOIN`)  
para especificar as colunas que são usadas para combinar as linhas de  
duas tabelas. Ele é útil quando as colunas que estão sendo usadas para a  
junção têm o mesmo nome em ambas as tabelas e você deseja evitar  
ambiguidades.
```sql
SELECT column_name(s)
FROM table1
JOIN table2 USING (column_name);
```