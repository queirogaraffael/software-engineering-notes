### Problema
Implementando um endpoint único de pagamento que suporta PIX e Cartão. A dúvida arquitetural foi: como retornar DTOs diferentes (um para PIX, outro para Cartão) a partir de um único endpoint, sem quebrar o contrato da API?
Contexto
- Stack: Spring Boot, Mercado Pago, Strategy Pattern, Jackson
- O sistema de cinema aceita dois métodos de pagamento: PIX e Cartão
- O padrão Strategy já havia sido escolhido para rotear a lógica de negócio pois cada método de pagamento tem seu próprio serviço
- A dúvida surgiu na camada de retorno: como o controller declarava `ResponseEntity<PaymentResponseDTO>`, parecia impossível retornar estruturas diferentes dependendo do método escolhido
### O que tentei
- Cogitei criar endpoints separados para PIX e Cartão,então isso supostamente resolveria o problema de retorno, mas quebraria a coesão arquitetural e duplicaria lógica
- Tentei entender se seria necessário um DTO genérico com campos opcionais, isso funcionaria, mas seria uma solução feia e sem semântica clara
### Solução
`PaymentResponseDTO` é uma interface, não uma classe concreta. Cada estratégia de pagamento retorna sua própria implementação (`PixPaymentResponseDTO`, `CardPaymentResponseDTO`). O Spring, via Jackson, serializa o objeto concreto corretamente, o cliente recebe exatamente os campos do método de pagamento utilizado, sem nenhuma configuração adicional.
```java
// Interface de contrato
public interface PaymentResponseDTO {
    void setPaymentId(Long id);
}
// Controller declara a interface
public ResponseEntity<PaymentResponseDTO> processUnifiedPayment(...) { ... }
// Service retorna a implementação concreta
PaymentResponseDTO response = paymentContext.execute(...);
// Jackson serializa o objeto real, não a interface
```
### Lição
Interfaces como tipo de retorno não engessam a resposta. O Jackson serializa o objeto concreto em runtime. O contrato garante consistência na camada de serviço, e o polimorfismo cuida do resto. A solução mais elegante muitas vezes já está no comportamento padrão do framework, e com isso, antes de criar soluções alternativas, vale entender o que o Spring ou o seu framework já faz por você.