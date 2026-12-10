Aqui está o texto organizado e melhorado:
---
Quem trabalha com Spring Boot provavelmente já precisou criar uma consulta utilizando a anotação `@Query`. No entanto, o Spring Boot permite que essas consultas sejam geradas automaticamente com base no próprio nome do método. Abaixo, seguem alguns exemplos de consultas criadas pelo nome do método e seus equivalentes usando `@Query`.
**Nota Importante:** Embora os nomes das consultas nos exemplos sejam iguais, a nomenclatura só precisa seguir um padrão específico quando _não_ se utiliza `@Query`. Caso a anotação `@Query` seja usada, o nome do método pode ser qualquer um.
### 1. Buscar usuários cujo nome contém uma substring
**Pelo nome do método:**
```java
List<User> findByUsernameContaining(String username);
```
**Com** `**@Query**`**:**
```java
@Query("SELECT u FROM User u WHERE u.username LIKE %:username%")
List<User> findByUsernameContaining(@Param("username") String username);
```
### 2. Encontrar produtos com descrição semelhante a uma string dada
**Pelo nome do método:**
```java
List<Product> findByDescriptionLike(String description);
```
**Com** `**@Query**`**:**
```java
@Query("SELECT p FROM Product p WHERE p.description LIKE %:description%")
List<Product> findByDescriptionLike(@Param("description") String description);
```
### 3. Buscar empregados com um sobrenome específico em um departamento específico
**Pelo nome do método:**
```java
List<Employee> findByLastNameContainingAndDepartmentId(String lastName, Long departmentId);
```
**Com** `**@Query**`**:**
```java
@Query("SELECT e FROM Employee e WHERE e.lastName LIKE %:lastName% AND e.department.id = :departmentId")
List<Employee> findByLastNameContainingAndDepartmentId(@Param("lastName") String lastName, @Param("departmentId") Long departmentId);
```
### 4. Encontrar clientes cujo endereço contém uma palavra-chave
**Pelo nome do método:**
```java
List<Client> findByAddressContaining(String address);
```
**Com** `**@Query**`**:**
```java
@Query("SELECT c FROM Client c WHERE c.address LIKE %:address%")
List<Client> findByAddressContaining(@Param("address") String address);
```
### 5. Buscar artigos cujo título ou conteúdo contém uma palavra-chave
**Pelo nome do método:**
```java
List<Article> findByTitleContainingOrContentContaining(String title, String content);
```
**Com** `**@Query**`**:**
```java
@Query("SELECT a FROM Article a WHERE a.title LIKE %:title% OR a.content LIKE %:content%")
List<Article> findByTitleContainingOrContentContaining(@Param("title") String title, @Param("content") String content);
```
---
Este texto organiza e clarifica a diferença entre a criação de consultas pelo nome do método e o uso da anotação `@Query`, facilitando o entendimento e a aplicação em projetos Spring Boot.