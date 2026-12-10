### Criando a primeira view
```sql
USE sakila;
CREATE VIEW vendas_por_cliente AS
SELECT
	cus.customer_id,
	cus.first_name,
	cus.last_name,
	pay.amount
FROM customer cus
JOIN payment pay
	ON cus.customer_id = pay.payment_id
ORDER BY pay.amount DESC(ASC)
```
Realizando DROP ou REPLACE
```sql
CREATE OR REPLACE VIEW vendas_por_cliente AS
```
  
```sql
SELECT * FROM sakila.vendas_por_cliente;
```