![[1. Engenharia de Software/attachments/5c3a0e24-4f82-4890-a387-42d00e6b124f/Attachments/Untitled.png|Untitled.png]]
Amazon Glue é um serviço de ETL (Extração, Transformação e Carregamento) totalmente gerenciado pela Amazon Web Services (AWS). Ele é projetado para ajudar a preparar e carregar dados para análise, oferecendo uma plataforma fácil de usar para catalogar, limpar, enriquecer e mover dados entre diferentes fontes de dados e destinos.
### Características do Amazon Glue
1. **Catálogo de Dados**:
	- **Catalogação Automática**: Glue pode descobrir e catalogar automaticamente metadados de fontes de dados como bancos de dados, armazenamentos de objetos (como Amazon S3), e fluxos de dados. O catálogo de dados é um repositório centralizado para armazenar metadados, que facilita a pesquisa e o acesso aos dados.
	- **Integração com AWS Lake Formation**: Pode ser integrado com o AWS Lake Formation para gerenciar permissões de acesso aos dados de maneira centralizada.
2. **Jobs de ETL**:
	- **Transformação de Dados**: Amazon Glue pode transformar dados usando scripts baseados em Apache Spark, uma estrutura de processamento de dados de código aberto. Ele suporta Python (PySpark) e Scala para escrever scripts de ETL.
	- **Gerador de Código Automático**: Glue pode gerar automaticamente scripts de ETL com base nos dados de entrada, o que reduz a quantidade de código que os desenvolvedores precisam escrever.
3. **Crawlers**:
	- **Descoberta de Esquema**: Crawlers são usados para percorrer suas fontes de dados, descobrir esquemas e dados, e então armazenar essa informação no catálogo de dados.
	- **Atualizações Periódicas**: Os crawlers podem ser agendados para executar periodicamente e manter o catálogo de dados atualizado com mudanças nos esquemas e novos dados.
4. **Glue DataBrew**:
	- **Preparação de Dados**: Uma ferramenta de preparação de dados que permite aos usuários explorar, limpar e normalizar dados sem a necessidade de escrever código. Ideal para usuários de negócios que querem preparar dados para análise.
5. **Integração com Outros Serviços AWS**:
	- **Amazon S3, RDS, Redshift, e mais**: Glue pode conectar-se a uma variedade de serviços de armazenamento e banco de dados da AWS, incluindo Amazon S3, Amazon RDS, Amazon Redshift, e Amazon DynamoDB.
	- **Streaming de Dados**: Pode processar fluxos de dados em tempo real, integrando-se com serviços como Amazon Kinesis e Apache Kafka.
6. **Escalabilidade e Gerenciamento de Recursos**:
	- **Escalabilidade Automática**: Glue gerencia automaticamente a infraestrutura necessária para executar trabalhos de ETL, escalando conforme necessário para lidar com grandes volumes de dados.
	- **Gerenciamento de Dependências**: Permite definir dependências entre diferentes tarefas de ETL, ajudando a orquestrar fluxos de trabalho complexos.
### Casos de Uso
- **Data Warehousing**: Preparação e carregamento de dados para data warehouses, como Amazon Redshift.
- **Data Lakes**: Catalogação e preparação de dados em data lakes, facilitando o acesso e análise.
- **Análise e Ciência de Dados**: Limpeza e transformação de dados para análise avançada e modelagem preditiva.
- **Integração de Dados**: Agregação de dados de múltiplas fontes para criar uma visão unificada.
Amazon Glue é uma ferramenta poderosa para gerenciar o pipeline de dados em ambientes de análise de dados e Big Data. Ela permite que empresas de todos os tamanhos gerenciem e transformem grandes volumes de dados de maneira eficiente e segura.