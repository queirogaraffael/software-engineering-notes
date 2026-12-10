O gerenciamento de cache é crucial para o desempenho de qualquer aplicação. Em um sistema com Spring Boot, você pode controlar tanto o **cache do lado do cliente (via HTTP)** quanto o **cache do lado do servidor (no backend)**, e a melhor abordagem é fazer com que os dois trabalhem juntos.
---
### **Como Configurar o** `**Cache-Control**` **(Cache no Cliente)**
Configurar o header `Cache-Control` em cada método de um controller é uma opção, mas geralmente não é a mais eficiente. Para evitar a duplicação de código, Spring Boot oferece alternativas mais limpas e robustas.
### **1. Configuração por Método (Abordagem Manual)**
Essa é uma boa opção se você precisa de um comportamento de cache muito específico para apenas um ou dois endpoints, diferente de todos os outros.
```sql
import org.springframework.http.HttpHeaders;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
@RestController
public class MyController {
    @GetMapping("/dados-cacheaveis")
    public ResponseEntity<String> getDadosComCache() {
        HttpHeaders headers = new HttpHeaders();
        headers.add("Cache-Control", "public, max-age=3600");
        return ResponseEntity.ok().headers(headers).body("Dados que podem ser cacheados.");
    }
    
    @GetMapping("/dados-nao-cacheaveis")
    public ResponseEntity<String> getDadosSemCache() {
        HttpHeaders headers = new HttpHeaders();
        headers.add("Cache-Control", "no-store");
        return ResponseEntity.ok().headers(headers).body("Estes dados não podem ser cacheados.");
    }
}
```
- **Vantagem**: Oferece controle granular.
- **Desvantagem**: Repetitivo e propenso a erros em aplicações maiores.
### **2. Configuração Global com um Interceptor (Abordagem Recomendada)**
Para a maioria dos casos, a melhor prática é centralizar a lógica de cache em um único local. Um `Interceptor` adiciona o header `Cache-Control` a todas as respostas ou a um conjunto específico de URLs, evitando a repetição de código.
```sql
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.InterceptorRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
import org.springframework.web.servlet.handler.HandlerInterceptorAdapter;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;
@Configuration
public class WebConfig implements WebMvcConfigurer {
    @Override
    public void addInterceptors(InterceptorRegistry registry) {
        registry.addInterceptor(new CacheControlInterceptor());
    }
    private static class CacheControlInterceptor extends HandlerInterceptorAdapter {
        @Override
        public void postHandle(HttpServletRequest request, HttpServletResponse response, Object handler,
                               org.springframework.web.servlet.ModelAndView modelAndView) throws Exception {
            // Aplica o header a todas as requisições
            response.setHeader("Cache-Control", "no-cache, no-store, must-revalidate");
            response.setHeader("Pragma", "no-cache");
        }
    }
}
```
- **Vantagem**: Centraliza a lógica, tornando o código mais limpo e fácil de manter.
- **Desvantagem**: Menos flexível se você precisar de muitas configurações de cache diferentes.
---
### **Sincronizando os Caches: Backend e Frontend**
A estratégia mais poderosa é **sincronizar o tempo de expiração** do seu cache de backend com o header `Cache-Control` do cliente. O objetivo é simples: quando um dado expira no servidor, ele deve expirar ao mesmo tempo no navegador do cliente (ou em um CDN/proxy).
### **Como Funciona na Prática**
1. Um dado é armazenado no seu **cache de backend** (por exemplo, com a anotação `@Cacheable`) com um tempo de vida (TTL).
2. Quando uma requisição chega, o controlador consulta o serviço.
3. Ao montar a resposta HTTP, o controlador define o `max-age` do header `**Cache-Control**` para o **mesmo valor** do TTL do cache de backend.
4. Dessa forma, a validade do dado é a mesma nos dois lugares.
### **Exemplo em Spring Boot**
Para ilustrar essa comunicação, vamos usar uma constante que define o tempo de vida do cache para ambos.
**1. O Serviço de Dados (Cache no Backend)**
Defina uma constante com o tempo de vida do cache. Em um projeto real, esse valor viria de um arquivo de configuração.
```sql
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;
@Service
public class DataService {
    // Tempo de vida do cache em segundos
    public static final long CACHE_TTL_SECONDS = 3600; 
    @Cacheable("dados")
    public String buscarDadosPesados() {
        System.out.println("Buscando dados no banco de dados...");
        // Simula uma operação demorada
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
        }
        return "Dados complexos foram buscados!";
    }
}
```
**2. O Controlador (Cache-Control para o Cliente)**
No controlador, você acessa a constante para definir o header `Cache-Control`, garantindo que o tempo de cache do cliente seja o mesmo do backend.
```sql
import org.springframework.http.HttpHeaders;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
@RestController
public class DataController {
    
    private final DataService dataService;
    public DataController(DataService dataService) {
        this.dataService = dataService;
    }
    @GetMapping("/dados")
    public ResponseEntity<String> getDados() {
        // 1. Chama o serviço. A resposta será cacheada no backend.
        String dados = dataService.buscarDadosPesados();
        
        // 2. Cria o header Cache-Control, usando o mesmo tempo de vida do cache do backend.
        HttpHeaders headers = new HttpHeaders();
        headers.add("Cache-Control", "public, max-age=" + DataService.CACHE_TTL_SECONDS);
        // 3. Retorna a resposta com o header configurado.
        return ResponseEntity.ok().headers(headers).body(dados);
    }
}
```
Essa abordagem garante que, quando o dado expira no servidor, o navegador também o considere obsoleto, forçando uma nova requisição e garantindo a consistência dos dados. É uma das formas mais robustas e eficientes de gerenciar o cache entre o cliente e o servidor.