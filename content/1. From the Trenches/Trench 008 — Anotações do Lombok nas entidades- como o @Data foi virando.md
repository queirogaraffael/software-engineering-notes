## **Problema**
Eu usava bastante a anotação `@Data` do Lombok nas minhas entidades JPA. Ela é conveniente porque gera getters, setters, `toString`, `equals` e `hashCode` automaticamente com uma única linha. Mas, com o passar do tempo, foram surgindo vários problemas derivados justamente dessa geração automática e genérica: problemas com `toString`, problemas com `equals`/`hashCode` sem regra explícita e setters públicos sem nenhuma regra de negócio por trás.
**Contexto**
- Stack: Spring Boot, Spring Data JPA, Hibernate, Lombok
- Entidades com relacionamentos (`@ManyToOne`, `@OneToMany`) e carregamento `LAZY`
- Entidades que precisam de invariantes de negócio (ex.: uma transação de pagamento só pode ser registrada se o status for válido)
## **O que tentei**
Com `@Data`, o `toString` gerado inclui todos os campos da entidade, inclusive os relacionamentos. Em relacionamentos com fetch `LAZY`, isso é perigoso: qualquer log ou depuração que chamasse o `toString` de uma entidade fora do contexto de uma sessão ativa do Hibernate podia disparar uma exceção de carregamento tardio, ou, pior, forçar o carregamento de toda a árvore de objetos relacionados sem eu ter pedido isso explicitamente.
O `equals`/`hashCode` gerado pelo `@Data` também usa todos os campos por padrão, incluindo campos mutáveis. Isso é um problema real para entidades JPA: se você coloca uma entidade numa `Set`, por exemplo, e depois um campo mutável muda de valor, o hash code muda junto, e a entidade pode "se perder" dentro da própria coleção onde foi inserida.
Por fim, `@Data` gera um setter público para cada campo, sem distinção nenhuma entre um campo que pode ser alterado livremente e um campo que só deveria mudar seguindo uma regra de negócio. Na prática, isso abria brecha para qualquer parte do código alterar o estado da entidade diretamente, sem passar pelas validações que deveriam existir.
## **Solução**
Passei a usar anotações do Lombok de forma granular, em vez do `@Data` genérico, e a controlar explicitamente o que cada entidade expõe:
```java
@Getter
@NoArgsConstructor
@EqualsAndHashCode(onlyExplicitlyIncluded = true)
@Entity
@Table(name = "order_payment")
public class OrderPayment {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    @EqualsAndHashCode.Include
    private Long id;
    @Column(nullable = false, unique = true)
    private String idempotencyKey;
    @Version
    private Long version;
    @Enumerated(EnumType.STRING)
    @NotNull
    private PaymentStatus paymentStatus;
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "order_id", nullable = false)
    @ToString.Exclude
    private Order order;
    @OneToMany(mappedBy = "orderPayment", cascade = CascadeType.ALL, orphanRemoval = true)
    @ToString.Exclude
    private List<PaymentTransaction> transactions = new ArrayList<>();
    public OrderPayment(Order order, PaymentType paymentMethod, String idempotencyKey) {
        if (order == null) {
            throw new OrderRequiredException("O pedido é obrigatório para criar um pagamento.");
        }
        this.order = order;
        this.paymentMethod = paymentMethod;
        this.paymentStatus = PaymentStatus.PENDING;
        this.idempotencyKey = idempotencyKey;
    }
    private void moveToStatus(PaymentStatus newStatus) {
        this.paymentStatus = this.paymentStatus.transitionTo(newStatus);
    }
    public void setProviderPaymentId(String providerPaymentId) {
        if (providerPaymentId == null || providerPaymentId.isBlank()) {
            throw new InvalidTransactionIdException("providerPaymentId inválido.");
        }
        if (this.providerPaymentId != null) {
            throw new TransactionAlreadyRegisteredException("providerPaymentId já registrado.");
        }
        this.providerPaymentId = providerPaymentId;
    }
    public void registerTransaction(PaymentStatus newStatus, String source, String details, LocalDateTime gatewayTimestamp) {
        if (newStatus == null || newStatus == PaymentStatus.UNKNOWN) {
            throw new InvalidPaymentStatusException("Status invalido: " + newStatus);
        }
        moveToStatus(newStatus);
        this.transactions.add(new PaymentTransaction(this, newStatus, source, details, gatewayTimestamp));
    }
}
```
Os pontos-chave dessa mudança:
- `@Getter` no lugar de `@Data`: leitura livre, mas nenhum setter gerado automaticamente
- `@EqualsAndHashCode(onlyExplicitlyIncluded = true)` combinado com `@EqualsAndHashCode.Include` apenas no `id`: identidade da entidade baseada exclusivamente na chave primária, do jeito que deveria ser
- `@ToString.Exclude` nos relacionamentos `LAZY`: o `toString` nunca mais força carregamento de dados que não pedi
- Setters escritos manualmente e só quando fazem sentido, cada um validando sua própria regra de negócio (`setProviderPaymentId`, por exemplo, valida o valor e impede sobrescrita); mudanças de estado que seguem uma máquina de estados, como o status do pagamento, ficam atrás de métodos como `moveToStatus`, nunca de um setter aberto
## **Lição**
`@Data` é um atalho que troca controle por conveniência, e isso é perfeitamente aceitável para um DTO simples, mas é arriscado numa entidade JPA, onde identidade, mutabilidade e regras de negócio importam de verdade.
A lição prática é: entidades não deveriam expor um setter para cada campo por padrão. Elas deveriam expor apenas o que faz sentido ser alterado de fora, e cada alteração relevante deveria passar por um método que carrega a regra de negócio junto, não só a atribuição de valor. Usar Lombok de forma granular, em vez de `@Data` genérico, é o que permite manter essa disciplina sem abrir mão da produtividade que o Lombok oferece.