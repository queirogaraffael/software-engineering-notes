Uma suíte de teste é uma forma de agrupar e executar múltiplas classes de teste em conjunto. Essa abordagem é especialmente útil para organizar testes relacionados, garantindo que todas as classes de teste de um determinado módulo ou funcionalidade sejam executadas em um único conjunto, facilitando a execução e manutenção dos testes.
---
## Abordagens em JUnit
### JUnit 4
No JUnit 4, a criação de uma suíte de teste é feita utilizando as anotações `@RunWith` e `@Suite.SuiteClasses`. Veja o exemplo:
```java
import org.junit.runner.RunWith;
import org.junit.runners.Suite;
@RunWith(Suite.class)
@Suite.SuiteClasses({
    TesteClasse1.class,
    TesteClasse2.class,
    TesteClasse3.class
})
public class SuiteDeTestes {
    // A classe permanece vazia. Sua função é apenas agrupar as classes de teste.
}
```
**Explicação:**
- `@RunWith(Suite.class)`: Informa que a execução da classe será feita por uma suíte.
- `@Suite.SuiteClasses`: Lista as classes de teste que serão executadas em conjunto.
- A classe `SuiteDeTestes` não necessita conter nenhum método, servindo apenas como contêiner para os testes.
---
### JUnit 5
O JUnit 5 oferece suporte a suítes de teste através da JUnit Platform. Utilizando a anotação `@Suite` em conjunto com outras anotações de seleção, é possível definir uma suíte de teste de forma mais flexível. Veja o exemplo:
```java
import org.junit.platform.suite.api.SelectClasses;
import org.junit.platform.suite.api.Suite;
@Suite
@SelectClasses({
    TesteClasse1.class,
    TesteClasse2.class,
    TesteClasse3.class
})
public class SuiteDeTestes {
    // Assim como no JUnit 4, essa classe serve apenas para agrupar os testes.
}
```
**Explicação:**
- `@Suite`: Indica que a classe é uma suíte de teste.
- `@SelectClasses`: Especifica as classes de teste que farão parte da suíte.
- O JUnit 5 também oferece outras anotações, como `@SelectPackages`, permitindo selecionar todos os testes dentro de um pacote específico.
---
## Conclusão
- **Organização:** A suíte de teste agrupa diversos testes, facilitando a execução e gerenciamento dos testes de um projeto.
- **JUnit 4:** Utiliza `@RunWith(Suite.class)` e `@Suite.SuiteClasses` para definir a suíte.
- **JUnit 5:** Utiliza `@Suite` junto com `@SelectClasses` ou `@SelectPackages`, oferecendo maior flexibilidade na seleção dos testes.
Utilize essas técnicas para estruturar e executar seus testes de forma mais organizada, garantindo uma execução eficiente e abrangente de todos os cenários desejados.