![[1. Engenharia de Software/attachments/cf81891f-757f-4f77-b8f9-9688a129b143/Attachments/Untitled.png|Untitled.png]]
O **Amazon Elastic Block Store (Amazon EBS)** é um serviço de armazenamento de bloco da Amazon Web Services (AWS) que fornece volumes de armazenamento persistentes para uso com instâncias Amazon EC2 (Elastic Compute Cloud). Os volumes EBS são altamente disponíveis e duráveis, projetados para uma ampla variedade de cargas de trabalho, incluindo bancos de dados, sistemas de arquivos e outras aplicações que requerem armazenamento de dados persistente.
### Características do Amazon EBS
1. **Volumes de Bloco Persistentes**:
	- **Definição**: Amazon EBS oferece volumes de bloco, o que significa que ele armazena dados em blocos individuais, que podem ser acessados e manipulados diretamente. Esses volumes são semelhantes aos discos rígidos tradicionais, mas são armazenados e gerenciados na infraestrutura de nuvem da AWS.
2. **Alta Disponibilidade e Durabilidade**:
	- **Replicação Automática**: Os volumes EBS são replicados automaticamente em várias zonas de disponibilidade dentro de uma região AWS, garantindo alta disponibilidade e durabilidade dos dados.
	- **Snapshos de Backup**: É possível criar snapshots dos volumes EBS, que são backups pontuais dos dados. Esses snapshots são armazenados no Amazon S3 e podem ser usados para criar novos volumes ou restaurar volumes existentes.
3. **Desempenho e Escalabilidade**:
	- **Tipos de Volumes**: O EBS oferece diferentes tipos de volumes, otimizados para diferentes requisitos de desempenho e custos:
		- **SSD Padrão (gp3, gp2)**: Projetado para cargas de trabalho que requerem desempenho de IOPS (Input/Output Operations Per Second) consistente e alto rendimento. Ideal para bancos de dados e sistemas de arquivos.
		- **IOPS Provisionado (io2, io1)**: Fornece desempenho IOPS consistente e escalável. Ideal para aplicações com alta necessidade de IOPS, como bancos de dados de alta performance.
		- **HDD (st1, sc1)**: Oferece armazenamento em disco magnético com custo-benefício, ideal para cargas de trabalho com alta taxa de transferência e uso intensivo de dados, como processamento de grandes volumes de dados.
4. **Gerenciamento de Volume**:
	- **Redimensionamento Dinâmico**: Os volumes EBS podem ser redimensionados e o desempenho ajustado conforme necessário, permitindo ajustar o armazenamento às necessidades de sua aplicação sem tempo de inatividade.
	- **Criptografia**: Suporte para criptografia de dados em repouso e em trânsito, usando chaves gerenciadas pelo AWS Key Management Service (KMS), para proteger dados sensíveis.
5. **Integração com Amazon EC2**:
	- **Anexar e Desanexar**: Volumes EBS podem ser anexados e desanexados de instâncias EC2 conforme necessário. Uma vez anexados, eles aparecem como dispositivos de bloco para a instância, e podem ser formatados e montados como sistemas de arquivos ou usados diretamente para armazenamento de dados de aplicação.
6. **Recuperação de Desastres e Backup**:
	- **Snapshots**: Snapshots de volumes EBS podem ser usados para backup e recuperação de desastres. Eles podem ser criados manualmente ou de forma automatizada e agendada.
	- **Replicações**: É possível replicar snapshots entre regiões para melhorar a recuperação de desastres e a disponibilidade dos dados.
### Casos de Uso Comuns
- **Bancos de Dados Relacionais e NoSQL**: Armazenamento de dados de banco de dados que requerem desempenho consistente e alta durabilidade.
- **Aplicações Empresariais**: Sistemas de gerenciamento de conteúdo, sistemas de arquivos empresariais e outras aplicações críticas que exigem armazenamento persistente e de alta disponibilidade.
- **Big Data e Análise**: Processamento de grandes volumes de dados e análise de dados, onde grandes quantidades de armazenamento e alta taxa de transferência são necessárias.
- **Ambientes de Desenvolvimento e Teste**: Provisão de ambientes de desenvolvimento e teste onde o armazenamento persistente é necessário para preservar o estado entre os ciclos de desenvolvimento.
O Amazon EBS é uma escolha versátil e robusta para armazenamento de dados em nuvem, oferecendo opções que atendem a uma ampla variedade de requisitos de desempenho, capacidade e custo.