Testes parametrizáveis são uma poderosa abordagem para executar o mesmo teste com diferentes conjuntos de dados, permitindo validar a funcionalidade de forma abrangente com múltiplos cenários. Essa técnica ajuda a evitar a duplicação de código e a garantir que a lógica seja testada de maneira consistente em várias condições.
---
## Abordagens em JUnit
### JUnit 4
No JUnit 4, utiliza-se a anotação `@RunWith(Parameterized.class)` para definir uma classe de teste que será executada com diferentes parâmetros. Veja o exemplo abaixo:
```java
import static org.junit.Assert.assertEquals;
import java.util.Arrays;
import java.util.Collection;
import org.junit.Test;
import org.junit.runner.RunWith;
import org.junit.runners.Parameterized;
@RunWith(Parameterized.class)
public class TesteParametrizado {
    @Parameterized.Parameters
    public static Collection<Object[]> dados() {
        return Arrays.asList(new Object[][] {
            { 1, 2, 3 },
            { 2, 3, 5 },
            { 3, 5, 8 }
        });
    }
    private int a;
    private int b;
    private int resultadoEsperado;
    public TesteParametrizado(int a, int b, int resultadoEsperado) {
        this.a = a;
        this.b = b;
        this.resultadoEsperado = resultadoEsperado;
    }
    @Test
    public void testSoma() {
        assertEquals(resultadoEsperado, a + b);
    }
}
```
**Explicação:**
- A anotação `@Parameterized.Parameters` fornece os dados para os testes, retornando uma coleção de arrays de objetos. Cada array representa um conjunto de parâmetros para o teste.
- O construtor da classe recebe os parâmetros, e o método de teste utiliza esses valores para realizar as asserções.
---
### JUnit 5
O JUnit 5 simplifica os testes parametrizados com a anotação `@ParameterizedTest` e diversos provedores de dados, como `@CsvSource`, `@ValueSource` e `@MethodSource`. No exemplo abaixo, utilizamos o `@CsvSource` para fornecer os dados:
```java
import static org.junit.jupiter.api.Assertions.assertEquals;
import org.junit.jupiter.params.ParameterizedTest;
import org.junit.jupiter.params.provider.CsvSource;
public class TesteParametrizado {
    @ParameterizedTest
    @CsvSource({
        "1, 2, 3",
        "2, 3, 5",
        "3, 5, 8"
    })
    void testSoma(int a, int b, int resultadoEsperado) {
        assertEquals(resultadoEsperado, a + b);
    }
}
```
**Explicação:**
- `@ParameterizedTest` indica que o método será executado várias vezes com diferentes conjuntos de dados.
- `@CsvSource` permite fornecer os dados diretamente no código em formato CSV, tornando o teste mais conciso e fácil de manter.
---
## Conclusão
Os testes parametrizáveis são uma excelente ferramenta para aumentar a cobertura dos testes e reduzir a repetição de código. Enquanto o JUnit 4 utiliza uma abordagem baseada em anotações e construtores, o JUnit 5 oferece uma sintaxe mais direta e flexível para parametrização dos testes.
Utilize essas técnicas para tornar seus testes mais robustos e eficientes, garantindo que sua aplicação seja testada com diversos cenários e dados de entrada.