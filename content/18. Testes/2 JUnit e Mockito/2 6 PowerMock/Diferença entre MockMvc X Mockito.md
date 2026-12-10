Ao desenvolver aplicações Spring Boot, especialmente no contexto de testes, é comum encontrar as ferramentas Mockito e MockMvc, juntamente com anotações como `@WebMvcTest` e `@SpringBootTest`. Embora todas estejam relacionadas a testes, elas servem a propósitos distintos e operam em diferentes níveis de granularidade. Compreender suas diferenças é crucial para escrever testes eficazes e eficientes.
## Mockito: O Framework de Mocking Genérico
**Mockito** é um framework **genérico de mocking para Java**. Seu principal objetivo é permitir a criação de "test doubles" (objetos simulados) para dependências, a fim de isolar a unidade de código que está sendo testada.
- **Propósito:** Isolar a unidade de teste (classe, método) de suas dependências externas.
- **Nível de Teste:** Ideal para **testes unitários**. Você testa uma classe ou um método específico, garantindo que ele se comporte corretamente, independentemente de como suas dependências reais funcionem.
- **Como Funciona:** Você "mocka" objetos de dependência e define o comportamento esperado para os métodos desses mocks. Isso permite simular cenários específicos (ex: uma chamada de banco de dados que retorna um erro, um serviço externo que retorna um determinado valor) sem ter que interagir com as dependências reais.Java
    
	**Exemplo de uso:**
    
	```html
	import org.junit.jupiter.api.BeforeEach;
	import org.junit.jupiter.api.Test;
	import org.mockito.InjectMocks;
	import org.mockito.Mock;
	import org.mockito.MockitoAnnotations;
	
	import static org.junit.jupiter.api.Assertions.assertEquals;
	import static org.mockito.Mockito.when;
	
	// Suponha uma classe de serviço e um repositório
	public class MyService {
	    private MyRepository myRepository;
	
	    public MyService(MyRepository myRepository) {
	        this.myRepository = myRepository;
	    }
	
	    public String getData() {
	        return "Processed: " + myRepository.findData();
	    }
	}
	
	public interface MyRepository {
	    String findData();
	}
	
	// Teste usando Mockito
	public class MyServiceTest {
	
	    @Mock // Cria um mock de MyRepository
	    private MyRepository myRepository;
	
	    @InjectMocks // Injeta o mock no MyService
	    private MyService myService;
	
	    @BeforeEach
	    void setUp() {
	        MockitoAnnotations.openMocks(this); // Inicializa os mocks
	    }
	
	    @Test
	    void testGetData() {
	        // Define o comportamento do mock: quando findData() for chamado, retorne "Mocked Data"
	        when(myRepository.findData()).thenReturn("Mocked Data");
	
	        String result = myService.getData();
	
	        // Verifica se o serviço processou os dados mockados corretamente
	        assertEquals("Processed: Mocked Data", result);
	    }
	}
	```
    
## MockMvc: Testando a Camada Web do Spring MVC
**MockMvc** é parte do **Spring MVC Test Framework**. Ele é projetado especificamente para **testar a camada web (controladores) de aplicações Spring MVC** de forma eficaz, sem a necessidade de iniciar um servidor HTTP completo.
- **Propósito:** Simular requisições HTTP e testar o comportamento dos controladores Spring MVC.
- **Nível de Teste:** Ideal para **testes de integração da camada web**. Ele permite verificar se as rotas estão funcionando, se os parâmetros são mapeados corretamente, se as validações estão sendo aplicadas e se as respostas HTTP (status, headers, corpo) estão conforme o esperado.
- **Como Funciona:** O MockMvc simula o `DispatcherServlet` do Spring, permitindo que você "execute" requisições HTTP (GET, POST, PUT, DELETE, etc.) contra seus controladores. Você pode então realizar asserções sobre a resposta retornada. Ele é frequentemente usado em conjunto com Mockito para mockar as dependências internas do controlador (como serviços ou repositórios).
    
	**Exemplo de uso:**
    
````html
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;1
import org.springframework.boot.test.mock.mockito.MockBean;
import org.springframework.test.web.servlet.MockMvc;
import static org.hamcrest.Matchers.containsString;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.content;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
// Suponha um controlador Spring
@RestController
public class MyController {
    private final MyService myService;
    public MyController(MyService myService) {
        this.myService = myService;
    }
    @GetMapping("/hello")
    public String hello() {
        return "Hello from Controller! " + myService.getData();
    }
}
// Teste usando MockMvc e Mockito para a dependência
@WebMvcTest(MyController.class) // Configura o ambiente Spring MVC para testar MyController
public class MyControllerTest {
    @Autowired
    private MockMvc mockMvc; // Injetado pelo @WebMvcTest
    @MockBean // Cria um mock de MyService e o injeta no contexto Spring
    private MyService myService;
    @Test
    void testHelloEndpoint() throws Exception {
        // Define o comportamento do mock de serviço
        when(myService.getData()).thenReturn("Service Data");
        // Executa uma requisição GET para /hello
        mockMvc.perform(get("/hello"))
            .andExpect(status().isOk()) // Espera status HTTP 200 OK
            .andExpect(content().string(containsString("Hello from Controller! Service Data"))); // Espera conteúdo específico
    }
}
```
````
## Anotações Essenciais no Spring Boot para Testes
### `@WebMvcTest`
- **Propósito:** É uma anotação de teste especializada para **testar controladores Spring MVC**.
- **O que faz:**
	- **Auto-configura o MockMvc:** Automaticamente configura e injeta uma instância de `MockMvc` para você.
	- **Limita o contexto da aplicação:** Carrega apenas o mínimo necessário para testar a camada web (controladores, `@ControllerAdvice`, filtros web, etc.). Ele não carrega `@Service`, `@Repository`, `@Component` ou configurações completas do Spring Boot.
	- **Suporte a** `**@MockBean**`**:** Permite usar `@MockBean` para substituir quaisquer beans do seu contexto por mocks, isolando o controlador de suas dependências reais. Isso é fundamental para testes unitários ou de integração leve da camada web.
- **Quando usar:** Quando você quer testar apenas a lógica do seu controlador e suas interações com o Spring MVC, sem iniciar todo o contexto da aplicação. É mais rápido e leve que `@SpringBootTest`.
### `@SpringBootTest`
- **Propósito:** É uma anotação de teste que inicia um **contexto completo da aplicação Spring Boot**.
- **O que faz:**
	- **Carrega o contexto completo:** Inicia a aplicação Spring Boot inteira, incluindo todos os beans (serviços, repositórios, componentes, etc.), configurações de banco de dados e outras dependências.
	- **Pode iniciar um servidor web real:** Por padrão, ele usa um servidor embarcado (como Tomcat) em uma porta aleatória, a menos que especificado o contrário (ex: `webEnvironment = SpringBootTest.WebEnvironment.NONE`).
	- **Suporte a** `**@Autowired**` **para qualquer bean:** Você pode injetar qualquer bean da sua aplicação.
- **Quando usar:** Quando você precisa de um teste de integração de ponta a ponta que envolva várias camadas da sua aplicação (controlador, serviço, repositório, banco de dados). É mais lento, pois carrega mais recursos, mas oferece um teste mais realista do sistema como um todo.
    
	**Exemplo de uso (com MockMvc para teste web e contexto completo):**
    
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.context.SpringBootTest;2
import org.springframework.test.web.servlet.MockMvc;
import org.springframework.test.web.servlet.setup.MockMvcBuilders;
import org.springframework.web.context.WebApplicationContext;
````html
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
@SpringBootTest // Carrega o contexto completo da aplicação
class FullIntegrationTest {
    @Autowired
    private WebApplicationContext webApplicationContext; // Para configurar o MockMvc manualmente
    private MockMvc mockMvc;
    @BeforeEach
    void setUp() {
        mockMvc = MockMvcBuilders.webAppContextSetup(webApplicationContext).build();
    }
    @Test
    void testSomeEndpointWithFullContext() throws Exception {
        // Este teste pode interagir com serviços e repositórios reais se não forem mockados
        mockMvc.perform(get("/some-real-endpoint"))
            .andExpect(status().isOk());
    }
}
```
**Nota:** Ao usar `@SpringBootTest` para testar controladores, é comum injetar o `MockMvc` diretamente (se `webEnvironment` não for `NONE`) ou configurá-lo manualmente como no exemplo acima, usando `WebApplicationContext`. Para testes de integração pura de serviço/repositório, você nem precisaria do `MockMvc`.
````
## Conclusão
|   |   |   |   |   |
|---|---|---|---|---|
|**Característica**|**Mockito**|**MockMvc**|**@WebMvcTest**|**@SpringBootTest**|
|**Tipo**|Framework de mocking genérico|Framework de teste da camada web Spring MVC|Anotação de teste Spring Boot|Anotação de teste Spring Boot|
|**Nível de Teste**|Unidade (isolado)|Integração (camada web)|Integração (camada web com contexto limitado)|Integração (completo, ponta a ponta)|
|**Foco**|Isolamento de dependências|Simulação de requisições HTTP para controllers|Teste de controladores com contexto otimizado|Teste da aplicação inteira|
|**Velocidade**|Muito Rápido|Rápido (simula sem servidor)|Rápido (contexto parcial)|Mais Lento (contexto completo)|
|**Dependências**|Qualquer objeto Java|Controladores Spring MVC|Controladores Spring MVC|Todos os beans da aplicação|
|**Uso Comum**|Testar lógica de serviço/repositório|Testar endpoints REST, validações, fluxos web|Testar controladores isoladamente (com mocks)|Testar a aplicação end-to-end, subindo o contexto|
Em resumo, Mockito é sua ferramenta para criar mocks e stubs para isolar suas classes durante testes unitários. MockMvc é sua ferramenta para testar a camada web do Spring MVC de forma eficiente. `@WebMvcTest` é uma anotação que otimiza e configura o ambiente para usar MockMvc e testar controladores. `@SpringBootTest` é a anotação para carregar o contexto completo da aplicação e realizar testes de integração mais abrangentes. A escolha entre eles depende do que você precisa testar e do nível de isolamento desejado.