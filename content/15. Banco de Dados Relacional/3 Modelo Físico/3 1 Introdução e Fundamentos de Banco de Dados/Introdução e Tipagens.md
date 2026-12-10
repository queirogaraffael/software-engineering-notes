  
[[Arquitetura de software - Padrão MVC]]
  
- Aspas duplas para colunas e aspas simples para strings
  
→ CREATE DATABASE nome;
1. Árvore, joão, matemática → char ou varchar
2. Arquivos → blob
3. (2,90), 8, 10, (3,14) → Float e int
4. Texto → Text
  
- Números que não precisam ser calculados podem ser varchar.
- 1 caractere = 1 byte → J|O|Ã|O
- VARCHAR - variável
- Utilizar CHAR quando o número de caracteres da coluna nunca for variável. CHAR(2) → se vc colocar menos vai salvar 2 bytes do mesmo jeito.
  
- SELECT Now() as DATA_HORA, ‘Felipe Mafra’ as Professor;
    
	DATA_HORA | Professor
    
	2018-11-19 04:29:45 Felipe Mafra
    
      
    
- SELECT name as Cliente;
    
	Cliente
    
	name1
    
	name2
    
	…