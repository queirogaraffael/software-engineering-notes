## **Problema**
Quando comecei a construir o meu projeto pessoal, o CineReserve, eu nunca tinha tido nenhuma experiência com sistemas distribuídos. Quando cheguei na parte de processar webhooks, também não tinha noção nenhuma de como esse tipo de processamento deveria funcionar na prática.
Estudando aos poucos, minha primeira ideia de solução foi construir o processamento dos eventos usando uma thread dedicada para ficar aguardando a atualização de cada webhook.
**Contexto**
- Stack: Java, Spring Boot
- Integração com webhooks de pagamento do Mercado Pago
- Cada evento recebido precisava disparar uma consulta ao provedor de pagamento e atualizar o status do pagamento no sistema
- Eu ainda não tinha experiência com filas, mensageria ou qualquer padrão de processamento assíncrono distribuído
## **O que tentei**
A implementação inicial usava uma thread para processar cada evento de webhook recebido, que ficava ativa aguardando a atualização do status do pagamento.
Qualquer pessoa com conhecimento intermediário a avançado em Java já sabe onde isso ia dar: threads são um recurso caro, e manter threads ativas esperando por uma atualização externa é receita para derrubar o sistema. Com poucas semanas de uso, ficou claro que a cada novo evento recebido, mais uma thread ficava presa esperando, aumentando a carga do sistema progressivamente. Sem controle de concorrência, sem retry estruturado e sem limite de recursos, era apenas uma questão de tempo até o sistema cair sob carga real.
## **Solução**
Substituí a abordagem por um sistema de mensageria com RabbitMQ, responsável por receber os eventos de webhook do Mercado Pago e processá-los de forma assíncrona e resiliente, sem depender de threads presas esperando resposta.
A estrutura ficou organizada em:
- Uma exchange principal (`payment.webhook.exchange`) e uma fila principal (`payment.webhook.queue`) para receber os eventos
- Um sistema de retry com backoff progressivo, usando filas intermediárias com TTL crescente (5s, 8s, 20s, 30s... até 150s) que devolvem a mensagem para a fila principal via dead-letter exchange quando o TTL expira
- Um limite máximo de tentativas (`MAX_RETRIES = 4`), após o qual o evento é enviado para uma parking lot queue, evitando reprocessamento infinito
- Um listener (`@RabbitListener`) que consome os eventos, consulta o status do pagamento no provedor externo e atualiza o sistema, delegando falhas temporárias para o retry policy e falhas não recuperáveis diretamente para a parking lot
Resumo da estrutura de retry:
```java
@RabbitListener(queues = PAYMENT_WEBHOOK_QUEUE)
public void processPayment(PaymentWebhookEvent event, Message message) {
    try {
        var snapshot = externalPaymentProvider.getPayment(event.getProviderPaymentId());
        paymentUpdateService.processPaymentUpdate(snapshot);
    } catch (ExternalServiceTemporaryException e) {
        try {
            retryPolicy.retry(event, message, retryPolicy.getRetryCount(message), e.getMessage());
        } catch (MaxRetriesExceededException ex) {
            failureHandler.sendToParkingLot(event);
        }
    } catch (Exception e) {
        failureHandler.sendToParkingLot(event);
    }
}
```
Cada tentativa de retry é roteada para uma fila com TTL diferente, com um pouco de jitter entre duas opções por tentativa, para evitar que retries se acumulem exatamente no mesmo instante:
```java
private String chooseRetryRoutingKey(int attempt) {
    boolean jitter = random.nextBoolean();
    return switch (attempt) {
        case 1 -> jitter ? RETRY_1A : RETRY_1B;
        case 2 -> jitter ? RETRY_2A : RETRY_2B;
        case 3 -> jitter ? RETRY_3A : RETRY_3B;
        case 4 -> jitter ? RETRY_4A : RETRY_4B;
        default -> PAYMENT_WEBHOOK_PARKING_LOT_QUEUE;
    };
}
```
## **Lição**
Thread não é sinônimo de processamento assíncrono, e usar uma thread para esperar um resultado externo é, na prática, trocar um problema síncrono por um problema síncrono mais caro. Cada thread presa consome recursos do sistema, e sem controle, isso escala junto com o volume de eventos até derrubar tudo.
Um sistema de mensageria como o RabbitMQ resolve isso de forma estrutural: o processamento vira orientado a eventos, o consumo é controlado, e falhas temporárias podem ser tratadas com retry e backoff sem travar nenhum recurso do sistema esperando.
A lição maior aqui é que a primeira solução que "funciona" nem sempre é a solução certa, ainda mais quando você está aprendendo um conceito novo (no meu caso, sistemas distribuídos) pela primeira vez. Entender minimamente o que já existe de padrão consolidado para um problema, antes de sair implementando por conta própria, teria me poupado essas semanas de retrabalho.