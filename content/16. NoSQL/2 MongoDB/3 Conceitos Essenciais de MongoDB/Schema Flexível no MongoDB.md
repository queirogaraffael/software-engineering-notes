## Conceito principal
O MongoDB permite que documentos diferentes coexistam na mesma collection com estruturas distintas.
Isso significa:
- Não há necessidade de migrations complexas
- Campos podem ser opcionais
- Documentos podem evoluir com o tempo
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
## Observação importante
O uso de schema flexível traz vantagens de evolução, mas também exige disciplina:
- Sem validação, qualquer estrutura pode ser inserida
- Recomenda-se uso de validação de schema no MongoDB quando necessário