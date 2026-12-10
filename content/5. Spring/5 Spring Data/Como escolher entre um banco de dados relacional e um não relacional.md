A escolha **não é ideológica**, é **contextual**. Sempre vale partir dos **requisitos do problema**, não da tecnologia da moda.
---
## Quando escolher **banco relacional (SQL)**
Escolha **relacional** quando **consistência e regras são centrais**.
### Use quando:
- **Relacionamentos complexos** entre entidades
    
	Ex: usuários ↔ pedidos ↔ pagamentos ↔ faturas
    
- **Transações ACID são obrigatórias**
    
	Ex: sistema financeiro, estoque, reservas, check-in/check-out
    
- **Integridade referencial importa**
    
	Ex: FK, constraints, regras de negócio no banco
    
- **Consultas ricas e ad hoc**
    
	Ex: joins, agregações, relatórios
    
- **Modelo de dados relativamente estável**
- **Baixo risco de inconsistência eventual**
### Exemplos típicos:
- Sistemas bancários
- ERPs
- Sistemas de reservas
- Sistemas administrativos
- Backends tradicionais (Spring + JPA)
### Exemplos de bancos:
PostgreSQL, MySQL, Oracle, SQL Server
**→ Regra prática**:
Se você precisa de `JOIN`, `TRANSACTION`, `ROLLBACK`, `CONSTRAINT`, pense primeiro em **relacional**.
---
## Quando escolher **não relacional (NoSQL)**
Escolha **NoSQL** quando **escala, flexibilidade e performance distribuída** são prioridade.
### Use quando:
- **Alto volume de dados** e **alta taxa de escrita**
- **Modelo de dados flexível ou imprevisível**
- **Escalabilidade horizontal fácil**
- **Latência muito baixa**
- **Consistência eventual é aceitável**
- **Poucas relações entre entidades**
### Casos comuns:
- Logs e métricas
- Eventos
- Catálogos
- Sessões de usuário
- Cache
- Big data
- Mensageria e streams
### Tipos e quando usar:
- **Documentos (MongoDB)**
    
	Dados semi-estruturados, JSON
    
- **Chave-valor (Redis, DynamoDB)**
    
	Sessão, cache, lookup rápido
    
- **Colunar (Cassandra)**
    
	Escrita massiva, time-series
    
- **Grafos (Neo4j)**
    
	Relacionamentos profundos e dinâmicos
    
**Regra prática**:
Se você não precisa de `JOIN` e seu acesso é por **chave**, NoSQL faz mais sentido.
---
## Erro comum e perigoso

> “Vou usar NoSQL porque é mais moderno”
Isso **quase sempre dá problema** depois:
- Dados duplicados
- Regras espalhadas na aplicação
- Dificuldade de consistência
- Queries complexas viram pesadelo
---
## O que acontece na prática
Quase nenhum sistema grande usa **apenas um**.
### Arquitetura comum:
- **PostgreSQL** → dados transacionais
- **Redis** → cache / sessão
- **ElasticSearch** → busca
- **MongoDB ou DynamoDB** → eventos ou dados flexíveis
→ Isso se chama **poliglot persistence**.
---
## Checklist:
Responda **sim** para qualquer um abaixo → vá de **relacional**:
- Preciso de transações fortes?
- Existem muitos relacionamentos?
- Consistência é crítica?
- O domínio é bem definido?
Responda **sim** para vários abaixo → considere **NoSQL**:
- Escala massiva?
- Modelo muda com frequência?
- Leitura/escrita simples por chave?
- Alta disponibilidade > consistência?