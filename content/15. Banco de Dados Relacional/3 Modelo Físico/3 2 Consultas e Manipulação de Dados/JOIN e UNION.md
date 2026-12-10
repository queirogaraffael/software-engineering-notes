### Utilizando o Inner join - unir duas tabelas
  
id first_name last_name —— rental amount
customer —— payment
  
- JOIN - ON junta mais tabelas
```sql
USE sakila; 
SELECT *
FROM customer \#1° tabela
JOIN payment ON customer.customer_id = payment.payment_id;
```
```sql
SELECT 
	cus.customer_id,
	cus.customer_name,
	cus.last_name,
	pay.rental_id,
	pay.amount
FROM customer cus
JOIN payment pay ON cus.customer_id = pay.payment_id;
```
```sql
FROM customer cus
JOIN payment pay 
       ON cus.customer_id = pay.payment_id
JOIN adress odr
       ON cus.customer_id = odr.adress._id;
       
 # se a tabela principal muda, toda a logica muda e no ultimo join não precisa fazer
 \#referência a tabela principal. TUDO depende da logica que você quer implementar
 
 SELECT
    prod.name,
    prov.name,
    prod.price
FROM products prod
JOIN providers prov
        ON prod.id_providers = prov.id
JOIN categories cat
        ON prod.id_categories = cat.id
WHERE 
    cat.name = "Super Luxury" AND
    prod.price > 1000;
    
SELECT 
    prod.name, 
    prov.name, 
    prod.price
FROM categories cat
JOIN products prod
        ON prod.id_categories = cat.id 
JOIN providers prov 
        ON prod.id_providers = prov.id
WHERE 
    cat.name = 'Super Luxury' 
    AND prod.price > 1000;
```
## UNION - do conjunto união
![[1. Engenharia de Software/attachments/3115db1f-7944-4b48-9213-3188a235e1d1/Attachments/Untitled.png|Untitled.png]]
- a quantidade e a ordem das colunas devem ser iguais em todas as queries;
- os tipos de dados das colunas precisam ser compatíveis.
- UNION ALL remove as duplicatas
  
```sql
SELECT nome_da_coluna FROM nome_da_tabela1
UNION
SELECT nome_da_coluna FROM nome_da_tabela2;
```
## INNER JOIN