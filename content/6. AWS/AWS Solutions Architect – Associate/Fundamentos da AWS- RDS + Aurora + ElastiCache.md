## Amazon RDS (Relational Database Service)
O **Amazon RDS** é um serviço gerenciado da AWS para bancos de dados relacionais. Ele automatiza tarefas administrativas como instalação, atualizações, backups, monitoramento e recuperação de falhas, permitindo que o desenvolvedor foque apenas na aplicação.
### Bancos de dados suportados
- MySQL
- PostgreSQL
- MariaDB
- Oracle
- Microsoft SQL Server
### Principais vantagens
- Backups automáticos
- Atualizações automáticas (opcional)
- Alta disponibilidade
- Escalabilidade
- Monitoramento integrado
- Criptografia nativa
- Integração com diversos serviços da AWS
### Casos de uso
- Aplicações web
- APIs
- Sistemas ERP
- E-commerce
- Sistemas financeiros
---
# RDS Read Replicas vs Multi-AZ
Esses dois recursos possuem objetivos completamente diferentes.
## Read Replicas
As **Read Replicas** são utilizadas para **escalar leitura**.
Funcionamento:
- Existe uma instância principal (Primary).
- As alterações são copiadas de forma **assíncrona** para uma ou mais réplicas.
- A aplicação envia consultas de leitura para essas réplicas.
Fluxo:
```
Aplicação
      |
      v
Primary Database
   |      |
   |      |
Replica  Replica
(Read)   (Read)
```
### Características
- Escala operações de leitura.
- Replicação assíncrona.
- Pode existir em outra região (Cross Region Replica).
- Não aumenta disponibilidade automaticamente.
- Em caso de falha da Primary, a promoção da réplica é manual (ou automatizada pela aplicação).
### Quando usar
- Sistemas com muitas consultas.
- Dashboards.
- Relatórios.
- Analytics.
---
## Multi-AZ
O **Multi-AZ** existe para fornecer **alta disponibilidade**, não para melhorar desempenho.
Funcionamento:
- Existe uma instância principal.
- Uma segunda instância fica em outra Availability Zone.
- Os dados são replicados de forma **síncrona**.
Fluxo:
```
AZ A
Primary Database
       |
Replicação síncrona
       |
AZ B
Standby Database
```
Se a Primary falhar:
- A AWS promove automaticamente a Standby.
- A aplicação continua utilizando o mesmo endpoint.
### Características
- Failover automático.
- Replicação síncrona.
- A Standby não recebe consultas.
- Transparente para a aplicação.
### Quando usar
Praticamente qualquer ambiente de produção.
---
## Diferença entre Read Replica e Multi-AZ
|Read Replica|Multi-AZ|
|---|---|
|Escala leitura|Alta disponibilidade|
|Replicação assíncrona|Replicação síncrona|
|Pode atender consultas|Não atende consultas|
|Pode existir em outra região|Mesma região|
|Failover manual (na maioria dos casos)|Failover automático|
---
# Amazon RDS Custom
O **Amazon RDS Custom** oferece maior controle sobre o sistema operacional e o banco de dados.
Foi criado principalmente para:
- Oracle
- Microsoft SQL Server
Permite:
- Instalar softwares adicionais.
- Alterar configurações do sistema operacional.
- Customizar o banco.
É indicado para aplicações legadas que exigem configurações específicas e que não são possíveis no RDS tradicional.
---
# Amazon Aurora
O **Amazon Aurora** é o banco de dados relacional desenvolvido pela AWS.
É compatível com:
- MySQL
- PostgreSQL
Porém possui arquitetura própria.
Segundo a AWS:
- até **5 vezes** mais rápido que MySQL.
- até **3 vezes** mais rápido que PostgreSQL.
---
## Arquitetura do Aurora
Ao contrário do RDS tradicional, onde cada instância possui seu próprio armazenamento, o Aurora separa computação e armazenamento.
```
Aurora Instance
        |
        |
Shared Storage Cluster
```
O armazenamento é compartilhado entre todas as instâncias.
Isso facilita:
- Escalabilidade
- Recuperação
- Alta disponibilidade
---
## Replicação
O Aurora replica automaticamente os dados em:
- 3 Availability Zones
- 6 cópias dos dados
```
AZ1
 2 cópias
AZ2
 2 cópias
AZ3
 2 cópias
```
Isso aumenta significativamente a tolerância a falhas.
---
## Aurora Replicas
O Aurora suporta até **15 réplicas de leitura**.
As réplicas compartilham o mesmo armazenamento.
Isso reduz a latência de replicação em comparação ao RDS.
---
## Endpoints
O Aurora oferece diferentes endpoints.
### Writer Endpoint
Sempre aponta para a instância que recebe escrita.
```
INSERT
UPDATE
DELETE
```
---
### Reader Endpoint
Distribui automaticamente consultas entre as réplicas.
Ideal para:
- SELECT
- Dashboards
- Relatórios
---
## Aurora Serverless
Permite que o banco aumente ou reduza capacidade automaticamente.
Vantagens:
- Paga apenas pelo uso.
- Escala automaticamente.
- Ideal para aplicações com carga variável.
Exemplos:
- Sistemas internos
- Ambientes de desenvolvimento
- Aplicações com uso imprevisível
---
## Aurora Global Database
Replica dados entre diferentes regiões.
Características:
- Baixa latência global.
- Recuperação rápida em caso de desastre.
- Ideal para aplicações internacionais.
---
## Aurora Machine Learning
Permite integrar modelos de Machine Learning diretamente ao Aurora utilizando serviços da AWS, como o Amazon SageMaker, para realizar previsões sem mover os dados para outro ambiente.
---
# Backup e Monitoramento
## Backups Automáticos
O RDS realiza backups automáticos diariamente.
Incluem:
- Banco
- Logs de transação
Permitem recuperação para qualquer instante dentro do período configurado (**Point-in-Time Recovery - PITR**).
Período de retenção:
- 1 até 35 dias
---
## Snapshots
São backups manuais.
Características:
- Permanecem armazenados até serem excluídos.
- Muito utilizados antes de grandes mudanças.
---
## Monitoramento
O RDS integra-se com:
- Amazon CloudWatch
- Enhanced Monitoring
- Performance Insights
Métricas comuns:
- CPU
- Memória
- IOPS
- Latência
- Conexões
- Espaço em disco
---
# Segurança no RDS
## Criptografia
Pode utilizar AWS KMS para criptografar:
- Dados armazenados
- Snapshots
- Réplicas
- Backups
---
## Segurança de rede
O acesso normalmente é controlado por:
- VPC
- Security Groups
- Network ACLs
O banco não precisa estar público para ser acessado por aplicações dentro da VPC.
---
## Autenticação IAM
Alguns mecanismos suportam autenticação utilizando credenciais temporárias do IAM, eliminando a necessidade de armazenar senhas no código da aplicação.
---
## SSL/TLS
As conexões podem ser criptografadas utilizando SSL/TLS.
---
# Amazon RDS Proxy
O **RDS Proxy** atua como um intermediário entre a aplicação e o banco de dados.
```
Aplicação
      |
      |
RDS Proxy
      |
      |
Amazon RDS
```
## Problema resolvido
Aplicações modernas (como AWS Lambda) podem abrir milhares de conexões simultaneamente.
Isso pode esgotar rapidamente o limite de conexões do banco.
O RDS Proxy cria um **pool de conexões**, reutilizando conexões existentes em vez de abrir uma nova para cada requisição.
## Benefícios
- Pool de conexões.
- Menor latência.
- Menor consumo de recursos.
- Melhor escalabilidade.
- Failover mais rápido.
---
# Amazon ElastiCache
O **Amazon ElastiCache** é um serviço gerenciado de cache em memória.
Ele reduz a quantidade de consultas feitas ao banco de dados e melhora significativamente o tempo de resposta das aplicações.
```
Cliente
     |
     |
ElastiCache
     |
Banco de Dados
```
---
## Como funciona
Quando uma informação é consultada:
1. A aplicação verifica primeiro o cache.
2. Se o dado existir (**Cache Hit**), ele é retornado imediatamente.
3. Caso contrário (**Cache Miss**), a aplicação consulta o banco, retorna o resultado e armazena esse dado no cache para futuras consultas.
---
## Motores suportados
### Redis
Mais completo.
Recursos:
- Estruturas de dados avançadas
- Persistência opcional
- Replicação
- Alta disponibilidade
- Pub/Sub
Ideal para:
- Sessões
- Rankings
- Filas
- Cache distribuído
---
### Memcached
Mais simples.
Características:
- Extremamente rápido
- Apenas chave/valor
- Sem persistência
- Sem replicação
Ideal para cache simples de aplicações.
---
## Benefícios do Cache
- Menor latência
- Menor carga no banco de dados
- Redução de custos
- Melhor experiência do usuário
- Maior escalabilidade
---
# ElastiCache para Solution Architects
Ao projetar uma arquitetura, o ElastiCache é frequentemente utilizado para:
- Armazenar sessões de usuários.
- Cachear resultados de consultas frequentes.
- Reduzir a carga sobre bancos relacionais.
- Armazenar dados temporários.
- Melhorar o desempenho de APIs.
- Implementar mecanismos de rate limiting e contadores.
- Criar sistemas de filas leves e mensageria utilizando Redis.
É importante lembrar que o cache deve armazenar **dados temporários**. A perda desses dados não deve comprometer a aplicação, pois eles podem ser reconstruídos a partir da fonte principal.
---
# Portas Importantes
|Serviço|Porta|
|---|---|
|SSH|22|
|FTP|21|
|SFTP|22|
|HTTP|80|
|HTTPS|443|
|MySQL|3306|
|PostgreSQL|5432|
|Oracle RDS|1521|
|Microsoft SQL Server|1433|
|MariaDB|3306|
|Redis|6379|
|Memcached|11211|
---
# Resumo para a Prova
- **Amazon RDS**: banco de dados relacional gerenciado pela AWS.
- **Read Replica**: aumenta a capacidade de leitura (replicação assíncrona).
- **Multi-AZ**: fornece alta disponibilidade (replicação síncrona e failover automático).
- **RDS Custom**: maior controle sobre Oracle e SQL Server.
- **Aurora**: banco relacional otimizado pela AWS, com armazenamento distribuído, até 15 réplicas de leitura e alta disponibilidade nativa.
- **Aurora Serverless**: capacidade ajustada automaticamente conforme a demanda.
- **Aurora Global Database**: replicação entre regiões para baixa latência e recuperação de desastres.
- **Backups automáticos** permitem recuperação para um ponto específico no tempo (PITR), enquanto **Snapshots** são backups manuais.
- **RDS Proxy**: gerencia pools de conexões para melhorar escalabilidade, especialmente com aplicações serverless.
- **ElastiCache**: serviço de cache em memória para reduzir latência e aliviar a carga do banco de dados.
- **Redis**: mais completo, com persistência, replicação e estruturas de dados avançadas.
- **Memcached**: solução simples e muito rápida para cache de chave/valor.
- Conheça as portas padrão dos principais protocolos e bancos de dados, pois são frequentemente cobradas em provas da AWS.