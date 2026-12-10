  
- PrimaryKey - Da propria linha
- ForeignKey - Liga a outra tabela
- Aspas duplas para colunas e aspas simples para strings
  
![[1. Engenharia de Software/attachments/edb3a115-950c-4e38-a21a-d63723fb46e9/Attachments/IMG_3847.jpeg]]
  
### USE, SELECT, WHERE, ORDER BY
```sql
USE Sakila;
SELECT actor_id FROM actor;
##########################################
SELECT * FROM sakila.actor;
##########################################
SELECT actor_id, first_name FROM actor;
##########################################
USE sakila;
SELECT actor_id, first_name, last_name 
FROM actor
ORDER BY first_name;
##########################################
USE sakila;
SELECT actor_id, first_name, last_name
FROM actor
WHERE actor_id = 1                  
ORDER BY last_name;
##########################################
SELECT
	custumer_id,
	amount,
	amount - (amount * 0.1) AS discount
FROM Payment
WHERE customer_id = 1;
##########################################
ORDER BY amount DESC
```
### AND, OR, NOT
```sql
USE sakila;
SELECT * FROM customer
WHERE store_id = 1 AND not store_id = 0;
```
### Operador IN
```sql
USE sakila;
SELECT *
FROM adress
WHERE district IN (’alberta’, ‘texas’);
#
WHERE amount BETWEEN 1.99 AND 3.99;
#
WHERE adress is NULL;
```
### Operador LIKE
```sql
USE sakila;
SELECT * 
FROM actor
WHERE first_name LIKE ‘A’;
```
  
‘AL%’ → Começa com AL
‘%C’ → Termina com C
  
‘abc’ LIKE ‘abc’ - V
‘abc’ LIKE ‘a%’ - V
‘abc’ LIKE ‘_b_’ - V
‘abc’ LIKE ‘c’ - F
---
  
### Operador LIMIT
```sql
SELECT *
FROM actor
LIMIT 5,10                  # 6,10 → onde começa, quantidade → 6-16
```
### Operador REGEXP
```sql
WHERE first_name REGEXP ‘^a’; # começa com a
```
‘^a|^d’ → começa com a ou d
‘[ger]a’ → ga, ea, ra
  
- REGEXP é um operador perecido com LIKE → ambos trabalham com strings
# DISTINCT
```sql
SELECT DISTINCT cidade
FROM clientes;
imprime todas as cidades dos clientes de uma forma não repetida
```