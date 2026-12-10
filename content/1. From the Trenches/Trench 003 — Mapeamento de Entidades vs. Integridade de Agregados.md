### Problema
No início do projeto, eu utilizava mappers automáticos para converter `DTOs` de request diretamente em entidades. Isso funcionava bem enquanto o domínio era simples. Porém, conforme o sistema evoluiu e comecei a aplicar Domain-Driven Design (DDD), percebi um risco arquitetural: delegar a criação de agregados a mappers enfraquecia as garantias do domínio.
No caso do agregado `Purchase`, existem atributos que fazem parte de sua invariante de criação, especificamente `user` e `idempotencyKey`. Um `Purchase` simplesmente não deveria existir sem esses dados.
Quando a criação da entidade ficava implícita em um mapper (`DTO → Entity`), diferentes serviços poderiam instanciar o agregado de maneiras diferentes, dependendo da configuração do mapper ou dos campos presentes no DTO. Isso abria espaço para instâncias incompletas ou inconsistentes.
### Contexto
- Stack: Java, Spring Boot, JPA
- Arquitetura evoluindo para DDD com agregados ricos
- DTOs representam dados de transporte, não o estado completo do domínio
- Mappers automáticos copiavam campos, mas não garantiam invariantes de criação do agregado
O problema não era apenas técnico, era de modelagem do domínio. Se a criação do `Purchase` dependesse de um mapper, nada impediria que alguém instanciasse o objeto sem garantir os atributos fundamentais do domínio.
### O que tentei
Inicialmente mantive mappers bidirecionais:
- `DTO → Entity`
- `Entity → DTO`
E tentei complementar com validações após a criação da entidade.
Mas isso gerava dois problemas arquiteturais:
1. O objeto podia nascer em estado inválido
2. As regras de criação do agregado ficavam espalhadas pela aplicação
Na prática, o mapper estava burlando o ponto de controle do domínio.
### Solução
Removi o mapper de DTO → Entity e passei a exigir que o agregado fosse instanciado explicitamente, garantindo que os atributos obrigatórios sejam fornecidos no momento da criação.
O construtor do agregado agora define claramente os requisitos mínimos para que um `Purchase` exista:
```java
Purchase purchase = new Purchase(user, idempotencyKey);
```
Dessa forma:
- o agregado sempre nasce com seus dados fundamentais
- existe um único padrão de criação
- as invariantes do domínio são respeitadas desde o início
O DTO continua sendo usado como fonte de dados de entrada, mas a construção do agregado passa a ser responsabilidade da camada de aplicação, que coordena o domínio.
```java
Purchase purchase = new Purchase(user, idempotencyKey);
for (TicketItemDTO item : dto.getItems()) {
    SeatReservation reservation = seatReservationRepositoryJpa
        .findByIdAndUser(item.getReservationId(), user)
        .orElseThrow(() -> new ResourceNotFoundException(
            "Reserva não encontrada ou não pertence ao usuário"));
    if (reservation.getStatus() != ReservationStatus.RESERVED) {
        throw new ReservationCannotBeConsumedException(
            "Reserva inválida para consumo");
    }
    if (!reservation.getMovieSession().isAvailableForPurchase()) {
        throw new SessionNotAvailableForPurchaseException(
            "Movie Session: " + reservation.getMovieSession().getId()
            + " não está disponível para compra.");
    }
    BigDecimal price = ticketPricingContext
        .calculate(item.getTicketCategory(), reservation.getMovieSession());
    purchase.addTicket(reservation, item.getTicketCategory(), price);
    reservation.consume();
}
purchase.moveToStatus(PurchaseStatus.WAITING_PAYMENT);
Purchase saved = purchaseRepository.save(purchase);
eventPublisher.publishEvent(
    new PurchaseCreatedEvent(
        saved.getId(),
        user.getId(),
        saved.getTotalPrice(),
        saved.getPurchaseDate()
    )
);
return purchaseMapper.toResponseDTO(saved);
```
O mapper continua existindo apenas para saída (`Entity → ResponseDTO`), onde não há risco de violar invariantes do domínio.
### Lição
Agregados não devem ser criados automaticamente a partir de DTOs.
Quando o domínio cresce, permitir `DTO → Entity` mapping direto pode:
- enfraquecer as garantias do modelo
- permitir a criação de objetos incompletos
- espalhar regras de criação pela aplicação
Ao exigir que o agregado seja criado explicitamente com os dados obrigatórios, o domínio passa a garantir sua própria consistência.