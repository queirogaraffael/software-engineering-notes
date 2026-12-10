## Amazon EBS (Elastic Block Store)
O **Amazon EBS** é um serviço de armazenamento em bloco utilizado principalmente por instâncias EC2. Ele funciona como um disco rígido virtual que pode ser anexado a uma máquina virtual.
### Principais características
- Armazenamento persistente: os dados permanecem mesmo após a instância ser desligada.
- Cada volume é criado dentro de uma **Availability Zone (AZ)** específica.
- Um volume EBS normalmente pode ser anexado a apenas uma instância EC2 por vez (com exceções, como o Multi-Attach).
- É possível aumentar o tamanho do volume sem perder os dados.
- Pode ser utilizado como disco do sistema operacional (Root Volume) ou como disco para armazenamento de dados.
### Casos de uso
- Sistema operacional da EC2
- Bancos de dados
- Aplicações que precisam de armazenamento persistente
- Arquivos de aplicações
---
# EBS Snapshots
Os **Snapshots** são backups incrementais dos volumes EBS armazenados no Amazon S3 (gerenciados internamente pela AWS).
### Como funcionam
- O primeiro snapshot copia todos os dados.
- Os snapshots seguintes armazenam apenas os blocos modificados.
- Permitem restaurar um volume para qualquer momento em que um snapshot foi criado.
- Podem ser copiados entre regiões AWS.
- Também podem ser compartilhados com outras contas AWS.
### Benefícios
- Backup
- Recuperação de desastres (Disaster Recovery)
- Migração entre regiões
- Criação rápida de novos volumes
---
# AMI (Amazon Machine Image)
Uma **AMI** é uma imagem pronta para criar novas instâncias EC2.
Ela contém:
- Sistema operacional
- Aplicações instaladas
- Configurações
- Drivers
- Volume de inicialização (Boot Volume)
É semelhante a criar uma imagem completa de um computador para reutilizá-la várias vezes.
### Tipos de AMI
### AWS Managed
Imagens fornecidas pela AWS.
Exemplos:
- Amazon Linux
- Ubuntu
- Windows Server
### Marketplace AMIs
Imagens disponibilizadas por empresas terceiras.
Podem incluir:
- Firewall
- Banco de dados
- Servidores Web
- Softwares comerciais
### Custom AMIs
Criadas pelo próprio usuário.
Permitem padronizar ambientes e reduzir tempo de provisionamento.
### Vantagens
- Provisionamento rápido
- Padronização de servidores
- Escalabilidade
- Facilidade para Auto Scaling Groups
---
# EC2 Instance Store
O **Instance Store** fornece armazenamento físico diretamente no servidor onde a instância EC2 está sendo executada.
Diferente do EBS:
- Não é persistente.
- Os dados são perdidos caso a instância seja parada, encerrada ou o hardware apresente falha.
### Características
- Altíssimo desempenho
- Baixa latência
- Não possui custo adicional (depende do tipo da instância)
- Ideal para dados temporários
### Casos de uso
- Cache
- Arquivos temporários
- Buffer
- Processamento intermediário
Nunca deve ser utilizado para armazenar dados importantes.
---
# Tipos de Volume EBS
A AWS oferece diferentes tipos de volumes, cada um otimizado para um cenário específico.
## SSD (Solid State Drive)
### gp3 (General Purpose SSD)
É o volume recomendado para a maioria das aplicações.
Características:
- Excelente custo-benefício
- Baixa latência
- IOPS e throughput configuráveis independentemente do tamanho
- Ideal para servidores Web, aplicações e bancos de dados pequenos e médios
### gp2
Versão mais antiga do gp3.
- O desempenho depende do tamanho do volume.
- Atualmente o gp3 é recomendado para novos projetos.
### io1 / io2 (Provisioned IOPS SSD)
Projetados para aplicações críticas.
Características:
- Altíssima performance
- IOPS extremamente elevadas
- Baixa latência consistente
Casos de uso:
- Oracle
- SQL Server
- SAP
- Bancos de dados de alta performance
---
## HDD (Hard Disk Drive)
### st1 (Throughput Optimized HDD)
Projetado para grandes volumes de dados acessados sequencialmente.
Casos de uso:
- Big Data
- Hadoop
- Data Warehouses
- Processamento em lote
---
### sc1 (Cold HDD)
Volume de menor custo.
Indicado para dados acessados com pouca frequência.
Exemplos:
- Arquivos históricos
- Backups
- Dados arquivados
---
# EBS Multi-Attach
Por padrão, um volume EBS só pode ser anexado a uma única instância EC2.
O recurso **Multi-Attach** permite anexar um mesmo volume EBS a várias instâncias EC2 simultaneamente.
### Características
- Disponível apenas para volumes **io1** e **io2**.
- Todas as instâncias devem estar na mesma Availability Zone.
- Exige um sistema de arquivos preparado para acesso simultâneo (cluster-aware).
### Casos de uso
- Clusters
- Aplicações altamente disponíveis
- Sistemas distribuídos
---
# EBS Encryption
O Amazon EBS oferece criptografia nativa utilizando o **AWS Key Management Service (AWS KMS)**.
A criptografia protege:
- Dados armazenados no volume
- Snapshots
- Dados em trânsito entre EC2 e EBS
### Benefícios
- Segurança dos dados
- Atendimento a requisitos de conformidade (Compliance)
- Transparente para a aplicação
- Sem necessidade de alterações no código
---
# Amazon EFS (Elastic File System)
O **Amazon EFS** é um sistema de arquivos totalmente gerenciado baseado no protocolo **NFS (Network File System)**.
Diferentemente do EBS, vários servidores podem acessar o mesmo sistema de arquivos simultaneamente.
### Características
- Compartilhado entre diversas instâncias EC2
- Escala automaticamente conforme os arquivos aumentam
- Não exige provisionamento manual de capacidade
- Alta disponibilidade
- Multi-AZ
### Casos de uso
- Aplicações Web
- Compartilhamento de arquivos
- CMS (WordPress, Drupal)
- Machine Learning
- Containers
- Ambientes Linux
---
# Classes de armazenamento do EFS
## Standard
- Máximo desempenho
- Dados acessados frequentemente
- Alta disponibilidade
---
## Infrequent Access (IA)
- Menor custo
- Dados pouco acessados
- Pode ser utilizado automaticamente através do Lifecycle Management
---
## Archive
Classe de menor custo.
Indicada para dados raramente acessados.
---
# Performance Modes do EFS
## General Purpose
Modo padrão.
Ideal para:
- Aplicações Web
- CMS
- Compartilhamento de arquivos
---
## Max I/O
Projetado para milhares de clientes simultâneos.
Ideal para:
- Big Data
- Analytics
- Grandes clusters
---
# Throughput Modes do EFS
## Bursting Throughput
O throughput aumenta automaticamente conforme o tamanho do sistema de arquivos.
---
## Provisioned Throughput
O usuário define manualmente a taxa de throughput, independentemente do tamanho armazenado.
---
## Elastic Throughput
A AWS ajusta automaticamente o throughput conforme a carga de trabalho.
É a opção mais flexível e recomendada para workloads com uso variável.
---
# EFS vs EBS
|Característica|Amazon EBS|Amazon EFS|
|---|---|---|
|Tipo|Armazenamento em bloco|Sistema de arquivos|
|Compartilhamento|Normalmente uma EC2|Várias EC2 simultaneamente|
|Persistência|Sim|Sim|
|Escopo|Uma Availability Zone|Múltiplas Availability Zones|
|Escalabilidade|Manual|Automática|
|Protocolo|Bloco|NFS|
|Sistema Operacional|Linux e Windows|Linux|
|Melhor para|Banco de dados, sistema operacional, aplicações|Compartilhamento de arquivos, aplicações distribuídas, containers|
---
# Quando utilizar cada serviço?
### Use **Amazon EBS** quando:
- Precisar de um disco para uma EC2.
- Estiver executando bancos de dados.
- Precisar de baixa latência.
- O armazenamento será utilizado por apenas uma instância (na maioria dos casos).
### Use **Amazon EFS** quando:
- Várias instâncias precisam acessar os mesmos arquivos.
- A aplicação exige armazenamento compartilhado.
- O tamanho do armazenamento precisa crescer automaticamente.
- A alta disponibilidade entre múltiplas AZs é importante.
### Use **EC2 Instance Store** quando:
- Os dados são temporários.
- O desempenho máximo é mais importante do que a persistência.
- A perda dos dados não representa um problema.
---
# Resumo Final
- **Amazon EBS** é um armazenamento em bloco persistente para instâncias EC2, ideal para sistemas operacionais, bancos de dados e aplicações.
- **Snapshots** permitem criar backups incrementais dos volumes EBS e restaurá-los quando necessário.
- **AMIs** são imagens reutilizáveis que facilitam a criação rápida e padronizada de novas instâncias EC2.
- **EC2 Instance Store** oferece armazenamento local de altíssimo desempenho, porém temporário e não persistente.
- A AWS disponibiliza diferentes **tipos de volumes EBS**, otimizados para desempenho (SSD) ou custo (HDD).
- **EBS Multi-Attach** permite compartilhar um volume entre múltiplas instâncias EC2 em cenários específicos de alta disponibilidade.
- **EBS Encryption** utiliza o AWS KMS para proteger dados em repouso e em trânsito.
- **Amazon EFS** é um sistema de arquivos compartilhado, escalável e altamente disponível, acessível simultaneamente por várias instâncias EC2.
- A principal diferença é que **EBS funciona como um disco anexado a uma máquina**, enquanto **EFS funciona como uma pasta compartilhada acessível por diversas máquinas ao mesmo tempo**.