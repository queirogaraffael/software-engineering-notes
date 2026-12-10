O `**ResponseEntity**` é um elemento fundamental no desenvolvimento de **APIs REST** com **Spring Boot**. Ele representa toda a resposta HTTP, incluindo o **corpo (body)**, os **cabeçalhos (headers)** e o **código de status HTTP**.
Usar os **métodos estáticos de fábrica** do `ResponseEntity` é a **melhor prática**, pois eles simplificam e limpam o código, removendo a necessidade de instanciar o objeto manualmente ou usar `status(HttpStatus).body(...)`.
## Por que usar Métodos Estáticos?
Eles servem como **atalhos (shortcuts)** para os códigos de status HTTP mais comuns, tornando o código mais **legível**, **direto** e **menos propenso a erros** de digitação de status numéricos.
|   |   |
|---|---|
|Vantagem|Descrição|
|**Legibilidade**|`ResponseEntity.noContent().build()` é muito mais claro que `ResponseEntity.status(204).build()`.|
|**Simplicidade**|Remove a necessidade de `new ResponseEntity(...)` ou `status(HttpStatus)`.|
|**Conveniência**|Alguns métodos (como `created()`) já facilitam a configuração de cabeçalhos importantes.|
---
## Métodos Estáticos Essenciais de `ResponseEntity`
Aqui estão os principais métodos estáticos que você usará no dia a dia, com seus códigos HTTP correspondentes e exemplos práticos.
|   |   |   |   |   |
|---|---|---|---|---|
|Método Estático|Código HTTP|Status|Uso Comum|Exemplo de Código|
|`**ok()**`|`200`|**OK**|Sucesso em `GET`, `PUT`, `POST` (em alguns casos).|`return ResponseEntity.ok(obj);`|
|`**created(URI location)**`|`201`|**Created**|Sucesso na criação de um novo recurso (`POST`). **Obrigatório** o `Location Header`.|`return ResponseEntity.created(uri).body(newResource);`|
|`**noContent()**`|`204`|**No Content**|Sucesso em `DELETE` ou `PUT` quando não há corpo de resposta.|`return ResponseEntity.noContent().build();`|
|`**badRequest()**`|`400`|**Bad Request**|O cliente enviou dados inválidos, incompletos ou malformados.|`return ResponseEntity.badRequest().body("Dados inválidos");`|
|`**notFound()**`|`404`|**Not Found**|O recurso solicitado não existe.|`return ResponseEntity.notFound().build();`|
### Exemplos Detalhados
### 1. `ok()` (200 OK)
Indica que a requisição foi bem-sucedida.
```sql
// 200 OK com o objeto 'user' no corpo da resposta
return ResponseEntity.ok(user);
// 200 OK sem corpo (útil, mas menos comum que com corpo)
return ResponseEntity.ok().build();
```
### 2. `created(URI location)` (201 Created)
Usado **após uma operação** `**POST**` **bem-sucedida** para informar que um novo recurso foi criado. É **crucial** que o cabeçalho `**Location**` seja definido com a URI (URL) do recurso recém-criado.
```sql
// 1. Cria a URI que aponta para o novo recurso
URI uri = URI.create("/produtos/" + novoProduto.getId());
// 2. Retorna 201, define o Location Header e inclui o objeto no corpo
return ResponseEntity.created(uri).body(novoProduto);
```
### 3. `noContent()` (204 No Content)
Ocorre quando a ação é bem-sucedida, mas a resposta **não tem corpo**. Ideal para a maioria dos `DELETE` e alguns `PUT`/`PATCH`.
```sql
// O recurso foi deletado com sucesso, mas não há nada para retornar no corpo.
return ResponseEntity.noContent().build();
```
### 4. `badRequest()` (400 Bad Request)
Usado quando há um **erro de validação** nos dados enviados pelo cliente.
```sql
// Erro de validação de campo
return ResponseEntity.badRequest().body("O campo 'nome' é obrigatório.");
```
### 5. `notFound()` (404 Not Found)
Indica que o recurso solicitado (ex: por ID) não foi encontrado no servidor.
```sql
// Se o serviço retorna null porque o ID não existe
if (objeto == null) {
    return ResponseEntity.notFound().build();
}
```
---
## O curinga: Método Não Estático `status(HttpStatus status)`
Quando você precisa retornar um código de status HTTP que **não possui um atalho estático** (como 403, 422, 500, etc.), use o método `**status()**`.
Ele recebe um `HttpStatus` (ou um código numérico) e permite encadear com `.body()` ou `.build()`.
### Exemplos
|   |   |   |   |
|---|---|---|---|
|Código HTTP|Status|Uso Comum|Exemplo de Código|
|`**403**`|**Forbidden**|Acesso negado (autenticado, mas não autorizado).|`return ResponseEntity.status(HttpStatus.FORBIDDEN).body("Acesso negado");`|
|`**422**`|**Unprocessable Entity**|Erro semântico (dados válidos, mas impossíveis de processar).|`return ResponseEntity.status(422).body("Entidade não processável");`|
|`**500**`|**Internal Server Error**|Erro inesperado do servidor.|`return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body(exception.getMessage());`|
### Comparação de sintaxe
|   |   |   |
|---|---|---|
|Abordagem|Exemplo para **201 Created**|Vantagem|
|**Método Estático**|`ResponseEntity.created(uri).body(newResource);`|**Claro**, específico e já configura o `Location Header`.|
|`**status(HttpStatus)**`|`ResponseEntity.status(HttpStatus.CREATED).body(newResource);`|Mais **flexível** para status incomuns.|
|**Construtor Manual**|`new ResponseEntity<>(newResource, HttpStatus.CREATED);`|Sintaxe **verbosa** e menos idiomática.|
---
## Resumo e Decisão
- **Sempre que possível, prefira os métodos estáticos** (`ok()`, `created()`, `noContent()`, `badRequest()`, `notFound()`). Eles são mais **limpos** e **legíveis**.
- Use o método `**status(HttpStatus)**` para códigos que não têm um atalho estático (`403`, `422`, `500`, etc.).