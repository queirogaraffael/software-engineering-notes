No JUnit, a anotação `@Ignore` e as Assumptions são recursos úteis para controle da execução de testes, permitindo ignorar ou condicionar a execução conforme necessário.
---
## @Ignore
A anotação `@Ignore` é utilizada para desativar testes temporariamente. Pode ser útil quando um teste está falhando devido a uma dependência externa ou ainda não foi totalmente implementado.
### Uso da anotação @Ignore
```java
import static org.junit.Assert.assertEquals;
import org.junit.Ignore;
import org.junit.Test;
public class TesteIgnorado {
    @Test
    @Ignore("Este teste está sendo ignorado temporariamente")
    public void testeIgnorado() {
        assertEquals(10, 5 + 5);
    }
}
```
**Explicação:**
- O JUnit não executará o teste anotado com `@Ignore`.
- Uma mensagem opcional pode ser fornecida para indicar o motivo da desativação.
---
## Assumptions
As Assumptions são verificações que determinam se um teste deve ser executado. Se a condição não for atendida, o teste será ignorado sem ser marcado como falha.
Isso é útil para cenários onde um teste só deve ser executado em determinadas condições, como um ambiente específico ou a presença de uma variável de sistema.
### Uso das Assumptions
```java
import static org.junit.jupiter.api.Assumptions.assumeTrue;
import static org.junit.jupiter.api.Assumptions.assumingThat;
import org.junit.jupiter.api.Test;
public class TesteComAssumptions {
    @Test
    void testeComAssumeTrue() {
        assumeTrue(System.getProperty("os.name").contains("Windows"), "Teste ignorado: Não está rodando no Windows");
        System.out.println("Este teste só roda no Windows.");
    }
    @Test
    void testeComAssumingThat() {
        String ambiente = System.getenv("TEST_ENV");
        assumingThat("PRODUCAO".equals(ambiente), () -> {
            System.out.println("Este bloco será executado apenas no ambiente de produção.");
        });
        System.out.println("Este código será executado independentemente do ambiente.");
    }
}
```
**Explicação:**
- `assumeTrue(condition)`: Se a condição for falsa, o teste será ignorado.
- `assumingThat(condition, executable)`: Se a condição for verdadeira, o bloco de código dentro da lambda será executado.
- Isso evita falhas desnecessárias ao rodar testes em ambientes inadequados.
---
## Conclusão
- `@Ignore` desativa completamente um teste.
- `assumeTrue` impede a execução de um teste caso uma condição não seja atendida.
- `assumingThat` permite executar parte do código condicionalmente.
Essas ferramentas ajudam a tornar os testes mais flexíveis e adaptáveis a diferentes cenários de execução.