## 1. Amazon Athena
O **Amazon Athena** é um serviço de consulta de dados **serverless** que permite executar consultas SQL diretamente sobre dados armazenados no **Amazon S3**.
Você não precisa criar servidores, clusters ou bancos de dados para consultar os dados.
### Como funciona
Imagine que você possui arquivos no S3:
```
S3
└── vendas/
    ├── vendas-2025.csv
    ├── vendas-2026.csv
    └── clientes.csv
```
O Athena pode executar consultas SQL nesses arquivos:
```sql
SELECT produto, SUM(valor)
FROM vendas
GROUP BY produto;
```
### Características
- Serverless.
- Usa SQL para consultar os dados.
- Normalmente utilizado com dados armazenados no S3.
- Não precisa carregar os dados para um banco de dados tradicional.
- Muito útil para análise ad-hoc.
- Pode consultar formatos como CSV, JSON, Parquet e ORC.
- Integra-se com o AWS Glue Data Catalog.
### Athena e S3
Uma ideia importante:
```
Amazon S3
   |
   | Dados
   v
Amazon Athena
   |
   | SQL
   v
Resultado da consulta
```
O S3 funciona como armazenamento e o Athena como mecanismo de consulta.
### Athena vs banco de dados tradicional
|Athena|Banco tradicional|
|---|---|
|Serverless|Normalmente requer infraestrutura|
|Consulta dados no S3|Dados geralmente ficam no próprio banco|
|SQL|SQL|
|Excelente para análise|Excelente para aplicações transacionais|
|Data Lake|OLTP/OLAP dependendo do banco|
### Quando usar?
Use Athena quando precisar:
- Analisar grandes quantidades de dados no S3.
- Fazer consultas ocasionais.
- Criar análises sobre um Data Lake.
- Evitar manter infraestrutura de banco de dados.
---
# 2. Amazon Redshift
O **Amazon Redshift** é um **Data Warehouse** da AWS voltado para análise de grandes volumes de dados.
Enquanto o Athena consulta dados diretamente no S3, o Redshift é um sistema de armazenamento e processamento analítico próprio.
### Principal objetivo
O Redshift é utilizado principalmente para:
- BI.
- Relatórios.
- Dashboards.
- Analytics.
- Consultas complexas.
- Processamento de grandes volumes de dados.
### Data Warehouse
Um Data Warehouse é projetado para análise de dados.
Exemplo:
```
Aplicações
   |
   v
Bancos transacionais
   |
   v
ETL / ELT
   |
   v
Redshift
   |
   v
BI / Analytics
```
### Redshift vs Athena
Essa é uma diferença importante para a prova:
|Athena|Redshift|
|---|---|
|Serverless|Data Warehouse|
|Consulta dados no S3|Armazena/processa dados para analytics|
|Excelente para consultas ad-hoc|Excelente para analytics recorrente|
|Paga principalmente pelas consultas|Paga pela infraestrutura/capacidade utilizada|
|Muito associado a Data Lakes|Muito associado a Data Warehouses|
O Redshift também possui integração com o S3 e pode trabalhar com dados externos.
### Redshift Serverless
Existe também o **Redshift Serverless**, que permite utilizar Redshift sem precisar gerenciar a infraestrutura de clusters diretamente.
---
# 3. Amazon OpenSearch Service
O **Amazon OpenSearch Service** é utilizado para **pesquisa, análise e visualização de dados**, principalmente quando é necessário realizar buscas rápidas em grandes volumes de informações.
É baseado no projeto open source **OpenSearch**, que surgiu a partir do Elasticsearch.
### Exemplos de utilização
Pode ser utilizado para:
- Logs de aplicações.
- Monitoramento.
- Busca textual.
- Análise de eventos.
- Observabilidade.
- Dashboards.
- Análise de documentos.
Exemplo:
```
Aplicação
   |
   v
Logs
   |
   v
OpenSearch
   |
   +--> Pesquisa
   |
   +--> Análise
   |
   +--> Dashboards
```
### OpenSearch vs banco de dados
OpenSearch não deve ser tratado simplesmente como substituto de PostgreSQL, MySQL ou DynamoDB.
Seu foco principal é:
**pesquisa + análise + observabilidade.**
---
# 4. Amazon EMR
**Amazon EMR (Elastic MapReduce)** é um serviço utilizado para processamento de grandes volumes de dados utilizando frameworks de Big Data.
Pode trabalhar com tecnologias como:
- Apache Spark.
- Hadoop.
- Hive.
- Presto/Trino, dependendo da configuração.
- Outros frameworks do ecossistema de Big Data.
### Exemplo
Imagine milhões ou bilhões de registros:
```
S3
 |
 v
EMR
 |
 +--> Apache Spark
 |
 v
Processamento
 |
 v
Resultados
```
O EMR pode processar esses dados de forma distribuída.
### EMR vs Redshift
**EMR:**
Focado em processamento distribuído e frameworks de Big Data.
**Redshift:**
Focado principalmente em Data Warehouse e consultas analíticas SQL.
---
# 5. Amazon QuickSight
O **Amazon QuickSight** é um serviço de **Business Intelligence (BI)** da AWS.
Ele permite criar:
- Dashboards.
- Gráficos.
- Relatórios.
- Visualizações.
- Análises de dados.
Pode consumir dados de diferentes fontes.
Exemplo:
```
S3
 |
Redshift
 |
Athena
 |
RDS
 |
 v
QuickSight
 |
 v
Dashboards
```
### Importante
QuickSight não é o serviço responsável por armazenar ou processar os dados primariamente.
Ele é principalmente a camada de:
**visualização + BI + dashboards.**
---
# 6. AWS Glue
O **AWS Glue** é um serviço **serverless de ETL** e integração de dados.
ETL significa:
- **Extract** — Extrair.
- **Transform** — Transformar.
- **Load** — Carregar.
### Exemplo
Você pode ter:
```
S3
 |
 | Dados brutos
 v
AWS Glue
 |
 | Transformação
 v
Dados organizados
 |
 v
S3 / Redshift
```
### Glue Data Catalog
Um dos componentes mais importantes do Glue é o **Glue Data Catalog**.
Ele funciona como um catálogo de metadados dos dados.
Por exemplo:
```
Tabela: vendas
Colunas:
- id
- produto
- valor
- data
```
O Glue pode descobrir automaticamente informações sobre os dados usando crawlers.
### Glue Crawler
O **Crawler** analisa os dados e pode identificar:
- Estrutura.
- Tabelas.
- Colunas.
- Tipos de dados.
- Partições.
Essas informações são registradas no **Glue Data Catalog**.
### Glue e Athena
Uma arquitetura muito comum:
```
S3
 |
 v
Glue Crawler
 |
 v
Glue Data Catalog
 |
 v
Athena
 |
 v
SQL
```
O Athena utiliza o catálogo para saber como interpretar os dados armazenados no S3.
---
# 7. AWS Lake Formation
O **AWS Lake Formation** ajuda a criar, administrar, proteger e governar um **Data Lake** na AWS.
Um Data Lake normalmente utiliza o S3 como armazenamento central de dados.
### Exemplo
```
              Data Lake
                  |
                 S3
                  |
       +----------+----------+
       |                     |
   Dados brutos          Dados tratados
       |                     |
       +----------+----------+
                  |
           Lake Formation
                  |
       Controle e governança
```
### Principais responsabilidades
O Lake Formation ajuda a controlar:
- Quem pode acessar os dados.
- Quais tabelas podem ser acessadas.
- Quais colunas podem ser acessadas.
- Permissões sobre dados.
- Governança do Data Lake.
- Descoberta e organização dos dados.
### Lake Formation vs Glue
Uma maneira simples de diferenciar:
**Glue:**
Integração, ETL e catálogo de dados.
**Lake Formation:**
Governança, segurança e gerenciamento do Data Lake.
Eles podem trabalhar juntos.
---
# 8. Amazon Managed Service for Apache Flink
O **Amazon Managed Service for Apache Flink** é utilizado para processamento de dados em **streaming**, ou seja, dados que chegam continuamente.
Em vez de esperar os dados serem armazenados para depois processá-los, o sistema pode processá-los praticamente em tempo real.
### Exemplo
Imagine uma aplicação gerando eventos:
```
Aplicação
   |
   v
Eventos contínuos
   |
   v
Streaming
   |
   v
Apache Flink
   |
   v
Processamento em tempo real
```
Pode ser utilizado para:
- Analytics em tempo real.
- Detecção de eventos.
- Processamento de streams.
- Monitoramento.
- Cálculos sobre eventos que chegam continuamente.
### Batch vs Streaming
**Batch:**
```
100 GB de dados
      |
      v
Processar tudo
      |
      v
Resultado
```
**Streaming:**
```
Evento -> Processa
Evento -> Processa
Evento -> Processa
Evento -> Processa
```
O Flink é especialmente útil no segundo cenário.
---
# 9. Amazon MSK — Managed Streaming for Apache Kafka
O **Amazon MSK** é o serviço gerenciado da AWS para **Apache Kafka**.
Kafka é uma plataforma utilizada para trabalhar com **event streaming** e mensagens/eventos em grande escala.
### Exemplo
```
Aplicação A
     |
     v
   Kafka
     |
     +------> Aplicação B
     |
     +------> Aplicação C
     |
     +------> Aplicação D
```
Os produtores enviam eventos para o Kafka e consumidores podem processar esses eventos.
### Exemplos
Imagine um e-commerce:
```
Pedido criado
     |
     v
Kafka
     |
     +--> Serviço de pagamento
     |
     +--> Serviço de estoque
     |
     +--> Serviço de entrega
     |
     +--> Analytics
```
### MSK vs SQS
Essa diferença é muito importante.
**SQS:**
Focado em filas de mensagens.
```
Producer -> Queue -> Consumer
```
**Kafka/MSK:**
Focado em **event streaming**, com tópicos, partições, consumidores e retenção de eventos.
```
Producer
    |
    v
Kafka Topic
    |
    +--> Consumer A
    |
    +--> Consumer B
    |
    +--> Consumer C
```
Kafka permite que diferentes consumidores processem o mesmo fluxo de eventos de maneira independente.
---
# 10. Big Data Ingestion Pipeline
Uma **Data Ingestion Pipeline** é uma arquitetura responsável por coletar dados de diferentes fontes e levá-los para sistemas de armazenamento e análise.
Uma arquitetura típica pode ser:
```
Aplicações
    |
    v
Amazon MSK
    |
    v
Processamento
    |
    v
Amazon S3
    |
    v
AWS Glue
    |
    v
Glue Data Catalog
    |
    +------> Athena
    |
    +------> Redshift
    |
    +------> EMR
              |
              v
          QuickSight
```
Outra arquitetura pode utilizar streaming:
```
Fontes de dados
      |
      v
     MSK
      |
      v
Apache Flink
      |
      v
     S3
      |
      v
    Glue
      |
      v
 Athena / Redshift
      |
      v
 QuickSight
```
Cada serviço possui uma responsabilidade diferente.
---
# 11. Como os serviços se relacionam
Uma maneira simples de organizar todos esses serviços é pensar em um pipeline de dados.
## Ingestão
Responsável por receber os dados.
**Amazon MSK**
```
Aplicações
    |
    v
   MSK
```
---
## Armazenamento
**Amazon S3**
Pode funcionar como base de um Data Lake.
```
Dados
 |
 v
S3
```
---
## Processamento
**EMR**
Processamento distribuído de Big Data.
**Apache Flink**
Processamento de dados em streaming.
**AWS Glue**
ETL e transformação de dados.
---
## Catálogo
**AWS Glue Data Catalog**
Mantém metadados sobre os dados.
```
S3
 |
 v
Glue Crawler
 |
 v
Glue Data Catalog
```
---
## Governança
**AWS Lake Formation**
Gerencia segurança, permissões e governança do Data Lake.
---
## Consulta
**Athena**
Consulta dados no S3 usando SQL.
---
## Data Warehouse
**Redshift**
Armazena e processa dados para analytics e BI.
---
## Pesquisa e observabilidade
**OpenSearch**
Pesquisa, análise de logs, observabilidade e busca textual.
---
## Visualização
**QuickSight**
Transforma dados em dashboards e visualizações.
---
# 12. Comparação dos principais serviços
|Serviço|Principal finalidade|
|---|---|
|**Athena**|Consultar dados no S3 usando SQL|
|**Redshift**|Data Warehouse e Analytics|
|**OpenSearch**|Pesquisa, logs e observabilidade|
|**EMR**|Processamento distribuído de Big Data|
|**QuickSight**|BI, dashboards e visualização|
|**Glue**|ETL, integração e catálogo de dados|
|**Lake Formation**|Governança e segurança de Data Lakes|
|**Apache Flink**|Processamento de dados em streaming|
|**MSK**|Streaming de eventos com Apache Kafka|
|**S3**|Armazenamento de objetos e Data Lake|
---
# 13. Como diferenciar rapidamente na prova
Uma boa forma de memorizar:
### "Quero consultar arquivos no S3 com SQL"
**Athena**
```
S3 + SQL = Athena
```
### "Quero um Data Warehouse"
**Redshift**
```
Data Warehouse = Redshift
```
### "Quero pesquisar logs e fazer observabilidade"
**OpenSearch**
```
Logs + Search = OpenSearch
```
### "Quero processamento de Big Data"
**EMR**
```
Big Data + Spark/Hadoop = EMR
```
### "Quero dashboards"
**QuickSight**
```
BI + Dashboard = QuickSight
```
### "Quero ETL"
**Glue**
```
ETL + Data Catalog = Glue
```
### "Quero governança de Data Lake"
**Lake Formation**
```
Data Lake + Governance = Lake Formation
```
### "Quero processamento de streaming"
**Managed Service for Apache Flink**
```
Streaming + Processing = Flink
```
### "Quero Kafka gerenciado"
**Amazon MSK**
```
Kafka gerenciado = MSK
```
---
# 14. Arquitetura completa para memorizar
Uma arquitetura de Data & Analytics pode ser visualizada assim:
```
                   FONTES
                     |
       +-------------+-------------+
       |             |             |
    Aplicações     Logs        Eventos
       |             |             |
       +-------------+-------------+
                     |
                    MSK
                     |
                     v
                  Flink
                     |
                     v
                    S3
              Data Lake
                     |
          +----------+----------+
          |                     |
       Glue ETL           Glue Crawler
          |                     |
          |                     v
          |              Glue Data Catalog
          |                     |
          +----------+----------+
                     |
        +------------+------------+
        |            |            |
      Athena      Redshift       EMR
        |            |            |
        +------------+------------+
                     |
                     v
                QuickSight
                     |
                     v
                 Dashboards
```
O **Lake Formation** atua transversalmente na governança e controle de acesso aos dados do Data Lake.
O **OpenSearch** pode atuar em paralelo para cenários de busca, logs e observabilidade.
---
# 15. O que mais importa para a AWS SAA
Para a prova, não é necessário decorar todos os detalhes internos desses serviços. O mais importante é reconhecer **qual serviço resolve determinado problema**.
Memorize principalmente:
```
S3
 |
 +--> Athena      = consultar com SQL
 |
 +--> Glue        = ETL + catálogo
 |
 +--> Lake        = Data Lake
      Formation   + governança
Redshift           = Data Warehouse
EMR                = Big Data / Spark / Hadoop
OpenSearch         = Busca / Logs / Observabilidade
QuickSight         = BI / Dashboards
MSK                = Apache Kafka / Event Streaming
Flink              = Processamento de Streaming
```
A distinção mais importante é:
**Data Lake → S3**
**Consulta SQL sobre Data Lake → Athena**
**ETL → Glue**
**Governança do Data Lake → Lake Formation**
**Data Warehouse → Redshift**
**Big Data com Spark/Hadoop → EMR**
**Streaming com Kafka → MSK**
**Processamento de streaming → Flink**
**Busca e logs → OpenSearch**
**Dashboards e BI → QuickSight**