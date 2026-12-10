## 1. Escolhendo o banco de dados correto
A AWS oferece diversos serviços de banco de dados, e a escolha depende principalmente do tipo de dados, modelo de acesso, necessidade de escalabilidade, desempenho e consistência da aplicação.
Uma forma simples de pensar:
|Serviço|Tipo|Principal utilização|
|---|---|---|
|RDS|Relacional|Aplicações SQL tradicionais|
|Aurora|Relacional|SQL com maior desempenho e disponibilidade|
|ElastiCache|Cache em memória|Reduzir latência e carga no banco|
|DynamoDB|NoSQL chave-valor/documento|Aplicações altamente escaláveis|
|S3|Object Storage|Arquivos, objetos e dados não estruturados|
|DocumentDB|NoSQL documental|Documentos no estilo MongoDB|
|Neptune|Grafo|Relacionamentos complexos entre entidades|
|Keyspaces|Wide-column / Cassandra|Aplicações distribuídas em grande escala|
|Timestream|Séries temporais|Dados relacionados a tempo|
A primeira decisão importante é entender **qual modelo de dados a aplicação precisa**.
---
# 2. Amazon RDS
O **Amazon RDS (Relational Database Service)** é um serviço gerenciado para bancos de dados relacionais.
Ele suporta mecanismos como:
- PostgreSQL
- MySQL
- MariaDB
- Oracle
- SQL Server
- IBM Db2
Em vez de instalar e administrar manualmente o banco em uma EC2, o RDS cuida de diversas tarefas operacionais.
### Principais características
O RDS oferece recursos como:
- Backups automatizados
- Patches
- Monitoramento
- Recuperação
- Escalabilidade vertical
- Multi-AZ
- Read Replicas
- Alta disponibilidade
### Quando usar?
Use RDS quando sua aplicação precisa de:
- SQL
- Tabelas relacionadas
- JOINs
- Transações relacionais
- Constraints
- Modelo tradicional de banco relacional
### Exemplo
Uma aplicação de e-commerce pode possuir:
```
customers
orders
products
payments
```
Essas entidades possuem relacionamentos entre si, tornando um banco relacional uma escolha natural.
---
# 3. Amazon Aurora
O **Amazon Aurora** é um banco de dados relacional desenvolvido pela AWS e compatível principalmente com **MySQL e PostgreSQL**.
Ele possui uma arquitetura otimizada para a nuvem e oferece alta disponibilidade e desempenho.
### Aurora x RDS
Uma diferença importante:
**RDS** é o serviço gerenciado que pode executar diferentes engines relacionais.
**Aurora** é uma engine de banco de dados criada pela AWS e disponibilizada através do RDS.
### Principais características
Aurora possui:
- Alta disponibilidade
- Armazenamento distribuído
- Replicação
- Failover
- Read Replicas
- Escalabilidade
- Compatibilidade com MySQL/PostgreSQL
### Aurora Serverless
O Aurora também possui opções Serverless, permitindo que a capacidade computacional seja ajustada conforme a demanda.
É útil para aplicações cuja utilização varia bastante.
---
# 4. Amazon ElastiCache
O **Amazon ElastiCache** é utilizado para criar **caches em memória**.
Os principais mecanismos são:
- Redis
- Memcached
Como os dados ficam em memória, o acesso pode ser muito mais rápido do que consultar um banco de dados tradicional.
### Exemplo
Imagine que uma aplicação recebe milhares de consultas para:
```
GET /products/123
```
Se o produto estiver no cache, a aplicação pode obter os dados rapidamente sem consultar o banco principal toda vez.
Fluxo:
```
Cliente
   ↓
Aplicação
   ↓
ElastiCache
   ↓
Banco de dados
```
Quando o dado está no cache:
```
Cliente
   ↓
Aplicação
   ↓
ElastiCache
```
### Principais benefícios
- Baixa latência
- Redução da carga no banco
- Alto desempenho
- Armazenamento em memória
### Quando usar?
É muito útil para:
- Sessões
- Cache de consultas
- Rankings
- Dados acessados frequentemente
- Informações temporárias
---
# 5. Amazon DynamoDB
O **Amazon DynamoDB** é um banco de dados **NoSQL** totalmente gerenciado.
Ele utiliza principalmente os modelos:
- Key-Value
- Document
DynamoDB é projetado para oferecer desempenho consistente e escalabilidade automática em grande escala.
### Estrutura
Uma tabela DynamoDB possui itens.
Por exemplo:
```
Users
userId    name       age
1         Raffael    27
2         João       30
```
O `userId` pode funcionar como chave de partição.
### Principais características
- Serverless
- Alta escalabilidade
- Baixa latência
- Alta disponibilidade
- Escalabilidade automática
- Integração com vários serviços AWS
### Quando usar?
DynamoDB é interessante quando:
- A aplicação precisa de grande escala
- O modelo relacional não é necessário
- As consultas são conhecidas antecipadamente
- É necessário baixa latência
- A aplicação possui grande quantidade de requisições
### Atenção
DynamoDB não é simplesmente um "MySQL mais rápido".
Ele utiliza um modelo diferente e exige que você pense principalmente em:
- Chaves
- Padrões de acesso
- Partition Key
- Sort Key
- Índices
---
# 6. Amazon S3
O **Amazon S3 (Simple Storage Service)** não é um banco de dados tradicional.
Ele é um serviço de **Object Storage**.
É utilizado para armazenar objetos, como:
- Imagens
- Vídeos
- PDFs
- Documentos
- Backups
- Arquivos estáticos
- Logs
- Datasets
Os objetos ficam armazenados dentro de **Buckets**.
Exemplo:
```
Bucket: minha-aplicacao
/images/foto1.jpg
/images/foto2.jpg
/documents/contrato.pdf
/videos/video.mp4
```
### Quando usar S3?
Use S3 quando o objetivo principal é armazenar arquivos ou objetos.
Por exemplo:
```
Aplicação
    ↓
S3
    ↓
foto.jpg
```
Em uma aplicação web, normalmente não é uma boa ideia armazenar grandes arquivos diretamente no RDS ou DynamoDB.
Uma abordagem comum é:
```
Banco de dados
    ↓
URL / referência do arquivo
S3
    ↓
Arquivo real
```
---
# 7. Amazon DocumentDB
O **Amazon DocumentDB** é um banco de dados NoSQL orientado a documentos.
Ele foi desenvolvido para ser compatível com workloads que utilizam **MongoDB**.
Os dados são armazenados em documentos semelhantes a JSON/BSON.
Exemplo:
```json
{
  "name": "Raffael",
  "age": 27,
  "skills": [
    "Java",
    "AWS",
    "Docker"
  ]
}
```
Esse modelo é interessante quando os dados possuem estrutura flexível.
### Quando usar?
É adequado para aplicações que trabalham com:
- Documentos
- Dados sem estrutura rígida
- JSON
- Catálogos
- Perfis de usuários
- Conteúdo de aplicações
---
# 8. Amazon Neptune
O **Amazon Neptune** é um banco de dados orientado a **grafos**.
Ele é projetado para trabalhar com dados em que os **relacionamentos** são tão importantes quanto os próprios dados.
Um grafo pode ser representado como:
```
Raffael
   ↓ amigo
João
   ↓ trabalha_com
Maria
```
Ou:
```
Pessoa → comprou → Produto
Pessoa → segue → Pessoa
Pessoa → pertence → Grupo
```
### Quando usar?
Neptune é útil em aplicações como:
- Redes sociais
- Sistemas de recomendação
- Detecção de fraude
- Knowledge Graphs
- Redes de relacionamento
- Sistemas em que existem muitos relacionamentos entre entidades
### Ideia principal
Se o problema principal da aplicação é descobrir:

> "Quem está relacionado com quem?"
um banco de grafos pode ser uma ótima escolha.
---
# 9. Amazon Keyspaces
O **Amazon Keyspaces** é um banco de dados compatível com **Apache Cassandra**.
Ele utiliza o modelo de banco de dados conhecido como **wide-column**.
É projetado para aplicações distribuídas que precisam lidar com grandes volumes de dados e grande quantidade de requisições.
### Principais características
- Serverless
- Alta escalabilidade
- Alta disponibilidade
- Compatibilidade com Cassandra
- Arquitetura distribuída
### Quando usar?
É indicado principalmente para aplicações que:
- Precisam de grande escala
- Possuem workloads distribuídos
- Utilizam o modelo Cassandra
- Precisam de alta disponibilidade
- Precisam lidar com grandes volumes de dados
---
# 10. Amazon Timestream
O **Amazon Timestream** é um banco de dados especializado em **time series**, ou séries temporais.
Séries temporais são dados associados a um determinado momento no tempo.
Exemplo:
```
10:00 → CPU = 40%
10:01 → CPU = 45%
10:02 → CPU = 52%
10:03 → CPU = 60%
```
### Exemplos de utilização
Timestream pode ser usado para:
- Métricas de aplicações
- Monitoramento
- IoT
- Sensores
- Dados de dispositivos
- Telemetria
- Métricas de infraestrutura
### Por que não usar um banco tradicional?
Porque o Timestream é otimizado para workloads em que os dados são continuamente registrados ao longo do tempo.
---
# 11. Como escolher o banco de dados?
Uma maneira simples de memorizar:
### Precisa de SQL?
Use:
```
RDS
Aurora
```
### Precisa de cache em memória?
Use:
```
ElastiCache
```
### Precisa de NoSQL altamente escalável?
Use:
```
DynamoDB
```
### Precisa armazenar arquivos?
Use:
```
S3
```
### Precisa armazenar documentos no estilo MongoDB?
Use:
```
DocumentDB
```
### Precisa representar relacionamentos complexos?
Use:
```
Neptune
```
### Precisa de Cassandra / wide-column?
Use:
```
Keyspaces
```
### Precisa de dados relacionados a tempo?
Use:
```
Timestream
```
---
# 12. Resumo para prova AWS SAA
|Necessidade|Serviço|
|---|---|
|Banco relacional tradicional|RDS|
|Banco relacional otimizado pela AWS|Aurora|
|Cache em memória|ElastiCache|
|NoSQL Key-Value/Document|DynamoDB|
|Armazenamento de objetos|S3|
|Banco de documentos compatível com MongoDB|DocumentDB|
|Banco de grafos|Neptune|
|Cassandra / Wide-column|Keyspaces|
|Séries temporais|Timestream|
## Regra mental
```
SQL → RDS / Aurora
Cache → ElastiCache
NoSQL → DynamoDB
Arquivos → S3
Documentos → DocumentDB
Relacionamentos → Neptune
Cassandra → Keyspaces
Tempo → Timestream
```
O ponto mais importante para a prova é **não tentar decorar apenas os nomes dos serviços**. Procure identificar o tipo de problema apresentado na questão.
Por exemplo:

> "A aplicação precisa armazenar imagens."
Pense:
```
Objeto/arquivo → S3
```

> "A aplicação precisa de um banco NoSQL com escala enorme e baixa latência."
Pense:
```
NoSQL → DynamoDB
```

> "A aplicação precisa descobrir relacionamentos entre pessoas."
Pense:
```
Grafo → Neptune
```

> "A aplicação precisa armazenar métricas de sensores ao longo do tempo."
Pense:
```
Time Series → Timestream
```
Essa associação entre **problema → modelo de dados → serviço AWS** é uma das formas mais eficientes de resolver questões sobre bancos de dados na certificação SAA.