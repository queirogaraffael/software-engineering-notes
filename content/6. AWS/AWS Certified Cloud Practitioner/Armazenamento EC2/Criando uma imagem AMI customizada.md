![[1. Engenharia de Software/attachments/7bc275e5-54f1-487b-8322-296bccca5a05/Attachments/Untitled.png|Untitled.png]]
Uma **Amazon Machine Image (AMI)** é uma imagem mestre que contém todas as informações necessárias para lançar uma instância em Amazon EC2 (Elastic Compute Cloud). Uma AMI inclui o sistema operacional, o software de aplicação, bibliotecas, dados de inicialização, volumes de armazenamento de dados e permissões de acesso. Em outras palavras, uma AMI é um template que você pode usar para criar cópias exatas (instâncias EC2) do ambiente de servidor.
### Componentes de uma AMI
1. **Sistema Operacional**:
	- A AMI contém uma cópia de um sistema operacional, como Linux, Windows ou outros sistemas suportados. Isso inclui todos os pacotes, configurações e patches de segurança necessários.
2. **Pacotes de Software**:
	- A AMI pode incluir o software de aplicação necessário para rodar uma instância. Isso pode incluir servidores web, bancos de dados, ambientes de desenvolvimento, bibliotecas, entre outros.
3. **Dados de Inicialização**:
	- Scripts de inicialização e dados de configuração podem ser incluídos na AMI para executar tarefas específicas na inicialização da instância, como instalar software adicional ou configurar serviços.
4. **Volumes de Armazenamento**:
	- A AMI especifica um ou mais volumes de armazenamento que devem ser anexados à instância quando ela é lançada. Isso inclui o volume raiz, que contém o sistema operacional, e quaisquer volumes adicionais.
5. **Permissões de Acesso**:
	- As permissões associadas à AMI determinam quem pode usar a AMI para lançar instâncias. AMIs podem ser públicas, privadas ou compartilhadas com contas específicas.
### Tipos de AMIs
1. **AMIs Públicas**:
	- Disponíveis para todos os usuários da AWS. Estas AMIs incluem sistemas operacionais básicos fornecidos pela AWS ou por fornecedores externos.
2. **AMIs Privadas**:
	- Criadas e mantidas por uma conta de usuário específica. Somente o proprietário da AMI e os usuários que receberam permissão podem usá-la.
3. **AMIs Compartilhadas**:
	- AMIs privadas que são compartilhadas com contas AWS específicas. Isso permite que outras contas usem a AMI para lançar instâncias sem tornar a AMI pública.
### Criação e Uso de AMIs
1. **Criação de uma AMI**:
	- Você pode criar uma AMI a partir de uma instância EC2 em execução. Isso inclui todas as personalizações feitas na instância, como instalações de software, configurações e dados.
	- AMIs também podem ser criadas a partir de snapshots de volumes EBS, permitindo que você crie uma nova AMI com base em um snapshot de dados.
2. **Lançamento de Instâncias EC2**:
	- Ao lançar uma nova instância EC2, você seleciona uma AMI para definir a configuração do sistema. A instância lançada é uma cópia da AMI, com as mesmas configurações de sistema e software.
	- Instâncias lançadas a partir de uma AMI podem ser modificadas, e uma nova AMI pode ser criada a partir da instância modificada para capturar o novo estado do sistema.
3. **Gerenciamento de AMIs**:
	- Você pode gerenciar suas AMIs através do Console de Gerenciamento da AWS, AWS CLI ou API. Isso inclui tarefas como listar AMIs, compartilhar AMIs, e excluir AMIs que não são mais necessárias.
### Casos de Uso Comuns
- **Escalabilidade e Implantação Rápida**: AMIs permitem o rápido lançamento de múltiplas instâncias EC2 com configurações idênticas, o que é ideal para escalar aplicações ou serviços.
- **Ambientes de Desenvolvimento e Teste**: Criação de AMIs com configurações de desenvolvimento ou teste específicas, permitindo que equipes trabalhem em ambientes consistentes.
- **Backups e Recuperação de Desastres**: AMIs podem ser usadas como parte de uma estratégia de recuperação de desastres, permitindo a recriação rápida de sistemas e serviços críticos.
- **Automação e Infraestrutura como Código (IaC)**: AMIs são frequentemente usadas em conjunto com ferramentas de automação e gerenciamento de infraestrutura, como AWS CloudFormation e Terraform, para definir e implantar infraestruturas de forma consistente e repetível.
Amazon Machine Images (AMIs) são fundamentais para a administração e automação de ambientes na AWS, oferecendo uma maneira eficiente e flexível de gerenciar a infraestrutura de nuvem.