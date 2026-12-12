  
### Operadores comparativos
|   |   |
|---|---|
|>|maior|
|<|menor|
|>=|maior ou igual|
|<=|menor ou igual|
|==|igual|
|!=|diferente|
### Expressões lógicas
  
|   |   |
|---|---|
|&&|E|
|\||OU|
|!|NÃO|
- !(X == 10)
  
### Estrutura condicional
  
  
![[Attachments/d6fd67c5-9e12-46b7-a794-95be760697fa/Attachments/Untitled.png|Untitled.png]]
---
  
![[Attachments/bccf7774-d254-46cd-bd9a-3fa194dab319/Attachments/Untitled.png|Untitled.png]]
  
### Operadores de atribuição cumulativa
  
|   |   |
|---|---|
|a += b;|a = a+b;|
|a -= b;|a = a - b;|
|a *= b;|a = a * b;|
|a /= b;|a = a / b;|
|a %= b;|a = a % b;|
### Estrutura switch-case
  
![[Attachments/804c1fa3-df19-4663-8c69-0c49edf72d38/Attachments/Untitled.png|Untitled.png]]
  
```java
switch (x) {
case 1:
	dia = "domingo";
	break;
case 2:
	dia = "segunda";
	break;
case 3:
	dia = "terca";
	break;
case 4:
	dia = "quarta";
	break;
case 5:
	dia = "quinta";
	break;
case 6:
	dia = "sexta";
	break;
case 7:
	dia = "sabado";
	break;
default:
	dia = "valor invalido";
	break;
}
```
  
### Expressão condicional ternária
  
- Pode as vezes substituir o if-else
  

> Sintaxe:  
> ( condição ) ? valor_se_verdadeiro : valor_se_falso
  
![[Attachments/7bf3ec89-7987-4e39-8036-cf9a157895be/Attachments/Untitled.png|Untitled.png]]
  
- Escopo de uma variável: é a região do programa onde a variável é  
	válida, ou seja, onde ela pode ser referenciada.