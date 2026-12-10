## **Decisão**
Reorganizar a estrutura de exceções do projeto separando exceções de domínio, de infraestrutura e globais em pacotes distintos, e introduzir classes abstratas intermediárias para criar uma hierarquia tipada que permita tratamento centralizado sem acoplar o domínio a preocupações de outras camadas.
## **Contexto**
- Stack: Spring Boot, Spring Web, `@ControllerAdvice`
- A arquitetura adotada é explicitamente em camadas: domain, infrastructure, shared
- O projeto cresceu ao ponto em que exceções de domínio, de infraestrutura e de serviços externos conviviam no mesmo pacote `shared.exception`, tornando difícil identificar a origem e a responsabilidade de cada exceção
- A ausência de hierarquia tipada obrigava o `GlobalExceptionHandler` a tratar cada exceção individualmente, sem possibilidade de captura por categoria
- A decisão surgiu de forma incremental conforme o projeto crescia, não foi planejada desde o início
## **Opções Consideradas**
**Opção 1 — Manter todas as exceções em** `**shared.exception**`
Era a abordagem original. Funcionava para projetos pequenos, mas à medida que o número de exceções cresceu, o pacote passou a misturar exceções com origens e responsabilidades completamente diferentes. Dificultava a leitura do código e não refletia a separação de camadas que a arquitetura propunha. Descartada por comprometer a coesão da estrutura.
**Opção 2 — Separar exceções por camada sem hierarquia de herança**
Resolveria o problema de organização, mas o `GlobalExceptionHandler` continuaria precisando de um método `@ExceptionHandler` para cada tipo de exceção individualmente. Qualquer nova exceção adicionada exigiria uma entrada correspondente no handler. Descartada por não escalar bem e não eliminar o acoplamento entre o handler e cada tipo concreto de exceção.
**Opção 3 — Separar exceções por camada com hierarquia de classes abstratas intermediárias**
Combina separação estrutural com tipagem hierárquica. `DomainException` é a raiz abstrata de todas as exceções de domínio. Classes abstratas intermediárias como `ResourceNotFoundException` e `StateConflictException` representam categorias semânticas dentro do domínio. Exceções concretas como `PurchaseNotFoundException` estendem essas categorias e ficam nos pacotes de seus respectivos agregados. O `GlobalExceptionHandler` captura por categoria, não por tipo concreto, o que elimina a necessidade de registrar cada nova exceção individualmente.
## **Decision Made**
A Opção 3 foi escolhida. A estrutura resultante ficou organizada da seguinte forma:
`domain.exception` concentra a hierarquia de exceções de domínio: `DomainException` como raiz abstrata, e classes abstratas intermediárias como `ResourceNotFoundException`, `StateConflictException` e `ValidationException` como categorias semânticas. Exceções concretas como `PurchaseNotFoundException` ficam nos pacotes de seus próprios agregados, como `domain.purchase.exception`, estendendo a categoria correspondente.
Exceções de infraestrutura ficam próximas de sua origem: falhas da API do Mercado Pago em `infra.mercadopago`, exceções de banco de dados em `infra.exception`. O `GlobalExceptionHandler` e estruturas compartilhadas pela camada HTTP permanecem em `shared.exception`.
O `GlobalExceptionHandler` captura por categoria abstrata, mapeando cada uma para o status HTTP correspondente, sem conhecer os tipos concretos:
```java
@ExceptionHandler(ResourceNotFoundException.class)
public ResponseEntity<ApiErrorResponse> handleNotFound(ResourceNotFoundException ex, HttpServletRequest request) {
    return buildErrorResponse(ex.getMessage(), HttpStatus.NOT_FOUND, request);
}
```
## **Trade-offs**
Ganhos:
- Exceções de domínio não carregam nenhuma dependência de infraestrutura ou HTTP
- O `GlobalExceptionHandler` escala sem crescimento proporcional: novas exceções concretas não exigem novos métodos no handler, desde que se encaixem em uma categoria existente
- A hierarquia tipada padroniza as respostas de erro e evita vazamento de dados sensíveis, já que o handler controla o que é exposto na resposta
- A localização de cada exceção reflete sua responsabilidade: exceções de compra vivem em `domain.purchase.exception`, não em um pacote genérico compartilhado
Sacrifícios:
- A introdução de novas categorias semânticas requer a criação de uma nova classe abstrata intermediária e um novo método no handler
- A hierarquia exige que o desenvolvedor conheça a estrutura de herança para posicionar corretamente cada nova exceção
## Resultado
A reestruturação foi feita de forma incremental conforme o projeto crescia, o que significa que refletiu necessidades reais e não especulação antecipada. O resultado é uma estrutura que respeita os limites de camada, escala sem degradar a coesão e centraliza o tratamento de erros sem acoplar o domínio à camada HTTP.