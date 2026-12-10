## Introdução
A AWS oferece diversos serviços de armazenamento, cada um desenvolvido para resolver um tipo específico de problema. Um dos erros mais comuns é acreditar que **EBS**, **EFS** e **FSx** são concorrentes diretos. Na realidade, eles possuem objetivos diferentes e utilizam modelos distintos de armazenamento.
Antes de entender cada serviço, é importante conhecer os principais tipos de armazenamento existentes.
---
# Tipos de Armazenamento
Existem três categorias principais de armazenamento na computação:
|Tipo|Exemplo AWS|Descrição|
|---|---|---|
|**Block Storage**|Amazon EBS|Fornece blocos de armazenamento semelhantes a um SSD ou HD virtual.|
|**File Storage**|Amazon EFS, Amazon FSx|Fornece um sistema de arquivos compartilhado acessado através da rede.|
|**Object Storage**|Amazon S3|Armazena objetos (arquivos) junto com seus metadados, sem estrutura tradicional de diretórios.|
Neste documento, o foco será nos serviços **EBS**, **EFS** e **FSx**.
---
# Comparação Geral
|Serviço|Tipo|Compartilhado?|Principal Caso de Uso|
|---|---|---|---|
|**Amazon EBS**|Block Storage|Normalmente não|Disco para EC2, bancos de dados e sistemas operacionais|
|**Amazon EFS**|File Storage|Sim|Compartilhamento de arquivos entre várias instâncias Linux|
|**Amazon FSx**|File Storage especializado|Sim|Sistemas de arquivos específicos como Windows, Lustre, NetApp e OpenZFS|
---
# Amazon EBS (Elastic Block Store)
## O que é?
O Amazon EBS fornece **armazenamento em bloco (Block Storage)** para instâncias EC2.
Pense nele como um **SSD ou HD virtual** conectado a uma máquina virtual.
Quando uma instância EC2 recebe um volume EBS, o sistema operacional o enxerga como um disco completamente novo.
Antes de utilizá-lo, é necessário:
- criar partições (opcional);
- formatar o disco;
- escolher um sistema de arquivos;
- montar o volume.
Exemplo:
```
EC2
 │
 ├── Volume EBS
 │
 └── ext4
```
Ou:
```
Volume EBS
     │
     └── ext4
            │
            ├── /home
            ├── /var
            └── /opt
```
Observe que o **EBS não fornece um sistema de arquivos**.
Ele fornece apenas o dispositivo de armazenamento.
Quem decide utilizar **ext4**, **XFS**, **NTFS** ou outro filesystem é o administrador do sistema.
---
## Características
- Armazenamento em bloco
- Persistente
- Baixa latência
- Alto desempenho (IOPS)
- Ideal para workloads transacionais
- Normalmente conectado a apenas uma EC2 por vez
- Pode ser utilizado como disco do sistema operacional (boot volume)
---
## Casos de uso
- Banco de dados (MySQL, PostgreSQL, Oracle, MongoDB)
- Disco do sistema operacional
- Aplicações Java
- Servidores Web
- Aplicações que precisam de armazenamento persistente
---
## Quando utilizar?
Sempre que a aplicação precisar de um **disco dedicado**, com baixa latência e alto desempenho.
---
# Amazon EFS (Elastic File System)
## O que é?
O Amazon EFS é um **serviço de File Storage totalmente gerenciado**.
Diferentemente do EBS, ele **já fornece o sistema de arquivos pronto**.
Você simplesmente monta o filesystem na máquina utilizando NFS.
Exemplo:
```
EC2 A
      \
       \
        ---- Amazon EFS
       /
EC2 B /
```
Todas as máquinas acessam exatamente os mesmos arquivos.
Se uma instância criar:
```
/dados/imagem.png
```
As demais instâncias verão esse mesmo arquivo imediatamente.
---
# O protocolo utilizado
O EFS utiliza:
```
NFSv4.x
(Network File System)
```
O NFS foi criado justamente para compartilhar arquivos entre computadores Linux.
---
# O EFS é somente para Linux?
Na prática, **sim**.
O Amazon EFS foi desenvolvido para workloads Linux e sistemas compatíveis com NFS.
Distribuições suportadas incluem:
- Ubuntu
- Amazon Linux
- Debian
- RHEL
- CentOS
- SUSE
Embora o Windows possua suporte limitado a clientes NFS, essa não é a solução recomendada pela AWS.
Para ambientes Windows, o serviço indicado é o **Amazon FSx for Windows File Server**.
---
## Características
- File Storage
- Compartilhado entre diversas EC2
- Crescimento automático
- Alta disponibilidade
- Gerenciado pela AWS
- Não é necessário criar ou formatar volumes
---
## Casos de uso
- Compartilhamento de arquivos
- Kubernetes (EKS)
- ECS
- Lambda
- Diretórios `/home`
- WordPress distribuído
- Conteúdo compartilhado entre aplicações
---
## Como montar
Basta montar o filesystem via NFS:
```bash
mount -t nfs ...
```
---
# Amazon FSx
## O que é?
O Amazon FSx também é um serviço de **File Storage**, porém focado em **sistemas de arquivos especializados**.
Enquanto o EFS oferece apenas um filesystem baseado em NFS, o FSx permite escolher entre diferentes tecnologias de mercado.
---
# Amazon FSx for Windows File Server
Sistema de arquivos desenvolvido especificamente para workloads Windows.
Utiliza o protocolo:
```
SMB
(Server Message Block)
```
Em vez do NFS utilizado pelo EFS.
---
## Recursos
- Integração com Active Directory
- Permissões NTFS
- ACLs
- Windows Explorer
- Compartilhamento de pastas
Exemplo:
```
\\Servidor\Financeiro
```
---
## Casos de uso
- Empresas que utilizam Windows Server
- Compartilhamento de arquivos corporativos
- Ambientes Microsoft
---
# Amazon FSx for Lustre
Lustre é um sistema de arquivos distribuído utilizado em supercomputadores.
Foi criado para oferecer throughput extremamente elevado.
---
## Casos de uso
- HPC (High Performance Computing)
- Machine Learning
- IA
- Renderização
- Simulações científicas
- Processamento massivo de dados
---
# Amazon FSx for NetApp ONTAP
Disponibiliza na AWS o famoso sistema de armazenamento da NetApp.
Possui recursos corporativos como:
- Snapshots
- Deduplicação
- Compressão
- Thin Provisioning
- Replicação
- Clones
- Multiprotocolo (NFS, SMB e iSCSI)
Muito utilizado em migração de datacenters para AWS.
---
# Amazon FSx for OpenZFS
Serviço baseado no OpenZFS.
Possui recursos avançados como:
- Snapshots
- Compressão
- Checksums de integridade
- Copy-on-Write (CoW)
- Clones
- Alto desempenho
É indicado para aplicações que já utilizam o ecossistema ZFS.
---
# Comparação Visual
```
                  ARMAZENAMENTO AWS
            ┌────────────────────────┐
            │         EBS            │
            │     Block Storage      │
            │      SSD Virtual       │
            └──────────┬─────────────┘
                       │
              Você escolhe o
             sistema de arquivos
         (ext4, XFS, NTFS...)
──────────────────────────────────────────────
            ┌────────────────────────┐
            │         EFS            │
            │      File Storage      │
            │        NFSv4.x         │
            │ Compartilhado Linux    │
            └────────────────────────┘
──────────────────────────────────────────────
            ┌────────────────────────┐
            │         FSx            │
            │ Specialized FileSystem │
            └──────────┬─────────────┘
                       │
     ┌─────────────────┼──────────────────┐
     │                 │                  │
 Windows SMB      Lustre HPC     NetApp/OpenZFS
```
---
# Comparação Final
|Característica|Amazon EBS|Amazon EFS|Amazon FSx|
|---|---|---|---|
|Tipo|Block Storage|File Storage|File Storage|
|Compartilhado|Normalmente não|Sim|Sim|
|Quem gerencia o filesystem?|Você|AWS|AWS|
|Sistema de arquivos|ext4, XFS, NTFS (você escolhe)|NFSv4.x|Windows, Lustre, NetApp ou OpenZFS|
|Crescimento automático|Não|Sim|Depende da configuração|
|Melhor para|Disco de EC2|Compartilhamento de arquivos Linux|Sistemas de arquivos especializados|
---
# Como Memorizar
## Amazon EBS
**Pense em um SSD virtual.**
- Block Storage
- Você cria o filesystem
- Ideal para bancos de dados e discos de EC2
---
## Amazon EFS
**Pense em um servidor de arquivos Linux compartilhado.**
- File Storage
- NFS
- Compartilhado entre várias EC2
- Voltado para ambientes Linux
---
## Amazon FSx
**Pense em sistemas de arquivos empresariais especializados.**
Você escolhe o filesystem conforme a necessidade:
- **FSx for Windows** → SMB + Active Directory
- **FSx for Lustre** → HPC e Machine Learning
- **FSx for NetApp ONTAP** → Recursos corporativos avançados
- **FSx for OpenZFS** → Workloads que utilizam ZFS
---
# Resumo para Certificação AWS
|Serviço|Memorize como|
|---|---|
|**Amazon EBS**|**Block Storage** (HD/SSD virtual para uma EC2)|
|**Amazon EFS**|**Shared File Storage para Linux (NFS)**|
|**Amazon FSx for Windows**|**Shared File Storage para Windows (SMB)**|
|**Amazon FSx for Lustre**|**Filesystem de alto desempenho para HPC e IA**|
|**Amazon FSx for NetApp ONTAP**|**Filesystem corporativo com recursos avançados**|
|**Amazon FSx for OpenZFS**|**Filesystem baseado em ZFS com snapshots e Copy-on-Write**|
## Dica de prova
A principal diferença conceitual entre esses serviços é:
- **Amazon EBS** entrega um **dispositivo de armazenamento em bloco**, semelhante a um SSD virtual. Você é responsável por criar e gerenciar o sistema de arquivos.
- **Amazon EFS** entrega um **sistema de arquivos compartilhado baseado em NFS**, totalmente gerenciado pela AWS e voltado principalmente para workloads Linux.
- **Amazon FSx** entrega **sistemas de arquivos especializados**, já configurados e gerenciados pela AWS, para casos de uso específicos como Windows, HPC, NetApp e OpenZFS.