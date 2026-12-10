Otimizar o desempenho de uma aplicação é crucial, e o cache é uma das ferramentas mais eficazes para isso. Existem duas estratégias principais: o **Cache-Control** (do lado do cliente) e o **Cache do Backend** (do lado do servidor).
---
### **1 - Cache-Control (HTTP / Frontend / Navegador)**
- **Onde atua**: No lado do cliente (navegador) e em intermediários como proxies e CDNs.
- **Como funciona**: É um _header_ HTTP que indica como, quando e por quanto tempo a resposta de um servidor pode ser armazenada em cache.
- **Diretivas Comuns**:
	- `no-cache`: O cliente precisa validar o recurso com o servidor antes de usá-lo, para garantir que não está obsoleto.
	- `no-store`: Nada deve ser armazenado em cache.
	- `max-age=3600`: O recurso pode ser armazenado por até 3600 segundos (1 hora) sem a necessidade de validação.
	- `public`: Pode ser cacheado por qualquer cache, incluindo caches compartilhados (proxies, CDNs).
	- `private`: Apenas o navegador do usuário pode armazenar o cache.
- **Objetivo**: Reduzir requisições desnecessárias ao servidor, melhorar o desempenho e acelerar o carregamento da página.
---
### **2 - Cache do Backend (Server-side cache)**
- **Onde atua**: No próprio servidor ou em uma camada intermediária (como Redis, Memcached ou um cache interno do framework).
- **Como funciona**: O servidor armazena dados ou respostas processadas para evitar recomputar consultas ou processamentos pesados a cada nova requisição.
- **Exemplos de uso**:
	- Cache de resultados de consultas SQL complexas.
	- Cache de templates HTML já renderizados.
	- Cache de respostas de APIs externas.
- **Objetivo**: Reduzir a carga no servidor, diminuir a latência e economizar recursos de processamento.
---
### **Resumindo a Diferença**
|   |   |   |
|---|---|---|
|Aspecto|Cache-Control (HTTP)|Cache do Backend|
|**Localização**|Navegador / CDN / proxies|Servidor / aplicação / banco de dados|
|**Controle**|Pelo _header_ HTTP|Pelo código do backend ou framework|
|**Propósito**|Evitar requisições desnecessárias|Evitar processamento ou consultas repetidas|
|**Exemplo Prático**|`Cache-Control: max-age=3600`|Armazenar resposta de uma consulta SQL em Redis|
---
### Exemplo de Configuração de Cache no Spring Boot
Para ilustrar, vamos criar um serviço simples que simula uma operação pesada e um controlador que usa esse serviço.
### **1. Cache no Backend (com** `**@EnableCaching**` **e** `**@Cacheable**`**)**
**Passo 1: Habilite o cache**
No arquivo `pom.xml`, adicione a dependência do Spring Boot Starter Cache:
```sql
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-cache</artifactId>
</dependency>
```
Em sua classe principal da aplicação, adicione a anotação `@EnableCaching` para ativar o gerenciamento de cache do Spring.
```sql
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.cache.annotation.EnableCaching;
@SpringBootApplication
@EnableCaching
public class DemoApplication {
    public static void main(String[] args) {
        SpringApplication.run(DemoApplication.class, args);
    }
}
```
**Passo 2: Crie um serviço com um método cacheável**
Crie um serviço que simule uma operação de busca demorada. A anotação `@Cacheable` fará com que o Spring armazene o resultado da primeira chamada para que chamadas subsequentes com o mesmo argumento retornem o valor do cache.
```sql
import org.springframework.cache.annotation.Cacheable;
import org.springframework.stereotype.Service;
@Service
public class DataService {
    @Cacheable("dados")
    public String buscarDadosPesados() {
        System.out.println("Buscando dados no banco de dados...");
        // Simula uma busca complexa, com latência de 2 segundos
        try {
            Thread.sleep(2000);
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
        return "Dados complexos foram buscados!";
    }
}
```
**Passo 3: Crie um controlador para acessar o serviço**
Crie um controlador para expor um endpoint que chama o serviço. A primeira requisição levará 2 segundos, mas a segunda e as seguintes (com o cache ativo) serão instantâneas.
```sql
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
@RestController
public class DataController {
    
    private final DataService dataService;
    public DataController(DataService dataService) {
        this.dataService = dataService;
    }
    @GetMapping("/dados")
    public String getDados() {
        return dataService.buscarDadosPesados();
    }
}
```
### **2. Cache-Control (para o lado do cliente)**
Você pode configurar o `Cache-Control` de forma global ou em um endpoint específico.
**Opção 1: Configuração global (recomendado)**
Crie uma classe de configuração para adicionar filtros que interceptem todas as respostas e adicionem o header.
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
            response.setHeader("Cache-Control", "no-cache, no-store, max-age=0, must-revalidate");
            response.setHeader("Pragma", "no-cache");
        }
    }
}
```
**Opção 2: Adicionar o header diretamente no controlador**
Você pode adicionar o header `Cache-Control` manualmente em um método de controlador.
```sql
import org.springframework.http.HttpHeaders;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;
@RestController
public class PageController {
    @GetMapping("/pagina-cache")
    public ResponseEntity<String> getPaginaCacheable() {
        HttpHeaders headers = new HttpHeaders();
        headers.add("Cache-Control", "public, max-age=3600"); // Cache de 1 hora
        return ResponseEntity.ok().headers(headers).body("Esta página pode ser cacheada!");
    }
}
```
Ambos os exemplos demonstram como você pode aplicar as estratégias de cache para otimizar o desempenho da sua aplicação Spring Boot, tanto no lado do servidor quanto no lado do cliente.