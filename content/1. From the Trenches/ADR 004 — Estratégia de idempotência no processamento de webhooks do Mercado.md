## **Decisão**
Garantir a idempotência no processamento de webhooks de pagamento por meio de três mecanismos combinados: descarte de eventos por versão desatualizada, validação de transições de status via máquina de estados e busca direta na API do Mercado Pago em vez de confiar nos dados do payload do webhook.
**Contexto**
- Stack: Spring Boot, Mercado Pago SDK, JPA
- O sistema recebe webhooks do Mercado Pago para atualizar o status de pagamentos associados a compras
- Webhooks podem chegar fora de ordem, duplicados ou com dados desatualizados, o que sem tratamento adequado pode gerar inconsistências nos dados de pagamento e nas compras associadas
- Inconsistências nesse contexto têm impacto direto: um pagamento aprovado que retorna para pendente, ou um pagamento cancelado que permanece como aprovado, gera prejuízo operacional e financeiro
- A solução foi construída incrementalmente conforme os riscos foram sendo identificados durante o desenvolvimento, e ainda está em evolução
## **Opções Consideradas**
**Opção 1 — Processar o webhook com os dados do payload diretamente, sem verificação adicional**
A abordagem mais simples. O payload do webhook contém o status do pagamento e seria suficiente para atualizar a entidade local. Descartada porque webhooks podem chegar fora de ordem e o payload de um evento antigo sobrescreveria um estado mais recente sem nenhuma proteção.
**Opção 2 — Usar apenas um campo de versão para descartar eventos desatualizados**
Reduziria o risco de eventos fora de ordem, mas não eliminaria o problema de receber um status já presente na entidade local e reprocessá-lo desnecessariamente. Também não protegia contra transições de status semanticamente inválidas. Descartada por ser insuficiente isoladamente.
**Opção 3 — Combinar verificação de versão, máquina de estados e busca direta na API externa**
Cada mecanismo atua em uma camada diferente do problema. A verificação de versão descarta eventos que chegaram fora de ordem antes de qualquer processamento. A máquina de estados impede transições semanticamente inválidas, como um pagamento aprovado retornando para pendente. A busca direta na API do Mercado Pago garante que os dados processados sejam sempre os mais recentes, independente do conteúdo do payload do webhook.
## **Decision Made**
A Opção 3 foi escolhida. Os três mecanismos atuam em sequência no processamento de cada webhook.
O campo `version` é recebido no payload do webhook e comparado com o valor armazenado na entidade local. Se a versão do evento for menor que a versão local, o evento é descartado e logado antes de qualquer outra operação:
```java
if (paymentLocal.isOutdatedVersion(event.getVersion())) {
    log.info("Evento desatualizado ignorado para o pagamento {}", purchaseId);
    return;
}
```
O status do pagamento é modelado como uma máquina de estados no enum `PaymentStatus`, com transições permitidas definidas explicitamente. Qualquer tentativa de transição inválida lança uma exceção antes de persistir:
```java
public boolean canTransitionTo(PaymentStatus next) {
    return next != null && allowedTransitions.contains(next);
}
```
O ID do pagamento recebido no webhook é usado exclusivamente para buscar os dados diretamente na API do Mercado Pago via `MercadoPagoPaymentService`. O payload do webhook não é confiado como fonte de dados, apenas como gatilho. Isso garante que o status processado sempre reflita o estado mais recente disponível na fonte:
```java
public ExternalPaymentSnapshot getPayment(Long paymentId) {
    Payment payment = paymentClient.get(paymentId);
    return new ExternalPaymentSnapshot(
        payment.getExternalReference() != null ? Long.valueOf(payment.getExternalReference()) : null,
        payment.getStatus(),
        payment.getStatusDetail()
    );
}
```
Erros na chamada externa são classificados em transitórios e permanentes para que o consumidor saiba para qual fila encaminhar o evento em caso de falha.
## **Trade-offs**
Ganhos:
- Eventos fora de ordem são descartados antes de qualquer processamento, sem risco de regressão de estado
- Transições semanticamente inválidas são bloqueadas pela própria entidade de domínio, sem depender de validação externa
- Os dados processados são sempre os mais recentes disponíveis na fonte, eliminando o risco de aplicar um snapshot desatualizado
Sacrifícios:
- Cada webhook gera uma chamada adicional à API do Mercado Pago, aumentando a latência do processamento e introduzindo dependência de disponibilidade do serviço externo
- A verificação de versão depende da confiabilidade do campo `version` enviado pelo Mercado Pago, sem validação independente desse valor
- Eventos descartados são apenas logados, sem mecanismo de reprocessamento ou alerta ativo para monitorar padrões anômalos ==(Em processo de melhorias)==
## Resultado
A estratégia foi construída incrementalmente conforme os riscos foram sendo identificados, o que significa que cada mecanismo resolveu um problema concreto observado durante o desenvolvimento. Os três mecanismos combinados cobrem os vetores de inconsistência mais críticos para o contexto de pagamentos. Falhas transitórias na chamada à API do Mercado Pago são tratadas por uma política de retry com backoff e jitter via filas dedicadas no RabbitMQ, com encaminhamento para parking lot após o limite de tentativas. O descarte por versão desatualizada é intencional e não possui retry, pois o evento é semanticamente irrelevante. A limitação que permanece em aberto é a ausência de monitoramento ativo sobre eventos descartados, o que impede a identificação de padrões anômalos no volume de webhooks ignorados.