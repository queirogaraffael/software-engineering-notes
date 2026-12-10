Este documento serve como **mapa mental e material de estudo prévio** para o _MongoDB Java Developer Path_. A ideia é que você chegue ao curso **já entendendo os conceitos-chave**, evitando aprender tudo do zero e focando no que realmente importa: **modelagem, performance e integração com Java/Spring**.
---
## Visão Geral do Path
O aprendizado se organiza em **quatro grandes camadas**:
1. **Fundamentos do MongoDB e MongoDB Atlas**
2. **Modelo de dados e operações CRUD**
3. **Performance, agregações e recursos avançados**
4. **Integração real com Java e Spring Data**

> Se você vem de **Java + Spring + SQL**, o principal desafio **não é sintaxe**, mas sim **mudar a forma de pensar dados**.
---
## 1 - MongoDB e Atlas — Fundamentos Essenciais
### O que é MongoDB
- Banco de dados **NoSQL orientado a documentos**
- Dados armazenados em **BSON (Binary JSON)**
- Estrutura principal:
	- **Database**
	- **Collections**
	- **Documents**
Analogias úteis:
- Documento ≈ objeto Java serializado
- Collection ≈ conjunto de objetos similares (não necessariamente idênticos)
### MongoDB Atlas
O Atlas é o **DBaaS oficial do MongoDB**.
Ele gerencia:
- Clusters
- Backups automáticos
- Replicação e alta disponibilidade
- Escalabilidade horizontal
- Segurança (IP Whitelist, usuários, roles)
Você aprenderá a:
- Criar e configurar clusters
- Conectar usando _connection strings_
- Entender diferenças entre **Shared**, **Dedicated** e **Serverless**

> Mentalidade-chave: _o banco deixa de ser infraestrutura e vira serviço._
---
## 2 - Modelo de Documento e Modelagem de Dados
### Document Model
O MongoDB **não impõe esquema rígido** como bancos relacionais.
Exemplo conceitual de documento:
```json
{
  "_id": "ObjectId(...)" ,
  "name": "Raffael",
  "skills": ["Java", "Spring", "MongoDB"],
  "experience": {
    "years": 3,
    "backend": true
  }
}
```
### Tipos de dados mais importantes
- `ObjectId`
- `String`, `Number`, `Boolean`
- `Array`
- `Embedded Documents`
- `Date`, `Decimal128`
### Modelagem: Embedded vs Referenced
Este é um **ponto crítico de arquitetura**.
**Embedded Documents**
- Dados fortemente relacionados
- Leitura mais rápida
- Menos necessidade de múltiplas queries
**Referenced Documents**
- Dados grandes ou reutilizáveis
- Evita duplicação
- Maior flexibilidade

> Regra prática: _dados acessados juntos devem ser armazenados juntos._
---
## 3 - Ferramentas de Interação
### mongosh (Mongo Shell)
Interface de linha de comando para:
- Criar databases e collections
- Executar CRUD
- Testar queries rapidamente
Comandos essenciais:
- `insertOne`, `insertMany`
- `find`
- `updateOne`
- `deleteOne`
### MongoDB Compass
- GUI oficial do MongoDB
- Visualização de documentos
- Criação e análise de índices
- Uso do **Explain Plan** para performance
Ideal para **debug e análise**, não para automação.
### MongoDB VS Code Extension
- Execução de _Playgrounds_ no editor
- Testes rápidos enquanto desenvolve
- Integração direta com o fluxo de código
---
## 4 - CRUD Operations — Base do MongoDB
### Create & Read
- `insertOne`, `insertMany`
- `find`, `findOne`
- Operadores de filtro:
	- `$eq`, `$gt`, `$lt`
	- `$in`, `$and`, `$or`
### Update & Delete
- `replaceOne`
- `updateOne`, `updateMany`
- Operadores:
	- `$set`
	- `$unset`
	- `$inc`
### Modificadores de resultado
- `sort`
- `limit`
- `skip`
- `countDocuments`

> Pergunta que você deve se fazer sempre:
> 
> “Essa query escala bem com milhões de documentos?”
---
## 5 - MongoDB com Java — Driver Oficial
### Conexão
- Uso do **MongoDB Java Driver**
- Objetos centrais:
	- `MongoClient`
	- `MongoDatabase`
	- `MongoCollection<Document>`
### CRUD em Java
- Uso de `Document` ou POJOs
- Queries com:
	- Filters
	- Updates
	- Projections
Exemplo conceitual:
```java
collection.find(eq("status", "ACTIVE"));
```
Importante:
- Não é ORM
- É acesso direto ao banco
Comparação mental:
- JPA → abstração pesada
- Mongo Driver → controle explícito
---
## 6 - Índices — Performance de Verdade
### Por que índices são críticos
Sem índices:
- MongoDB faz **COLLSCAN**
- Performance degrada rapidamente
### Tipos de índices
- Single field
- Compound (ordem dos campos importa)
- Multikey (arrays)
Você aprenderá a:
- Criar índices
- Remover índices
- Avaliar impacto nas queries

> Toda query frequente deve nascer **com índice pensado**.
---
## 7 - Aggregation Framework
### Conceito
Equivalente funcional a:
```sql
SELECT ... GROUP BY ... HAVING ...
```
Mas baseado em **Pipeline**:
```
$match → $group → $sort → $project
```
### Estágios mais importantes
- `$match`
- `$group`
- `$project`
- `$sort`
- `$lookup` (join-like)
- `$unwind`
Usado para:
- Relatórios
- Métricas
- Dashboards
### Aggregation com Java
- Pipelines construídos via API Java
- Mais verboso, porém seguro e tipado
---
## 8 - Transações e ACID
- MongoDB suporta **transações multi-documento**
- Funciona melhor em **Replica Sets**
Quando usar:
- Operações críticas
- Necessidade de consistência forte
Quando evitar:
- Alto volume
- Casos sensíveis à latência

> MongoDB não é anti-transação, mas **não foi feito para abuso**.
---
## 9 - Atlas Search
- Full-text search nativo
- Baseado em **Apache Lucene**
- Muito mais poderoso que `$text`
Você aprenderá:
- Criar search indexes
- Fazer buscas textuais avançadas
- Trabalhar com score e relevância
Use quando:
- Busca complexa
- Ranking
- Filtros combinados
---
## 10 - Spring Data MongoDB (Eletivo Crucial)
### Componentes principais
- `MongoRepository`
- `MongoTemplate`
- Anotações:
	- `@Document`
	- `@Id`
	- `@Field`
	- `@Indexed`
Comparação mental:
- JPA + SQL → esquema rígido
- Spring Data Mongo → flexível, exige boa modelagem

> Abstração ajuda, mas **não corrige modelagem ruim**.
---
## O que ter claro antes de começar o curso
- MongoDB **não é SQL sem JOIN**
- Modelagem é decisão de arquitetura
- Índices são requisito, não detalhe
- Driver Java ≠ ORM
- Atlas resolve infra, não lógica de negócio
---
## Sugestão de Estudo Prévio
1. Revisar **Document vs Relational**
2. Estudar **Embedded vs Referenced**
3. Exercício mental:

> “Como eu modelaria meu projeto de hotel usando MongoDB?”