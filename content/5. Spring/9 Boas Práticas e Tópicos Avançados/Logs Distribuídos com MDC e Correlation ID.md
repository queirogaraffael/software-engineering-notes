## Conceito
O **MDC (Mapped Diagnostic Context)** é um recurso do Logback (e Log4j) que permite associar pares chave-valor à thread atual via `ThreadLocal`. Qualquer log emitido por aquela thread inclui automaticamente esses valores no output, sem necessidade de passá-los como parâmetro em cada método.
Aplicado a um servidor HTTP, isso permite que cada requisição receba um identificador único (Correlation ID) que aparece em todas as linhas de log geradas por aquela requisição — em qualquer camada da aplicação.
## O problema sem MDC
Em um servidor com múltiplas requisições concorrentes, os logs de threads diferentes se misturam no console:
```jsx
[Thread-1] Buscando usuário do banco
[Thread-2] Buscando usuário do banco
[Thread-1] Usuário encontrado
[Thread-2] Erro ao buscar usuário
```
Impossível determinar qual thread gerou o erro ou rastrear o caminho de uma requisição específica.
## Solução: Filter + MDC
```java
@Component
public class MdcFilter implements Filter {
    private static final String CORRELATION_ID_HEADER = "X-Correlation-ID";
    private static final String MDC_KEY = "correlationId";
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        HttpServletRequest httpRequest = (HttpServletRequest) request;
        String correlationId = httpRequest.getHeader(CORRELATION_ID_HEADER);
        if (correlationId == null || correlationId.isEmpty()) {
            correlationId = UUID.randomUUID().toString();
        }
        MDC.put(MDC_KEY, correlationId);
        try {
            chain.doFilter(request, response);
        } finally {
            MDC.clear(); // obrigatório — ver seção abaixo
        }
    }
}
```
**Fluxo:**
1. A requisição chega. O filter lê o header `X-Correlation-ID` (para sistemas com gateway que já geram o ID) ou gera um UUID novo.
2. O ID é armazenado no MDC da thread atual.
3. A requisição segue para Controllers e Services. Todos os logs emitidos nessa thread carregam o ID automaticamente.
4. No bloco `finally`, o MDC é limpo.
## Por que o MDC.clear() no finally é obrigatório
O Tomcat usa um **pool de threads**. As threads não morrem ao final de uma requisição — elas retornam ao pool e são reutilizadas. Se o MDC não for limpo, a próxima requisição que reutilizar aquela thread herdará o `correlationId` da requisição anterior, corrompendo o rastreamento.
O bloco `finally` garante a limpeza mesmo se uma exceção for lançada durante o processamento.
## Propagação automática sem poluição de assinatura
```java
@Service
public class WorkerService {
    public void executeDeepBusinessLogic() {
        // Nenhum correlationId foi recebido como parâmetro
        // O Logback busca no MDC da thread automaticamente
        log.info("Executando regra de negócio em camada profunda.");
        log.info("O correlationId aparecerá nesta linha sem nenhum esforço adicional.");
    }
}
```
## Configuração do Logback
```xml
<configuration>
    <appender name="CONSOLE" class="ch.qos.logback.core.ConsoleAppender">
        <encoder>
            <pattern>%d{yyyy-MM-dd HH:mm:ss} [%thread] %-5level %logger{36} - [%X{correlationId}] - %msg%n</pattern>
        </encoder>
    </appender>
    <root level="INFO">
        <appender-ref ref="CONSOLE" />
    </root>
</configuration>
```
`%X{correlationId}` instrui o Logback a buscar a chave `correlationId` no MDC da thread. Se a chave não existir, o campo fica vazio.
## Resultado com MDC ativo
```jsx
2026-06-02 18:38:01 [exec-1] INFO  MdcFilter     - [a1b2c3d4] - Iniciando requisição POST /api/compras
2026-06-02 18:38:01 [exec-2] INFO  MdcFilter     - [e5f6g7h8] - Iniciando requisição GET /api/autores
2026-06-02 18:38:01 [exec-1] INFO  CompraService - [a1b2c3d4] - Verificando estoque do livro ID: 42
2026-06-02 18:38:02 [exec-2] INFO  AuthorService - [e5f6g7h8] - Buscando lista de autores no banco
2026-06-02 18:38:02 [exec-1] ERROR CompraService - [a1b2c3d4] - Erro ao processar pagamento: Saldo insuficiente
2026-06-02 18:38:02 [exec-2] INFO  AuthorService - [e5f6g7h8] - Retornados 15 autores com sucesso
```
Filtrando por `a1b2c3d4` (via `grep` ou ferramentas como Kibana, Grafana Loki, Datadog), você obtém apenas o rastro completo daquela requisição, isolado das demais.