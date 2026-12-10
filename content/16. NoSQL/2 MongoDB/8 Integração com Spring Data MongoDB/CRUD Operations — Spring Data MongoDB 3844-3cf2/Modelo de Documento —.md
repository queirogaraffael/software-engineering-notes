O documento `Produto` representa a entidade principal utilizada em todos os exemplos CRUD.
No MongoDB, os dados são armazenados como documentos BSON dentro de collections.
Classe utilizada:
```java
@Document(collection = "produtos")
public class Produto {
    @Id
    private String id;
    private String nome;
    private String categoria;
    private BigDecimal preco;
    private Integer estoque;
    private Boolean disponivel;
    private List<String> tags;
    private Instant criadoEm;
    private Instant atualizadoEm;
}
```
---
## Estrutura equivalente no MongoDB
Documento armazenado:
```json
{
  "_id": ObjectId("665abc123"),
  "nome": "Teclado Mecânico",
  "categoria": "Periféricos",
  "preco": 399.99,
  "estoque": 50,
  "disponivel": true,
  "tags": [
    "teclado",
    "mecânico",
    "gamer"
  ],
  "criadoEm": ISODate("2026-06-17T10:00:00Z"),
  "atualizadoEm": ISODate("2026-06-17T12:00:00Z")
}
```
---
# Mapeamento dos campos
|Java|MongoDB|Descrição|
|---|---|---|
|`@Id String id`|`_id`|Identificador único do documento|
|`nome`|`nome`|Nome do produto|
|`categoria`|`categoria`|Categoria do produto|
|`preco`|`preco`|Valor monetário|
|`estoque`|`estoque`|Quantidade disponível|
|`disponivel`|`disponivel`|Status do produto|
|`tags`|`tags`|Lista de características|
|`criadoEm`|`criadoEm`|Data de criação|
|`atualizadoEm`|`atualizadoEm`|Última alteração|
---
# Campo `_id`
Todo documento MongoDB possui obrigatoriamente um campo `_id`.
Características:
- Sempre possui índice único.
- Não pode ser removido.
- Garante identificação do documento.
Exemplo:
```json
{
  "_id": "produto-001"
}
```
ou
```json
{
  "_id": ObjectId("665abc123")
}
```
---
## Geração automática do ID
Quando o objeto Java não possui ID:
```java
Produto produto = Produto.builder()
        .nome("Mouse Gamer")
        .build();
repository.save(produto);
```
O MongoDB gera automaticamente:
```json
{
  "_id": ObjectId("...")
}
```
Após o `save`, o objeto Java recebe o valor:
```java
produto.getId();
```
---
## ID informado manualmente
Também é possível definir:
```java
Produto produto = Produto.builder()
        .id("produto-custom-001")
        .nome("Produto Customizado")
        .build();
```
Resultado:
```json
{
  "_id": "produto-custom-001"
}
```
Caso outro documento tente utilizar o mesmo `_id`:
```
DuplicateKeyException
```
---
# Collection
A annotation:
```java
@Document(collection = "produtos")
```
define:
```
Database
 └── produtos
      ├── documento 1
      ├── documento 2
      └── documento 3
```