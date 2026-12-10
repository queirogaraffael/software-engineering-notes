## 1. Por que configurar CORS no Spring?
Se você tem, por exemplo:
- **Frontend**: `http://localhost:3000` (React, Angular, etc.)
- **Backend**: `http://localhost:8080` (Spring Boot)
Quando o frontend tenta chamar a API (`fetch` ou `axios`), o navegador bloqueia porque são **origens diferentes**.
Aí entra o **CORS**, que você precisa liberar no backend.
---
## 2. Maneiras de habilitar CORS no Spring Boot
### a) Em nível de método (mais restrito)
Se você quiser liberar CORS só para um endpoint específico, pode usar a anotação `@CrossOrigin`:
```java
@RestController
@RequestMapping("/api")
public class ProdutoController {
    // Só esse endpoint permite chamadas do localhost:3000
    @CrossOrigin(origins = "http://localhost:3000")
    @GetMapping("/produtos")
    public List<Produto> listarProdutos() {
        // lógica...
        return List.of(new Produto("Pão", 2.5));
    }
}
```
- `origins`: define quais domínios podem acessar.
- Pode ser para permitir todos.
---
### b) Em nível de controlador (todos os métodos)
```java
@CrossOrigin(origins = "http://localhost:3000")
@RestController
@RequestMapping("/api/produtos")
public class ProdutoController {
    @GetMapping
    public List<Produto> listar() {
        return List.of(new Produto("Café", 5.0));
    }
    @PostMapping
    public Produto salvar(@RequestBody Produto produto) {
        return produto;
    }
}
```
---
### c) Configuração global (melhor prática)
Se você quer configurar **para toda a API**, pode criar uma classe de configuração:
```java
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.servlet.config.annotation.CorsRegistry;
import org.springframework.web.servlet.config.annotation.WebMvcConfigurer;
@Configuration
public class CorsConfig {
    @Bean
    public WebMvcConfigurer corsConfigurer() {
        return new WebMvcConfigurer() {
            @Override
            public void addCorsMappings(CorsRegistry registry) {
                registry.addMapping("/**") // todos os endpoints
                        .allowedOrigins("http://localhost:3000") // libera só o frontend
                        .allowedMethods("GET", "POST", "PUT", "DELETE", "OPTIONS") // métodos liberados
                        .allowedHeaders("*") // cabeçalhos permitidos
                        .allowCredentials(true); // permite enviar cookies/autenticação
            }
        };
    }
}
```
- `/**` → significa **todas as rotas**.
- `allowedOrigins("*")` → liberaria para qualquer domínio (não recomendado em produção).
---
## 3. Dica importante
- O CORS só **vale no navegador**.
- Se você usar `Postman`, `curl` ou outro backend chamando a API, **não precisa** de CORS.