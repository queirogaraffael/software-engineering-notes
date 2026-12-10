## MongoDB Certification Topic: Data Modeling
Este documento serve como um guia abrangente de estudo para a certificação do MongoDB, cobrindo os conceitos fundamentais de modelagem de dados (Embedded vs. References) e os principais padrões de design de esquema (_Schema Design Patterns_).
## 1. Embedded Documents vs. References
A escolha entre embutir documentos (_Embedded_) ou usar referências (_References_) é a decisão de arquitetura mais importante no MongoDB. O ecossistema NoSQL prioriza a forma como os dados são acessados em vez de como eles são estruturados rigidamente.
### Tabela Comparativa: Embedded vs. References
|   |   |   |
|---|---|---|
|**Característica**|**Embedded Documents**|**References**|
|**Localização dos Dados**|Dados residem no mesmo documento.|Dados ficam em collections separadas, conectados por um identificador (`ID`).|
|**Operação de Leitura**|`1 find()` retorna o registro completo. Sem necessidade de JOINs.|Requer múltiplos `find()` ou o uso do operador `$lookup`.|
|**Junção (JOIN)**|Inexistente/Desnecessária.|Realizada via `$lookup` em um _aggregation pipeline_.|
|**Atomicidade**|Operações de escrita são atômicas ao nível de um único documento.|Exige o uso de transações multidocumento para garantir consistência.|
|**Redundância**|Pode gerar duplicação de dados (Desnormalização).|Mantém os dados normalizados (Sem duplicação).|
|**Limitações**|Sujeito ao limite estrito de **16MB** por documento BSON.|Sem limites práticos para o crescimento de relacionamentos.|
### Implementação Prática (Java / MongoTemplate)
### Modelo Embedded: Tudo em um único Documento
Ideal para dados que são acessados juntos e não possuem crescimento indefinido. Retorna o documento principal e suas dependências com apenas uma operação de leitura.
```
// Criando um Post com Comentários EMBUTIDOS (1 único find() resolve)
Document blogPostEmbedded = new Document()
        .append("titulo", "Introdução ao MongoDB")
        .append("conteudo", "MongoDB é um banco de dados NoSQL...")
        .append("autorNome", "Ana Silva")      // desnormalizado
        .append("autorEmail", "ana@email.com") // desnormalizado
        .append("publicadoEm", Instant.now())
        .append("tags", List.of("mongodb", "nosql", "banco-de-dados"))
        .append("comentarios", List.of(
                new Document()
                        .append("autorNome", "Bruno")
                        .append("texto", "Ótimo post!")
                        .append("criadoEm", Instant.now()),
                new Document()
                        .append("autorNome", "Carla")
                        .append("texto", "Muito útil, obrigada!")
                        .append("criadoEm", Instant.now())
        ));
mongoTemplate.getCollection("blog_posts_embedded").insertOne(blogPostEmbedded);
// Leitura Eficiente: 1 find() = post + comentários (Sem JOIN!)
Document post = mongoTemplate.getCollection("blog_posts_embedded")
        .find(new Document("titulo", "Introdução ao MongoDB")).first();
```
### Modelo References: Coleções Separadas vinculadas por ID
Indicado quando as entidades possuem ciclos de vida independentes ou quando o volume de dados filhos pode estourar o limite do documento.
```
// 1. Cria o autor na sua própria collection
Document autor = new Document()
        .append("nome", "Daniel Rocha")
        .append("email", "daniel@email.com")
        .append("bio", "Desenvolvedor apaixonado por MongoDB");
mongoTemplate.getCollection("autores").insertOne(autor);
Object autorId = autor.get("_id"); // ObjectId gerado automaticamente
// 2. Post faz REFERÊNCIA ao autor pelo ID
Document blogPostRef = new Document()
        .append("titulo", "Índices no MongoDB")
        .append("conteudo", "Índices são fundamentais para performance...")
        .append("autorId", autorId)  // Referência vinculada
        .append("publicadoEm", Instant.now());
mongoTemplate.getCollection("blog_posts_ref").insertOne(blogPostRef);
// Leitura: Necessita de 2 queries ou de um estágio $lookup (Aggregation)
Document postBuscado = mongoTemplate.getCollection("blog_posts_ref")
        .find(new Document("titulo", "Índices no MongoDB")).first();
Document autorBuscado = mongoTemplate.getCollection("autores")
        .find(new Document("_id", postBuscado.get("autorId"))).first();
```
### Regras Gerais de Decisão
### Use EMBEDDED quando:
- **Relação de Composição ("Contém"):** Entidades que não fazem sentido isoladamente (ex: um Pedido contém seus Itens).
- **Acesso Simultâneo:** Os dados dependentes quase sempre são lidos junto com o documento principal (ex: ler o post do blog e carregar seus comentários iniciais).
- **Crescimento Limitado:** O array de dados embutidos possui um limite previsível e nunca violará o teto de 16MB.
- **Contexto Único de Atualização:** Modificações ocorrem predominantemente no mesmo escopo transacional.
### Use REFERENCES quando:
- **Ciclo de Vida Independente ("Tem"):** A entidade relacionada possui relevância própria no sistema (ex: um Usuário tem Posts).
- **Acesso Isolado:** A entidade filha é frequentemente consultada sem a necessidade do documento pai.
- **Crescimento Indefinido (Unbounded Arrays):** O array pode crescer linearmente ou exponencialmente (ex: comentários de um post que pode viralizar).
- **Dados Compartilhados:** A mesma informação é referenciada por múltiplos documentos espalhados pelo banco.
- **Atualizações Frequentes:** Evita o custo de atualizar cópias desnormalizadas em massa quando uma propriedade compartilhada é alterada.
## 2. Schema Design Patterns
O MongoDB possui padrões de modelagem consagrados para resolver problemas recorrentes de performance, escalabilidade e limitações de hardware.
### 1. Extended Reference Pattern
- **Problema:** Múltiplas consultas exigem dados de outra collection (ex: exibir o nome do cliente em uma listagem de pedidos), gerando overhead com excesso de `$lookup` ou queries sequenciais.
- **Solução:** Armazena-se o `_id` de referência da entidade externa juntamente com apenas os campos mais acessados e que raramente mudam.
```
Document pedido = new Document()
        .append("numeroPedido", "ERP-001")
        .append("total", 1500.00)
        .append("clienteId", "CLI-001")                // Referência pura
        .append("clienteNome", "Ana Silva")            // Desnormalizado para leitura rápida
        .append("clienteEmail", "ana@email.com")       // Desnormalizado para leitura rápida
        .append("status", "confirmado");
        // Campos densos como 'clienteBio' ou 'historico' ficam apenas na collection de clientes
```
- **Trade-off:** Otimiza drasticamente a velocidade de leitura ao custo de atualizações ligeiramente mais complexas se as propriedades duplicadas forem alteradas.
### 2. Subset Pattern
- **Problema:** Um documento sofre com o crescimento indefinido de um array interno (ex: milhares de comentários em um único artigo), ameaçando estourar o limite de 16MB de um arquivo BSON.
- **Solução:** Divide-se o array. O documento principal mantém embutido apenas um subconjunto fixo contendo os registros mais recentes.
```
Document post = new Document()
        .append("titulo", "Post Viral sobre MongoDB")
        .append("conteudo", "Conteúdo do post...")
        .append("totalComentarios", 1523)  // Campo computado auxiliar
        .append("ultimosComentarios", List.of( // Armazena apenas o SUBSET mais recente
                new Document().append("autor", "User1522").append("texto", "Incrível!"),
                new Document().append("autor", "User1523").append("texto", "Adorei!")
        ));
```
- **Resultado:** Garante que o documento principal permaneça leve e rápido para carregar na interface inicial.
### 3. Bucket Pattern
- **Problema:** Sistemas de IoT ou Time-Series que geram milhões de inserções individuais geram alto consumo de armazenamento devido a metadados replicados e indexação ineficiente.
- **Solução:** Agrupa-se os dados em "baldes" (_buckets_) cronológicos ou baseados em capacidade, salvando várias leituras dentro de um array interno estruturado.
```
Document bucket = new Document()
        .append("sensorId", "SENSOR-001")
        .append("hora", "2024-01-15T10:00:00Z")
        .append("totalLeituras", 4)
        .append("temperatureMin", 21.2) // Dados pré-computados do bloco
        .append("temperatureMax", 23.5)
        .append("temperatureAvg", 22.3)
        .append("leituras", List.of(     // Leituras agrupadas para evitar overhead de múltiplos documentos
                new Document().append("t", "10:00:00").append("temperatura", 21.2),
                new Document().append("t", "10:15:00").append("temperatura", 22.1),
                new Document().append("t", "10:30:00").append("temperatura", 23.5),
                new Document().append("t", "10:45:00").append("temperatura", 22.4)
        ));
```
- **Vantagens:** Reduz o volume geral de documentos de forma linear, compacta os índices do banco e viabiliza computações prévias de agregações direto no documento do bucket.
### 4. Attribute Pattern
- **Problema:** Entidades que possuem uma infinidade de características variáveis e dinâmicas (ex: catálogo de produtos de diferentes categorias). Criar um índice tradicional para cada especificação técnica individual torna-se insustentável.
- **Solução:** Transforma-se as propriedades dinâmicas em uma estrutura padronizada de array de objetos contendo pares de chave-valor.
```
// TV e Sapato utilizam a mesma estrutura interna de array genérico para propriedades distintas
Document tv = new Document()
        .append("nome", "Smart TV 55\"")
        .append("atributos", List.of(
                new Document().append("chave", "resolucao").append("valor", "4K"),
                new Document().append("chave", "polegadas").append("valor", "55")
        ));
Document sapato = new Document()
        .append("nome", "Tênis Running")
        .append("atributos", List.of(
                new Document().append("chave", "tamanho").append("valor", "42"),
                new Document().append("chave", "cor").append("valor", "Azul")
        ));
```
- **Vantagens:** Permite criar um único índice composto (_Compound Index_) nas propriedades:
    
	`db.produtos_attr.createIndex({ "atributos.chave": 1, "atributos.valor": 1 })`
    
	Esse índice atenderá consultas por qualquer atributo dinâmico via `$elemMatch` sem a necessidade de criar novos índices específicos no banco de dados.
    
### 5. Computed Pattern
- **Problema:** Operações matemáticas ou agregações complexas repetidas constantemente sobre grandes volumes de dados oneram a CPU do servidor a cada leitura da aplicação.
- **Solução:** Calcula-se o resultado no momento da escrita e armazena-se o valor final diretamente em um campo dedicado do documento. (Exemplo demonstrado no campo `totalComentarios` dentro do **Subset Pattern** e nos campos de média/mínimo/máximo dentro do **Bucket Pattern**).
- **Vantagens:** Transfere a carga computacional da fase de leitura para a fase de escrita, respondendo requisições instantaneamente com dados pré-calculados.
## Regras Práticas de Modelagem
1. **Acessados juntos? Modelar juntos.** Se sua aplicação consome duas entidades simultaneamente na maior parte do tempo, use o modelo _Embedded_.
2. **Entidade independente? Modelar separado.** Se o ciclo de vida do dado existe por si só e possui operações exclusivas, utilize _References_.
3. **Pode crescer indefinidamente? Modelar separado.** Nunca permita arrays sem limite máximo (_unbounded_) dentro de um documento estruturado. Utilize referências ou aplique o _Subset Pattern_.