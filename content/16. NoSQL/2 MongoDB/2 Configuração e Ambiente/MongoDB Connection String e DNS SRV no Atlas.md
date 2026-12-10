## Visão Geral
Uma **Connection String** é a URL utilizada por aplicações, drivers e ferramentas do MongoDB para estabelecer conexão com um banco de dados.
No MongoDB Atlas, a forma mais comum de conexão utiliza o esquema `**mongodb+srv://**`, que simplifica a descoberta dos servidores do cluster através do DNS.
Exemplo:
```bash
mongosh "mongodb+srv://analytics.xwgj1.mongodb.net/" --apiVersion 1 --username <username>
```
---
# Entendendo a Connection String
## 1. `mongosh`
```bash
mongosh
```
É o **MongoDB Shell**, o cliente oficial de linha de comando do MongoDB.
Ele permite:
- Executar consultas
- Inserir documentos
- Atualizar dados
- Administrar bancos de dados
- Testar conexões
Ao executar o comando, o shell tenta se conectar ao cluster especificado na connection string.
---
## 2. `mongodb+srv://analytics.xwgj1.mongodb.net/`
```bash
mongodb+srv://analytics.xwgj1.mongodb.net/
```
Esta é a **connection string**.
### Componentes
### Esquema
```
mongodb+srv://
```
Indica ao driver que ele deve utilizar registros DNS do tipo **SRV** para descobrir automaticamente os servidores do cluster.
### Hostname
```
analytics.xwgj1.mongodb.net
```
É o hostname do serviço fornecido pelo Atlas.
Importante:
- Não representa um servidor específico.
- Representa um ponto de entrada para o cluster.
- O driver utilizará esse hostname para consultar o DNS e descobrir os nós reais.
---
## 3. `-apiVersion 1`
```bash
--apiVersion 1
```
Define a utilização da **Stable API** do MongoDB.
Objetivos:
- Garantir compatibilidade entre versões.
- Evitar mudanças inesperadas de comportamento.
- Facilitar manutenção de aplicações.
Muito utilizado em:
- Produção
- Scripts automatizados
- Ambientes corporativos
---
## 4. `-username <username>`
```bash
--username <username>
```
Define o usuário utilizado para autenticação.
Exemplo:
```bash
--username admin
```
A senha normalmente será solicitada posteriormente pelo shell.
Vantagens:
- Evita expor senhas no histórico do terminal.
- Maior segurança operacional.
---
# O que é DNS SRV?
## Definição
SRV (**Service Record**) é um tipo de registro DNS definido pela **RFC 2782**.
Ele permite que aplicações descubram automaticamente:
- Hosts responsáveis por um serviço
- Portas utilizadas
- Prioridades entre servidores
Sem precisar configurar essas informações manualmente.
---
# Como o MongoDB Atlas utiliza SRV
Quando um driver encontra:
```
mongodb+srv://analytics.xwgj1.mongodb.net/
```
ele executa duas consultas DNS:
## Consulta SRV
Busca os servidores que fazem parte do cluster.
Exemplo conceitual:
```
cluster-shard-00-00.xwgj1.mongodb.net:27017
cluster-shard-00-01.xwgj1.mongodb.net:27017
cluster-shard-00-02.xwgj1.mongodb.net:27017
```
## Consulta TXT
Busca configurações adicionais.
Exemplo:
```
replicaSet=atlas-abc-shard-0
authSource=admin
```
Essas configurações são aplicadas automaticamente pelo driver.
---
# Vantagens do `mongodb+srv`
## 1. Connection String mais simples
Sem SRV:
```
mongodb://host1:27017,host2:27017,host3:27017/?replicaSet=myReplicaSet&authSource=admin
```
Com SRV:
```
mongodb+srv://analytics.xwgj1.mongodb.net/
```
---
## 2. Descoberta automática de nós
O driver encontra automaticamente:
- Primary
- Secondary
- Novos servidores adicionados
---
## 3. Menor acoplamento
Se a infraestrutura mudar:
- Troca de servidores
- Migração de nós
- Escalonamento do cluster
A aplicação continua funcionando sem alteração na connection string.
---
## 4. Facilita alta disponibilidade
Como o driver conhece todos os membros do Replica Set, ele consegue:
- Detectar falhas
- Reconectar automaticamente
- Encontrar o novo Primary após uma eleição
---
# Hostname vs Hosts Reais
Uma dúvida comum é:

> "Se eu não informo os hosts, como o driver sabe para onde conectar?"
A resposta é que o hostname informado na string:
```
analytics.xwgj1.mongodb.net
```
não é o servidor final.
Ele é apenas o ponto de entrada para a descoberta via DNS.
O DNS retorna os hosts reais do cluster.
Fluxo simplificado:
```
Aplicação
     ↓
analytics.xwgj1.mongodb.net
     ↓
Consulta DNS SRV
     ↓
Lista de nós do Replica Set
     ↓
Conexão com o cluster
```
---
# Restrições do `mongodb+srv`
Ao utilizar:
```
mongodb+srv://
```
é obrigatório informar apenas um hostname.
Correto:
```
mongodb+srv://analytics.xwgj1.mongodb.net/
```
Incorreto:
```
mongodb+srv://host1,host2,host3/
```
Se você deseja listar hosts manualmente, deve utilizar o formato tradicional:
```
mongodb://host1,host2,host3/
```
---
# Relação com Replica Sets
O Atlas utiliza Replica Sets para fornecer:
- Alta disponibilidade
- Recuperação automática de falhas
- Redundância de dados
A consulta DNS SRV permite que o driver descubra automaticamente os membros desse Replica Set.
Por isso, na maioria dos casos, você não precisa conhecer ou configurar os nós individualmente.
---
# Resumo
- A Connection String define como um cliente se conecta ao MongoDB.
- `mongosh` é o shell oficial do MongoDB.
- `mongodb+srv://` utiliza DNS SRV para descoberta automática dos servidores.
- `analytics.xwgj1.mongodb.net` é um hostname de serviço, não um nó específico.
- O driver consulta registros DNS SRV e TXT para obter hosts e configurações.
- O uso de SRV simplifica a configuração e reduz o acoplamento da aplicação à infraestrutura.
- O Atlas utiliza esse mecanismo para conectar clientes a Replica Sets de forma transparente.
- Alterações na topologia do cluster normalmente não exigem mudanças na Connection String.