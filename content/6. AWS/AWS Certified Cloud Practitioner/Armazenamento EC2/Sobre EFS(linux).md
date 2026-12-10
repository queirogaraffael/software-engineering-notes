![[1. Engenharia de Software/attachments/aa457534-78f7-4b4e-9bcb-2c98d773a964/Attachments/Untitled.png|Untitled.png]]
O **Amazon Elastic File System (Amazon EFS)** é um serviço de armazenamento de arquivos gerenciado e escalável da Amazon Web Services (AWS). Ele permite que você crie e configure sistemas de arquivos que podem ser montados em múltiplas instâncias de Amazon EC2 e outros serviços na AWS, fornecendo um sistema de arquivos compartilhado, de alto desempenho e altamente disponível.
### Características do Amazon EFS
1. **Escalabilidade Automática**:
	- **Crescimento e Redução Automática**: O EFS pode crescer e reduzir automaticamente à medida que você adiciona ou remove arquivos, sem a necessidade de provisionar capacidade de armazenamento com antecedência. Isso facilita o gerenciamento de armazenamento, pois você só paga pelo que utiliza.
2. **Alta Disponibilidade e Durabilidade**:
	- **Replicação de Dados**: Os dados são armazenados e replicados automaticamente em múltiplas zonas de disponibilidade dentro de uma região, garantindo alta disponibilidade e durabilidade dos dados.
	- **Resiliência a Falhas**: O EFS é projetado para ser resiliente a falhas de hardware e desastres, garantindo que os dados permaneçam acessíveis mesmo em caso de falhas.
3. **Acesso Simultâneo por Múltiplas Instâncias**:
	- **Sistema de Arquivos Compartilhado**: Várias instâncias de EC2, em uma ou mais zonas de disponibilidade, podem acessar o mesmo sistema de arquivos simultaneamente, tornando o EFS ideal para casos de uso que exigem acesso compartilhado a dados.
	- **Suporte a NFS**: O EFS suporta o protocolo NFS (Network File System), o que facilita a montagem e acesso aos sistemas de arquivos a partir de instâncias de EC2 e outros servidores compatíveis com NFS.
4. **Desempenho Escalável**:
	- **Classes de Desempenho**: O EFS oferece duas classes de desempenho:
		- **Standard**: Ideal para cargas de trabalho de alta performance, com baixa latência e alta taxa de transferência.
		- **Infrequent Access (IA)**: Para dados menos acessados, com custo mais baixo, mas ainda oferecendo alta durabilidade.
	- **Bursting e Provisioned Throughput**: O EFS oferece dois modos de desempenho: Bursting Throughput (ajusta automaticamente o desempenho baseado na carga de trabalho) e Provisioned Throughput (permite definir a taxa de transferência independentemente do tamanho dos dados).
5. **Segurança e Conformidade**:
	- **Criptografia de Dados**: O EFS suporta criptografia de dados em repouso e em trânsito, utilizando chaves gerenciadas pelo AWS Key Management Service (KMS).
	- **Controles de Acesso**: Integra-se com o AWS Identity and Access Management (IAM) para controle de acesso granular, além de suportar listas de controle de acesso (ACLs) a nível de sistema de arquivos.
6. **Fácil Integração e Gerenciamento**:
	- **Integração com Serviços AWS**: EFS integra-se com vários serviços da AWS, como EC2, Lambda, e containers, facilitando a implementação de soluções de armazenamento compartilhado.
	- **Gerenciamento Simplificado**: Totalmente gerenciado pela AWS, eliminando a necessidade de gerenciar hardware, replicação de dados, e outras tarefas administrativas.
### Casos de Uso Comuns
1. **Ambientes de Desenvolvimento e Teste**: Compartilhamento de dados e ambientes de desenvolvimento entre múltiplos desenvolvedores ou equipes.
2. **Aplicações de Análise de Dados**: Processamento de grandes volumes de dados, onde os dados precisam ser acessados simultaneamente por múltiplas instâncias ou processos.
3. **Armazenamento de Dados Compartilhados**: Para aplicações web ou empresariais que necessitam de acesso compartilhado a arquivos, como sistemas de gerenciamento de conteúdo ou repositórios de dados centralizados.
4. **Backups e Arquivamento**: Armazenamento de backups e arquivos, aproveitando a durabilidade e segurança do EFS.
O Amazon EFS é uma solução robusta e flexível para necessidades de armazenamento de arquivos na nuvem, oferecendo uma maneira fácil de configurar e gerenciar sistemas de arquivos compartilhados com alta disponibilidade, desempenho e segurança.