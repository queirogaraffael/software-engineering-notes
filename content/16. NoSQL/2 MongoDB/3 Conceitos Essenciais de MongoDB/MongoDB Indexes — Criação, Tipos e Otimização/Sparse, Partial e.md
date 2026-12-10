# Unique Index
## Conceito
Unique Index garante que nenhum documento possua valores duplicados em determinado campo.
Exemplo:
```java
@Indexed(unique=true)
private String email;
```
---
Índice:
```jsx
db.pessoas.createIndex(
{
 email:1
},
{
 unique:true
}
)
```
---
Documento válido:
```json
{
 email:"ana@email.com"
}
```
---
Tentativa:
```json
{
 email:"ana@email.com"
}
```
Resultado:
```
DuplicateKeyException
```
---
# Aplicações comuns
## Usuários
```json
{
 username:"rafael"
}
```
---
## Clientes
```json
{
 cpf:"123456789"
}
```
---
## Produtos
```json
{
 codigo:"ABC-001"
}
```
---
# Unique em campos inexistentes
Um ponto importante:
MongoDB considera documentos sem o campo.
Exemplo:
Índice:
```jsx
{
 email:1
}
```
com:
```jsx
unique:true
```
Documento:
```json
{
 nome:"Ana"
}
```
Não possui email.
O MongoDB cria uma entrada:
```
email:null
```
Por isso:
vários documentos sem email podem causar conflito.
---
Exemplo:
Documento 1:
```json
{
 nome:"Ana"
}
```
Documento 2:
```json
{
 nome:"Bruno"
}
```
Pode gerar:
```
DuplicateKey
```
dependendo da configuração.
Para resolver:
usar Sparse Index.
---
# Sparse Index
## Conceito
Sparse significa:
```
esparso
```
O índice contém apenas documentos que possuem o campo.
---
Exemplo:
```java
@Indexed(
 sparse=true
)
private String telefone;
```
---
Documentos:
```json
{
 nome:"Ana",
 telefone:"83999999"
}
```
entra no índice.
---
Documento:
```json
{
 nome:"Bruno"
}
```
não entra.
---
# Comparação
Sem sparse:
```
Ana
telefone=99999
Bruno
telefone=null
```
Com sparse:
```
Ana
telefone=99999
```
Somente quem possui o campo.
---
# Quando usar Sparse?
Campos opcionais.
Exemplos:
- telefone secundário;
- código promocional;
- CPF opcional;
- data de aprovação.
---
# Sparse + Unique
Combinação comum:
```jsx
db.users.createIndex(
{
 telefone:1
},
{
 unique:true,
 sparse:true
}
)
```
Significa:
- se possuir telefone → deve ser único;
- se não possuir telefone → ignorado.
Exemplo:
Permitido:
```json
{
 nome:"Ana"
}
```
```json
{
 nome:"Bruno"
}
```
Ambos sem telefone.
---
Mas:
```json
{
 nome:"Ana",
 telefone:"9999"
}
```
e:
```json
{
 nome:"Bruno",
 telefone:"9999"
}
```
Não permitido.
---
# Partial Index
## Conceito
Partial Index é um índice criado somente para documentos que satisfazem uma condição.
Ele é mais poderoso que Sparse.
Sparse apenas verifica:
```
campo existe?
```
Partial verifica:
```
qualquer condição?
```
---
Exemplo:
Somente usuários ativos:
```jsx
db.users.createIndex(
{
 email:1
},
{
 partialFilterExpression:{
   ativo:true
 }
}
)
```
---
Documentos:
```json
{
 email:"ana@email.com",
 ativo:true
}
```
entra.
---
```json
{
 email:"bruno@email.com",
 ativo:false
}
```
não entra.
---
# Sparse vs Partial
|Característica|Sparse|Partial|
|---|---|---|
|Verifica existência do campo|Sim|Sim|
|Aceita condições complexas|Não|Sim|
|Mais flexível|Não|Sim|
|Usa expressão|Não|Sim|
---
# Exemplo de Partial avançado
Índice:
```jsx
{
 salario:1
}
```
somente funcionários acima de 5000:
```jsx
{
 partialFilterExpression:{
   salario:{
      $gt:5000
   }
 }
}
```
---
# Quando usar Partial?
Casos:
- usuários ativos;
- produtos disponíveis;
- documentos aprovados;
- pedidos finalizados.