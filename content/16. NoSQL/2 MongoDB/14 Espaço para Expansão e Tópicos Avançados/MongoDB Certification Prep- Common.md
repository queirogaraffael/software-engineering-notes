Este guia reúne as principais armadilhas, pegadinhas e pontos críticos de diferenciação para a prova de certificação **Associate Developer MongoDB**.
## 1. CRUD - Armadilhas Comuns
- **save() vs updateOne()**
    
	O uso de `save(obj)` com um `_id` existente realiza um **REPLACE completo**, sobrescrevendo e perdendo campos não informados no objeto. Já o `updateOne()` utilizando o operador `$set` modifica **apenas os campos especificados**.
    
	_Regra:_ Use `$set` para atualizar campos específicos. `save()` só deve ser usado se tiver o objeto completo.
    
- **Campo null vs Campo ausente**
    
	A query simples `{ campo: null }` retorna tanto documentos onde o campo possui o valor explicitamente nulo quanto documentos onde o campo está **ausente**.
    
	- Para filtrar apenas se o campo existe: `{ campo: { $exists: true } }`
	- Para filtrar apenas registros explicitamente nulos: `{ campo: { $exists: true, $eq: null } }`
- **updateMany / deleteMany sem filtro**
    
	Executar `db.collection.updateMany({}, ...)` ou `db.collection.deleteMany({})` afeta **TODOS** os documentos da coleção. Sempre valide o objeto de filtro antes da execução.
    
- **$push vs $addToSet**
    
	O operador `$push` adiciona o elemento ao array permitindo duplicatas. O `$addToSet` garante a unicidade dos elementos no array (comportamento de Set).
    
- **insertOne vs save() para _id duplicado**
    
	No contexto de desenvolvimento Java/Spring Data, o uso de `mongoTemplate.insert()` com um `_id` já existente gera uma `DuplicateKeyException`. O método `repository.save()` atua como um **UPSERT** (atualizando o registro se o ID existir).
    

> **Nota de Sintaxe:** Operadores de query (`$eq`, `$ne`, `$gt`, `$gte`, `$lt`, `$lte`, `$in`, `$nin`, `$and`, `$or`, `$not`, `$exists`) e operadores de atualização (`$set`, `$unset`, `$inc`, `$push`, `$pull`, `$addToSet`) utilizam sempre o prefixo `$`.
## 2. Indexação (Indexes)
- **Regra ESR (Equality, Sort, Range)**
    
	A ordem dos campos em um índice composto (Compound Index) é vital. Um índice definido como `{ a: 1, b: 1 }` suporta consultas que filtram por `a` ou consultas combinadas por `a` e `b`. No entanto, ele **não otimiza** buscas filtradas apenas por `b`.
    
- **TTL Index**
    
	A remoção de documentos expirados não é em tempo real. O processo interno do MongoDB avalia a expiração a cada 60 segundos aproximadamente. Documentos podem durar até 60 segundos a mais do que o definido em `expireAfterSeconds`.
    
- **drop() vs deleteMany({})**
    
	A operação `deleteMany({})` limpa os dados mas **preserva as definições de índices**. O comando `drop()` remove os dados, a coleção e todos os índices associados.
    
- **Multikey Index**
    
	Um índice composto **não pode possuir mais de um campo do tipo array**. Um índice mapeando `{ a: 1, b: 1 }` onde ambos os campos contêm arrays é inválido. Apenas um campo array é permitido por compound index.
    
- **Índice do _id**
    
	O índice no campo `_id` é criado automaticamente em todas as coleções, é estritamente único e **não pode ser deletado** sob nenhuma circunstância.
    

> **Dica de Otimização:** Use o método `explain('executionStats')` para validar o plano de execução. O cenário ideal para performance eficiente ocorre quando `nReturned == totalDocsExamined`, caracterizando um **IXSCAN** (bom) em vez de um custoso **COLLSCAN** (ruim).
## 3. Framework de Agregação (Aggregation Pipeline)
1. **Posicionamento do $match:** Deve ser inserido o mais cedo possível no pipeline. Quando posicionado no início, ele é capaz de aproveitar os índices da coleção e reduz a volumetria de dados processados pelos estágios subsequentes.
2. **Obrigatoriedade do _id no $group:** O estágio `$group` requer obrigatoriamente a declaração do campo `_id` (mesmo que seja `null`). Configurar `_id: null` cria um único grupo para todos os documentos. Configurar `_id: '$campo'` cria um grupo por valor do campo.
3. **Comportamento padrão do $unwind:** Por padrão, o estágio `$unwind` descarta documentos onde o array alvo é nulo ou inexistente. Caso precise mantê-los, ative a propriedade `preserveNullAndEmptyArrays: true`.
4. **Saída do $lookup:** O resultado do estágio de join `$lookup` é **sempre um Array**, mesmo que a relação seja de 1 para 1. Recomenda-se utilizar o estágio `$unwind` logo após para "achatar" a estrutura.
5. **Estágios de Busca Especializados:** Operadores como `$search` (Atlas Search) e `$vectorSearch` têm restrição severa de sintaxe: **devem ser obrigatoriamente o primeiro estágio** do pipeline.

> **Contagem de Elementos:** Utilize a sintaxe `$sum: 1` dentro do acumulador de grupo para realizar contagens de documentos no `$group`, ou utilize o estágio dedicado `$count`.
## 4. Modelagem de Dados (Data Modeling)
- **Limite de Tamanho do Documento:** Documentos BSON possuem um limite estrito de **16MB**. Estruturas embutidas que crescem de maneira ilimitada (unbounded arrays) violam essa restrição. Use relações por referência nesses cenários.
- **Desnormalização e Performance:** Diferente do modelo relacional clássico (onde se evita a redundância através de Joins), no MongoDB a **duplicação controlada de dados é aceitável e encorajada** para otimizar leituras e mitigar a necessidade de computações distribuídas em tempo de execução.
- **Critérios de Decisão:**
	- Acessados sempre juntos? -> Embed (Embutir)
	- Entidade independente ou compartilhada por muitos? -> Reference (Referência)
	- Cresce sem limite fixo? -> Reference (Referência)
## 5. Transações Multi-Documento
- **Requisito de Infraestrutura:** Transações que abrangem múltiplos documentos exigem a arquitetura de um **Replica Set**. Ambientes Atlas já são Replica Sets por padrão. Em ambientes locais, configure a inicialização com o parâmetro `-replSet`.
- **Atomicidade Nativa:** Operações aplicadas a um **único documento** já são nativamente atômicas e ACID pelo próprio design do banco, dispensando o overhead de transações. Transações só são necessárias para modificações em múltiplos documentos.
- **Integração com Spring:** A anotação `@Transactional` será completamente ignorada de forma silenciosa (sem lançar erros) se um Bean do tipo `MongoTransactionManager` não for explicitamente registrado no contexto da aplicação Java.
- **Write Concern Padrão:** Dentro de transações, o isolamento padrão aplicado é `writeConcern: majority`.
## 6. Tabelas Comparativas de Busca
### Comparativo: Text Index vs Atlas Search
- **Disponibilidade:**
	- Text Index ($text): Qualquer implantação MongoDB.
	- Atlas Search ($search): Apenas clusters hospedados no MongoDB Atlas.
- **Mecanismo (Engine):**
	- Text Index ($text): Nativo do MongoDB.
	- Atlas Search ($search): Apache Lucene integrado.
- **Fuzzy Search / Autocomplete / Facets / Highlighting:**
	- Text Index ($text): Não suportado nativamente.
	- Atlas Search ($search): Suportado nativamente com alta flexibilidade.
- **Relevance Scoring:**
	- Text Index ($text): Básico.
	- Atlas Search ($search): Avançado (TF-IDF).
- **Quantidade por Coleção:**
	- Text Index ($text): Apenas 1 índice de texto por coleção.
	- Atlas Search ($search): Múltiplos índices permitidos.
### Comparativo: Atlas Search vs Vector Search
- **Abordagem de Busca:**
	- Atlas Search: Busca textual baseada em palavras-chave (Lexical).
	- Vector Search: Busca semântica baseada em significado (Embeddings).
- **Operador do Pipeline:**
	- Atlas Search: `$search`
	- Vector Search: `$vectorSearch`
- **Posição no Stage:** Ambos devem ser obrigatoriamente o primeiro estágio do pipeline.
- **Requisito de Infraestrutura:**
	- Atlas Search: Disponível inclusive em instâncias gratuitas (M0).
	- Vector Search: Requer clusters dedicados (Tier M10 ou superior).
- **Metadado de Score:**
	- Atlas Search: `searchScore`
	- Vector Search: `vectorSearchScore`
## 7. Tabela de Referência Rápida (Quick Reference)
### Query Operators
- `$eq`, `$ne` -> Igual, Diferente
- `$gt`, `$gte` -> Maior que, Maior ou igual
- `$lt`, `$lte` -> Menor que, Menor ou igual
- `$in`, `$nin` -> Contido em lista, Não contido em lista
- `$and`, `$or`, `$not`, `$nor` -> Operadores lógicos (E, OU, NEGAÇÃO)
- `$exists` -> Validação de existência do campo (true/false)
- `$type` -> Filtra pelo tipo BSON do campo
- `$all` -> Array contém todos os valores especificados
- `$elemMatch` -> Garante que pelo menos um elemento do array cumpra múltiplos critérios simultâneos
- `$size` -> Valida o tamanho exato de um array
### Update Operators
- `$set`, `$unset` -> Define ou remove um campo do documento
- `$inc`, `$mul` -> Incrementa ou multiplica valores numéricos
- `$min`, `$max` -> Atualiza o campo apenas se o valor informado for menor/maior que o atual
- `$rename` -> Renomeia o nome de um campo
- `$push`, `$pull` -> Adiciona ou remove elementos de um array
- `$addToSet` -> Adiciona elementos a um array omitindo duplicatas
- `$pop` -> Remove o primeiro (-1) ou o último (1) elemento de um array
- `$currentDate` -> Define o campo com a data/hora atual
### Aggregation Stages
- `$match` -> Filtragem de documentos (equivalente ao WHERE)
- `$group` -> Agrupamento de registros com acumuladores (GROUP BY)
- `$sort` -> Ordenação de resultados (ORDER BY)
- `$project` -> Modelagem, inclusão, exclusão ou transformação de campos
- `$limit`, `$skip` -> Paginação (LIMIT e OFFSET)
- `$count` -> Conta os documentos do estágio atual
- `$unwind` -> Desconstrói um campo de array gerando um documento para cada elemento
- `$lookup` -> Executa a junção com outra coleção (JOIN)
- `$addFields` -> Adiciona novos campos mantendo os já existentes intactos
- `$out` -> Grava o resultado do pipeline em uma coleção específica
### Acumuladores de Grupo ($group)
- `$sum` -> Soma valores (ou utiliza `$sum: 1` para contagem)
- `$avg` -> Calcula a média aritmética
- `$min`, `$max` -> Obtém o valor mínimo ou máximo do grupo
- `$push` -> Cria um array com todos os valores encontrados no grupo
- `$addToSet` -> Cria um array contendo apenas valores únicos do grupo
- `$first`, `$last` -> Retorna o primeiro ou o último elemento do agrupamento