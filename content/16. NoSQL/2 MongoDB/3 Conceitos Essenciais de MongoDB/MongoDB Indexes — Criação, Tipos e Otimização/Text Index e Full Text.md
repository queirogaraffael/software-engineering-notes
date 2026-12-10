# Conceito
Text Index permite pesquisar palavras dentro de campos de texto.
Diferente de:
```jsx
{
 bio:"Java"
}
```
que exige correspondência exata.
Text Index trabalha com:
- palavras;
- frases;
- relevância.
---
# Criando Text Index
Spring Data:
```java
@TextIndexed
private String bio;
```
MongoDB:
```jsx
db.pessoas.createIndex({
 bio:"text"
})
```
---
# Exemplo
Documento:
```json
{
 "bio":
 "Desenvolvedor Java especialista em MongoDB"
}
```
Busca:
```jsx
db.pessoas.find({
 $text:{
    $search:"Java"
 }
})
```
Resultado:
Documento encontrado.
---
# Tokenização
O MongoDB quebra o texto em tokens.
Texto:
```
Desenvolvedor Java Backend
```
vira:
```
desenvolvedor
java
backend
```
Cada palavra pode ser pesquisada.
---
# Stopwords
São palavras comuns ignoradas.
Exemplo:
```
a
o
de
the
and
```
Essas palavras possuem pouco valor de busca.
---
# Stemming
Permite relacionar palavras semelhantes.
Exemplo:
```
develop
developer
development
```
Podem ser relacionadas.
---
# Busca com múltiplos termos
Consulta:
```jsx
{
 $text:{
   $search:"java mongodb"
 }
}
```
Por padrão:
```
OR
```
Resultado:
Documentos contendo:
```
java
```
ou
```
mongodb
```
---
# Frase exata
Consulta:
```jsx
{
 $text:{
   $search:"\"java mongodb\""
 }
}
```
Procura exatamente:
```
java mongodb
```
---
# Negação
Consulta:
```jsx
{
 $text:{
   $search:"java -python"
 }
}
```
Significa:
Encontrar:
```
java
```
Excluir:
```
python
```
---
# Limitação importante
Uma collection possui apenas:
```
1 Text Index
```
Porém:
```java
@TextIndexed
private String titulo;
@TextIndexed
private String descricao;
```
São combinados.
---
# Text Index vs Atlas Search
## Text Index
Características:
- built-in;
- simples;
- menor configuração.
Suporta:
- palavras;
- stemming;
- relevância básica.
---
## Atlas Search
Baseado no:
```
Apache Lucene
```
Possui:
- fuzzy search;
- autocomplete;
- ranking avançado;
- filtros complexos.
---
# Quando usar Text Index?
Bom para:
- busca simples;
- descrições;
- artigos;
- comentários.
Não ideal para:
- sistemas de busca complexos;
- e-commerce grande;
- autocomplete.