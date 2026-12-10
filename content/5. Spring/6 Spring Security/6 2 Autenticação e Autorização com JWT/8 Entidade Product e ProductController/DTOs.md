```java
public record ProductRequestDTO(
        @NotBlank
        String name,
        @NotNull
        Integer price
) {
}
```
```java
public record ProductResponseDTO(String id, String name, Integer price) {
    public ProductResponseDTO(Product product){
        this(product.getId(), product.getName(), product.getPrice());
    }
}
```