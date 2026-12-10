## Conceito
O problema N+1 ocorre quando, ao iterar sobre uma lista de N entidades, o JPA dispara uma query adicional para cada entidade para carregar uma associação lazy. O resultado é 1 query para buscar os pais + N queries para buscar os filhos — totalizando N+1 queries ao banco.
## Por que acontece
O JPA não carrega associações `@OneToMany` automaticamente (FetchType padrão é LAZY). Os dados são carregados sob demanda: somente quando o código acessa a coleção é que o Hibernate dispara o SELECT. Se isso ocorre dentro de um loop sobre N entidades com uma sessão aberta, o resultado são N selects adicionais.
## Exemplo do problema
```java
@Entity
public class Author {
    @OneToMany(mappedBy = "author", fetch = FetchType.LAZY, cascade = CascadeType.ALL)
    private List<Book> books = new ArrayList<>();
}
```
```java
@Transactional(readOnly = true)
public void executeProblematicNPlusOne() {
    List<Author> authors = repository.findAllProblematic(); // 1 query
    for (Author author : authors) {
        int bookCount = author.getBooks().size(); // 1 query por autor
        log.info("Autor: {}, Livros: {}", author.getName(), bookCount);
    }
}
```
Com 5 autores: 1 query inicial + 5 queries de livros = **6 queries**. Com 1000 autores: **1001 queries**.
## Por que isso degrada performance
**Latência de rede** é o principal fator. Cada query representa uma viagem completa entre a aplicação e o banco de dados. Com 1001 viagens a 2ms cada, a operação leva pelo menos 2 segundos — mesmo que o banco seja rápido.
Além da latência:
- **Sobrecarga no banco**: cada query exige parse, compilação e geração de plano de execução. 1000 queries consomem CPU e memória do servidor do banco para toda a aplicação.
- **Esgotamento do connection pool**: o HikariCP geralmente mantém 10-20 conexões. Uma requisição segurando uma conexão por 1001 queries sequenciais bloqueia outras requisições, levando a timeouts.
## Solução com JOIN FETCH
```java
public interface AuthorRepository extends JpaRepository<Author, Long> {
    @Query("SELECT a FROM Author a")
    List<Author> findAllProblematic();
    @Query("SELECT a FROM Author a JOIN FETCH a.books")
    List<Author> findAllWithBooksOptimized();
}
```
```java
@Transactional(readOnly = true)
public void executeOptimizedJoinFetch() {
    List<Author> authors = repository.findAllWithBooksOptimized(); // 1 query com JOIN
    for (Author author : authors) {
        int bookCount = author.getBooks().size(); // dados já em memória, sem query
        log.info("Autor: {}, Livros: {}", author.getName(), bookCount);
    }
}
```
O `JOIN FETCH` força o Hibernate a trazer autores e livros em uma única query. Os dados já estão em memória ao iterar.
## Detalhe importante: @ManyToOne é EAGER por padrão
```java
@Entity
public class Book {
    // @ManyToOne é EAGER por padrão na JPA
    // Sem explicitar LAZY, toda busca de Book carrega Author automaticamente
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "author_id")
    private Author author;
}
```
Boa prática: sempre definir `fetch = FetchType.LAZY` em associações `@ManyToOne` para evitar carregamento desnecessário.
## Cuidado com JOIN FETCH e paginação
Usar `JOIN FETCH` de coleções com `Pageable` faz o Hibernate carregar todos os registros para memória e paginar na JVM. Com tabelas grandes, isso causa `OutOfMemoryError`. Nesse cenário, considere `@EntityGraph` ou queries separadas.