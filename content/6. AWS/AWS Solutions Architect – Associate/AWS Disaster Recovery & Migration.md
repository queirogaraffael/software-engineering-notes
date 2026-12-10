## 1. Disaster Recovery (DR) na AWS
**Disaster Recovery (DR)** é o conjunto de estratégias utilizadas para recuperar uma aplicação ou infraestrutura após um desastre.
Um desastre pode ser:
- Falha de hardware
- Falha de software
- Corrupção de dados
- Erro humano
- Ataque cibernético
- Indisponibilidade de uma região
- Problemas no ambiente on-premises
O objetivo principal é garantir que a aplicação possa **voltar a funcionar rapidamente**, minimizando perda de dados e tempo de indisponibilidade.
### Principais conceitos
Dois conceitos são muito importantes:
**RPO — Recovery Point Objective**
Define **quanto de dados podemos perder**.
Exemplo:

> RPO = 1 hora
Se ocorrer um desastre, podemos perder até aproximadamente 1 hora de dados.
**RTO — Recovery Time Objective**
Define **quanto tempo a aplicação pode ficar indisponível**.
Exemplo:

> RTO = 30 minutos
Significa que a aplicação deve voltar a funcionar em até aproximadamente 30 minutos.
### Relação entre RPO e RTO
|Conceito|Pergunta|
|---|---|
|RPO|Quanto de dados posso perder?|
|RTO|Quanto tempo posso ficar offline?|
Quanto menores forem RPO e RTO, geralmente **mais cara e complexa será a estratégia de Disaster Recovery**.
---
# 2. Estratégias de Disaster Recovery
Existem diferentes níveis de preparação para recuperação.
### Backup and Restore
É a estratégia mais simples.
Os dados são armazenados em backups e, em caso de desastre, a infraestrutura é reconstruída e os dados restaurados.
**Vantagens:**
- Mais barato
- Simples de implementar
**Desvantagens:**
- RTO maior
- RPO pode ser maior
- Recuperação pode demorar
Exemplo:
```
Aplicação
   ↓
Backup
   ↓
Disaster
   ↓
Criar infraestrutura
   ↓
Restaurar backup
   ↓
Aplicação volta
```
---
### Pilot Light
Mantém apenas os componentes essenciais funcionando continuamente.
Por exemplo:
- Banco de dados replicado
- Dados sincronizados
- Infraestrutura principal desligada
Quando ocorre um desastre, os demais componentes são ativados.
É mais rápido que Backup & Restore, mas também mais caro.
---
### Warm Standby
Existe um ambiente secundário já funcionando, porém com capacidade reduzida.
Exemplo:
```
Produção
   ↓
Ambiente completo
DR
   ↓
Ambiente menor, mas funcionando
```
Durante um desastre, o ambiente de DR pode ser escalado.
Isso proporciona um **RTO menor** do que Pilot Light.
---
### Multi-Site / Hot Site
É uma arquitetura em que existem ambientes completos funcionando simultaneamente.
```
Região A
Aplicação completa
       ↓
Região B
Aplicação completa
```
Se uma região falhar, o tráfego pode ser direcionado para a outra.
**Vantagens:**
- RTO muito baixo
- Alta disponibilidade
**Desvantagens:**
- Custo elevado
- Maior complexidade
---
# 3. AWS Elastic Disaster Recovery — DRS
O **AWS Elastic Disaster Recovery (AWS DRS)** é utilizado para realizar Disaster Recovery de servidores.
Ele permite replicar servidores de um ambiente de origem para a AWS.
A origem pode ser:
- On-premises
- Outra nuvem
- Outro ambiente
Os dados são replicados continuamente para uma área de staging na AWS.
Em caso de desastre, é possível iniciar os servidores na AWS.
### Fluxo simplificado
```
Servidor de origem
       ↓
Replicação contínua
       ↓
AWS Staging Area
       ↓
Disaster
       ↓
Recovery
       ↓
Servidores EC2
```
O DRS é especialmente útil para **recuperar servidores inteiros**, sem precisar reconstruir manualmente toda a infraestrutura.
### Ideia para prova

> **AWS DRS = Disaster Recovery de servidores**
---
# 4. AWS Database Migration Service — DMS
O **AWS Database Migration Service (DMS)** é utilizado para migrar bancos de dados para a AWS ou entre diferentes bancos.
Pode ser utilizado para:
- On-premises → AWS
- AWS → AWS
- Banco → outro banco
Por exemplo:
```
Oracle
   ↓
AWS DMS
   ↓
Amazon Aurora
```
Uma característica importante é que o DMS pode realizar a migração **com o banco de origem permanecendo disponível**.
Isso permite reduzir o downtime.
---
## 5. AWS DMS — Homogeneous vs Heterogeneous Migration
### Homogeneous Migration
Origem e destino utilizam a mesma tecnologia de banco.
Exemplo:
```
MySQL → MySQL
PostgreSQL → PostgreSQL
Oracle → Oracle
```
É geralmente mais simples.
### Heterogeneous Migration
Origem e destino utilizam tecnologias diferentes.
Exemplo:
```
Oracle → PostgreSQL
SQL Server → Aurora PostgreSQL
```
Nesse cenário, pode ser necessário utilizar o **AWS Schema Conversion Tool (SCT)** para converter schemas e código SQL.
### Resumo
```
Mesmo banco
   ↓
Homogeneous
   ↓
DMS
Banco diferente
   ↓
Heterogeneous
   ↓
DMS + SCT
```
---
# 6. RDS & Aurora Migrations
O AWS DMS pode ser utilizado para migrar bancos existentes para serviços como:
- Amazon RDS
- Amazon Aurora
Exemplo:
```
On-Premises MySQL
        ↓
       DMS
        ↓
Amazon Aurora MySQL
```
Uma estratégia comum é:
1. Configurar a replicação.
2. Copiar os dados existentes.
3. Continuar replicando alterações.
4. Validar o banco de destino.
5. Fazer o **cutover** para o novo banco.
O objetivo é reduzir o tempo em que a aplicação precisa ficar indisponível.
---
# 7. Estratégias On-Premises com AWS
A AWS oferece diferentes maneiras de integrar ambientes **on-premises** com a nuvem.
Podemos ter:
```
On-Premises
      ↓
     AWS
```
Existem três estratégias importantes.
### Backup para AWS
Os dados permanecem principalmente on-premises, mas backups são armazenados na AWS.
Exemplo:
```
On-Premises
     ↓
Backup
     ↓
Amazon S3 / AWS Backup
```
É uma estratégia relativamente simples e barata.
---
### Disaster Recovery para AWS
A infraestrutura principal continua on-premises, enquanto a AWS funciona como ambiente de recuperação.
```
Produção
On-Premises
     ↓
Replicação
     ↓
AWS
     ↓
DR
```
Se o ambiente on-premises falhar, a AWS assume a operação.
---
### Full Migration
A infraestrutura é migrada definitivamente para a AWS.
```
On-Premises
     ↓
Migration
     ↓
AWS
```
Nesse caso, a AWS deixa de ser apenas um ambiente de DR e passa a ser o ambiente principal.
---
# 8. AWS Backup
O **AWS Backup** é um serviço centralizado para realizar e gerenciar backups de vários serviços AWS.
Ele permite criar políticas centralizadas de backup.
Pode trabalhar com recursos como:
- Amazon EC2
- Amazon EBS
- Amazon RDS
- Amazon Aurora
- Amazon DynamoDB
- Amazon EFS
- Amazon FSx
- Amazon S3
A ideia principal é:
```
AWS Backup
     ↓
Centraliza
     ↓
Backups de vários serviços
```
---
## Backup Plans
Com AWS Backup, podemos definir políticas que especificam:
- Quando fazer backup
- Com que frequência
- Por quanto tempo manter
- Onde armazenar
- Quando excluir
- Políticas de retenção
Por exemplo:
```
Todos os dias
     ↓
Backup
     ↓
Retenção: 30 dias
```
Isso facilita a padronização dos backups.
---
## Backup Vault
O **Backup Vault** é utilizado para armazenar backups gerenciados pelo AWS Backup.
Também pode ser utilizado para aplicar controles de segurança e retenção.
Um conceito importante é o **Vault Lock**, que ajuda a impedir que backups sejam excluídos ou alterados antes do período de retenção definido.
Isso é importante contra:
- Erros humanos
- Ataques
- Ransomware
- Exclusões acidentais
---
# 9. AWS Application Migration Service — MGN
O **AWS Application Migration Service (MGN)** é utilizado para migrar aplicações e servidores para a AWS.
Ele permite realizar uma migração do ambiente de origem para **Amazon EC2**.
Exemplo:
```
Servidor On-Premises
        ↓
Replicação contínua
        ↓
AWS MGN
        ↓
EC2
```
A principal ideia é permitir uma migração com **poucas alterações na aplicação**.
É uma abordagem conhecida como **lift-and-shift**.
### Lift-and-Shift
Significa:

> "Mover a aplicação para a AWS sem realizar grandes modificações."
Por exemplo:
```
Servidor físico
      ↓
     MGN
      ↓
     EC2
```
A aplicação continua funcionando de maneira semelhante, mas passa a utilizar infraestrutura AWS.
### MGN vs DRS
Os dois serviços são relacionados, mas possuem objetivos diferentes:
|Serviço|Objetivo principal|
|---|---|
|AWS MGN|Migração de aplicações/servidores para AWS|
|AWS DRS|Disaster Recovery de servidores|
Uma maneira simples de lembrar:
**MGN → Migration**
**DRS → Disaster Recovery**
---
# 10. Transferindo grandes volumes de dados para a AWS
Quando existe uma quantidade muito grande de dados, transferir tudo pela internet pode ser:
- Lento
- Caro
- Difícil de administrar
A AWS possui diferentes soluções.
### AWS Snow Family
A **AWS Snow Family** permite transportar grandes quantidades de dados fisicamente.
Exemplo:
```
Data Center
    ↓
Snow Device
    ↓
Transporte físico
    ↓
AWS
```
É útil quando:
- Existe uma quantidade enorme de dados
- A conexão de rede é limitada
- A transferência pela internet demoraria muito
---
## AWS DataSync
O **AWS DataSync** é utilizado para transferir dados entre ambientes on-premises e AWS pela rede.
Exemplo:
```
On-Premises
     ↓
AWS DataSync
     ↓
S3 / EFS / FSx
```
É especialmente útil para migração e sincronização de grandes volumes de arquivos.
---
## Storage Gateway
O **AWS Storage Gateway** conecta ambientes on-premises com armazenamento AWS.
Pode fornecer diferentes tipos de interfaces de armazenamento, permitindo que aplicações locais utilizem serviços AWS.
---
# 11. VMware Cloud on AWS
O **VMware Cloud on AWS** permite executar workloads VMware utilizando a infraestrutura AWS.
A ideia é possibilitar que empresas que já utilizam VMware possam aproveitar a AWS sem precisar migrar imediatamente todas as aplicações para serviços nativos.
Arquitetura simplificada:
```
VMware
   ↓
VMware Cloud on AWS
   ↓
Infraestrutura AWS
```
Isso pode ser interessante para empresas que:
- Já possuem grande infraestrutura VMware
- Querem expandir capacidade
- Precisam migrar data centers
- Querem utilizar AWS sem refatorar imediatamente suas aplicações
---
# 12. Comparação dos principais serviços
|Serviço|Principal objetivo|
|---|---|
|**AWS DRS**|Disaster Recovery de servidores|
|**AWS DMS**|Migração de bancos de dados|
|**AWS SCT**|Conversão de schema entre diferentes bancos|
|**AWS Backup**|Backups centralizados|
|**AWS MGN**|Migração de servidores/aplicações para EC2|
|**AWS DataSync**|Transferência de arquivos/dados pela rede|
|**Snow Family**|Transferência física de grandes volumes de dados|
|**VMware Cloud on AWS**|Executar VMware na AWS|
---
# 13. DMS vs MGN vs DRS
Essa comparação é bastante importante para a prova SAA.
### AWS DMS
Pense:

> **Database**
Utilizado quando o objetivo é migrar **bancos de dados**.
```
Database → DMS → Database
```
### AWS MGN
Pense:

> **Migration**
Utilizado para migrar **servidores/aplicações** para AWS.
```
Server → MGN → EC2
```
### AWS DRS
Pense:

> **Disaster Recovery**
Utilizado para manter uma estratégia de recuperação de servidores.
```
Server
  ↓
Replication
  ↓
AWS
  ↓
Recovery
```
---
# 14. DMS vs DataSync vs Snow Family
Outra comparação importante:
|Serviço|O que transfere?|Como?|
|---|---|---|
|**DMS**|Bancos de dados|Pela rede|
|**DataSync**|Arquivos/dados|Pela rede|
|**Snow Family**|Grandes volumes de dados|Dispositivo físico|
### Regra simples
**Banco → DMS**
**Arquivos → DataSync**
**Quantidade gigantesca de dados + rede lenta → Snow Family**
---
# 15. Mapa mental para memorizar
```
AWS Disaster Recovery & Migration
│
├── Disaster Recovery
│   ├── Backup & Restore
│   ├── Pilot Light
│   ├── Warm Standby
│   └── Multi-Site / Hot Site
│
├── Disaster Recovery
│   └── AWS DRS
│
├── Database Migration
│   ├── AWS DMS
│   └── AWS SCT
│
├── Backup
│   └── AWS Backup
│
├── Application Migration
│   └── AWS MGN
│
├── Data Transfer
│   ├── DataSync
│   └── Snow Family
│
└── VMware
    └── VMware Cloud on AWS
```
# 16. O que mais importa para a SAA
Para a prova, eu daria prioridade a estes pontos:
1. **RPO = quantidade de dados que pode ser perdida.**
2. **RTO = tempo máximo aceitável para recuperação.**
3. **Backup & Restore → mais barato, porém recuperação mais lenta.**
4. **Pilot Light → componentes essenciais ficam preparados.**
5. **Warm Standby → ambiente secundário já está funcionando.**
6. **Multi-Site → ambientes completos funcionando, maior custo.**
7. **AWS DRS → Disaster Recovery de servidores.**
8. **AWS DMS → migração de bancos de dados.**
9. **AWS SCT → conversão de schema para migrações heterogêneas.**
10. **AWS Backup → gerenciamento centralizado de backups.**
11. **AWS MGN → migração de servidores/aplicações para EC2.**
12. **DataSync → transferência de arquivos pela rede.**
13. **Snow Family → transferência física de grandes volumes de dados.**
14. **VMware Cloud on AWS → VMware rodando sobre infraestrutura AWS.**