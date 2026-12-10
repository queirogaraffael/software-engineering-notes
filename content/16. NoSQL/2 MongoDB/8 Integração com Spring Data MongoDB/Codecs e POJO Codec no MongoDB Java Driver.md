Esse é um dos assuntos mais importantes do MongoDB Java Driver porque explica como o driver transforma objetos Java em BSON e vice-versa.
Se você entender Codecs, entenderá como o driver consegue fazer coisas como:
```java
collection.insertOne(new Product(...));
```
sem que você precise converter o objeto manualmente para `Document`.
---
# O que é um Codec?
Codec significa literalmente:
**COder + DECoder**
Ou seja, uma classe responsável por duas operações:
- transformar um objeto Java em BSON (`encode`)
- transformar BSON em objeto Java (`decode`)
Visualmente:
```
Objeto Java
      │
      │ encode()
      ▼
 BSON / MongoDB
      │
      │ decode()
      ▼
Objeto Java
```
Todo dado que entra ou sai do MongoDB passa por algum Codec.
### Por que isso existe?
O MongoDB armazena BSON. O Java trabalha com objetos. O driver precisa converter um para o outro.
Sem codecs, seria necessário escrever algo assim toda vez:
```java
Document doc = new Document()
    .append("name", product.getName())
    .append("price", product.getPrice())
    .append("stock", product.getStock());
```
Com codecs:
```java
collection.insertOne(product);
```
### Qual é a responsabilidade central do Codec?
Ele sempre responde à mesma pergunta:

> _"Tenho um BSON. Como transformo isso em um objeto Java?"_
e também:

> _"Tenho um objeto Java. Como transformo isso em BSON?"_
Não importa se o objeto é:
- uma `String`
- um `Document`
- um `Product`
- um `ProductSummary`
- um resultado de uma `aggregation`
- um DTO criado a partir de uma `projection`
Se houver um codec registrado para o tipo de destino, o driver consegue fazer essa conversão automaticamente. Esse é o papel central do sistema de codecs: **desacoplar o formato de armazenamento (BSON) das classes Java que representam os dados**, permitindo que você trabalhe com objetos tipados em vez de manipular `Document` manualmente.
---
# Categorias de Codecs
Um `Codec` não serve apenas para tipos primitivos ou utilitários; ele serve para qualquer tipo Java que o driver saiba converter para BSON e de volta. Podemos dividi-los em duas grandes categorias:
### 1. Codecs para tipos simples
Exemplos:
- `StringCodec`
- `IntegerCodec`
- `BooleanCodec`
- `DateCodec`
- `ObjectIdCodec`
- `UUIDCodec`
Quando você faz:
```java
new Document("name", "John");
```
o driver usa internamente um `StringCodec` para gravar "John" como um BSON String.
### 2. Codecs para objetos (POJOs)
Exemplo:
```java
class Product {
    private String name;
    private double price;
}
```
O `PojoCodec` não grava o objeto inteiro "de uma vez". Na verdade, ele opera como um coordenador:
```
ProductCodec.encode(product)
       │
       ├── campo "name"  ──> StringCodec
       │
       └── campo "price" ──> DoubleCodec
```
Visualmente:
```
Product
 │
 ├── name  ─> StringCodec
 │
 ├── price ─> DoubleCodec
 │
 └── stock ─> IntegerCodec
```
O `PojoCodec` coordena a serialização do objeto, enquanto os codecs dos tipos individuais serializam cada campo. Por isso, o `PojoCodec` depende dos outros codecs simples para completar seu trabalho.
---
# O CodecRegistry
O driver possui um registro central chamado `CodecRegistry`. Ele funciona como um diretório consultado pelo driver para encontrar o codec apropriado para cada tipo.
Imagine a estrutura:
```
CodecRegistry
 ├── DocumentCodec
 ├── StringCodec
 ├── IntegerCodec
 ├── DateCodec
 ├── UUIDCodec
 ├── BooleanCodec
 ├── Decimal128Codec
 ├── PojoCodec
 └── ...
```
Quando você salva ou busca algo, o driver pergunta ao `CodecRegistry`: _"Existe algum codec para esse tipo?"_. Se existir, ele o utiliza; se não existir, lança uma `CodecConfigurationException`.
---
# Entendendo o PojoCodecProvider e o automatic(true)
Esses dois conceitos estão diretamente relacionados, mas possuem responsabilidades diferentes.
- **PojoCodecProvider**: é o componente que sabe **como criar codecs para classes Java (POJOs)**.
- **automatic(true)**: é uma configuração desse provider que diz **quando e como ele deve criar esses codecs**.
### O problema que o PojoCodecProvider resolve
Imagine que você tenha a classe `Product`. Quando você chama `collection.insertOne(product)`, o driver entende como salvar `String` ou `Double`, mas não sabe o que é um `Product`. Ele precisa de um `ProductCodec`.
O `PojoCodecProvider` atua como uma fábrica de codecs:
```
CodecRegistry
      │
      ▼
PojoCodecProvider
      │
      ▼
ProductCodec
      │
      ▼
Product <-> BSON
```
Se o seu projeto tiver classes como `User`, `Product`, `Order`, `Address` e `Category`, você não precisa escrever codecs manuais para cada uma. O `PojoCodecProvider` descobre os campos via **Reflection** (reflexão) e gera internamente uma estrutura equivalente a:
```java
class ProductCodec implements Codec<Product> {
    public void encode(...) {
        writer.writeString(product.getName());
        writer.writeDouble(product.getPrice());
    }
    public Product decode(...) {
        Product p = new Product();
        ...
        return p;
    }
}
```
### O que faz o `automatic(true)`?
Sem o modo automático:
```java
PojoCodecProvider.builder().build();
```
O provider **não tenta descobrir classes automaticamente**. Você teria que registrar cada classe manualmente:
```java
PojoCodecProvider.builder()
        .register(Product.class)
        .register(User.class)
        .register(Order.class)
        .build();
```
Com o `automatic(true)`:
```java
PojoCodecProvider.builder()
        .automatic(true)
        .build();
```
Você instrui o provider: _"Sempre que aparecer uma classe desconhecida, tente criar um codec automaticamente sob demanda (lazy)."_
Fluxo de execução com `automatic(true)`:
```
insertOne(product)
       │
       ▼
CodecRegistry ──(Existe ProductCodec?)──> Não
       │
       ▼
PojoCodecProvider ──(automatic(true))──> Analisa Product.class via Reflection
       │
       ▼
Cria ProductCodec e guarda no Registry
       │
       ▼
Usa o ProductCodec para converter o objeto
```
### Processamento recursivo e coleções
O modo automático analisa a classe de forma recursiva:
- **Objetos Aninhados:**
```
User ──> campo address ──>(AddressCodec existe?)──> Não ──>(automatic(true))──> Cria AddressCodec
```
Ele desce pela árvore de objetos (`User` ──> `Address` ──> `City`) criando os codecs necessários.
- **Listas e Coleções:**
```
Order ──> field products (List<Product>) ──>(ProductCodec existe?)──> Não ──> Cria ProductCodec
```
### Por que o `automatic(true)` não fica ativado por padrão?
Nem toda aplicação utiliza POJOs; muitas trabalham apenas com a classe genérica `Document`. Para evitar que o driver gasta recursos analisando classes via reflexão sem necessidade, o suporte a POJOs é _opt-in_ (você precisa habilitá-lo explicitamente).
---
# Como habilitar o POJO Codec no projeto
Para habilitar o suporte a POJOs com criação automática de codecs, configure o `CodecRegistry` na inicialização do cliente:
```java
CodecRegistry codecRegistry = fromRegistries(
    MongoClientSettings.getDefaultCodecRegistry(),
    fromProviders(
        PojoCodecProvider.builder()
            .automatic(true)
            .build()
    )
);
MongoClientSettings settings = MongoClientSettings.builder()
    .codecRegistry(codecRegistry)
    .build();
MongoClient client = MongoClients.create(settings);
```
Com essa configuração, suas coleções deixam de ser genéricas (`MongoCollection<Document>`) e passam a ser fortemente tipadas:
```java
MongoCollection<Product> collection = database.getCollection("products", Product.class);
```
---
# Operações do dia a dia com MongoCollection tipada
### Inserção
```java
Product product = new Product("Notebook", 4500);
collection.insertOne(product);
```
### Busca
```java
Product product = collection.find().first();
```
### Atualização
Os filtros e atualizações continuam utilizando os nomes dos campos no BSON:
```java
collection.updateOne(
    Filters.eq("name", "Notebook"),
    Updates.set("price", 5000)
);
```
---
# Uso avançado de Codecs: Projections e Aggregations
Uma das maiores vantagens do ecossistema de codecs é a integração com projeções e agregadores, permitindo mapear dados parciais ou transformados diretamente para objetos Java.
### 1. Projections com a mesma classe (Mapeamento de dados parciais)
Imagine o documento armazenado no MongoDB:
```json
{
   "_id": 1,
   "name": "Notebook",
   "price": 4500,
   "stock": 10,
   "category": "Electronics"
}
```
Ao executar uma consulta tipada com projeção:
```java
MongoCollection<Product> collection = database.getCollection("products", Product.class);
Product product = collection.find()
                            .projection(include("name", "price"))
                            .first();
```
O BSON retornado pelo banco contém apenas `name` e `price`. O `PojoCodec` instanciará o objeto `Product` preenchendo os campos retornados e atribuindo o valor padrão (`null` para objetos ou `0` para primitivos) aos campos omitidos:
```java
Product {
    name = "Notebook",
    price = 4500.0,
    stock = null
}
```
### 2. Projections mapeando para outra classe (DTOs / Summaries)
Se você precisa retornar apenas um subconjunto de dados sem carregar a entidade principal, pode mapear a consulta diretamente para uma classe resumida (DTO):
```java
public class ProductSummary {
    private String name;
    private double price;
    // getters e setters
}
```
A consulta é feita obtendo a coleção com a classe de destino:
```java
MongoCollection<ProductSummary> summaries = database.getCollection("products", ProductSummary.class);
ProductSummary summary = summaries.find()
                                  .projection(include("name", "price"))
                                  .first();
```
O `PojoCodec` recebe o BSON reduzido `{"name": "Notebook", "price": 4500}` e materializa diretamente uma instância de `ProductSummary`.
### 3. Aggregations mapeando para objetos Java
O mesmo princípio se aplica a pipelines de agregação.
Pipeline:
```jsx
[
    {
        $project: {
            name: 1,
            total: 1
        }
    }
]
```
Classe de destino:
```java
public class SalesReport {
    private String name;
    private double total;
    // getters e setters
}
```
Execução:
```java
MongoCollection<SalesReport> reports = database.getCollection("sales", SalesReport.class);
SalesReport report = reports.aggregate(pipeline).first();
```
O `PojoCodec` converte o documento resultante da agregação diretamente em um objeto `SalesReport`.
---
# Estrutura da Classe e Anotações Úteis
Para que o `PojoCodecProvider` consiga instanciar e preencher seus objetos Java, a classe precisa seguir algumas convenções simples:
1. Construtor sem argumentos (ou construtor anotado para desserialização).
2. Getters e Setters para os atributos salvos.
```java
public class Product {
    private ObjectId id;
    private String name;
    private double price;
    public Product() {}
    public Product(String name, double price) {
        this.name = name;
        this.price = price;
    }
    // Getters e Setters
}
```

> **Nota sobre o ID:** Por padrão, o driver mapeia automaticamente um atributo chamado `id` em Java para o campo `_id` do BSON.
### Anotações BSON
Quando a convenção padrão não for suficiente, você pode ajustar o comportamento com anotações:
- `**@BsonId**`: Define explicitamente qual atributo representa o campo `_id`.
```java
@BsonId
private ObjectId id;
```
- `**@BsonProperty**`: Altera o nome do campo salvo no BSON.
```java
@BsonProperty("product_name")
private String name;
```
_(Resulta no documento BSON: `{"product_name": "Notebook"}`)_
- `**@BsonIgnore**`: Ignora o atributo na serialização e desserialização.
```java
@BsonIgnore
private String temporaryData;
```
- `**@BsonCreator**`: Define qual construtor deve ser utilizado na desserialização, sendo ideal para objetos imutáveis.
```java
@BsonCreator
public Product(
    @BsonProperty("name") String name,
    @BsonProperty("price") double price
) {
    this.name = name;
    this.price = price;
}
```
---
# Quando criar um Codec personalizado?
Na maioria das aplicações, os codecs padrão fornecidos pelo driver aliados ao `PojoCodecProvider` cobrem todas as necessidades.
Um codec personalizado (implementando a interface `Codec<T>`) só é necessário em casos específicos, tais como:
- Armazenar um tipo Java complexo em um formato BSON não convencional.
- Customizar totalmente a lógica de serialização/desserialização de uma biblioteca externa de terceiros.
- Integrar tipos customizados de data/hora ou estruturas que o Reflection do POJO Codec não consiga mapear automaticamente.
---
# Resumo dos Componentes
|Componente|Responsabilidade|
|---|---|
|**Codec**|Converte uma instância específica entre Java e BSON (`Product` ↔ BSON).|
|**CodecProvider**|Interface/fabrica que sabe criar ou fornecer Codecs quando solicitada.|
|**PojoCodecProvider**|Provider especializado em analisar e criar Codecs para POJOs via reflexão.|
|**automatic(true)**|Habilita a criação automática e sob demanda de codecs para qualquer POJO encontrado.|
|**CodecRegistry**|Ponto central de registro consultado pelo driver para encontrar o Codec correto.|
|**MongoCollection<Document>**|Opera com documentos genéricos não tipados.|
|**MongoCollection<Product>**|Opera diretamente com objetos Java fortemente tipados.|
|**@BsonId**|Marca o atributo que representa o `_id` do BSON.|
|**@BsonProperty**|Mapeia um atributo Java para um nome diferente no BSON.|
|**@BsonIgnore**|Exclui um atributo do processo de persistência.|
|**@BsonCreator**|Indica o construtor utilizado para instanciar objetos imutáveis durante o `decode`.|
---
# O Fluxo Completo da Aplicação
```
MongoCollection<Product>
        │
 insertOne(product)
        │
        ▼
  CodecRegistry ──(Procura ProductCodec)
        │
        ├── Não encontra ──> PojoCodecProvider (automatic=true) ──> Cria ProductCodec
        │
        ▼
   ProductCodec
        │
     encode() ──> Chama StringCodec para "name", DoubleCodec para "price", etc.
        │
        ▼
      BSON
        │
        ▼
    MongoDB
        │
        ▼
      BSON
        │
        ▼
   ProductCodec
        │
     decode()
        │
        ▼
Objeto Java (Product)
```