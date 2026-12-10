### 1. **Domínio do Core Java**
- Princípios de POO (`SOLID`, `DRY`, `KISS`).
- `Generics`, Expressões Lambda e Interfaces Funcionais.
- API de `Streams` do Java (operações `map`/`reduce`, `collectors`).
- Framework de `Collections` do Java.
- API de `Reflection` do Java.
- Tratamento de Exceções.
### 2. **Multithreading e Concorrência**
- Sincronização de Threads, `Executors`, `Locks`.
- Framework `Fork/Join`.
- Entendimento de `race conditions`, `deadlocks` e `thread pools`.
- Utilitários de concorrência (`java.util.concurrent`).
### 3. **Padrões de Projeto e Arquitetura**
- Padrões de projeto comuns (`Singleton`, `Factory`, `Builder`).
- Padrões de arquitetura (`MVC`, Microsserviços, Arquitetura Orientada a Eventos).
- Injeção de Dependência (`DI`) e Inversão de Controle (`IoC`).
### 4. **Gerenciamento de Memória em Java**
- Tipos de Garbage Collection (`G1`, `CMS`, `ZGC`).
- Gerenciamento de `Heap` e `Stack` na JVM.
- Ferramentas de Profiling (`JProfiler`, `VisualVM`).
- Análise de vazamentos de memória (`memory leaks`), `thread dumps` e `heap dumps`.
### 5. **Classloaders e Reflection**
- `Classloaders` customizados.
- Carregamento dinâmico de classes.
- Uso de `Reflection` para manipulação de comportamento em tempo de execução.
### 6. **Spring Framework e Spring Boot**
- **Spring Core:** Injeção de Dependência, AOP (Programação Orientada a Aspectos).
- **Spring Boot:** Autoconfiguração, suporte a Microsserviços.
- **Spring Security:** `OAuth2`, `JWT`.
- **Spring Data:** `JPA`, integração com `Hibernate`.
- **Spring Cloud:** `Netflix OSS`, `Circuit Breakers`.
### 7. **Arquitetura de Microsserviços**
- Descoberta de Serviços (`Eureka`, `Consul`).
- Balanceamento de Carga, Rastreamento Distribuído (`distributed tracing`) e `Circuit Breaking`.
- API Gateway (`Zuul`, `NGINX`).
- Comunicação assíncrona com `Kafka`, `RabbitMQ`.
### 8. **Web Services RESTful**
- Princípios REST, construção de APIs.
- Manipulação de `JSON`/`XML`.
- Versionamento de APIs e documentação com `OpenAPI`/`Swagger`.
### 9. **Java I/O e NIO**
- I/O blocante vs. não-blocante (`NIO`).
- I/O Assíncrono, `Channels`, `Selectors`.
- Manipulação de arquivos, serialização e desserialização.
### 10. **Programação Reativa**
- `Project Reactor`, `RxJava`.
- Arquitetura orientada a eventos, `backpressure`.
- `Reactive Streams`, I/O não-blocante.
### 11. **JPA / Hibernate**
- Princípios de ORM, relacionamentos entre entidades.
- `Lazy loading` vs. `Eager loading`.
- Estratégias de cache, otimização de consultas.
### 12. **Otimização de Banco de Dados**
- Otimização de `SQL`, indexação e transações.
- Bancos de dados NoSQL (`MongoDB`, `Cassandra`).
- Princípios `ACID` e Teorema `CAP`.
### 13. **Sistemas Distribuídos**
- Consistência, Disponibilidade e Particionamento (`Teorema CAP`).
- `Event Sourcing`, `CQRS` (Command Query Responsibility Segregation).
- Cache distribuído (`Redis`, `Hazelcast`).
- Ferramentas: `Apache ZooKeeper`, `Consul`, `etcd`.
### 14. **Testes e TDD/BDD**
- Testes unitários (`JUnit`, `Mockito`).
- Testes de integração e funcionais.
- Desenvolvimento Orientado a Comportamento (`BDD` com `Cucumber`).
### 15. **CI/CD e DevOps**
- Integração Contínua (`Jenkins`, `CircleCI`).
- Conteinerização com `Docker`.
- Orquestração com `Kubernetes`.
- Controle de versão (`Git`), estratégias de versionamento e `branching`.
### 16. **Tuning e Otimização de Performance**
- `Tuning` da JVM, otimização do Garbage Collection.
- Ferramentas para `profiling` e monitoramento (`Prometheus`, `Grafana`).