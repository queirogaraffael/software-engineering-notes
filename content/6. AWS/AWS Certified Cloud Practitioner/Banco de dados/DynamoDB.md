- É freetier
- É serverless
Amazon DynamoDB é um serviço de banco de dados NoSQL totalmente gerenciado oferecido pela Amazon Web Services (AWS). Ele é projetado para fornecer desempenho rápido e previsível com escalabilidade automática. DynamoDB é uma solução flexível e de alta disponibilidade, que pode lidar com grandes volumes de dados e tráfego de aplicativos.
### Características do Amazon DynamoDB
1. **Modelo de Dados NoSQL**:
	- **Chave-Valor e Documentos**: DynamoDB armazena dados em formato de chave-valor e como documentos JSON, permitindo flexibilidade na estrutura dos dados.
	- **Esquema Flexível**: Ao contrário dos bancos de dados relacionais, DynamoDB não exige que você defina um esquema rígido para suas tabelas, permitindo adicionar e remover atributos conforme necessário.
2. **Desempenho Rápido e Escalável**:
	- **Latência de Milissegundos**: Projetado para fornecer latência de milissegundos em qualquer escala, mesmo com grandes volumes de dados e tráfego.
	- **Escalabilidade Automática**: DynamoDB ajusta automaticamente a capacidade de leitura e gravação para lidar com o aumento ou diminuição da carga de trabalho, garantindo desempenho consistente.
3. **Alta Disponibilidade e Durabilidade**:
	- **Replicação Multirregional**: DynamoDB replica automaticamente os dados em várias regiões e zonas de disponibilidade, proporcionando alta disponibilidade e recuperação de desastres.
	- **Backups e Recuperação**: Suporte para backups automáticos e sob demanda, além de capacidade de recuperação pontual (PITR) para restaurar dados a um estado anterior.
4. **Segurança**:
	- **Criptografia de Dados**: Suporte para criptografia em trânsito e em repouso, protegendo os dados contra acesso não autorizado.
	- **Controle de Acesso Granular**: Integração com AWS Identity and Access Management (IAM) para gerenciar permissões detalhadas de acesso aos dados.
5. **Transações**:
	- **Consistência Forte e Eventual**: DynamoDB oferece consistência eventual por padrão, mas permite consistência forte para leituras, garantindo que a leitura sempre retorne o valor mais recente.
	- **Suporte para Transações**: Permite operações ACID (Atomicidade, Consistência, Isolamento, Durabilidade) para garantir a integridade dos dados.
6. **Streams e Integrações**:
	- **DynamoDB Streams**: Permite capturar mudanças em tabelas DynamoDB em tempo real, útil para replicação de dados e gatilhos de eventos.
	- **Integração com Outras AWS Services**: Pode ser integrado com outros serviços AWS, como Lambda, para processamento de eventos, e Data Pipeline, para ETL (extração, transformação e carregamento) de dados.
### Casos de Uso
- **Aplicações Web de Alta Escala**: Ideal para aplicativos de jogos, redes sociais e comércio eletrônico que exigem baixa latência e alta disponibilidade.
- **Aplicações IoT**: Armazenamento e processamento de grandes volumes de dados gerados por dispositivos de Internet das Coisas (IoT).
- **Análise de Dados em Tempo Real**: Captura e análise de eventos em tempo real, como logs de atividades e dados de sensores.
- **Gerenciamento de Sessões**: Armazenamento de sessões de usuário em tempo real para aplicativos web e móveis.
Amazon DynamoDB é uma escolha popular para desenvolvedores que precisam de uma solução de banco de dados flexível, de alto desempenho e que possa escalar automaticamente com a carga de trabalho. Ele é amplamente utilizado em uma variedade de indústrias e casos de uso, desde startups até grandes corporações.