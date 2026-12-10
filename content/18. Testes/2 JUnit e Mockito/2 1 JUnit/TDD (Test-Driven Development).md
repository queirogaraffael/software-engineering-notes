O **Test-Driven Development (TDD)**, ou **Desenvolvimento Orientado a Testes**, é uma abordagem de desenvolvimento de software onde os testes automatizados são escritos **antes** da implementação do código de produção.
### **Ciclo do TDD**
O TDD segue um ciclo de três passos fundamentais:
1. **Escrever um teste**
	- Antes de implementar a funcionalidade, escreva um teste que inicialmente falhe.
	- Esse teste define o comportamento esperado da funcionalidade.
2. **Fazer o teste passar**
	- Escreva apenas o código necessário para passar no teste.
	- O foco é a funcionalidade mínima que faz o teste ser bem-sucedido.
3. **Refatorar o código**
	- Após o teste passar, melhore a estrutura e a legibilidade do código sem alterar seu comportamento.
	- Os testes garantem que a funcionalidade continua correta após a refatoração.
### **Benefícios do TDD**
- **Design incremental** → O código evolui de forma controlada e estruturada.
- **Código mais confiável** → Testes garantem que novas mudanças não quebrem funcionalidades existentes.
- **Facilidade de manutenção** → Código testado é mais fácil de modificar e melhorar no futuro.
---
## **Exemplo de Testes com TDD**
Aqui está um exemplo de testes unitários para uma **Calculadora**, seguindo o ciclo **teste → código → refatoração**:
```java
import org.junit.Assert;
import org.junit.Before;
import org.junit.Test;
public class CalculadoraTest {
    private Calculadora calc;
    @Before
    public void setup() {
        calc = new Calculadora();
    }
    @Test
    public void deveSomarDoisValores() {
        // Cenário
        int a = 5;
        int b = 3;
        // Ação
        int resultado = calc.somar(a, b);
        // Verificação
        Assert.assertEquals(8, resultado);
    }
    @Test
    public void deveSubtrairDoisValores() {
        // Cenário
        int a = 8;
        int b = 5;
        // Ação
        int resultado = calc.subtrair(a, b);
        // Verificação
        Assert.assertEquals(3, resultado);
    }
    @Test
    public void deveDividirDoisValores() throws NaoPodeDividirPorZeroException {
        // Cenário
        int a = 6;
        int b = 3;
        // Ação
        int resultado = calc.divide(a, b);
        // Verificação
        Assert.assertEquals(2, resultado);
    }
    @Test(expected = NaoPodeDividirPorZeroException.class)
    public void deveLancarExcecaoAoDividirPorZero() throws NaoPodeDividirPorZeroException {
        int a = 10;
        int b = 0;
        calc.divide(a, b);
    }
}
```
---
### **Resumo**
- O **TDD** orienta o desenvolvimento **com base em testes**, garantindo código confiável e de fácil manutenção.
- O ciclo **"Teste → Código → Refatoração"** promove um design limpo e eficiente.
- Testes automatizados evitam **regressões**, assegurando que funcionalidades existentes continuem funcionando após modificações.
Essa abordagem melhora a qualidade do código e reduz problemas futuros no desenvolvimento de software.