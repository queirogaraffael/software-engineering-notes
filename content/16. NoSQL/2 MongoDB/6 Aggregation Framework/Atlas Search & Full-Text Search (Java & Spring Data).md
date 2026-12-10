## Visão Geral: O que é Atlas Search?
O **Atlas Search** é um mecanismo de busca _full-text_ robusto e totalmente integrado ao MongoDB Atlas. Ele elimina a necessidade de gerenciar um cluster externo separado (como Elasticsearch), pois roda lado a lado com o banco de dados.
- **Motor de Busca:** Baseado no **Apache Lucene** (o mesmo motor utilizado por ferramentas líderes como Elasticsearch e Solr).
- **Caso de Uso:** Ideal para buscas complexas, relevância de termos, erros de digitação, autocompletar e filtros dinâmicos por facetas.
### Tabela Comparativa: Text Index (`$text`) vs. Atlas Search (`$search`)
|   |   |   |
|---|---|---|
|**Recurso / Característica**|**Text Index ($text)**|**Atlas Search ($search)**|
|**Disponibilidade**|Qualquer ambiente MongoDB (On-premise / Atlas)|**Apenas no MongoDB Atlas**|
|**Motor Interno**|Mecanismo embutido nativo do MongoDB|Baseado em **Apache Lucene**|
|**Poder de Análise**|Básica (tokenização simples de palavras)|Avançado (Fuzzy search, wildcards, regex)|
|**Índices por Collection**|Permite apenas **1** text index por collection|Permite **Múltiplos** search indexes|
|**Cálculo de Relevância**|Relevância básica|Scoring avançado (algoritmos como TF-IDF / BM25)|
|**Recursos UX Nativos**|Não possui|Autocomplete, Highlighting e Facetas (filtros)|
## Entidade de Domínio (Mapeamento Spring Data)
Para os exemplos práticos, consideramos a coleção `artigos` representada pela seguinte classe de entidade Java usando Spring Data MongoDB e Lombok:
```
import lombok.*;
import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.mapping.Document;
import java.time.Instant;
import java.util.List;
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(collection = "artigos")
public class Artigo{
    @Id
    private String id;
    private String titulo;
    private String conteudo;
    private String autor;
    private List<String> tags;
    private Integer visualizacoes;
    private Double rating;
    private Instant publicadoEm;
}
```
## Como Configurar um Search Index no Atlas
1. Acesse o **Atlas UI** ➡️ Vá até o seu cluster ➡️ Clique na aba **Search**.
2. Clique no botão **"Create Search Index"**.
3. Escolha entre o **Visual Editor** ou o editor **JSON**.
### 🔹 1. Índice Padrão ("default")
Indexa dinamicamente todos os campos do tipo texto/string contidos nos documentos automaticamente.
```
{
  "mappings": {
    "dynamic": true
  }
}
```
### 🔹 2. Índice Customizado (Específico)
Mapeia estritamente apenas os campos selecionados e define comportamentos avançados, como análise de autocompletar.
```
{
  "mappings": {
    "dynamic": false,
    "fields": {
      "titulo": { "type": "string" },
      "conteudo": { "type": "string" },
      "autor": { "type": "string" },
      "tags": { "type": "string" },
      "titulo_autocomplete": {
        "type": "autocomplete",
        "tokenization": "edgeGram",
        "minGrams": 2,
        "maxGrams": 10
      }
    }
  }
}
```
## O Estágio `$search` no Aggregation Pipeline

> **REGRA DE OURO PARA CERTIFICAÇÃO:** O estágio `$search` **DEVE SER o PRIMEIRO estágio** do seu aggregation pipeline. A única exceção rara é quando ele vem precedido por um `$unionWith`.
### Principais Operadores do `$search`:
- `text`: Busca padrão por correspondência de palavras.
- `phrase`: Busca por sequências exatas de palavras (frases literais).
- `autocomplete`: Previsão de termos baseada em caracteres parciais inseridos pelo usuário.
- `fuzzy`: Busca flexível com tolerância a erros gramaticais ou de digitação.
- `range`: Filtros de intervalo baseados em valores numéricos ou datas.
- `wildcard`: Busca usando curingas tradicionais como e `?`.
- `regex`: Busca avançada por padrões de Expressões Regulares.
## Implementação Prática e Exemplos de Consultas
Abaixo estão centralizados os padrões de consultas no `mongosh` e suas respectivas implementações utilizando o `MongoTemplate` do Spring Data MongoDB.
### 1. Text Search (Busca Textual Simples)
Realiza uma varredura por termos específicos dentro de múltiplos campos definidos no caminho (`path`).
### Consulta no Mongosh:
```
db.artigos.aggregate([
   { $search: {
     index: "default",
     text: {
       query: "aggregation pipeline",
       path: ["titulo", "conteudo"]
     }
   }},
   { $project: { titulo: 1, score: { $meta: "searchScore" } } }
])
```
### Implementação com MongoTemplate (Java):
```
public void buscarArtigosPorTexto(){
    Document searchStage = new Document("$search", new Document()
            .append("index", "default")
            .append("text", new Document()
                    .append("query", "aggregation pipeline")
                    .append("path", List.of("titulo", "conteudo"))
            )
    );
    Document projectStage = new Document("$project", new Document()
            .append("titulo", 1)
            .append("autor", 1)
            .append("score", new Document("$meta", "searchScore"))
    );
    List<Document> pipeline = List.of(searchStage, projectStage);
    List<Document> results = mongoTemplate.getCollection("artigos")
            .aggregate(pipeline)
            .into(new java.util.ArrayList<>());
    results.forEach(d -> System.out.println("Título: " + d.get("titulo") + " | Score: " + d.get("score")));
}
```
### 2. Autocomplete (Preenchimento Automático)
Prevê o que o usuário deseja buscar enquanto ele digita as primeiras letras do termo. _Requer configuração prévia do tipo `autocomplete` no índice do Atlas._
### Consulta no Mongosh:
```
db.artigos.aggregate([
   { $search: {
     index: "default",
     autocomplete: { query: "indic", path: "titulo" }
   }},
   { $limit: 5 },
   { $project: { titulo: 1 } }
])
```
### 3. Operador `compound` (Combinação de Filtros)
Permite construir lógicas de busca extremamente complexas unindo diferentes operadores.
### Cláusulas suportadas pelo `compound`:
- `must`: Condições obrigatórias (**AND** lógico). **Afeta diretamente o score** de relevância.
- `filter`: Filtros puros obrigatórios (**AND** lógico). **NÃO afeta o score** (altamente performático).
- `should`: Condições opcionais (**OR** lógico). Caso atendidas, **aumentam o score** do documento.
- `mustNot`: Condições de exclusão obrigatória (**NOT** lógico). Não afeta o score.
### Consulta no Mongosh:
```
db.artigos.aggregate([
   { $search: {
     index: "default",
     compound: {
       must:  [{ text: { query: "mongodb", path: "titulo" } }],
       filter: [{ range: { path: "rating", gte: 4.7 } }],
       mustNot:[{ text: { query: "spring", path: "conteudo" } }]
     }
   }}
])
```
### 4. Facetas com `$searchMeta` (Filtros Agrupados por Categoria)
Permite calcular contagens agregadas dinâmicas por propriedades específicas, simulando os filtros de categorias comuns em plataformas de e-commerce.
### Consulta no Mongosh:
```
db.artigos.aggregate([
   { $searchMeta: {
     index: "default",
     facet: {
       operator: { text: { query: "mongodb", path: "conteudo" } },
       facets: {
         autorFacet: { type: "string", path: "autor" },
         ratingFacet: { type: "number", path: "rating", boundaries: [4.0, 4.5, 5.0] }
       }
     }
   }}
])
```
### Retorno Estruturado Esperado:
```
{
  "count": { "total": 10 },
  "facet": {
    "autorFacet": {
      "buckets": [
        { "_id": "Ana Silva", "count": 3 },
        { "_id": "Bruno Costa", "count": 1 }
      ]
    }
  }
}
```