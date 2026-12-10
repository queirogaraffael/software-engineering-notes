## O que é Vector Search?
O **Vector Search** realiza buscas por similaridade utilizando vetores numéricos denominados _embeddings_. A diferença fundamental entre a busca tradicional e a busca vetorial reside no entendimento do contexto:
- **Text Search:** Busca exata por palavras. Exemplo: _"Encontre documentos com a palavra 'carro'"_.
- **Vector Search:** Busca pelo significado. Exemplo: _"Encontre documentos semanticamente similares a 'automóvel'"_.
O Vector Search compreende o **significado (semântica)**, e não apenas a sintaxe das palavras:
- `carro` e `automóvel` → Alta similaridade.
- `carro` e `banana` → Baixa similaridade.
## O que são Embeddings?
Embeddings são representações numéricas (vetores) de dados não estruturados (texto, imagens, áudio) geradas por modelos de Machine Learning ou Large Language Models (LLMs).
- **Exemplo:** `"MongoDB é ótimo"` ➡️ `[0.023, -0.145, 0.887, ..., 0.034]` (Vetor de N dimensões).
- Textos semanticamente similares geram vetores que ficam próximos no espaço n-dimensional.
### Principais Modelos de Embedding:
|   |   |   |
|---|---|---|
|**Modelo**|**Provedor**|**Dimensões**|
|`text-embedding-ada-002`|OpenAI|1536|
|`text-embedding-3-small`|OpenAI|1536|
|`embed-english-v3.0`|Cohere|1024|
|`text-embedding-gecko`|Google|768|
## Métricas de Similaridade
- `**cosine**` **(Cosseno):** Mede o ângulo entre dois vetores, ignorando a magnitude. É a mais utilizada para textos. O score varia de `1` (opostos) a `1` (idênticos).
- `**euclidean**` **(Distância Euclidiana):** Mede a distância geométrica linear no espaço n-dimensional. Útil quando a magnitude dos dados importa. Quanto menor a distância, mais similar é o documento.
- `**dotProduct**` **(Produto Escalar):** Projeção de um vetor sobre o outro. É a métrica mais eficiente computacionalmente, mas exige que os vetores estejam normalizados (_unit vectors_).
## Configuração do Vector Search Index no Atlas

> **Requisito Crítico:** Requer **Atlas M10+**. O recurso de Vector Search não está disponível no Free Tier (M0).
### Passo a Passo via Interface:
1. Acesse o **Atlas UI** ➡️ Vá até o seu **Cluster** ➡️ Clique na aba **Search** ➡️ Selecione **Create Search Index**.
2. Escolha a opção **Atlas Vector Search**.
3. Configure a definição utilizando a sintaxe JSON abaixo:
JSON
```
{
  "fields": [
    {
      "type": "vector",
      "path": "embedding",
      "numDimensions": 1536,
      "similarity": "cosine"
    }
  ]
}
```

> ❗ **Atenção para a Prova:** A propriedade `numDimensions` precisa ser rigorosamente exata e idêntica ao modelo de embedding utilizado (ex: 1536 para OpenAI). Caso mude de modelo, será obrigatório recriar o índice e reindexar todos os documentos do banco de dados.
## O Stage `$vectorSearch` no Pipeline de Agregação
O operador `$vectorSearch` possui sintaxe própria e restrições severas de execução no MongoDB.
### Sintaxe no `mongosh`:
```
db.filmes_embedding.aggregate([
  {
    $vectorSearch: {
      index: "vector_index",
      path: "embedding",
      queryVector: [0.023, -0.145, 0.887, 0.234, -0.567, 0.123, 0.456, -0.789, 0.111, -0.222, 0.333, -0.444, 0.555, -0.666, 0.777, -0.888], // Vetor gerado pela aplicação via LLM
      numCandidates: 100, // Candidatos avaliados pelo algoritmo ANN (Mínimo: 10 * limit)
      limit: 10 // Quantidade máxima de documentos a retornar
    }
  },
  {
    $project: {
      titulo: 1,
      genero: 1,
      score: { $meta: "vectorSearchScore" } // Projeta o score de similaridade calculado
    }
  }
])
```
### Parâmetros Importantes:
- `**numCandidates**`**:** Define a quantidade de documentos candidatos que o algoritmo **ANN (Approximate Nearest Neighbors)** vai avaliar. Quanto maior o número, maior a precisão, porém mais lenta será a consulta.
- **Pré-filtragem (**`**filter**`**):** É possível adicionar filtros internos ao stage para otimizar a busca antes do cálculo de similaridade. O campo utilizado no filtro precisa ser mapeado no índice do Atlas.JavaScript
    
	```
	filter: { genero: "Ficção Científica" }
	```
    
## Implementação Prática com Java & Spring Boot
Abaixo está o exemplo completo de mapeamento e uso do pipeline através do Spring Data MongoDB (`MongoTemplate`).
```
package com.exemplo.mongodb.vector;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;
import org.bson.Document;
import org.springframework.boot.CommandLineRunner;
import org.springframework.core.annotation.Order;
import org.springframework.data.mongodb.core.MongoTemplate;
import org.springframework.stereotype.Component;
import java.util.Arrays;
import java.util.List;
@Slf4j
@Component
@Order(1)
@RequiredArgsConstructor
public class VectorSearchExample implements CommandLineRunner{
    private final MongoTemplate mongoTemplate;
    // Vetor simulando o embedding gerado por uma API (ex: OpenAI)
    private static final List<Double> EMBEDDING_QUERY_SIMULATED = Arrays.asList(
            0.023, -0.145, 0.887, 0.234, -0.567, 0.123, 0.456, -0.789,
            0.111, -0.222, 0.333, -0.444, 0.555, -0.666, 0.777, -0.888
    );
    @Override
    public void run(String... args){
        setupCollection();
        executarBuscaVetorial();
    }
    private void setupCollection(){
        mongoTemplate.dropCollection("filmes_embedding");
        // Os documentos devem armazenar o vetor gerado previamente pelo modelo de ML
        List<Document> filmes = List.of(
            new Document()
                .append("titulo", "O Poderoso Chefão")
                .append("descricao", "A história de uma família da máfia italiana nos EUA.")
                .append("genero", "Drama/Crime")
                .append("embedding", List.of(0.8, -0.3, 0.6, 0.1, -0.9, 0.4, 0.2, -0.7, 0.5, -0.2, 0.8, -0.4, 0.3, -0.6, 0.7, -0.5)),
            new Document()
                .append("titulo", "Matrix")
                .append("descricao", "Um hacker descobre que a realidade é uma simulação computacional.")
                .append("genero", "Ficção Científica")
                .append("embedding", List.of(-0.5, 0.8, -0.3, 0.9, 0.2, -0.7, 0.4, 0.1, -0.6, 0.3, -0.8, 0.5, 0.7, -0.2, -0.4, 0.6))
        );
        mongoTemplate.getCollection("filmes_embedding").insertMany(filmes);
        log.info("Dataset inicial criado com {} documentos.", filmes.size());
    }
    private void ejecutarBuscaVetorial(){
        try {
            // Estágio 1: Definição do operador $vectorSearch
            Document vectorSearchStage = new Document("$vectorSearch", new Document()
                    .append("index", "vector_index")
                    .append("path", "embedding")
                    .append("queryVector", EMBEDDING_QUERY_SIMULATED)
                    .append("numCandidates", 10)
                    .append("limit", 2)
            );
            // Estágio 2: Projeção de dados e metadados do Score
            Document projectStage = new Document("$project", new Document()
                    .append("titulo", 1)
                    .append("genero", 1)
                    .append("score", new Document("$meta", "vectorSearchScore"))
            );
            List<Document> resultados = mongoTemplate.getCollection("filmes_embedding")
                    .aggregate(List.of(vectorSearchStage, projectStage))
                    .into(new java.util.ArrayList<>());
            resultados.forEach(doc ->
                log.info("Filme Encontrado: {} | Score de Similaridade: {}", doc.get("titulo"), doc.get("score"))
            );
        } catch (Exception e) {
            log.warn("Falha ao executar: certifique-se de usar o Atlas M10+ com o índice criado.");
        }
    }
}
```
### Ecossistema Java Recomendado para Integração com LLMs:
- **Spring AI:** Abstração nativa do ecossistema Spring para trabalhar com IA e gerenciamento de múltiplos provedores de embeddings.
- **LangChain4j:** Versão Java da famosa ferramenta LangChain, focada em pipelines de LLM e arquiteturas RAG (Retrieval-Augmented Generation).
## Dicas Cruciais para a Prova de Certificação do MongoDB
1. **Regra do Limite:** O valor definido para `numCandidates` deve ser obrigatoriamente **maior ou igual a 10 vezes o valor de** `**limit**` (`numCandidates >= 10 * limit`).
2. **Ordem do Pipeline:** O operador `$vectorSearch` **DEVE ser o primeiro estágio (**`**$stage**`**)** contido dentro do pipeline de agregação. Ele falhará se houver qualquer operador antes dele.
3. **Diferenciação: Vector Search** (Baseado em embeddings/similaridade matemática) é conceitualmente e tecnicamente diferente de **Atlas Search** (Baseado em texto estruturado com análise léxica através de tecnologia baseada em Lucene).