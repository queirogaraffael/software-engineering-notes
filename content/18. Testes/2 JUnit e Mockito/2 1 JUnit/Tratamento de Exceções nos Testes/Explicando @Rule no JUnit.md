O JUnit oferece a anotação `@Rule` para permitir a aplicação de regras que modificam o comportamento dos testes. Entre essas regras, duas muito úteis são `ErrorCollector` e `ExpectedException`.
### 1. ErrorCollector
A classe `ErrorCollector` permite a coleta de múltiplos erros dentro de um único teste. Em testes tradicionais, o JUnit interrompe a execução assim que encontra a primeira asserção falha. Com `ErrorCollector`, é possível continuar executando o teste e registrar todas as falhas encontradas. Isso é útil para validar múltiplas condições sem precisar rodar o teste várias vezes.
**Exemplo de uso:**
```java
import static org.junit.Assert.*;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.ErrorCollector;
public class ErrorCollectorTest {
    @Rule
    public ErrorCollector error = new ErrorCollector();
    @Test
    public void testMultipleAssertions() {
        error.checkThat(2 + 2, org.hamcrest.CoreMatchers.is(5)); // Falha, mas continua
        error.checkThat("Hello", org.hamcrest.CoreMatchers.is("World")); // Falha, mas continua
        error.checkThat(10, org.hamcrest.CoreMatchers.lessThan(5)); // Falha, mas continua
    }
}
```
**Explicação:**
- Em um teste normal, a primeira falha interromperia a execução.
- Com `ErrorCollector`, todas as falhas são coletadas e exibidas ao final da execução do teste.
### 2. ExpectedException
A classe `ExpectedException` permite que um teste especifique exceções esperadas de forma mais detalhada, incluindo a mensagem da exceção. Isso é uma alternativa ao uso de `expected` na anotação `@Test`.
**Exemplo de uso:**
```java
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.ExpectedException;
public class ExpectedExceptionTest {
    @Rule
    public ExpectedException exception = ExpectedException.none();
    @Test
    public void testExpectedException() {
        exception.expect(IllegalArgumentException.class);
        exception.expectMessage("Número inválido");
        throw new IllegalArgumentException("Número inválido");
    }
}
```
**Explicação:**
- `exception.expect(IllegalArgumentException.class);` indica que o teste espera essa exceção específica.
- `exception.expectMessage("Número inválido");` verifica se a mensagem da exceção contém esse texto.
- Se a exceção não for lançada ou a mensagem não corresponder, o teste falhará.
Essas regras tornam os testes mais flexíveis e permitem um melhor controle sobre os erros e exceções que ocorrem durante a execução.