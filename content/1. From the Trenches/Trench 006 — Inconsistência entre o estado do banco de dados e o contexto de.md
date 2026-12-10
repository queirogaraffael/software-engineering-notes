## **Problema**
Dois testes de integração falhavam de forma aparentemente inexplicável. Em ambos os casos, a operação era executada com sucesso: o serviço logava a conclusão, o banco de dados refletia a mudança e o endpoint retornava `204 No Content,`mas a asserção de pós-condição, que buscava a entidade atualizada direto no repositório, continuava lendo o valor antigo. O dado estava correto no banco, mas o que o teste enxergava não era.
**Contexto**
- Stack: Spring Boot, Spring Data JPA, JUnit, MockMvc, Hibernate
- `FuncionarioControllerTest.testDesligarFuncionarioSuccess` — verificava se o campo `ativo` do funcionário havia sido atualizado para `false`
- `PromocaoControllerTest.testDesativarPromocaoSuccess` — verificava se o campo `ativada` da promoção havia sido atualizado para `false`
- Ambos os testes faziam uma chamada HTTP via MockMvc e em seguida buscavam a entidade no repositório para confirmar o estado
## **O que tentei**
A primeira leitura dos logs apontava para um problema de visibilidade transacional: a operação completava, mas o teste parecia ler um estado anterior. A suspeita inicial foi de que o teste estivesse segurando uma referência stale do primeiro nível de cache do Hibernate, o que faria com que o `findById` retornasse o objeto já carregado em memória em vez de ir ao banco.
Investigando mais, o problema ficou claro. O Hibernate mantém um cache de primeiro nível — o contexto de persistência — durante a duração de uma sessão. Quando uma atualização é feita via query JPQL com `@Modifying`, o Hibernate executa o SQL diretamente no banco, mas não sincroniza esse resultado com os objetos que já estão carregados na memória da sessão atual. O `findById` subsequente, dentro do mesmo contexto, devolve o objeto em cache, que ainda carrega o valor antigo. O banco estava correto; a memória não estava.
## **Solução**
Os dois casos foram resolvidos de formas diferentes, levando em conta a complexidade de cada método.
No caso de `Promocao`, o método de serviço já utilizava uma query JPQL com `@Modifying` por conta da lógica adicional envolvida. A solução foi adicionar `clearAutomatically = true` e `flushAutomatically = true` à anotação, instruindo o Hibernate a limpar o contexto de persistência após a execução da query, garantindo que leituras posteriores fossem ao banco:
```java
@Modifying(clearAutomatically = true, flushAutomatically = true)
@Query("UPDATE Promocao p SET p.ativada = :ativada WHERE p.id = :idPromocao")
void alterarStatusPromocao(@Param("idPromocao") Long idPromocao,
                           @Param("ativada") boolean ativada);
```
No caso de `Funcionario`, o método era mais simples e não havia razão para manter a query JPQL. A solução foi substituir a abordagem por dirty checking do próprio JPA: carregar a entidade, chamar o setter e deixar o Hibernate detectar a mudança e persistir ao final da transação. Sem query direta ao banco, sem necessidade de sincronizar o contexto manualmente:
```java
@Transactional
public void desligarFuncionarioById(Long id) {
    Funcionario funcionario = funcionarioRepository.findById(id)
            .orElseThrow(() -> new ResourceNotFoundException(
                    "Funcionario com id " + id + " não encontrado"
            ));
    funcionario.setAtivo(false);
}
```
## **Lição**
`@Modifying` executa SQL diretamente no banco e contorna o ciclo de vida normal do Hibernate. Quando isso acontece, o contexto de persistência não sabe da mudança e continua servindo o estado anterior para qualquer leitura dentro da mesma sessão. `clearAutomatically = true` resolve isso limpando o contexto após a execução.
A escolha entre as duas abordagens não é técnica em primeiro lugar, é pragmática. Quando o método é simples, dirty checking é mais limpo e elimina o problema por completo. Quando o método já carrega complexidade suficiente, manter o `@Modifying` com os parâmetros corretos é uma decisão válida, desde que se tenha consciência do que acontece com o contexto de persistência ao tomar esse caminho.