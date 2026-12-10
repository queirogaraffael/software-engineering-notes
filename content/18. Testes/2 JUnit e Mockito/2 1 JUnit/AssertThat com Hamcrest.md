O método `assertThat` do Hamcrest oferece uma maneira mais fluida e expressiva de escrever assertivas, tornando os testes mais legíveis e genéricos.
## **Vantagens do** `**assertThat**`
**Código mais legível** → Asserções mais descritivas e intuitivas.
**Mais flexível** → Pode combinar múltiplas condições em uma única asserção.
**Melhor feedback de erro** → As mensagens de falha são mais claras do que as do `assertEquals`.
## **Exemplo prático com Hamcrest**
```java
import static org.hamcrest.MatcherAssert.assertThat;
import static org.hamcrest.Matchers.*;
public class LocacaoServiceTest {
    @Test
    public void deveValidarLocacao() {
        // Cenário
        LocacaoService service = new LocacaoService();
        Usuario usuario = new Usuario("Usuario 1");
        Filme filme = new Filme("Filme 1", 2, 5.0);
        // Ação
        Locacao locacao = service.alugarFilme(usuario, filme);
        // Verificações
        assertThat(locacao.getValor(), is(equalTo(5.0))); // Verifica se o valor é exatamente 5.0
        assertThat(locacao.getValor(), is(not(6.0))); // Certifica que o valor não é 6.0
        assertThat(isMesmaData(locacao.getDataLocacao(), new Date()), is(true)); // Confirma que a data de locação é a atual
        assertThat(isMesmaData(locacao.getDataRetorno(), obterDataComDiferencaDias(1)), is(true)); // Verifica a data de retorno
    }
}
```
---
## **Principais Matchers do Hamcrest**
Aqui estão alguns dos `Matchers` mais úteis que você pode utilizar:
### **Comparação de valores**
- `equalTo(value)` → Verifica se o valor é exatamente igual.
- `not(value)` → Confirma que o valor não é o esperado.
- `greaterThan(value)` / `lessThan(value)` → Compara valores numéricos.
### **Trabalhando com Strings**
- `containsString("texto")` → Verifica se uma string contém determinado valor.
- `startsWith("prefixo")` → Confirma se a string começa com determinado texto.
- `endsWith("sufixo")` → Confirma se a string termina com determinado texto.
- `equalToIgnoringCase("Texto")` → Compara ignorando maiúsculas/minúsculas.
### **Verificação de Listas e Coleções**
- `hasItem(valor)` → Verifica se um elemento está na lista.
- `hasSize(n)` → Confirma o tamanho da coleção.
- `contains(valores...)` → Verifica se a lista contém exatamente os valores informados, na mesma ordem.
### **Verificando Nulidade**
- `nullValue()` → Verifica se o objeto é nulo.
- `notNullValue()` → Confirma que o objeto não é nulo.
---
### **Por que usar Hamcrest?**
O uso de `assertThat` com os `Matchers` do Hamcrest melhora a legibilidade dos testes e torna a depuração mais fácil, fornecendo mensagens de erro mais claras quando um teste falha.
Usar Hamcrest é uma excelente prática para escrever testes mais descritivos e compreensíveis, tornando o código de testes mais expressivo e manutenível.
[[O que é Hamcrest]]