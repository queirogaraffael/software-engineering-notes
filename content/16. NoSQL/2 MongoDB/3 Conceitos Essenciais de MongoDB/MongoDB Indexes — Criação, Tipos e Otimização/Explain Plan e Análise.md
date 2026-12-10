# Conceito
Explain mostra como o MongoDB executou uma consulta.
Ele responde:
- qual índice foi usado?
- quantos documentos foram analisados?
- quanto tempo demorou?
---
# Exemplo
Consulta:
```jsx
db.pessoas
.find({
 email:"ana@email.com"
})
.explain(
"executionStats"
)
```
---
# Modos
## queryPlanner
Mostra:
- plano escolhido;
- índices candidatos.
Não executa.
---
## executionStats
Executa a query.
Mostra:
- tempo;
- documentos analisados;
- documentos retornados.
É o mais utilizado para otimização.
---
## allPlansExecution
Executa planos candidatos.
Útil para analisar decisões do optimizer.
---
# Principais campos
## winningPlan
Plano escolhido.
Exemplo:
```json
{
 stage:"IXSCAN"
}
```
---
## IXSCAN
Significa:
```
Index Scan
```
O MongoDB utilizou índice.
---
## COLLSCAN
Significa:
```
Collection Scan
```
MongoDB percorreu documentos.
---
# nReturned
Quantidade retornada.
Exemplo:
```json
{
 nReturned:10
}
```
---
# totalDocsExamined
Quantidade analisada.
Ideal:
```
nReturned
=
totalDocsExamined
```
---
Exemplo bom:
```
nReturned:100
totalDocsExamined:100
```
---
Exemplo ruim:
```
nReturned:10
totalDocsExamined:100000
```
---
# executionTimeMillis
Tempo da execução.
Exemplo:
```json
{
 executionTimeMillis:2
}
```
---
# Eficiência do índice
Uma métrica importante:
```
Documentos examinados
/
Documentos retornados
```
Quanto menor:
melhor.
---
# Exemplo ruim
Consulta:
```jsx
{
 cidade:"São Paulo"
}
```
Sem índice:
```
COLLSCAN
Examined:
1.000.000
Returned:
100
```
---
# Exemplo bom
Com índice:
```
IXSCAN
Examined:
100
Returned:
100
```