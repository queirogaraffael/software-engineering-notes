## Mapeamento conceitual
|Relacional (SQL)|MongoDB|
|---|---|
|Table|Collection|
|Row|Document|
|Column|Field|
|Primary Key|_id|
|Foreign Key|Reference|
|JOIN|$lookup / Embedding|
---
## Exemplo: modelagem de pedido
No modelo relacional, seriam necessárias múltiplas tabelas:
- orders
- order_items
- customers
No MongoDB, tudo pode ser armazenado em um único documento.
---
## Exemplo prático
```java
@Component
@RequiredArgsConstructor
public class BsonTypesExample implements CommandLineRunner {
    private final MongoTemplate mongoTemplate;
    @Override
    public void run(String... args) {
        limparDados();
        demonstrarSchemaFlexivel();
    }
    private void demonstrarSchemaFlexivel() {
        BsonTypesDocument simples = BsonTypesDocument.builder()
                .nome("Mouse Básico")
                .precoDouble(29.99)
                .build();
        BsonTypesDocument completo = BsonTypesDocument.builder()
                .nome("Teclado Mecânico")
                .precoDouble(399.99)
                .precoExato(new java.math.BigDecimal("399.99"))
                .ativo(true)
                .criadoEm(java.time.Instant.now())
                .tags(java.util.List.of("teclado", "gamer"))
                .build();
        mongoTemplate.insert(simples);
        mongoTemplate.insert(completo);
    }
    private void limparDados() {
        mongoTemplate.dropCollection(BsonTypesDocument.class);
    }
}
```
---
## Trade-offs do modelo documental
### Vantagens
- Leitura sem JOIN
- Alta performance em consultas agregadas
- Estruturas naturais para dados aninhados
### Desvantagens
- Possível duplicação de dados
- Atualizações podem ser mais complexas
- Exige modelagem cuidadosa