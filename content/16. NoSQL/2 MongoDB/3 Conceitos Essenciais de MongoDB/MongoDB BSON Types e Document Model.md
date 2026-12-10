## Visão geral
MongoDB utiliza BSON (Binary JSON) como formato interno de armazenamento e transmissão de dados. O BSON estende o JSON tradicional ao adicionar tipos de dados mais ricos, permitindo representar estruturas mais complexas de forma eficiente.
Enquanto o JSON suporta apenas tipos básicos (string, number, boolean, array, object e null), o BSON adiciona suporte a tipos como ObjectId, Date, Decimal128 e Binary Data.
---
## Principais tipos BSON
### Identificador único
- **ObjectId**
	- Tipo padrão do campo `_id`
	- Gerado automaticamente pelo MongoDB
	- Contém timestamp + identificador aleatório + contador
	- Ordenável por tempo de criação
### Texto
- **String**
	- UTF-8
	- Tipo mais comum em documentos
### Numéricos
- **Int32** → inteiros 32 bits
- **Int64** → inteiros 64 bits
- **Double** → ponto flutuante (64 bits)
- **Decimal128** → alta precisão (ideal para valores monetários)
### Lógicos
- **Boolean** → true / false
### Data e tempo
- **Date (ISODate)**
	- Armazenado como timestamp UTC em milissegundos desde epoch
### Estruturas
- **Array**
	- Pode conter tipos mistos
	- Indexação multikey
- **Embedded Document**
	- Documentos aninhados dentro de outros documentos
### Outros
- **null**
	- Valor explícito nulo
	- Diferente de campo inexistente
---
## Classe base (modelo simplificado)
```java
@Document(collection = "bson_types_example")
public class BsonTypesDocument {
    @Id
    private String id;
    private String nome;
    private Integer quantidadeInt32;
    private Long quantidadeLong;
    private Double precoDouble;
    private java.math.BigDecimal precoExato;
    private Boolean ativo;
    private java.time.Instant criadoEm;
    private java.util.Date criadoEmLegacy;
    private java.util.List<String> tags;
    private java.util.List<Integer> notas;
    private Endereco endereco;
    private String campoNulavel;
    @Field("qtd_estoque")
    private Integer quantidadeEmEstoque;
    public static class Endereco {
        private String rua;
        private String cidade;
        private String estado;
        private String cep;
    }
}
```