## Visão geral
Uma **transaction** no MongoDB permite executar múltiplas operações de leitura e escrita como uma única unidade lógica.
O objetivo principal é garantir **atomicidade**:
- Se todas as operações forem executadas com sucesso → ocorre o **commit**.
- Se qualquer operação falhar → ocorre o **rollback** e todas as alterações da transação são desfeitas.
Esse recurso é importante quando várias alterações precisam permanecer consistentes entre si, como:
- transferências bancárias;
- criação de pedidos;
- atualização de estoque;
- operações financeiras.
---
# O problema que uma transação resolve
Imagine uma transferência de R$200:
1. Retirar R$200 da conta de João.
2. Adicionar R$200 na conta de Maria.
Sem transação:
```java
bankingCollection.updateOne(fromAccount, withdrawal);
bankingCollection.updateOne(toAccount, deposit);
```
Possível problema:
```
João -200
Maria +0
```
Se ocorrer uma falha entre as duas operações, o sistema fica inconsistente.
---
Com uma transação:
```
BEGIN TRANSACTION
João -200
Maria +200
COMMIT
```
Se algo falhar:
```
ROLLBACK
```
Resultado:
```
João continua com o saldo original
Maria continua com o saldo original
```
---
# Estrutura de uma transação no MongoDB
O fluxo básico é:
```
MongoClient
      |
      v
ClientSession
      |
      v
Transaction
      |
      v
Operações CRUD
```
Uma transaction sempre depende de uma `ClientSession`.
---
# 1. Criando o MongoClient
Exemplo:
```java
final MongoClient client =
    MongoClients.create(connectionString);
```
O `MongoClient` representa a conexão da aplicação com o servidor MongoDB.
Ele é responsável por:
- enviar comandos;
- gerenciar conexões;
- acessar bancos e coleções.
---
# 2. Criando uma sessão
Código:
```java
final ClientSession clientSession =
    client.startSession();
```
A `ClientSession` representa o contexto onde a transação será executada.
Ela permite que o MongoDB saiba quais operações pertencem à mesma transação.
Sem sessão:
```java
collection.updateOne(filter, update);
```
Operação independente.
Com sessão:
```java
collection.updateOne(
    clientSession,
    filter,
    update
);
```
A operação pertence à transação atual.
---
# 3. Criando o TransactionBody
Exemplo:
```java
TransactionBody<String> txnBody =
    new TransactionBody<String>() {
        public String execute() {
            // operações da transação
            return "success";
        }
    };
```
O `TransactionBody` contém todas as operações que devem ser executadas dentro da transação.
O método:
```java
execute()
```
é chamado pelo MongoDB quando a transação começa.
---
# 4. Obtendo a coleção
Exemplo:
```java
MongoCollection<Document> bankingCollection =
    client.getDatabase("bank")
          .getCollection("accounts");
```
Acessa:
```
Banco: bank
Coleção: accounts
```
Exemplo de documento:
```json
{
   "account_id": "MDB310054629",
   "balance": 1000
}
```
---
# 5. Criando o filtro da conta de origem
Código:
```java
Bson fromAccount =
    Filters.eq(
        "account_id",
        "MDB310054629"
    );
```
Equivale ao MongoDB:
```jsx
{
   account_id: "MDB310054629"
}
```
Essa conta será debitada.
---
# 6. Criando a operação de saque
Código:
```java
Bson withdrawal =
    Updates.inc(
        "balance",
        -200
    );
```
Equivale a:
```jsx
{
   $inc: {
      balance: -200
   }
}
```
O saldo será reduzido em 200.
---
# 7. Criando o filtro da conta destino
Código:
```java
Bson toAccount =
    Filters.eq(
        "account_id",
        "MDB643731035"
    );
```
Essa conta receberá o dinheiro.
---
# 8. Criando a operação de depósito
Código:
```java
Bson deposit =
    Updates.inc(
        "balance",
        200
    );
```
Equivale a:
```jsx
{
   $inc: {
      balance: 200
   }
}
```
---
# 9. Executando operações dentro da transação
Débito:
```java
bankingCollection.updateOne(
    clientSession,
    fromAccount,
    withdrawal
);
```
Crédito:
```java
bankingCollection.updateOne(
    clientSession,
    toAccount,
    deposit
);
```
O ponto importante é:
```java
clientSession
```
As duas operações usam a mesma sessão.
Logo:
```
update 1
+
update 2
=
mesma transaction
```
---
# 10. Executando a transação
Código:
```java
clientSession.withTransaction(txnBody);
```
Esse método gerencia o ciclo completo:
```
1. Inicia transaction
2. Executa execute()
3. Se tudo funcionar:
       commit
4. Se ocorrer erro:
       abort / rollback
```
Conceitualmente:
```java
startTransaction();
try {
    updateOne();
    updateOne();
    commitTransaction();
} catch(Exception e) {
    abortTransaction();
}
```
---
# 11. Tratamento de erros
Exemplo:
```java
try {
    clientSession.withTransaction(txnBody);
}
catch(RuntimeException e){
    System.out.println(e);
}
```
Se uma operação falhar:
```
Transaction abortada
        |
        v
Alterações revertidas
```
---
# 12. Fechando a sessão
Código:
```java
finally {
    clientSession.close();
}
```
A sessão deve ser fechada para liberar recursos.
O ideal é sempre fechar:
- quando a operação termina;
- mesmo quando ocorre erro.
---
# Exemplo completo do fluxo
Estado inicial:
Conta A:
```json
{
   "account_id": "A",
   "balance": 1000
}
```
Conta B:
```json
{
   "account_id": "B",
   "balance": 500
}
```
Após uma transaction:
```json
{
   "account_id": "A",
   "balance": 800
}
```
```json
{
   "account_id": "B",
   "balance": 700
}
```
---
Caso ocorra erro:
```java
updateOne(debito);
throw new RuntimeException();
updateOne(credito);
```
Resultado:
```json
{
   "account_id": "A",
   "balance": 1000
}
```
```json
{
   "account_id": "B",
   "balance": 500
}
```
Nada é persistido.
---
# Atomicidade no MongoDB
Um ponto importante:
O MongoDB já possui atomicidade no nível de documento.
Exemplo:
```jsx
{
   _id: 1,
   balance: 1000,
   history: []
}
```
Atualizar esse único documento:
```jsx
db.accounts.updateOne(
   {
      _id: 1
   },
   {
      $inc: {
         balance: -100
      }
   }
)
```
Já é uma operação atômica.
A transaction é necessária quando existe uma dependência entre múltiplos documentos ou coleções.
---
# Quando usar transactions?
Use quando:
- várias operações precisam acontecer juntas;
- uma falha não pode deixar dados parcialmente atualizados.
Exemplos:
## Transferência bancária
```
Conta A -100
Conta B +100
```
---
## Pedido de compra
```
Criar pedido
+
Baixar estoque
+
Registrar pagamento
```
---
## Sistema financeiro
```
Débito
+
Crédito
+
Registro de auditoria
```
---
# Boas práticas
## 1. Manter transactions curtas
Evite:
```java
Thread.sleep(30000);
```
Dentro da transaction.
Transactions longas:
- consomem recursos;
- aumentam chance de conflitos;
- podem ser abortadas.
---
## 2. Validar antes de atualizar
Exemplo:
```java
Document account =
    bankingCollection
        .find(fromAccount)
        .first();
if(account.getInteger("balance") < 200){
    throw new RuntimeException(
        "Saldo insuficiente"
    );
}
```
---
## 3. Não usar transactions desnecessariamente
Para uma única alteração:
```jsx
db.users.updateOne(
   {
      _id: 1
   },
   {
      $set: {
         active: true
      }
   }
)
```
Uma transaction geralmente não é necessária.
---
# Resumo
|Conceito|Função|
|---|---|
|`MongoClient`|Conexão com MongoDB|
|`ClientSession`|Contexto da transaction|
|`TransactionBody`|Operações que fazem parte da transaction|
|`withTransaction()`|Executa e controla commit/rollback|
|`commit`|Confirma alterações|
|`rollback`|Desfaz alterações|
---
## Fluxo mental
```
startSession()
      ↓
withTransaction()
      ↓
updateOne(session)
updateOne(session)
      ↓
Sucesso → commit
Erro → rollback
      ↓
close session
```
Definição para entrevistas:

> Uma transaction no MongoDB permite agrupar múltiplas operações em uma única unidade atômica. Todas as operações são confirmadas juntas com um commit ou revertidas juntas com um rollback, garantindo consistência dos dados em operações que envolvem múltiplos documentos ou coleções.