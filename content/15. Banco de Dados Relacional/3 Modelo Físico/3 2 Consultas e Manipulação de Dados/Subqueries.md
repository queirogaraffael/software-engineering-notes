### Criando uma subquery - tipo uma função
  
```sql
USE sakila;
SELECT *
FROM payment
WHERE amount > AVG         -> query
SELECT AVG(amount)
FROM payment               -> subquery
ou assim:
WHERE amount > (
		SELECT AVG(amount)
		FROM payment)
```
### Trabalhando com o MAX em SubQueries
```sql
USE sakila;
SELECT MAX(amount)
FROM payment
WHERE customer_id = 1
USE sakila;
FROM payment
WHERE amount = (
		SELECT MAX(Amount)
		FROM payment
		WHERE customer_id = 1
)
```
### Utilizando o IN
```sql
USE sakila;
	SELECT customer_id, COUNT(*) AS compras_realizadas # TOTAL DE COMPRAS REALIZADAS
FROM payment
GROUP BY customer_id
HAVING COUNT(*) > 30
```
```sql
USE sakila;
SELECT * 
FROM customer
WHERE customer_id IN (
	SELECT customer_id, COUNT(*) AS compras_realizadas
	FROM payment
	GROUP BY customer_id
	HAVING COUNT(*) > 30
)
```
### Utilizando o ANY - return true if **if all subquery values meet the condition**
```sql
USE sakila;
SELECT * 
FROM customer
WHERE customer_id ANY(
	SELECT customer_id
	FROM payment
	GROUP BY customer_id
	HAVING COUNT(*) > 35
)
```
  
- IN e ANY são iguais, porém ANY não pode receber uma lista de expressão.