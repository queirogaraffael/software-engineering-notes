A classe `Criteria` do **Spring Data MongoDB** possui vários operadores que representam os operadores de consulta do MongoDB (`$eq`, `$gt`, `$in`, `$exists`, etc.).
Abaixo está um resumo completo dos principais operadores agrupados por categoria.
Import:
```java
import org.springframework.data.mongodb.core.query.Criteria;
```
---
# 1. Igualdade
## `is()`
Equivale ao operador MongoDB `$eq` (igualdade).
MongoDB:
```jsx
{
    nome: "Notebook"
}
```
Java:
```java
Criteria.where("nome").is("Notebook");
```
Exemplo boolean:
```java
Criteria.where("disponivel").is(true);
```
---
# 2. Comparação numérica
## `gt()` — Greater Than
Maior que (`$gt`)
MongoDB:
```jsx
{
    preco: {
        $gt: 1000
    }
}
```
Java:
```java
Criteria.where("preco").gt(1000);
```
---
## `gte()` — Greater Than or Equal
Maior ou igual (`$gte`)
```java
Criteria.where("preco").gte(1000);
```
MongoDB:
```jsx
{
    preco: {
        $gte: 1000
    }
}
```
---
## `lt()` — Less Than
Menor que (`$lt`)
```java
Criteria.where("preco").lt(1000);
```
---
## `lte()` — Less Than or Equal
Menor ou igual (`$lte`)
```java
Criteria.where("preco").lte(1000);
```
---
# 3. Operadores de existência
## `exists()`
Verifica se um campo existe (`$exists`).
MongoDB:
```jsx
{
    desconto: {
        $exists: true
    }
}
```
Java:
```java
Criteria.where("desconto").exists(true);
```
Remover documentos que possuem o campo:
```java
Criteria.where("desconto").exists(false);
```
---
## `type()`
Busca documentos pelo tipo BSON (`$type`).
Exemplo:
```java
Criteria.where("idade").type(16);
```
Alguns códigos BSON:
|Tipo|Código|
|---|---|
|Double|1|
|String|2|
|Object|3|
|Array|4|
|Boolean|8|
|Date|9|
|Int|16|
---
# 4. Arrays
## `in()`
Valor deve estar dentro de uma lista (`$in`).
MongoDB:
```jsx
{
    categoria: {
        $in: ["Livro", "Eletrônico"]
    }
}
```
Java:
```java
Criteria.where("categoria")
        .in("Livro", "Eletrônico");
```
---
## `nin()`
Valor não pode estar na lista (`$nin`).
```java
Criteria.where("categoria")
        .nin("Livro", "Eletrônico");
```
---
## `all()`
O array precisa conter todos os valores (`$all`).
MongoDB:
```jsx
{
    tags: {
        $all: ["java", "mongodb"]
    }
}
```
Java:
```java
Criteria.where("tags")
        .all("java", "mongodb");
```
---
## `size()`
Quantidade exata de elementos no array (`$size`).
MongoDB:
```jsx
{
    tags: {
        $size: 3
    }
}
```
Java:
```java
Criteria.where("tags")
        .size(3);
```
---
## `elemMatch()`
Procura elementos dentro de arrays de objetos (`$elemMatch`).
MongoDB:
```jsx
{
    notas: {
        $elemMatch: {
            materia: "Java",
            nota: {
                $gt: 8
            }
        }
    }
}
```
Java:
```java
Criteria.where("notas")
        .elemMatch(
            Criteria.where("materia")
                    .is("Java")
                    .and("nota")
                    .gt(8)
        );
```
---
# 5. Texto e regex
## `regex()`
Pesquisa usando expressão regular (`$regex`).
MongoDB:
```jsx
{
    nome: {
        $regex: "^Note"
    }
}
```
Java:
```java
Criteria.where("nome")
        .regex("^Note");
```
Com flags:
```java
Criteria.where("nome")
        .regex("notebook", "i");
```
`i` = ignorar maiúsculas/minúsculas.
---
## `not()`
Negação (`$not`).
Exemplo:
```java
Criteria.where("nome")
        .not()
        .regex("^A");
```
MongoDB:
```jsx
{
    nome: {
        $not: {
            $regex: "^A"
        }
    }
}
```
---
# 6. Operadores lógicos
## `and()`
Combina condições no mesmo documento.
MongoDB:
```jsx
{
    disponivel: true,
    preco: {
        $gt: 100
    }
}
```
Java:
```java
Criteria.where("disponivel")
        .is(true)
        .and("preco")
        .gt(100);
```
---
## `orOperator()`
Equivale ao `$or`.
MongoDB:
```jsx
{
    $or: [
        {
            categoria: "Livro"
        },
        {
            categoria: "Filme"
        }
    ]
}
```
Java:
```java
new Criteria()
    .orOperator(
        Criteria.where("categoria").is("Livro"),
        Criteria.where("categoria").is("Filme")
    );
```
---
## `andOperator()`
Equivale ao `$and`.
```java
new Criteria()
    .andOperator(
        Criteria.where("preco").gt(100),
        Criteria.where("disponivel").is(true)
    );
```
---
## `norOperator()`
Equivale ao `$nor`.
```java
new Criteria()
    .norOperator(
        Criteria.where("status").is("cancelado"),
        Criteria.where("status").is("bloqueado")
    );
```
---
# 7. Operadores geográficos
Usados com dados `GeoJSON`.
## `near()`
Busca pontos próximos.
```java
Criteria.where("localizacao")
        .near(point);
```
---
## `nearSphere()`
Distância considerando esfera terrestre.
```java
Criteria.where("localizacao")
        .nearSphere(point);
```
---
## `within()`
Dentro de uma área.
```java
Criteria.where("localizacao")
        .within(circle);
```
---
## `withinSphere()`
Dentro de uma esfera.
```java
Criteria.where("localizacao")
        .withinSphere(circle);
```
---
# 8. Operadores de objeto
## `byExample()`
Busca usando exemplo de objeto.
```java
ExampleMatcher matcher =
        ExampleMatcher.matching();
Criteria.byExample(produto);
```
---
# 9. Operadores especiais
## `matchingDocumentStructure()`
Usado com validação de schema MongoDB.
MongoDB:
```jsx
{
    $jsonSchema: {
        required: ["nome"]
    }
}
```
Java:
```java
Criteria.matchingDocumentStructure(schema);
```
---
# 10. Métodos auxiliares importantes
## `where()`
Inicia um critério.
```java
Criteria.where("nome");
```
---
## `and()`
Adiciona outro campo.
```java
Criteria.where("nome")
        .is("Mouse")
        .and("marca")
        .is("Logitech");
```
---
## `orOperator()`, `andOperator()`, `norOperator()`
Criam agrupamentos lógicos.
---
# Tabela de memorização para certificação
|MongoDB|Criteria Java|
|---|---|
|`$eq`|`.is()`|
|`$gt`|`.gt()`|
|`$gte`|`.gte()`|
|`$lt`|`.lt()`|
|`$lte`|`.lte()`|
|`$in`|`.in()`|
|`$nin`|`.nin()`|
|`$exists`|`.exists()`|
|`$regex`|`.regex()`|
|`$not`|`.not()`|
|`$all`|`.all()`|
|`$size`|`.size()`|
|`$elemMatch`|`.elemMatch()`|
|`$and`|`.andOperator()`|
|`$or`|`.orOperator()`|
|`$nor`|`.norOperator()`|
|`$type`|`.type()`|
Para a certificação MongoDB Developer, os mais importantes para decorar são:
```java
where()
is()
gt()
gte()
lt()
lte()
in()
nin()
exists()
regex()
elemMatch()
andOperator()
orOperator()
```
Esses cobrem a grande maioria das questões envolvendo `MongoTemplate` e `Criteria`.