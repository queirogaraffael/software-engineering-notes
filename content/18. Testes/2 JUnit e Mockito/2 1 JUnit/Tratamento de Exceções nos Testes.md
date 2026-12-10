## Conceitos Importantes
- **Exceção vs. Falha**:
	- **Exceção**: É um erro que ocorre durante a execução do método, como tentar alugar um filme sem estoque.
	- **Falha**: É uma discrepância entre o resultado esperado e o resultado obtido. Em testes, uma falha pode indicar um bug ou uma condição não prevista.
- **Objetivo**:
    
	Garantir que métodos lancem as exceções corretas em cenários inválidos, como tentar alugar um filme sem estoque ou passar parâmetros nulos.
    
---
## Abordagens para Testar Exceções
### 1. Abordagem "Elegante" com Anotação @Test
Utilize o atributo `expected` da anotação `@Test` para indicar que uma exceção específica deve ser lançada. Essa forma é simples e direta, mas oferece menos controle sobre a mensagem da exceção.
```java
@Test(expected = FilmeSemEstoqueException.class)
public void testLocacao_filmeSemEstoque() throws Exception {
    // Cenário: Filme sem estoque
    LocacaoService service = new LocacaoService();
    Usuario usuario = new Usuario("Usuario 1");
    Filme filme = new Filme("Filme 2", 0, 4.0);
    // Ação: Tentativa de alugar o filme
    service.alugarFilme(usuario, filme);
}
```
---
### 2. Abordagem "Robusta" com Try/Catch e Assert.fail()
Essa abordagem permite maior controle sobre a verificação, possibilitando confirmar a mensagem da exceção e identificar exatamente qual parte do teste falhou.
```java
@Test
public void testLocacao_filmeSemEstoque_2() {
    // Cenário: Filme sem estoque
    LocacaoService service = new LocacaoService();
    Usuario usuario = new Usuario("Usuario 1");
    Filme filme = new Filme("Filme 2", 0, 4.0);
    // Ação e Verificação
    try {
        service.alugarFilme(usuario, filme);
        Assert.fail("Deveria ter lançado uma exceção");
    } catch (Exception e) {
        // Valida a mensagem de exceção
        assertThat(e.getMessage(), is("Filme sem estoque"));
    }
}
```
---
### 3. Abordagem "Robusta e Completa" com ExpectedException
A regra `ExpectedException` permite definir, de forma mais flexível, qual exceção e qual mensagem se espera que sejam lançadas durante a execução do teste. Essa abordagem oferece um controle mais refinado, especialmente quando se quer validar detalhes específicos da exceção.
```java
@Rule
public ExpectedException exception = ExpectedException.none();
@Test
public void testLocacao_filmeSemEstoque_3() throws Exception {
    // Cenário: Filme sem estoque
    LocacaoService service = new LocacaoService();
    Usuario usuario = new Usuario("Usuario 1");
    Filme filme = new Filme("Filme 2", 0, 4.0);
    // Configura a exceção esperada e a mensagem
    exception.expect(FilmeSemEstoqueException.class);
    exception.expectMessage("Filme sem estoque");
    // Ação: Deve lançar a exceção configurada
    service.alugarFilme(usuario, filme);
}
```
---
### Exemplo Completo: Vários Cenários de Exceções
[[Explicando @Rule no JUnit]]
```java
public class LocacaoServiceTest {
    // Permite a coleta de múltiplos erros em um único teste
    @Rule
    public ErrorCollector error = new ErrorCollector();
    // Permite especificar exceções esperadas com mensagens
    @Rule
    public ExpectedException exception = ExpectedException.none();
    @Test
    public void testeLocacao() throws Exception {
        // Cenário: Filme com estoque
        LocacaoService service = new LocacaoService();
        Usuario usuario = new Usuario("Usuario 1");
        Filme filme = new Filme("Filme 1", 1, 5.0);
        // Ação
        Locacao locacao = service.alugarFilme(usuario, filme);
        // Verificação: Várias assertivas com ErrorCollector
        error.checkThat(locacao.getValor(), is(equalTo(5.0)));
        error.checkThat(isMesmaData(locacao.getDataLocacao(), new Date()), is(true));
        error.checkThat(isMesmaData(locacao.getDataRetorno(), obterDataComDiferencaDias(1)), is(true));
    }
    @Test(expected = FilmeSemEstoqueException.class)
    public void testLocacao_filmeSemEstoque() throws Exception {
        // Cenário: Filme sem estoque
        LocacaoService service = new LocacaoService();
        Usuario usuario = new Usuario("Usuario 1");
        Filme filme = new Filme("Filme 2", 0, 4.0);
        // Ação: Deve lançar FilmeSemEstoqueException
        service.alugarFilme(usuario, filme);
    }
    @Test
    public void testLocacao_usuarioVazio() {
        // Cenário: Usuário nulo
        LocacaoService service = new LocacaoService();
        Filme filme = new Filme("Filme 2", 1, 4.0);
        // Ação e Verificação com try/catch
        try {
            service.alugarFilme(null, filme);
            Assert.fail("Deveria lançar exceção de usuário vazio");
        } catch (LocadoraException e) {
            assertThat(e.getMessage(), is("Usuario vazio"));
        }
    }
    @Test
    public void testLocacao_FilmeVazio() throws Exception {
        // Cenário: Filme nulo
        LocacaoService service = new LocacaoService();
        Usuario usuario = new Usuario("Usuario 1");
        // Configura a exceção esperada
        exception.expect(LocadoraException.class);
        exception.expectMessage("Filme vazio");
        // Ação: Deve lançar exceção de filme vazio
        service.alugarFilme(usuario, null);
    }
}
```
---
## Considerações Finais
- **Elegância e Robustez**:
    
	A escolha da abordagem depende do nível de controle que você deseja ter. A anotação `expected` é elegante e simples, enquanto o uso de `try/catch` e `ExpectedException` oferece robustez e detalhes mais precisos sobre a exceção.
    
- **Coleta de Erros**:
    
	O `ErrorCollector` permite que todas as assertivas sejam verificadas mesmo que uma falhe, garantindo um feedback mais completo dos erros durante o teste.
    
- **Foco na Exceção**:
    
	Em testes de exceção, o importante é garantir que o comportamento da aplicação, ao se deparar com condições inválidas, seja o esperado. Detalhar a mensagem da exceção pode facilitar o diagnóstico e a manutenção do código.
    
Essas práticas tornam seus testes mais elegantes, robustos e fáceis de manter, garantindo que o tratamento de exceções seja realizado de forma eficaz e clara.