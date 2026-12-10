### Funções com strings
```sql
SELECT ('    Carros        ')
SELECT TRIM('    Carros        ') -> remove todos os espaços em branc
o
SELECT LTRIM('    Carros        ') -> left -> RTRIM
SELECT TRIM(BOTH 'a' FROM 'aaaaCarros') -> Carros
SELECT TRIM(LEADING 'a' FROM 'aaaaCarrosaaa') -> Carrosaaa
SELECT TRIM(TRAILING 'a' FROM 'aaaaCarrosaaa') -> aaaaCarros
SELECT LOCATE('o', 'Carros') -> 5 
SELECT lcase('Carros') -> carros
SELECT ucase('Carros') -> CARROS
SELECT length('Carros') -> 6
SELECT repeat('Carros', 4)
SELECT right('Carros', 2) -> os
```