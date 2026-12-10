## Componentes Principais
### 1. **TestRunner**
- **O que faz**:  
	Motor de execução de testes. Controla:  
	- Ordem de execução dos testes  
	- Gestão de lifecycle (`@Before`, `@After`)  
	- Coleta de resultados
- **Exemplo Prático**:
    
	```java
	public static void main(String[] args) {
	    JUnitCore.runClasses(MinhaClasseDeTeste.class);
	}
	```
    
### 2. **TestFixture**
- **Para que serve**:  
	Ambiente controlado para testes. Usado para:  
	- Inicializar recursos (DB, arquivos)  
	- Fazer cleanup após testes
- **Anotações Chave**:
    
	```java
	@BeforeAll // Setup inicial (uma vez)
	@BeforeEach // Antes de cada teste
	@AfterEach // Após cada teste
	@AfterAll // Cleanup final
	```
    
### 3. **TestSuite**
- **Vantagens**:  
	• Agrupar testes relacionados  
	• Executar múltiplas classes em sequência
- **Como implementar (JUnit 5)**:
    
	```java
	@Suite
	@SelectClasses({TesteLogin.class, TesteCadastro.class})
	public class SuitePrincipal { }
	```
    
### 4. **Result Reporting**
- **Formatos comuns**:  
	• XML (CI/CD integration)  
	• HTML (para visualização humana)
- **Ferramentas**:  
	Maven Surefire Plugin, Gradle Report Plugins
---
## Configuração Básica
### Dependências (Maven):
```xml
<dependency>
    <groupId>org.junit.jupiter</groupId>
    <artifactId>junit-jupiter</artifactId>
    <version>5.9.2</version>
    <scope>test</scope>
</dependency>
```
### Anotações Essenciais:
```java
@Test // Marca um método como teste
@Disabled // Ignora o teste
@DisplayName("Nome amigável") // Personaliza o nome
```
---
## Boas Práticas
### Nomenclatura de Testes:
```java
@Test
@DisplayName("deveLancarExcecaoQuandoEmailInvalido")
void testEmailInvalido() { ... }
```
### Execução Seletiva:
- **IDEs**: Clique direito no método/classe para rodar testes específicos
- **Terminal**:
    
	```bash
	mvn test -Dtest=MinhaClasseDeTeste\#metodoEspecifico
	```
    
---
## Interface Visual (Metáfora do "Vidro")
- **Barra Verde**: Todos os testes passaram
- **Barra Vermelha**: Pelo menos 1 teste falhou
- **Detalhes**: Clicar em testes falhos mostra:  
	- Stacktrace completo  
	- Valores esperados vs. recebidos
---
## Dicas Pro
1. Use `Assertions.assertAll()` para múltiplas verificações
2. `@ParameterizedTest` para testes com dados variáveis
3. `@Tag` para criar categorias de testes
🔗 **Recursos Úteis**:
- [Documentação Oficial JUnit 5](https://junit.org/junit5/)
- [JUnit Samples no GitHub](https://github.com/junit-team/junit5-samples)
---