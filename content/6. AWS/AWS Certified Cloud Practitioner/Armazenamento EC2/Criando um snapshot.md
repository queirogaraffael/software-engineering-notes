![[1. Engenharia de Software/attachments/32010c7a-b160-403a-953a-affbb1cb7c2f/Attachments/Untitled.png|Untitled.png]]
Um **snapshot** é uma cópia pontual e consistente dos dados de um volume de armazenamento em um determinado momento. No contexto do Amazon Elastic Block Store (EBS), um snapshot é uma cópia dos dados de um volume EBS, armazenada de forma segura no Amazon S3 (Simple Storage Service). Snapshots são usados para backup, recuperação de desastres e migração de dados entre volumes ou regiões da AWS.
### Características dos Snapshots do Amazon EBS
1. **Backup e Recuperação de Dados**:
	- **Cópia Consistente**: Snapshots capturam o estado exato dos dados em um volume EBS no momento em que o snapshot é criado, garantindo uma cópia consistente dos dados, mesmo se o volume estiver em uso.
	- **Backup Incremental**: Após o primeiro snapshot completo, os snapshots subsequentes são incrementais, significando que apenas os blocos de dados que foram alterados desde o último snapshot são armazenados. Isso economiza espaço de armazenamento e reduz o tempo necessário para criar snapshots.
2. **Armazenamento no Amazon S3**:
	- **Durabilidade**: Snapshots são armazenados de forma redundante no Amazon S3, garantindo alta durabilidade e disponibilidade dos dados.
	- **Acesso e Gerenciamento**: Snapshots podem ser gerenciados através do Console de Gerenciamento da AWS, AWS CLI, ou SDKs da AWS, facilitando a automação e integração em fluxos de trabalho de backup.
3. **Criação e Restauração de Volumes**:
	- **Criação de Novos Volumes**: Snapshots podem ser usados para criar novos volumes EBS. Os novos volumes são cópias exatas dos volumes originais no momento do snapshot e podem ser anexados a instâncias EC2.
	- **Restaurar Volumes**: Snapshots podem ser usados para restaurar um volume ao estado do snapshot, o que é útil para recuperação de desastres ou correção de erros de dados.
4. **Automação e Programação**:
	- **Snapshots Automatizados**: É possível automatizar a criação de snapshots usando o AWS Data Lifecycle Manager (DLM), que permite definir políticas para a criação e expiração de snapshots.
	- **Retenção e Gerenciamento**: Políticas de retenção podem ser aplicadas para gerenciar o ciclo de vida dos snapshots, definindo quanto tempo os snapshots devem ser mantidos.
5. **Segurança**:
	- **Criptografia**: Snapshots de volumes EBS criptografados também são criptografados. Os dados são protegidos tanto em repouso quanto em trânsito.
6. **Transferência entre Regiões**:
	- **Migração de Dados**: Snapshots podem ser copiados para outras regiões AWS, facilitando a migração de dados, configuração de ambientes de recuperação de desastres e aumento da disponibilidade dos dados.
### Casos de Uso Comuns
- **Backup e Restauração**: Criação de backups regulares de volumes EBS para proteger contra falhas de hardware, erros de software ou exclusão acidental de dados.
- **Recuperação de Desastres**: Configuração de planos de recuperação de desastres, onde snapshots são usados para restaurar dados em caso de falha em uma região ou infraestrutura.
- **Migração de Dados**: Transferência de dados entre diferentes regiões AWS ou ambientes, usando snapshots para criar cópias dos dados em novos volumes.
- **Ambientes de Desenvolvimento e Teste**: Criação rápida de clones de volumes de produção para uso em ambientes de desenvolvimento e teste, garantindo que os dados de teste sejam uma cópia fiel dos dados de produção.
Snapshots do Amazon EBS são uma ferramenta poderosa para garantir a segurança e a disponibilidade dos dados na AWS, oferecendo uma forma flexível e eficiente de gerenciar backups e recuperação de dados.