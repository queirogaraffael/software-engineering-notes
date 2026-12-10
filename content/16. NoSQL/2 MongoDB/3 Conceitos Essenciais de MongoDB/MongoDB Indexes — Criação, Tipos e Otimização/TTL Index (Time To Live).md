# Conceito
TTL Index significa:
```
Time To Live Index
```
É um tipo especial de índice utilizado para remover automaticamente documentos depois de determinado período.
Diferentemente dos outros índices, que existem para acelerar consultas, o TTL Index possui uma função adicional:
```
gerenciar ciclo de vida dos documentos
```
O MongoDB monitora esses documentos e remove automaticamente quando o tempo configurado é atingido.
---
# Por que TTL Index existe?
Muitos sistemas possuem dados temporários:
Exemplos:
- tokens de autenticação;
- sessões de usuários;
- códigos de recuperação de senha;
- cache;
- logs temporários;
- documentos temporários;
- filas de processamento.
Sem TTL:
A aplicação precisaria fazer:
```jsx
db.tokens.deleteMany({
 criadoEm:{
   $lt: dataLimite
 }
})
```
periodicamente.
Com TTL:
O MongoDB faz isso automaticamente.
---
# Exemplo prático
Documento:
```json
{
 "_id":1,
 "usuario":"rafael",
 "token":"abc123",
 "criadoEm":
 "2026-06-19T10:00:00"
}
```
Índice:
```jsx
db.tokens.createIndex(
 {
   criadoEm:1
 },
 {
   expireAfterSeconds:3600
 }
)
```
Significa:
```
criadoEm + 3600 segundos
```
O documento será removido.
Ou seja:
```
10:00
 +
1 hora
 =
11:00
```
---
# TTL no Spring Data MongoDB
Exemplo:
```java
@Indexed(
    expireAfterSeconds = 3600
)
private Instant criadoEm;
```
O Spring cria:
```jsx
db.pessoas.createIndex(
 {
  criadoEm:1
 },
 {
  expireAfterSeconds:3600
 }
)
```
---
# expireAfterSeconds
Esse parâmetro define quanto tempo o documento permanece depois da data armazenada.
Exemplo:
```java
@Indexed(
 expireAfterSeconds = 86400
)
private Instant criadoEm;
```
86400 segundos:
```
24 horas
```
---
# expireAfterSeconds = 0
Existe um comportamento especial:
```jsx
{
 expireAfterSeconds:0
}
```
Nesse caso:
O MongoDB interpreta o valor do campo como o momento exato da expiração.
Exemplo:
Documento:
```json
{
 "expiraEm":
 "2026-06-19T18:00:00"
}
```
Índice:
```jsx
{
 expireAfterSeconds:0
}
```
Resultado:
O documento será removido depois das:
```
18:00
```
---
# Uso comum
Exemplo:
Sistema de reset de senha.
Documento:
```json
{
 usuario:"rafael",
 codigo:"839201",
 expiraEm:
 "2026-06-19T20:00:00"
}
```
Após esse horário:
O código deixa de existir.
---
# Limitação importante: TTL não é imediato
Um erro comum é pensar:
```
expireAfterSeconds = 3600
```
significa:
"o documento será removido exatamente depois de 1 hora"
Não necessariamente.
O MongoDB possui um processo em background chamado:
```
TTL Monitor
```
Ele verifica documentos expirados periodicamente.
A verificação ocorre aproximadamente:
```
a cada 60 segundos
```
Então:
Documento pode permanecer:
```
1 hora + alguns segundos
```
---
# TTL é executado pelo MongoDB
A aplicação não precisa:
- chamar delete;
- criar scheduler;
- executar job.
O banco faz automaticamente.
---
# Limitações do TTL Index
## 1. Apenas campos de data
TTL funciona com:
```java
Instant
Date
```
Exemplo:
```java
private Instant criadoEm;
```
Não funciona corretamente com:
```java
String
Integer
```
---
## 2. Apenas um campo
TTL é baseado em um único campo.
Não é possível:
```jsx
{
 criadoEm:1,
 status:1
}
```
---
## 3. Não remove imediatamente
Existe atraso pelo TTL Monitor.
---
# Casos reais de uso
## Sessões
```json
{
 usuario:"123",
 criadoEm:"..."
}
```
---
## Tokens JWT temporários
```json
{
 token:"abc",
 criadoEm:"..."
}
```
---
## Cache
```json
{
 chave:"produto:10",
 valor:"Notebook",
 criadoEm:"..."
}
```
---
## Logs temporários
```json
{
 evento:"login",
 criadoEm:"..."
}
```