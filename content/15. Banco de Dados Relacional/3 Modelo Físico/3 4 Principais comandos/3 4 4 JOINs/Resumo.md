# Tipos de JOIN em SQL
O comportamento de `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN` e `FULL JOIN` está diretamente ligado ao que acontece com os **registros que não encontram correspondência** entre as tabelas — e é aí que entram os `NULL`.
---
## 1. INNER JOIN
- Só traz as **linhas que têm correspondência nos dois lados**.
- Se não houver correspondência, aquela linha **não aparece no resultado**.
- Não gera `NULL`, apenas exclui registros sem match.
Exemplo:
Se `CLIENTE` tem um `id_cliente` que não aparece em `PEDIDO`, esse cliente **não vai aparecer**.
---
## 2. LEFT JOIN (ou LEFT OUTER JOIN)
- Traz **todas as linhas da tabela da esquerda** (antes do `JOIN`).
- Se não houver correspondência na direita → coloca `NULL` nos campos da tabela da direita.
Exemplo:
Lista todos os clientes, mesmo os que não fizeram pedidos (os campos de pedido vêm `NULL`).
---
## 3. RIGHT JOIN (ou RIGHT OUTER JOIN)
- O inverso do `LEFT JOIN`: traz **todas as linhas da tabela da direita**.
- Se não houver correspondência na esquerda → preenche com `NULL` os campos da esquerda.
Exemplo:
Lista todos os pedidos, mesmo que não exista cliente vinculado (o `nome_cliente` fica `NULL`).
---
## 4. FULL JOIN (ou FULL OUTER JOIN)
- Combina os dois: traz **todas as linhas de ambas as tabelas**.
- Quando não há correspondência de um lado ou do outro → preenche com `NULL`.
Exemplo:
Mostra todos os clientes e todos os pedidos.
- Cliente sem pedido → pedido vem `NULL`.
- Pedido sem cliente → cliente vem `NULL`.
---
## Resumo Visual
|Tipo de JOIN|Linhas sem correspondência|Onde aparecem `NULL`|
|---|---|---|
|**INNER**|Excluídas|Nenhum lado|
|**LEFT**|Mantidas da esquerda|Colunas da direita|
|**RIGHT**|Mantidas da direita|Colunas da esquerda|
|**FULL**|Mantidas dos dois lados|Colunas sem match|