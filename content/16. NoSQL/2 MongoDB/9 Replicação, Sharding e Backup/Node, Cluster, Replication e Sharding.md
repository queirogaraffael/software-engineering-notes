# MongoDB — Node, Cluster, Replication e Sharding
## Introdução
Ao estudar MongoDB, é comum encontrar termos como:
- Node
- Replica Set
- Replication
- Shard
- Sharding
- Cluster
Muitos iniciantes confundem esses conceitos porque todos fazem parte da arquitetura distribuída do MongoDB.
A melhor forma de entender é lembrar que:
- Replication resolve problemas de disponibilidade.
- Sharding resolve problemas de escala.
- Cluster é o ambiente completo.
- Node é uma instância individual do MongoDB.
---
# O que é um Node?
Um Node é uma única instância do MongoDB em execução.
Na prática, corresponde a um processo `mongod`.
Pode estar rodando em:
- Servidor físico
- Máquina virtual
- Container Docker
- Serviço em nuvem
Exemplo:
```
Node A
└── MongoDB (mongod)
```
Um node sozinho consegue:
- Armazenar documentos
- Executar consultas
- Criar índices
- Receber escritas
---
# O que é um Cluster?
Um Cluster é um conjunto de nodes trabalhando juntos.
Exemplo:
```
Cluster
├── Node A
├── Node B
└── Node C
```
O objetivo de um cluster é fornecer recursos que um único servidor não consegue oferecer sozinho, como:
- Alta disponibilidade
- Tolerância a falhas
- Escalabilidade horizontal
- Distribuição de carga
---
# Replication
## O que é?
Replication é o mecanismo que cria múltiplas cópias dos mesmos dados em diferentes nodes.
O conjunto desses nodes é chamado de Replica Set.
---
# Replica Set
Um Replica Set normalmente possui:
- 1 Primary
- 1 ou mais Secondarys
- Opcionalmente um Arbiter
Exemplo:
```
Primary
   |
   +--> Secondary 1
   |
   +--> Secondary 2
```
---
## Primary
O Primary é o node responsável por receber operações de escrita.
Exemplo:
```jsx
db.users.insertOne({
    name: "Raffael"
})
```
A operação é enviada para o Primary.
---
## Secondary
Os Secondarys copiam continuamente os dados do Primary.
```
Primary
   |
   +--> Secondary 1
   |
   +--> Secondary 2
```
Todos armazenam exatamente os mesmos dados.
---
## Arbiter
O Arbiter não armazena dados.
Sua única função é participar das eleições para escolha de um novo Primary.
```
Primary
   |
Secondary
   |
 Arbiter
```
---
# Failover Automático
Se o Primary falhar:
```
Antes
Primary
├── Secondary 1
└── Secondary 2
```
Os Secondarys iniciam uma eleição.
```
Depois
Secondary 1 (Novo Primary)
└── Secondary 2
```
Esse processo é chamado de Failover.
A aplicação continua funcionando com mínima interrupção.
---
# Objetivo da Replication
A replicação existe para fornecer:
- Alta disponibilidade
- Tolerância a falhas
- Disaster Recovery
- Redundância dos dados
- Escalabilidade de leitura (em alguns cenários)
---
# O que a Replication NÃO resolve?
Replication não aumenta a capacidade total de armazenamento.
Exemplo:
```
Servidor A = 1 TB
Servidor B = 1 TB
Servidor C = 1 TB
```
Com replicação:
```
Dados armazenáveis = 1 TB
```
Porque todos os servidores possuem a mesma cópia dos dados.
```
Primary     -> 1 TB
Secondary 1 -> 1 TB
Secondary 2 -> 1 TB
```
O objetivo é redundância, não distribuição.
---
# Sharding
## O que é?
Sharding é a técnica utilizada para dividir os dados entre vários servidores.
Ao invés de todos armazenarem os mesmos dados, cada servidor armazena apenas uma parte.
---
## Exemplo
Sem sharding:
```
Servidor Único
Usuários 1 até 3 bilhões
```
Com sharding:
```
Shard 1
└── Usuários 1 até 1 bilhão
Shard 2
└── Usuários 1 bilhão até 2 bilhões
Shard 3
└── Usuários 2 bilhões até 3 bilhões
```
Cada shard guarda apenas uma fração dos dados.
---
# Objetivo do Sharding
O sharding existe para:
- Aumentar capacidade de armazenamento
- Aumentar throughput de escrita
- Escalar horizontalmente
- Evitar gargalos em um único servidor
---
# O que o Sharding NÃO resolve?
Sharding não foi criado para fornecer alta disponibilidade.
Um shard isolado pode falhar e tornar aquela parte dos dados indisponível.
Por isso, em ambientes reais, cada shard costuma ser um Replica Set.
---
# Componentes de um Sharded Cluster
## Shards
Responsáveis por armazenar os dados.
```
Shard 1
└── Parte dos documentos
```
---
## Config Servers
Armazenam os metadados do cluster.
Exemplos:
- Qual shard contém determinado documento
- Como os dados estão distribuídos
```
Config Servers
└── Metadados do Cluster
```
---
## Mongos
O Mongos atua como roteador.
A aplicação não conversa diretamente com os shards.
Ela conversa com o Mongos.
```
Aplicação
    |
  Mongos
    |
+---+---+
|   |   |
S1  S2  S3
```
O Mongos sabe em qual shard cada dado está armazenado.
---
# Comparação: Replication vs Sharding
|Característica|Replication|Sharding|
|---|---|---|
|Alta disponibilidade|Sim|Não necessariamente|
|Tolerância a falhas|Sim|Não necessariamente|
|Aumenta armazenamento|Não|Sim|
|Escala leitura|Sim|Sim|
|Escala escrita|Pouco|Sim|
|Dados duplicados|Sim|Não|
|Complexidade|Menor|Maior|
---
# Analogia Simples
## Replication
Imagine três HDs contendo exatamente os mesmos arquivos.
```
HD A -> Fotos
HD B -> Fotos
HD C -> Fotos
```
Se um HD quebrar, os outros continuam funcionando.
O objetivo é redundância.
---
## Sharding
Agora imagine dividir os arquivos entre vários HDs.
```
HD A -> Fotos de 2020
HD B -> Fotos de 2021
HD C -> Fotos de 2022
```
O objetivo é aumentar a capacidade total de armazenamento.
---
# Arquitetura Utilizada em Produção
Grandes empresas normalmente utilizam Replication e Sharding ao mesmo tempo.
Exemplo:
```
                Mongos
                   |
         +---------+---------+
         |                   |
      Shard 1             Shard 2
         |                   |
     Replica Set         Replica Set
   P  S  S              P  S  S
```
Cada shard é um Replica Set.
Assim o sistema ganha:
- Escalabilidade horizontal (Sharding)
- Alta disponibilidade (Replication)
Essa é a arquitetura normalmente utilizada por grandes plataformas, como e-commerces, fintechs e redes sociais.
---
# MongoDB Atlas
Quando você cria um cluster no MongoDB Atlas, normalmente está criando um Replica Set.
Exemplo:
```
Cluster M10
├── Node 1 (Primary)
├── Node 2 (Secondary)
└── Node 3 (Secondary)
```
Você se conecta ao cluster usando uma Connection String:
```java
mongodb+srv://usuario:senha@cluster.mongodb.net/
```
O driver MongoDB descobre automaticamente:
- Quem é o Primary
- Quem são os Secondarys
- Como redirecionar as operações
---
# Como Escolher?
Uma boa regra mental é:
|Problema|Solução|
|---|---|
|Se um servidor cair, não posso ficar fora do ar|Replication|
|Preciso de redundância dos dados|Replication|
|Meu banco não cabe mais em uma máquina|Sharding|
|Tenho muitas escritas e um servidor não aguenta|Sharding|
|Preciso de escala e disponibilidade|Sharding + Replication|
---
# Resumo para Certificações
Guarde estas definições:
- Node = uma instância MongoDB.
- Replica Set = vários nodes contendo os mesmos dados.
- Replication = mecanismo de redundância.
- Shard = uma parte dos dados.
- Sharding = mecanismo de distribuição.
- Cluster = conjunto de nodes organizados para disponibilidade e/ou escalabilidade.
A frase mais importante para lembrar é:
**Replication = Redundância**
**Sharding = Distribuição**
Essa distinção é uma das mais cobradas em provas e certificações MongoDB.