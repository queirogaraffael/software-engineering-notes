![[1. Engenharia de Software/attachments/a1389f83-dcd9-4f92-be8c-3d9bcde4c73d/Attachments/Untitled.png|Untitled.png]]
O AWS Storage Gateway é um serviço híbrido de armazenamento que conecta o armazenamento local a serviços de armazenamento baseados na nuvem da AWS. Ele permite que as empresas integrem perfeitamente seus ambientes de TI locais com a infraestrutura de armazenamento em nuvem da AWS, oferecendo uma maneira eficiente de expandir a capacidade de armazenamento e garantir a continuidade dos negócios. O Storage Gateway suporta vários casos de uso, incluindo backup e recuperação de desastres, migração de dados para a nuvem e integração de aplicativos baseados na nuvem com dados locais.
### Principais Modos de Operação do AWS Storage Gateway
1. **File Gateway (Gateway de Arquivos)**:
	- **Descrição**: Apresenta sistemas de arquivos como NFS (Network File System) ou SMB (Server Message Block), permitindo que você armazene e recupere arquivos no S3.
	- **Funcionalidade**: Transforma arquivos armazenados localmente em objetos S3, permitindo acesso através de protocolos de arquivo tradicionais. Os dados são armazenados na nuvem como objetos S3, mas são acessíveis localmente como arquivos.
	- **Casos de Uso**: Arquivamento de arquivos, backup, migração de dados, e integração com fluxos de trabalho baseados em nuvem.
2. **Volume Gateway**:
	- **Descrição**: Apresenta volumes de armazenamento em blocos usando iSCSI (Internet Small Computer Systems Interface), permitindo que você use volumes no local como armazenamento de blocos de backup ou armazenamento em nuvem.
	- **Modos de Operação**:
		- **Stored Volumes**: Os dados são armazenados localmente e regularmente copiados para a AWS para backup. Permite recuperação de desastres e backup com latência reduzida.
		- **Cached Volumes**: A maioria dos dados é armazenada na AWS, mantendo os dados frequentemente acessados em cache localmente. Isso permite economia de espaço local, utilizando a nuvem para escalabilidade.
	- **Casos de Uso**: Backup e recuperação de desastres, expansão de armazenamento local e armazenamento em cache de alta performance.
3. **Tape Gateway**:
	- **Descrição**: Emula bibliotecas de fitas virtuais (VTL - Virtual Tape Library), permitindo que os sistemas de backup existentes armazenem dados em fitas virtuais no S3.
	- **Funcionalidade**: Os dados são armazenados no S3 como "fitas virtuais" e podem ser arquivados no Amazon S3 Glacier ou S3 Glacier Deep Archive para armazenamento de longo prazo.
	- **Casos de Uso**: Substituição de bibliotecas de fitas físicas, arquivamento de longo prazo, e redução de custos de armazenamento de backup.
### Benefícios do AWS Storage Gateway
1. **Integração Híbrida**:
	- Facilita a integração de ambientes de TI locais com a nuvem da AWS, proporcionando uma transição suave e contínua de armazenamento.
2. **Escalabilidade e Flexibilidade**:
	- Permite a expansão dinâmica da capacidade de armazenamento sem necessidade de investimentos em infraestrutura física adicional.
3. **Economia de Custos**:
	- Reduz a necessidade de hardware e manutenção locais, transferindo o armazenamento para a nuvem com preços escaláveis e baseados no uso.
4. **Backup e Recuperação de Desastres**:
	- Oferece opções robustas para backup e recuperação de dados, incluindo replicação de dados e migração de dados para locais seguros na nuvem.
5. **Performance**:
	- A tecnologia de cache local melhora a performance de acesso a dados frequentemente usados, enquanto os dados menos usados são armazenados de forma eficiente na nuvem.
### Considerações
- **Conectividade**: A largura de banda da conexão com a internet pode afetar a performance, especialmente ao mover grandes volumes de dados.
- **Latência**: Embora o cache local ajude, o acesso a dados que residem apenas na nuvem pode ter latência maior.
- **Custos de Transferência de Dados**: Custos de transferência de dados entre a infraestrutura local e a nuvem devem ser considerados, especialmente para grandes volumes de dados.
O AWS Storage Gateway é uma solução versátil e poderosa para empresas que desejam expandir sua infraestrutura de armazenamento para a nuvem, mantendo a funcionalidade e a integração com seus sistemas locais existentes.