## **Decisão**
Incorporar práticas de Domain-Driven Design diretamente nas entidades de domínio, concentrando invariantes, validações e regras de negócio nas próprias entidades em vez de espalhá-las pela camada de serviço, mantendo a arquitetura de camadas existente.
## **Contexto**
- Stack: Spring Boot, JPA, arquitetura de camadas
- O projeto cresceu ao ponto em que regras de negócio relevantes estavam distribuídas pelos métodos de serviço, sem um lugar central que as representasse
- A ausência de encapsulamento nessas regras tornava a manutenção progressivamente mais custosa: lógicas similares precisavam ser reescritas a cada novo método de serviço que as demandasse
- A arquitetura de camadas foi mantida intencionalmente, pois é adequada ao escopo do projeto e introduzir um modelo de domínio completamente separado das anotações JPA adicionaria complexidade sem ganho proporcional
- A decisão foi tomada incrementalmente conforme o projeto crescia e os custos do modelo anterior se tornavam mais evidentes
## **Opções Consideradas**
**Opção 1 — Manter as regras de negócio na camada de serviço**
Era a abordagem original. Funcionava para operações simples, mas à medida que o número de métodos de serviço cresceu, regras similares começaram a ser reescritas em múltiplos lugares. Qualquer alteração em uma regra exigia rastrear todos os pontos onde ela havia sido replicada. Descartada por não escalar e por diluir a responsabilidade de representar o domínio.
**Opção 2 — Separar completamente o modelo de domínio das anotações JPA, adotando DDD estrutural completo**
Eliminaria o acoplamento entre o modelo de domínio e a infraestrutura de persistência. Descartada por introduzir complexidade estrutural desproporcional ao contexto do projeto, que já possui uma arquitetura de camadas funcional e adequada ao seu escopo.
**Opção 3 — Incorporar práticas DDD nas entidades existentes, mantendo a arquitetura de camadas**
Concentra invariantes, validações e comportamentos de negócio nas próprias entidades sem alterar a estrutura arquitetural. As entidades continuam sendo gerenciadas pelo JPA, mas passam a ser responsáveis por suas próprias regras, expondo métodos que representam operações de domínio em vez de apenas carregar dados.
## **Decisão tomada**
A Opção 3 foi escolhida e aplicada às entidades do projeto. As principais práticas adotadas foram:
Invariantes no construtor, garantindo que uma entidade nunca seja criada em estado inválido:
```java
public Purchase(User user, String idempotencyKey) {
    if (user == null)
        throw new UserRequiredException("Usuário é obrigatório.");
    if (idempotencyKey == null || idempotencyKey.isBlank())
        throw new IdempotencyKeyRequiredException("Chave de idempotência obrigatória.");
    this.user = user;
    this.idempotencyKey = idempotencyKey;
    this.purchaseDate = LocalDateTime.now();
    this.purchaseStatus = PurchaseStatus.CREATED;
}
```
Métodos de domínio que encapsulam regras de negócio e protegem o estado interno da entidade, como `addTicket`, que valida reserva, preço e status da compra antes de qualquer modificação, e `moveToStatus`, que delega a validação da transição à máquina de estados:
```java
public void addTicket(SeatReservation reservation, TicketCategory category, BigDecimal price) {
    if (purchaseStatus != PurchaseStatus.CREATED)
        throw new PurchaseModificationNotAllowedException("Compra não pode ser modificada.");
    if (reservation == null)
        throw new ReservationRequiredException("Reserva obrigatória.");
    if (reservation.isExpired())
        throw new ReservationExpiredException("Reserva expirada.");
    if (price == null || price.compareTo(BigDecimal.ZERO) <= 0)
        throw new InvalidTicketPriceException("Preço inválido.");
    Ticket ticket = new Ticket(reservation.getSeatNumber(), reservation.getMovieSession(), category, price, this);
    tickets.add(ticket);
    totalPrice = totalPrice.add(price);
}
```
Exceções lançadas pela própria entidade, semanticamente ligadas ao domínio e posicionadas no pacote correspondente ao agregado.
## **Trade-offs**
Ganhos:
- Regras de negócio têm um único lugar de definição, eliminando reescrita e reduzindo o risco de inconsistência entre métodos de serviço
- A camada de serviço fica mais enxuta e passa a orquestrar operações em vez de reimplementar regras
- O estado de uma entidade só pode ser modificado por caminhos explicitamente definidos por ela mesma, o que reduz a superfície de erros
- A leitura do código de domínio passa a refletir as operações reais do negócio
Sacrifícios:
- As entidades acumulam mais responsabilidade, o que exige disciplina para não transformar métodos de domínio em lógica de aplicação disfarçada
- O acoplamento entre modelo de domínio e JPA permanece, o que é uma limitação conhecida e aceita dado o contexto do projeto
## Resultado
A adoção foi incremental e orientada por necessidades reais observadas durante o crescimento do projeto. O resultado mais concreto foi a redução de duplicação de lógica na camada de serviço e um modelo de domínio que comunica as regras do negócio diretamente pelo código. A abordagem ainda está em evolução, com espaço para incorporar práticas adicionais conforme novas necessidades surgirem.