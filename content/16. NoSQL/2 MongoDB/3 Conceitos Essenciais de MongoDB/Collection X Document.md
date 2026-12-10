## Document (Documento)
Um **document** é a **unidade básica de dados** no MongoDB.
Ele equivale, conceitualmente, a uma **linha (row)** em um banco relacional.
- É armazenado em **BSON** (JSON binário)
- Contém pares **campo → valor**
- Pode ter **estruturas aninhadas** e **arrays**
- Cada documento é **independente** (schema flexível)
Exemplo de documento:
```json
{
  "_id": ObjectId("65a123..."),
  "nome": "Raffael",
  "idade": 25,
  "skills": ["Java", "Spring", "AWS"],
  "ativo": true
}
```
Pontos importantes:
- `_id` é obrigatório e único
- Documentos **não precisam ter os mesmos campos**
- Um documento representa **uma entidade concreta**
---
## Collection (Coleção)
Uma **collection** é um **conjunto de documentos**.
Equivale, conceitualmente, a uma **tabela** em bancos relacionais.
- Não exige schema fixo
- Agrupa documentos do **mesmo domínio**
- Pode ter **índices**
- Pode ter **validações de schema** (opcional)
Exemplo:
```
users (collection)
 ├─ document 1
 ├─ document 2
 ├─ document 3
```
Exemplo de nomes comuns de collections:
- `users`
- `orders`
- `payments`
- `products`
---
## Comparação direta (MongoDB × SQL)
|MongoDB|Banco Relacional|
|---|---|
|Database|Database|
|Collection|Table|
|Document|Row|
|Field|Column|
|Embedded doc|Join (às vezes)|
Atenção: **collection ≠ tabela 1:1**
No MongoDB, muitas vezes você **embute dados** em documentos em vez de fazer JOIN.
---
## Relação entre eles
- **Uma collection contém vários documents**
- **Um document pertence a uma única collection**
- Você **não cria documento fora de collection**
- Collections são criadas **implicitamente** ao inserir o primeiro documento
---
## Exemplo prático
```jsx
db.users.insertOne({
  nome: "Ana",
  email: "ana@email.com"
})
```
- `users` → collection
- `{ nome, email }` → document
---
## Erro comum de quem vem do SQL
Pensar assim:

> “Preciso de várias collections porque os documentos são diferentes”
Na prática:
- Use **1 collection por agregado/domínio**
- Diferenças pequenas → resolva no **document**
- Diferenças grandes → outra collection
---
## Regra mental simples

> **Document = o dado**
> 
> **Collection = onde os dados semelhantes vivem**