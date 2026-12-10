# 5. Hash Index
Um Hash Index utiliza uma função hash.
```
"João"
↓
Hash()
↓
Posição 42
```
A busca costuma ser extremamente rápida.
Complexidade média:
O(1)
---
Excelente para:
```
WHERE id = 10
```
Ruim para:
```
WHERE idade > 18
```
Porque não existe ordenação.