# Conteúdo da Página
## 1. Hierarquia da Arquitetura (Architecture Hierarchy)
A estrutura organizacional dos dados e da infraestrutura no MongoDB segue uma lógica piramidal, do nível mais macro (infraestrutura) ao nível mais micro (dado individual):
- **Cluster (Grupo):** O nível mais alto da infraestrutura, que engloba todo o conjunto de servidores e nós que trabalham de forma cooperativa para sustentar a aplicação.
- **Node (Nó):** Uma instância ou servidor individual executando o processo do banco de dados dentro do cluster.
- **Database (Banco de Dados):** O contêiner físico ou lógico que agrupa conjuntos de coleções de dados dentro de um nó.
- **Collection (Coleção):** O equivalente às tabelas nos bancos de dados relacionais. É um agrupamento de documentos que compartilham afinidade lógica, embora não exijam um esquema rígido.
- **Document (Documento):** A unidade básica de armazenamento de dados no MongoDB. Os dados são estruturados em formato flexível semelhante ao JSON (tecnicamente armazenados como BSON).
## 2. Pilares de Sistemas Distribuídos no MongoDB
O MongoDB foi projetado nativamente como um sistema distribuído para resolver problemas de escalabilidade e continuidade de negócios através de três conceitos fundamentais:
### 2.1. Alta Disponibilidade com Replicação (Replication)
A replicação consiste em manter os mesmos dados sincronizados entre múltiplos nós para garantir redundância e tolerância a falhas.
- **Replica Set (Conjunto de Réplicas):** Uma estrutura composta por múltiplos nós que hospedam o mesmo conjunto de dados.
- **Mapeamento de Operações (Leituras e Escritas):**
	- A aplicação cliente (`Client Application`) interage com o banco por meio de um driver (`Driver`).
	- **Escritas (Writes):** São direcionadas obrigatoriamente para o nó principal ativo (Primary Node).
	- **Leituras (Reads):** Por padrão, são feitas no nó principal, mas podem ser configuradas para ler a partir dos nós secundários para distribuir carga.
	- **Tolerância a Falhas:** Caso o nó principal fique indisponível (marcado com falha/indisponibilidade no sistema), o processo de replicação garante alta disponibilidade (`high availability`). Os nós secundários restantes realizam uma eleição automatizada para definir um novo nó principal, mantendo o sistema funcional e os dados acessíveis sem interrupção para o cliente.
### 2.2. Escalabilidade Horizontal com Sharding (Sharding)
Quando o volume de dados ou a quantidade de requisições excede a capacidade de um único servidor, o MongoDB utiliza o Sharding para distribuir a carga de escrita e armazenamento.
- **Roteador (**`**mongos**`**):** Atua como a interface entre a aplicação cliente e o cluster fragmentado. Ele intercepta as requisições e sabe exatamente para qual fragmento (shard) direcionar a operação.
- **Shards (Fragmentos):** Divisões horizontais dos dados do banco. No modelo estruturado, os dados são distribuídos entre diferentes servidores independentes (ex: `Shard A`, `Shard B`, `Shard C`).
- **Arquitetura Interna de um Shard:** Cada Shard individual (como o Shard A, B ou C) não é um servidor único, mas sim um **Replica Set** próprio. Isso garante que cada fragmento do cluster também possua sua própria alta disponibilidade e tolerância a falhas de forma independente.
## 3. Opções de Implantação (Deployment Options)
O MongoDB oferece flexibilidade no modelo de implantação para atender a diferentes necessidades de infraestrutura:
- **On-Premise / Self-Managed:** Instalação e gerenciamento manual da infraestrutura de clusters, replica sets e processos `mongos` em servidores próprios ou nuvens privadas.
- **MongoDB Atlas (Cloud Managed):** Solução totalmente gerenciada na nuvem (Database-as-a-Service), que automatiza a criação da hierarquia de arquitetura, configuração de replica sets para alta disponibilidade e escalabilidade por sharding de forma nativa e simplificada.