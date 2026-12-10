## Configurando e Limpando Recursos em Testes
### 1. Métodos com `@Before` e `@After`
Utilize as anotações `@Before` e `@After` para definir métodos que serão executados **antes** e **depois** de cada caso de teste, respectivamente.
Isso garante que cada teste seja executado em um ambiente limpo e independente.
### Exemplo:
```java
import org.junit.Before;
import org.junit.After;
import org.junit.Test;
import static org.junit.Assert.assertEquals;
public class ExemploTeste {
    private int valor;
    @Before
    public void setUp() {
        // Configuração executada antes de cada teste
        valor = 5;
        System.out.println("Antes de cada teste");
    }
    @After
    public void tearDown() {
        // Limpeza executada após cada teste
        valor = 0;
        System.out.println("Depois de cada teste");
    }
    @Test
    public void testeAdicao() {
        int resultado = valor + 5;
        assertEquals(10, resultado);
    }
    @Test
    public void testeSubtracao() {
        int resultado = valor - 3;
        assertEquals(2, resultado);
    }
}
```
**Explicação:**
- `**@Before**` **(**`**setUp**`**)**: Inicializa variáveis e configura o ambiente para cada teste.
- `**@After**` **(**`**tearDown**`**)**: Limpa ou reseta os recursos utilizados, garantindo que cada teste comece com o ambiente em estado conhecido.
---
### 2. Configuração para Membros Estáticos: `@BeforeClass` e `@AfterClass`
Quando há a necessidade de configurar recursos ou estados que são **compartilhados entre todos os testes** (por exemplo, conexões com banco de dados ou dados comuns imutáveis), use os métodos anotados com `@BeforeClass` e `@AfterClass`.
Esses métodos são executados uma única vez antes de todos os testes e após a execução de todos os testes, respectivamente.
### Exemplo:
```java
import org.junit.BeforeClass;
import org.junit.AfterClass;
import org.junit.Before;
import org.junit.After;
import org.junit.Test;
import static org.junit.Assert.assertEquals;
public class ExemploTesteEstatico {
    // Membro estático compartilhado entre todos os testes
    private static int valorEstatico;
    @BeforeClass
    public static void setUpClass() {
        // Configuração executada uma vez antes de todos os testes
        valorEstatico = 10;
        System.out.println("Antes de todos os testes");
    }
    @AfterClass
    public static void tearDownClass() {
        // Limpeza executada uma vez após todos os testes
        valorEstatico = 0;
        System.out.println("Depois de todos os testes");
    }
    @Before
    public void setUp() {
        System.out.println("Antes de cada teste");
    }
    @After
    public void tearDown() {
        System.out.println("Depois de cada teste");
    }
    @Test
    public void testeMultiplicacao() {
        int resultado = valorEstatico * 2;
        assertEquals(20, resultado);
    }
    @Test
    public void testeDivisao() {
        int resultado = valorEstatico / 2;
        assertEquals(5, resultado);
    }
}
```
**Explicação:**
- `**@BeforeClass**` **(**`**setUpClass**`**)**: Inicializa os recursos estáticos uma única vez para todos os testes.
- `**@AfterClass**` **(**`**tearDownClass**`**)**: Executa a limpeza dos recursos estáticos ao final da execução dos testes.
- O uso desses métodos é ideal para operações custosas ou para dados que não se alteram durante os testes, mantendo a eficiência e consistência da suíte de testes.
---
## Por Que Usar Membros Estáticos em Testes?
Membros estáticos em testes podem ser úteis para:
- **Configuração Compartilhada**:
    
	Configurações custosas ou demoradas (como iniciar um banco de dados embutido ou carregar um conjunto de dados imutável) que precisam ser feitas uma única vez.
    
- **Dados Comuns**:
    
	Dados que serão usados em vários testes sem alteração. Isso reduz a duplicação de código e aumenta a eficiência.
    
- **Mocking e Stubbing**:
    
	Preparar mocks ou stubs de serviços externos que são caros para inicializar e que serão compartilhados entre os testes.
    
**Exemplo Prático com Banco de Dados:**
```java
public class DatabaseTest {
    private static DatabaseConnection connection;
    @BeforeClass
    public static void setUpClass() {
        // Inicializa a conexão com o banco de dados uma única vez
        connection = DatabaseConnection.getInstance();
        connection.connect();
        System.out.println("Conexão com o banco de dados estabelecida");
    }
    @AfterClass
    public static void tearDownClass() {
        // Fecha a conexão com o banco de dados após a execução dos testes
        connection.disconnect();
        System.out.println("Conexão com o banco de dados fechada");
    }
    @Before
    public void setUp() {
        // Reseta o estado do banco de dados antes de cada teste
        connection.reset();
        System.out.println("Estado do banco de dados resetado");
    }
    @After
    public void tearDown() {
        System.out.println("Teste concluído");
    }
    @Test
    public void testInsert() {
        boolean result = connection.insert("data");
        assertEquals(true, result);
    }
    @Test
    public void testDelete() {
        boolean result = connection.delete("data");
        assertEquals(true, result);
    }
}
```
**Resumo:**
- **Eficiência**: Configurações dispendiosas são feitas apenas uma vez.
- **Consistência**: Dados compartilhados garantem um estado imutável e consistente durante os testes.
- **Organização**: Separa claramente a configuração global da configuração individual dos testes.
---
Essa abordagem com `@Before`, `@After`, `@BeforeClass` e `@AfterClass` torna seus testes mais organizados, eficientes e fáceis de manter, garantindo que cada teste seja executado em um ambiente bem configurado e isolado, enquanto recursos compartilhados são gerenciados de forma centralizada.