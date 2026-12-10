# Compound Index
## Conceito
Um **Compound Index** é um índice criado utilizando múltiplos campos.
Enquanto um Single Field Index possui apenas uma chave:
```jsx
{
 nome:1
}
```
um Compound Index possui uma sequência de campos:
```jsx
{
 cidade:1,
 score:-1
}
```
Cada campo dentro do índice possui uma posição específica.
Essa posição é extremamente importante.
---
# Criando Compound Index no Spring Data
Utilizando:
```java
@CompoundIndex(
    name = "idx_cidade_score",
    def = "{'cidade':1, 'score':-1}"
)
```
O Spring Data cria:
```jsx
db.pessoas.createIndex(
{
 cidade:1,
 score:-1
},
{
 name:"idx_cidade_score"
}
)
```
---
# Como o MongoDB organiza um Compound Index?
Imagine documentos:
```json
{
 "nome":"Ana",
 "cidade":"São Paulo",
 "score":95
}
{
 "nome":"Bruno",
 "cidade":"Rio",
 "score":82
}
{
 "nome":"Carla",
 "cidade":"São Paulo",
 "score":88
}
```
Índice:
```jsx
{
 cidade:1,
 score:-1
}
```
Será organizado aproximadamente:
```
Belo Horizonte
        |
        score 70

Rio de Janeiro
        |
        score 82

São Paulo
        |
        score 95
        score 88
```
Primeiro ordena por:
```
cidade
```
Depois por:
```
score
```
---
# A ordem dos campos importa
Considere:
```jsx
{
 cidade:1,
 score:-1
}
```
Esse índice possui uma ordem:
```
1º cidade
2º score
```
O MongoDB consegue utilizar esse índice seguindo o prefixo inicial.
---
# Prefix Rule
Compound indexes funcionam através do conceito de prefixo.
Índice:
```jsx
{
 cidade:1,
 score:-1
}
```
Possui estes prefixos:
```
(cidade)
(cidade, score)
```
---
## Consulta usando apenas cidade
Query:
```jsx
db.pessoas.find({
 cidade:"São Paulo"
})
```
Funciona.
Porque:
```
cidade
```
é o primeiro campo.
---
## Consulta usando cidade e score
Query:
```jsx
db.pessoas.find({
 cidade:"São Paulo",
 score:90
})
```
Funciona.
Usa o índice completo:
```
cidade + score
```
---
## Consulta usando somente score
Query:
```jsx
db.pessoas.find({
 score:90
})
```
Não utiliza esse índice.
Por quê?
Porque o índice começa com:
```
cidade
```
O MongoDB não consegue pular diretamente para:
```
score
```
---
# Exemplo visual
Índice:
```
cidade
 |
 +-- score
```
Busca:
```
cidade
```
MongoDB:
```
OK
```
---
Busca:
```
cidade + score
```
MongoDB:
```
OK
```
---
Busca:
```
score
```
MongoDB:
```
Não consegue utilizar eficientemente
```
---
# ESR Rule
Uma das regras mais importantes para criação de Compound Index é:
```
Equality → Sort → Range
```
Ou:
```
Igualdade → Ordenação → Intervalo
```
---
# Equality
Campos utilizados com igualdade devem aparecer primeiro.
Exemplo:
Consulta:
```jsx
{
 cidade:"São Paulo"
}
```
Isso é Equality.
Índice:
```jsx
{
 cidade:1
}
```
---
# Sort
Campos utilizados para ordenação vêm depois.
Exemplo:
Consulta:
```jsx
db.pessoas
.find({
 cidade:"São Paulo"
})
.sort({
 score:-1
})
```
Índice ideal:
```jsx
{
 cidade:1,
 score:-1
}
```
Porque:
```
cidade = filtro
score = ordenação
```
---
# Range
Campos utilizados com intervalo normalmente ficam por último.
Exemplo:
```jsx
{
 idade:{
    $gte:18
 }
}
```
Range:
```
>= 18
```
---
# Exemplo completo ESR
Consulta:
```jsx
db.pessoas.find(
{
 cidade:"São Paulo",
 idade:{
    $gte:30
 }
})
.sort({
 score:-1
})
```
Campos:
```
cidade → Equality
score → Sort
idade → Range
```
Índice:
```jsx
{
 cidade:1,
 score:-1,
 idade:1
}
```
---
# Erro comum
Criar:
```jsx
{
 idade:1,
 cidade:1,
 score:1
}
```
para a consulta:
```jsx
{
 cidade:"São Paulo",
 idade:{
  $gte:30
 }
}
.sort({
 score:-1
})
```
Problema:
A ordem não segue ESR.
---
# Quando usar Compound Index?
Use quando consultas frequentemente utilizam:
- múltiplos filtros;
- filtros + ordenação;
- relatórios;
- dashboards;
- pesquisas por combinação de campos.
Exemplo:
Sistema de funcionários:
Consulta:
```jsx
{
 departamento:"TI",
 salario:{
   $gte:5000
 }
}
.sort({
 nome:1
})
```
Índice:
```jsx
{
 departamento:1,
 nome:1,
 salario:1
}
```