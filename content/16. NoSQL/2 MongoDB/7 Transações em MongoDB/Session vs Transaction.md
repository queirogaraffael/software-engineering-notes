## Visão geral
No MongoDB, **Session** e **Transaction** são conceitos relacionados, mas possuem responsabilidades diferentes.
A diferença principal é:
- **Session** → representa um contexto de comunicação entre a aplicação e o MongoDB.
- **Transaction** → representa um conjunto de operações que deve ser executado de forma atômica.
Uma **transaction sempre precisa de uma session**, porém uma **session pode existir sem transaction**.
---
# Session
## Conceito
Uma **session** representa uma "conversa" entre o cliente e o MongoDB.
Ela mantém um contexto para determinadas operações e permite recursos avançados como:
- Transactions.
- Retryable writes.
- Causal consistency.
Uma session não altera o comportamento das operações por si só. Ela apenas fornece um contexto onde essas operações podem acontecer.
---
## Exemplo sem transaction
Java:
```java
ClientSession session = mongoClient.startSession();
collection.insertOne(session, document);
session.close();
```
Neste exemplo:
```
Existe uma Session
Não existe uma Transaction
```
A operação `insertOne` é executada normalmente.
---
# Transaction
## Conceito
Uma **transaction** é um conjunto de operações que deve ser tratado como uma única unidade lógica.
Ela segue as propriedades ACID:
|Propriedade|Descrição|
|---|---|
|Atomicidade|Todas as operações são aplicadas ou nenhuma é aplicada|
|Consistência|O banco permanece em um estado válido|
|Isolamento|Operações concorrentes não causam inconsistências|
|Durabilidade|Após o commit, os dados permanecem salvos|
---
# Exemplo clássico: transferência bancária
Imagine duas contas:
```json
{
   "_id": 1,
   "name": "João",
   "balance": 1000
}
```
Operação desejada:
1. Remover R$100 da conta de João.
2. Adicionar R$100 na conta de Maria.
---
## Sem transaction
Fluxo:
```
João -100
Maria +100
```
Se a segunda operação falhar:
```
João -100
Maria +0
```
O sistema fica inconsistente.
---
## Com transaction
Fluxo:
```
BEGIN TRANSACTION
João -100
Maria +100
COMMIT
```
Se qualquer operação falhar:
```
ROLLBACK
```
Nenhuma alteração é persistida.
---
# Relação entre Session e Transaction
A hierarquia é:
```
MongoClient
    |
    |
 Session
    |
    |
 Transaction
    |
    |
 Operações CRUD
```
A transaction vive dentro de uma session.
---
# Exemplo em Java
```java
try (ClientSession session = client.startSession()) {
    session.startTransaction();
    collection.updateOne(
        session,
        Filters.eq("_id", 1),
        Updates.inc("balance", -100)
    );
    collection.updateOne(
        session,
        Filters.eq("_id", 2),
        Updates.inc("balance", 100)
    );
    session.commitTransaction();
}
```
Fluxo de execução:
```
startSession()
      ↓
startTransaction()
      ↓
updateOne()
updateOne()
      ↓
commitTransaction()
```
---
# Uma Session pode existir sem Transaction?
Sim.
Exemplo:
```java
ClientSession session = client.startSession();
collection.insertOne(
    session,
    document
);
session.close();
```
A session apenas fornece o contexto da operação.
---
# Uma Transaction pode existir sem Session?
Não.
O MongoDB não possui:
```java
collection.startTransaction();
```
O fluxo correto é:
```java
ClientSession session = client.startSession();
session.startTransaction();
```
A transaction depende da session.
---
# Uma Session pode possuir várias Transactions?
Sim.
Uma mesma session pode executar múltiplas transactions ao longo do seu ciclo de vida.
Exemplo:
```
Session A
Transaction 1
    insert
    update
    commit

Transaction 2
    delete
    update
    commit
```
A session continua sendo o mesmo contexto.
---
# Quando usar apenas Session?
## Retryable Writes
Sessions permitem que o driver identifique operações que podem ser tentadas novamente em caso de falhas temporárias.
Exemplo:
```java
session.insertOne(document);
```
Se ocorrer uma falha de rede momentânea, o driver pode repetir a operação de forma segura.
---
## Causal Consistency
Garante que uma leitura observe uma escrita anterior realizada dentro do mesmo contexto.
Exemplo:
Fluxo esperado:
```
write:
nome = "Raffael"

read:
nome = "Raffael"
```
Mesmo em ambientes distribuídos.
---
# Quando utilizar Transaction?
Transactions devem ser utilizadas quando várias operações precisam ser tratadas como uma única unidade.
Exemplos:
## Transferência financeira
```
Debitar conta A
Creditar conta B
```
---
## Pedido de compra
```
Criar pedido
Diminuir estoque
Registrar pagamento
```
---
## Atualizações relacionadas em múltiplas coleções
```
Atualizar usuário
Atualizar histórico
Atualizar permissões
```
---
# Atomicidade no nível de documento
Um detalhe importante do MongoDB é que muitas operações não precisam de transactions.
O MongoDB já garante atomicidade no nível de **um único documento**.
Exemplo:
Documento:
```json
{
   "_id": 1,
   "items": [
      {
         "product": "Notebook",
         "quantity": 1
      }
   ],
   "total": 5000
}
```
Atualização:
```jsx
db.orders.updateOne(
   {
      _id: 1
   },
   {
      $set: {
         total: 5500
      }
   }
)
```
Essa operação já é atômica.
A transaction só é necessária quando várias alterações precisam ocorrer juntas envolvendo múltiplos documentos ou coleções.
---
# Comparação final
|Característica|Session|Transaction|
|---|---|---|
|Representa|Contexto de comunicação|Grupo de operações|
|Depende de|MongoClient|Session|
|Pode existir sozinho|Sim|Não|
|Possui commit/rollback|Não|Sim|
|Garante ACID|Não|Sim|
|Principal uso|Contexto, retry, consistência causal|Operações atômicas|
|Exemplo|Retryable writes|Transferência bancária|
---
# Regra mental
```
Session = ambiente onde operações acontecem
Transaction = conjunto de operações que precisa terminar completamente ou não acontecer
```
Ou seja:

> A Session fornece o contexto. A Transaction define a unidade de trabalho atômica dentro desse contexto.