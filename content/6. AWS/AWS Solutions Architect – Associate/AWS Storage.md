[[AWS Storage- Amazon EBS, Amazon EFS e Amazon FSx]]
## 1. AWS Snow Family
A **AWS Snow Family** é um conjunto de dispositivos físicos utilizados para **transferir grandes volumes de dados entre o ambiente local e a AWS**, principalmente quando transferir os dados pela internet seria muito lento, caro ou inviável.
A ideia principal é:

> Em vez de enviar os dados pela internet, a AWS envia um dispositivo físico para você, você coloca os dados nele e devolve o dispositivo para a AWS.
[![](https://images.openai.com/static-rsc-4/MLPeDCHExskZvf84TiNaHLSWiQ0SSfo99E0f0MrtWXs-GlHaPlO7WJOBQb_3FDarPHHlIiXJ-tAUnuZnSCTiWrAl1kUi_2yGYE8hEXFHY3cV85y4bdztz7EpYxHIi3fHtofnFVvcbGfozXLxIw6daGKkg8AtGBiKWTSDxItGOcBT5ZdFiOMaelDGn3MKm6Yr?purpose=fullsize)](https://images.openai.com/static-rsc-4/MLPeDCHExskZvf84TiNaHLSWiQ0SSfo99E0f0MrtWXs-GlHaPlO7WJOBQb_3FDarPHHlIiXJ-tAUnuZnSCTiWrAl1kUi_2yGYE8hEXFHY3cV85y4bdztz7EpYxHIi3fHtofnFVvcbGfozXLxIw6daGKkg8AtGBiKWTSDxItGOcBT5ZdFiOMaelDGn3MKm6Yr?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/AVPZ0VfE4ygJ02XFVQEni84vOKfDONbde0nTC47OEvQz9GCb0mcnbp3MYXrpxG3M2We-w8wpwO172E4LAbj3SjAAk8f9WpD_WICwZwHVl5jVn1yHoeCBc-2W5OuTeubq7AxSnVP0RKjWdKE-MeFjPmLkXAptyuwajYrDPGuZc_zx8aW75v8FUhWh3RTIYOJa?purpose=fullsize)](https://images.openai.com/static-rsc-4/AVPZ0VfE4ygJ02XFVQEni84vOKfDONbde0nTC47OEvQz9GCb0mcnbp3MYXrpxG3M2We-w8wpwO172E4LAbj3SjAAk8f9WpD_WICwZwHVl5jVn1yHoeCBc-2W5OuTeubq7AxSnVP0RKjWdKE-MeFjPmLkXAptyuwajYrDPGuZc_zx8aW75v8FUhWh3RTIYOJa?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/Mrlu5y39EV-JULAaIkCMTfavSenkLer9U_6slV7_VZIu0J4VW2p5QbAzp41FnnYtD4kjpSae3n3CLikFBUEZFdkP_WT2jWH8eh_IKX8A0RjwbNK5WIaWV8Ji9TUVA5CdmvTMLMyeFtcKTGyZBxGP8UgkCNIgE4OC7fnXEzx7N_ETS9afUbpHnne5E_bMq9_B?purpose=fullsize)](https://images.openai.com/static-rsc-4/Mrlu5y39EV-JULAaIkCMTfavSenkLer9U_6slV7_VZIu0J4VW2p5QbAzp41FnnYtD4kjpSae3n3CLikFBUEZFdkP_WT2jWH8eh_IKX8A0RjwbNK5WIaWV8Ji9TUVA5CdmvTMLMyeFtcKTGyZBxGP8UgkCNIgE4OC7fnXEzx7N_ETS9afUbpHnne5E_bMq9_B?purpose=fullsize)
[![](https://images.openai.com/static-rsc-4/ny_C55rQiftd2RTtjNlAZsjGnrDKcafI2tSvH_q8OLzu1W9B2uhwxEukIToxz-w--nicMFbe-LULXA2dWO-4MBn4gF8PjqSxUWueTVBNfF4z6hVM9LdcdBDH1Akrh7kwELLegRLFkkjBoblKKXk82SgOD1yZSDHxMn2YegnfM0_dOCtdC2VcxIfFmTBJKTJE?purpose=fullsize)](https://images.openai.com/static-rsc-4/ny_C55rQiftd2RTtjNlAZsjGnrDKcafI2tSvH_q8OLzu1W9B2uhwxEukIToxz-w--nicMFbe-LULXA2dWO-4MBn4gF8PjqSxUWueTVBNfF4z6hVM9LdcdBDH1Akrh7kwELLegRLFkkjBoblKKXk82SgOD1yZSDHxMn2YegnfM0_dOCtdC2VcxIfFmTBJKTJE?purpose=fullsize)
### Por que utilizar Snow Family?
Imagine que uma empresa possui **500 TB de dados** em um datacenter local.
Transferir tudo pela internet pode levar dias ou semanas, dependendo da velocidade disponível.
Com a Snow Family:
```
Datacenter
    |
    | Dados
    v
Snowball
    |
    | Transporte físico
    v
AWS
    |
    v
S3
```
A transferência passa a depender principalmente do **transporte físico do dispositivo**, e não da velocidade da internet.
---
## 2. Principais dispositivos da Snow Family
### AWS Snowcone
É um dispositivo pequeno e portátil.
Pode ser utilizado em locais onde existe pouco espaço ou conectividade limitada.
É adequado para:
- Edge Computing
- Coleta de dados
- Ambientes remotos
- Transferência de dados
---
### AWS Snowball Edge
É um dispositivo maior, utilizado para:
- Transferência de grandes volumes de dados
- Edge Computing
- Processamento local
- Armazenamento local
Uma característica importante é que o Snowball Edge não serve apenas para transportar dados.
Ele também pode executar **workloads localmente**.
Por exemplo:
```
Local
   |
   +--> Snowball Edge
          |
          +--> Armazenamento
          |
          +--> Processamento
          |
          +--> Aplicações
```
Isso é útil quando o ambiente possui pouca ou nenhuma conectividade com a AWS.
---
### AWS Snowmobile
É uma solução extremamente grande para transferência de **quantidades enormes de dados**.
Em vez de enviar um pequeno dispositivo, a AWS pode utilizar um **contêiner físico semelhante a um caminhão** para transportar grandes volumes de dados.
É destinado a cenários de **migração em escala de exabytes**.
---
## 3. Snowball + Glacier
Um cenário comum é utilizar o **Snowball** para transferir grandes quantidades de dados para o Amazon S3 e posteriormente utilizar o **S3 Glacier** para armazenamento de longo prazo.
Exemplo:
```
Datacenter
     |
     | 500 TB
     v
Snowball
     |
     v
Amazon S3
     |
     | Lifecycle
     v
S3 Glacier
```
A ideia é:
1. Dados estão no ambiente local.
2. Snowball transporta os dados para a AWS.
3. Dados são armazenados no S3.
4. Uma regra de **S3 Lifecycle** pode mover os objetos para uma classe Glacier.
5. Os dados ficam armazenados por longo prazo com custo menor.
### Quando isso faz sentido?
Principalmente para:
- Arquivos históricos
- Backups
- Dados que precisam ser preservados
- Arquivos que raramente são acessados
- Arquivamento de longo prazo
---
# 4. Amazon FSx
O **Amazon FSx** fornece sistemas de arquivos gerenciados pela AWS.
A ideia principal é:

> FSx é utilizado quando sua aplicação precisa de um sistema de arquivos com características específicas.
Enquanto o S3 trabalha com **objetos**, o FSx fornece um **filesystem tradicional**.
Existem diferentes opções de FSx.
---
## 5. Amazon FSx for Windows File Server
É um filesystem baseado em **Windows File Server**.
É indicado principalmente para aplicações Windows que precisam de:
- SMB
- Active Directory
- Windows File Server
- Compartilhamento de arquivos
- ACLs e permissões baseadas em Windows
Exemplo:
```
EC2 Windows
     |
     | SMB
     v
FSx for Windows File Server
```
Pode ser utilizado como um compartilhamento de arquivos acessível por diversas máquinas.
### Quando usar?
Se a questão da prova mencionar:
- Windows
- SMB
- Active Directory
- Windows File Server
Pense em:
**FSx for Windows File Server**
---
# 6. Amazon FSx for Lustre
O **Lustre** é um filesystem de alto desempenho.
É muito utilizado em workloads que precisam processar grandes quantidades de dados rapidamente.
Exemplos:
- Machine Learning
- High Performance Computing (HPC)
- Processamento de vídeo
- Big Data
- Computação científica
Uma característica importante é sua integração com o **Amazon S3**.
Podemos ter:
```
             Amazon S3
                |
                |
                v
          FSx for Lustre
                |
        +-------+-------+
        |       |       |
       EC2     EC2     EC2
```
O S3 pode armazenar os dados permanentemente enquanto o FSx for Lustre fornece um filesystem de alto desempenho para processamento.
### Palavra-chave para prova
**High Performance + HPC + Machine Learning + S3 → FSx for Lustre**
---
# 7. Amazon FSx for NetApp ONTAP
O **FSx for NetApp ONTAP** fornece um filesystem baseado na tecnologia **NetApp ONTAP**.
É interessante quando uma organização já utiliza tecnologias NetApp ou precisa de recursos avançados de armazenamento.
Entre seus recursos estão:
- NFS
- SMB
- iSCSI
- Snapshots
- Replicação
- Recursos avançados de gerenciamento de dados
É bastante flexível para ambientes híbridos e workloads corporativos.
---
# 8. Amazon FSx for OpenZFS
É um filesystem baseado no **OpenZFS**.
É indicado para workloads que precisam de um filesystem de alto desempenho baseado em ZFS.
Pode ser utilizado com:
- NFS
- Linux
- Workloads que precisam de baixa latência
- Migração de aplicações que já utilizam ZFS
---
# 9. Comparação rápida do FSx
|Serviço|Principal característica|
|---|---|
|**FSx for Windows File Server**|Windows, SMB, Active Directory|
|**FSx for Lustre**|HPC, Machine Learning, alto desempenho|
|**FSx for NetApp ONTAP**|NetApp, NFS/SMB/iSCSI, recursos avançados|
|**FSx for OpenZFS**|ZFS, NFS, workloads Linux|
Uma forma simples de memorizar:
```
Windows       → FSx Windows
HPC/ML        → FSx Lustre
NetApp        → FSx ONTAP
ZFS           → FSx OpenZFS
```
---
# 10. AWS Storage Gateway
O **AWS Storage Gateway** permite conectar seu ambiente **on-premises** aos serviços de armazenamento da AWS.
Ele funciona como uma ponte entre:
```
On-Premises
     |
     v
Storage Gateway
     |
     v
AWS Storage
```
É muito útil para empresas que possuem infraestrutura local, mas querem utilizar armazenamento da AWS.
Um ponto importante:

> Storage Gateway é principalmente uma solução de integração entre ambientes on-premises e AWS.
---
# 11. Tipos de Storage Gateway
Existem três principais tipos que você deve conhecer para a SAA:
### 1. S3 File Gateway
Permite que aplicações locais acessem o **Amazon S3 através de uma interface de arquivos**.
A aplicação pode trabalhar com arquivos usando protocolos como **NFS e SMB**, enquanto os dados são armazenados no S3.
```
Aplicação On-Premises
        |
      NFS/SMB
        |
        v
S3 File Gateway
        |
        v
       S3
```
É útil quando a aplicação tradicional espera trabalhar com arquivos, mas você deseja armazená-los no S3.
---
### 2. Volume Gateway
Permite apresentar **volumes de armazenamento para servidores locais**, enquanto os dados são armazenados ou respaldados na AWS.
É útil para:
- Backup
- Disaster Recovery
- Extensão do armazenamento local
---
### 3. Tape Gateway
Permite substituir fitas físicas tradicionais por armazenamento virtual na AWS.
É utilizado principalmente para sistemas de backup que tradicionalmente trabalham com **tape libraries**.
```
Backup Application
       |
       v
Tape Gateway
       |
       v
Virtual Tape
       |
       v
AWS
```
Pode ser integrado ao **Amazon S3 e Glacier** para armazenamento de longo prazo.
### Resumo
```
S3 File Gateway → Arquivos → S3
Volume Gateway  → Volumes → AWS
Tape Gateway    → Fitas virtuais → AWS
```
---
# 12. AWS Transfer Family
O **AWS Transfer Family** permite transferir arquivos para dentro e para fora da AWS utilizando protocolos tradicionais de transferência de arquivos.
Ele é útil quando uma empresa possui aplicações ou parceiros que já utilizam protocolos como:
- SFTP
- FTPS
- FTP
Em vez de criar uma aplicação própria para receber arquivos, podemos utilizar o Transfer Family.
Exemplo:
```
Parceiro
   |
   | SFTP
   v
AWS Transfer Family
   |
   v
Amazon S3
```
Um cenário muito comum:
Uma empresa recebe diariamente arquivos de seus parceiros via **SFTP** e deseja armazená-los no S3.
Nesse caso:
**SFTP + S3 → AWS Transfer Family**
---
# 13. AWS DataSync
O **AWS DataSync** é utilizado para **transferir dados de maneira automatizada entre armazenamento on-premises e serviços de armazenamento da AWS**.
Ele é especialmente útil para:
- Migração de dados
- Transferências recorrentes
- Sincronização
- Backup
- Transferência entre sistemas de arquivos
Exemplo:
```
On-Premises
     |
     | DataSync
     v
AWS
     |
     +--> S3
     |
     +--> EFS
     |
     +--> FSx
```
O DataSync automatiza e acelera a transferência.
---
# 14. DataSync vs Snowball
Essa é uma comparação importante.
### DataSync
Utiliza a **rede** para transferir os dados.
```
On-Premises
     |
     | Internet / conexão de rede
     v
AWS DataSync
     |
     v
AWS
```
É interessante quando você possui uma conexão de rede adequada.
---
### Snowball
Utiliza um **dispositivo físico** para transportar os dados.
```
On-Premises
     |
     v
Snowball
     |
     | Transporte físico
     v
AWS
```
É interessante quando temos **quantidades enormes de dados** e a transferência pela rede seria muito lenta.
### Regra mental
```
Transferência pela rede → DataSync
Transferência física     → Snowball
```
---
# 15. DataSync vs Storage Gateway
Eles podem parecer semelhantes, mas possuem propósitos diferentes.
### DataSync
É principalmente uma ferramenta para **transferir/sincronizar dados**.
```
Origem
  |
  | DataSync
  v
Destino
```
Exemplo:
```
NFS on-premises
      |
      v
    DataSync
      |
      v
     S3
```
---
### Storage Gateway
É principalmente uma **ponte contínua entre o ambiente local e a AWS**.
```
Aplicações locais
       |
       v
Storage Gateway
       |
       v
AWS Storage
```
Portanto:
**DataSync → mover/sincronizar dados**
**Storage Gateway → integrar armazenamento local com AWS**
---
# 16. Comparação geral das opções de Storage
Uma maneira muito boa de estudar esses serviços é pensar em **qual problema você precisa resolver**.
|Necessidade|Serviço|
|---|---|
|Armazenamento de objetos|**S3**|
|Sistema de arquivos Linux tradicional|**EFS**|
|Windows File Server|**FSx for Windows**|
|HPC / Machine Learning|**FSx for Lustre**|
|NetApp|**FSx for NetApp ONTAP**|
|ZFS|**FSx for OpenZFS**|
|Transferência física de grandes volumes|**Snow Family**|
|Transferência/sincronização pela rede|**DataSync**|
|Integração on-premises com S3|**S3 File Gateway**|
|Volumes para ambiente on-premises|**Volume Gateway**|
|Fitas virtuais|**Tape Gateway**|
|SFTP/FTPS/FTP para S3/EFS|**Transfer Family**|
---
# 17. Como diferenciar os serviços na prova
Essa parte é especialmente importante para a **AWS SAA**.
### "Preciso transferir centenas de TB ou PB"
Pense em:
**Snow Family**
---
### "Preciso transferir dados pela rede"
Pense em:
**DataSync**
---
### "Tenho um ambiente on-premises e quero integrá-lo continuamente à AWS"
Pense em:
**Storage Gateway**
---
### "Minha aplicação utiliza SFTP"
Pense em:
**AWS Transfer Family**
---
### "Preciso de Windows File Server"
Pense em:
**FSx for Windows File Server**
---
### "Preciso de HPC ou Machine Learning com filesystem de alta performance"
Pense em:
**FSx for Lustre**
---
### "Minha empresa utiliza NetApp"
Pense em:
**FSx for NetApp ONTAP**
---
### "Preciso de ZFS"
Pense em:
**FSx for OpenZFS**
---
# 18. Mapa mental final
```
AWS STORAGE EXTRAS
│
├── Transferência física
│   └── Snow Family
│       ├── Snowcone
│       ├── Snowball Edge
│       └── Snowmobile
│
├── File Systems
│   └── FSx
│       ├── Windows File Server
│       ├── Lustre
│       ├── NetApp ONTAP
│       └── OpenZFS
│
├── Integração On-Premises
│   └── Storage Gateway
│       ├── S3 File Gateway
│       ├── Volume Gateway
│       └── Tape Gateway
│
├── Transferência de arquivos
│   └── Transfer Family
│       ├── SFTP
│       ├── FTPS
│       └── FTP
│
└── Sincronização / Migração
    └── DataSync
```
## Resumo para memorizar
|Serviço|Palavra-chave|
|---|---|
|**Snow Family**|Transporte físico|
|**Snowball Edge**|Dados + Edge Computing|
|**Snowmobile**|Exabytes|
|**FSx Windows**|Windows / SMB|
|**FSx Lustre**|HPC / ML|
|**FSx ONTAP**|NetApp|
|**FSx OpenZFS**|ZFS|
|**Storage Gateway**|On-premises ↔ AWS|
|**S3 File Gateway**|Arquivos ↔ S3|
|**Volume Gateway**|Volumes|
|**Tape Gateway**|Fitas virtuais|
|**Transfer Family**|SFTP / FTPS / FTP|
|**DataSync**|Migração / sincronização pela rede|
**A distinção mais importante para a prova:**

> **Snow Family = mover dados fisicamente.**
> 
> **DataSync = mover/sincronizar dados pela rede.**
> 
> **Storage Gateway = conectar armazenamento on-premises à AWS.**
> 
> **Transfer Family = receber/enviar arquivos usando protocolos tradicionais como SFTP.**
> 
> **FSx = filesystem gerenciado especializado.**