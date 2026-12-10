## **Decisão**
Desacoplar o envio de e-mail do fluxo principal de compra utilizando `@TransactionalEventListener` com `@Async`, publicando um evento após o commit da transação de compra em vez de chamar o serviço de e-mail diretamente dentro do fluxo.
## **Contexto**
- Stack: Spring Boot, Spring Events, JavaMailSender
- O fluxo de compra é a operação mais crítica do sistema: envolve reserva de assentos, cálculo de preço, persistência e transição de status
- O envio de e-mail é uma notificação secundária, sem impacto direto na validade da compra
- A infraestrutura de e-mail é externa e sujeita a falhas independentes da aplicação
- A decisão precisava ser tomada porque o acoplamento síncrono entre compra e e-mail introduzia dois riscos concretos: latência adicionada ao tempo de resposta da compra e possibilidade de uma falha no envio de e-mail impedir a efetivação da compra
## **Opções Consideradas**
**Opção 1 — Chamada síncrona direta ao serviço de e-mail dentro do fluxo de compra**
Era a implementação inicial. O serviço de e-mail era invocado diretamente dentro do método de compra, dentro da mesma transação. Qualquer falha na infraestrutura de e-mail propagava uma exceção que podia reverter a transação inteira, colocando a compra refém de um serviço secundário. Descartada por introduzir acoplamento inaceitável entre o fluxo principal e uma dependência de infraestrutura externa.
**Opção 2 — Processamento de e-mail via fila de mensagens com consumidor dedicado**
Resolveria o desacoplamento de forma robusta, com garantias de entrega e retry nativos. Descartada por introduzir complexidade operacional desproporcional ao problema: criar consumidores, gerenciar conexões com broker e lidar com dead-letter queues para um caso de notificação secundária não justificava o custo nesse momento.
**Opção 3 — Publicação de evento com** `**@TransactionalEventListener**` **e processamento assíncrono com** `**@Async**`
Desacopla o envio de e-mail do fluxo de compra sem introduzir infraestrutura adicional. O evento é publicado após o commit da transação de compra, garantindo que o e-mail só seja processado quando a compra já está persistida. O processamento assíncrono evita que o tempo de resposta da compra seja afetado. Falhas no envio são tratadas localmente no listener, sem propagar para o fluxo principal.
## **Decision Made**
A Opção 3 foi escolhida. O fluxo de compra publica um `PurchaseCreatedEvent` após persistir a compra. Um listener dedicado, anotado com `@TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)` e `@Async`, processa o evento em thread separada após o commit, busca os dados do usuário via projeção e delega o envio ao serviço de e-mail. Falhas são capturadas e logadas sem propagar exceção, preservando a integridade do fluxo principal.
## **Trade-offs**
Ganhos:
- O fluxo de compra não é afetado por falhas na infraestrutura de e-mail
- O tempo de resposta da compra não carrega a latência do envio de e-mail
- O listener tem responsabilidade única e pode ser alterado ou removido sem tocar no fluxo de compra
- Sem dependência de infraestrutura adicional
Sacrifícios:
- Não há garantia de entrega do e-mail: se a aplicação cair entre o commit e o processamento do evento, o e-mail é perdido sem possibilidade de retry automático (==isso pode ser e está sendo contornado com outras abordagens mais simples)==
- Falhas de envio são apenas logadas, sem mecanismo de reprocessamento. ==(Aqui também)==
- O modelo de eventos do Spring não oferece as garantias de durabilidade que uma fila de mensagens ofereceria
## Resultado
A solução resolveu o problema imediato com complexidade proporcional ao contexto atual do projeto. O fluxo de compra ficou isolado da infraestrutura de e-mail e o tempo de resposta não foi impactado. As limitações de durabilidade são conhecidas e aceitas para o momento, com a consciência de que uma fila de mensagens seria o caminho natural caso requisitos de garantia de entrega se tornassem necessários.