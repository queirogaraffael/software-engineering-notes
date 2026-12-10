Em testes unitários, as assertivas são usadas para validar se uma determinada condição é verdadeira, ligando expressões lógicas aos resultados esperados. A seguir, veja um exemplo prático que demonstra o uso de diversas assertivas:
```java
public class AssertTest {
    @Test
    public void testAssertivas() {
        // Assertivas booleanas
        Assert.assertTrue("A expressão deveria ser verdadeira", true);
        Assert.assertFalse("A expressão deveria ser falsa", false);
        // Comparação de valores inteiros e mensagens customizadas
        Assert.assertEquals("Erro de comparação: valores diferentes", 1, 1);
        // Comparação de valores decimais com delta (precisão)
        Assert.assertEquals("Comparação com delta falhou", 0.51234, 0.512, 0.001);
        Assert.assertEquals("Comparação com delta usando Math.PI", Math.PI, 3.14, 0.01);
        // Comparação de tipos primitivos e objetos
        int i = 5;
        Integer i2 = 5;
        // Utilizando boxing e unboxing para comparar valores
        Assert.assertEquals("Inteiros com boxing não são iguais", Integer.valueOf(i), i2);
        Assert.assertEquals("Comparação após unboxing falhou", i, i2.intValue());
        // Comparação de Strings
        Assert.assertEquals("As strings devem ser iguais", "bola", "bola");
        Assert.assertNotEquals("As strings não devem ser iguais", "bola", "casa");
        Assert.assertTrue("As strings devem ser iguais ignorando case", "bola".equalsIgnoreCase("Bola"));
        Assert.assertTrue("A string não inicia com o prefixo esperado", "bola".startsWith("bo"));
        // Comparação de objetos customizados
        Usuario u1 = new Usuario("Usuario 1");
        Usuario u2 = new Usuario("Usuario 1");
        Usuario u3 = null;
        // Para que a comparação funcione corretamente, o método equals deve ser implementado na classe Usuario
        Assert.assertEquals("Os usuários deveriam ser iguais", u1, u2);
        // Verificação de referências (mesma instância)
        Assert.assertSame("Deve ser a mesma instância", u2, u2);
        Assert.assertNotSame("Não são a mesma instância", u1, u2);
        // Verificação de nulidade
        Assert.assertNull("O objeto deve ser nulo", u3);
        Assert.assertNotNull("O objeto não deve ser nulo", u2);
    }
}
```
---
## Principais Pontos
- **Assertivas Booleanas**:
    
	Utilizadas para validar condições que retornam `true` ou `false`.
    
- **Comparação de Valores**:
    
	`assertEquals` compara valores primitivos ou objetos. Ao comparar objetos, verifique se o método `equals` foi implementado corretamente.
    
- **Comparação com Delta**:
    
	Ao comparar valores decimais, é necessário definir um delta para tolerância de diferença, garantindo que pequenas variações não causem falhas no teste.
    
- **Comparação de Referência**:
    
	`assertSame` e `assertNotSame` verificam se duas referências apontam para o mesmo objeto na memória.
    
- **Nulidade**:
    
	`assertNull` e `assertNotNull` ajudam a validar se os objetos estão ou não instanciados.
    
Essas assertivas são fundamentais para garantir que o comportamento da aplicação esteja conforme o esperado durante a execução dos testes unitários com JUnit. Cada método de assertiva é uma ferramenta poderosa para detectar e diagnosticar erros no código.