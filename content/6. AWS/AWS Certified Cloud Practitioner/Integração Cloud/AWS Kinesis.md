![[1. Engenharia de Software/attachments/38d56178-8ceb-4724-a818-9c99d06847fb/Attachments/Untitled.png|Untitled.png]]
AWS Kinesis é um conjunto de serviços de análise de dados em tempo real oferecido pela Amazon Web Services (AWS). Ele é projetado para coletar, processar e analisar grandes fluxos de dados em tempo real, permitindo que você obtenha insights rapidamente e reaja a eventos à medida que eles ocorrem.
O AWS Kinesis é dividido em três componentes principais:
1. **Kinesis Data Streams:**
	- **Funcionalidade:** Permite coletar e processar grandes fluxos de dados em tempo real. É ideal para cenários onde você precisa capturar grandes volumes de dados, como logs de aplicativos, dados de sensores, ou dados de jogos, e processá-los em tempo real.
	- **Processamento de Dados:** Os dados são divididos em "shards" e processados em paralelo. Você pode usar consumidores como AWS Lambda, Amazon EC2 ou outros para processar os dados.
	- **Durabilidade:** Os dados podem ser armazenados por um período de tempo configurável, permitindo que sejam reprocessados, se necessário.
2. **Kinesis Data Firehose:**
	- **Funcionalidade:** Simplifica o processo de carregar dados de streaming para destinos como Amazon S3, Amazon Redshift, Amazon Elasticsearch Service, e Splunk. Ele pode transformar e carregar dados em tempo real sem precisar gerenciar nenhum recurso de infraestrutura.
	- **Transformação de Dados:** Permite transformar os dados usando AWS Lambda antes de entregá-los ao destino.
3. **Kinesis Data Analytics:**
	- **Funcionalidade:** Permite analisar e processar fluxos de dados em tempo real usando SQL. É útil para criar aplicações de análise de streaming, como dashboards em tempo real, alertas, ou relatórios.
	- **Integração com Outras Fontes:** Pode consumir dados de Kinesis Data Streams e Kinesis Data Firehose, bem como de outras fontes, para realizar análises em tempo real.
O AWS Kinesis é amplamente utilizado em casos de uso que envolvem processamento de dados em tempo real, como análise de logs, monitoramento de atividades de usuários, coleta de dados de dispositivos IoT, processamento de transações financeiras, e muito mais. Ele ajuda as organizações a obter insights rápidos e agir sobre os dados em tempo real, em vez de esperar por processos de batch ou análises pós-evento.