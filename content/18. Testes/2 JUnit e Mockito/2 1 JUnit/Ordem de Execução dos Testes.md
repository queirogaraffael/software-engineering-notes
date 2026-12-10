Por padrão, o JUnit executa os métodos de teste de forma aleatória dentro de uma classe, garantindo que os testes sejam independentes e não dependam de uma ordem específica. Se os testes forem corretamente isolados, essa ordem aleatória não afetará o resultado.
No entanto, para casos específicos onde a ordem de execução é importante, é possível utilizar a anotação `@FixMethodOrder` para definir a sequência de execução dos testes.
### Exemplo com Ordem Ascendente (por nome do método)
```java
import org.junit.FixMethodOrder;
import org.junit.Test;
import org.junit.runners.MethodSorters;
import org.junit.Assert;
@FixMethodOrder(MethodSorters.NAME_ASCENDING)
public class OrdemTest {
    public static int contador = 0;
    @Test
    public void inicia() {
        contador = 1;
    }
    @Test
    public void verifica() {
        Assert.assertEquals(1, contador);
    }
}
```
**Explicação:**
- **Execução Aleatória**:
    
	Por padrão, o JUnit não garante uma ordem específica para a execução dos testes. Isso reforça a importância de escrever testes independentes.
    
- `**@FixMethodOrder(MethodSorters.NAME_ASCENDING)**`:
    
	Essa anotação força o JUnit a executar os métodos de teste em ordem ascendente baseada no nome dos métodos. No exemplo, o método `inicia()` será executado antes do método `verifica()`.
    
- **Cenário de Uso**:
    
	Embora seja recomendável que os testes sejam independentes, essa funcionalidade pode ser útil para testar cenários em que a ordem de execução influencia o estado, permitindo o controle para verificar comportamentos sequenciais.