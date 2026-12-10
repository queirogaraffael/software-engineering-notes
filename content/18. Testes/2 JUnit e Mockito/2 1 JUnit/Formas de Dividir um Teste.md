## Conceito Principal
- **Uma assertiva por teste**:
    
	Ter apenas uma assertiva por teste ajuda a identificar a origem do erro de forma mais rápida e precisa. Se várias assertivas forem utilizadas em um mesmo teste, o erro reportado pode não indicar claramente qual parte da lógica falhou.
    
## Estrutura Recomendada para Testes
Divida o teste em três partes principais:
1. **Cenário**
	- Definição e inicialização das variáveis e objetos necessários para o teste.
	- Exemplo: Instanciar serviços, criar objetos de domínio (como `Usuario` e `Filme`).
2. **Ação**
	- Invocação do método ou funcionalidade que se deseja testar.
	- Exemplo: Chamar o método `alugarFilme()`.
3. **Validação**
	- Coleta e verificação dos resultados produzidos pela ação, comparando-os com o resultado esperado.
	- Utilização de assertivas para confirmar que o comportamento está de acordo com o esperado.
## Exemplo Prático com `ErrorCollector`
O `ErrorCollector` é uma regra do JUnit que permite executar todas as assertivas mesmo se uma delas falhar, mostrando todos os erros ao final da execução do teste. Isso é útil para identificar múltiplas falhas em um único teste.
```java
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.*;
import org.junit.Rule;
import org.junit.Test;
import org.junit.rules.ErrorCollector;
public class LocacaoServiceTest {
    @Rule // Acrescenta regras para o teste, permitindo a verificação contínua das assertivas
    public ErrorCollector error = new ErrorCollector();
    @Test
    public void testeLocacao() {
        // Cenário: Inicializa os objetos e variáveis necessários
        LocacaoService service = new LocacaoService();
        Usuario usuario = new Usuario("Usuario 1");
        Filme filme = new Filme("Filme 1", 2, 5.0);
        // Ação: Invoca o método a ser testado
        Locacao locacao = service.alugarFilme(usuario, filme);
        // Validação: Verifica se os resultados estão de acordo com o esperado
        // Todas as assertivas serão avaliadas, mesmo se uma falhar
        error.checkThat(locacao.getValor(), is(equalTo(5.0)));
        error.checkThat(isMesmaData(locacao.getDataLocacao(), new Date()), is(true));
        error.checkThat(isMesmaData(locacao.getDataRetorno(), obterDataComDiferencaDias(1)), is(true));
    }
}
```
## Pontos Importantes
- **Clareza e Foco**:
    
	Cada parte do teste (cenário, ação e validação) deve estar claramente definida, facilitando a leitura e manutenção.
    
- **Assertiva Única por Teste**:
    
	Embora o uso do `ErrorCollector` permita múltiplas assertivas, é recomendado que, em testes simples, se opte por uma única assertiva para reduzir a ambiguidade na identificação de falhas.
    
- **Feedback Imediato**:
    
	Dividir o teste dessa forma torna mais fácil identificar qual parte específica (configuração, execução ou verificação) está causando um problema, agilizando a correção de bugs.