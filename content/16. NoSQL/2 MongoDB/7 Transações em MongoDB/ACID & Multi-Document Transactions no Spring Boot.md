## Visão Geral e Conceitos Fundamentais
O MongoDB oferece suporte a garantias ACID tanto em escopo de documento único quanto em múltiplos documentos. Para a certificação e desenvolvimento no ecossistema Spring, é crucial entender quando e como aplicar cada abordagem.
### O Acrônimo ACID no MongoDB
- **A - Atomicidade:** Garantia de "tudo ou nada". Ou todas as operações são consolidadas (_commit_), ou nenhuma é aplicada (_rollback_).
- **C - Consistência:** Os dados são conduzidos sempre de um estado válido para outro estado válido, respeitando as regras do banco.
- **I - Isolamento:** Transações concorrentes não interferem entre si. O MongoDB utiliza o nível de isolamento `snapshot`.
- **D - Durabilidade:** Uma vez confirmado o _commit_, os dados persistem mesmo em cenários de falha de hardware.
### Transações em Documento Único (Single-Document ACID)
- **Sempre disponível:** Operações em um **único documento** são atômicas e isoladas por padrão, independentemente da arquitetura do banco.
- **Dispensa configurações:** Não exige a criação de transações explícitas ou uso de Replica Sets.
- _Exemplo:_ Um comando `updateOne` modificando múltiplos campos através do operador `$set` é inerentemente atômico.
### Transações em Múltiplos Documentos (Multi-Document ACID)
- **Escopo:** Necessário quando a operação envolve múltiplos documentos na mesma coleção ou em coleções distintas.
- **Requisito de Infraestrutura: Requer obrigatoriamente um Replica Set (ou ambiente MongoDB Atlas).**
- **Por que o Replica Set é obrigatório?** Transações dependem do _oplog_ (operation log) para registrar e reverter (_rollback_) operações caso algo falhe. O _oplog_ só existe em estruturas de Replica Set.
- _Erro Comum:_ Executar transações em uma instância isolada (_Standalone_) lança a exceção:
    
	`"Transaction numbers are only allowed on a replica set member or mongos"`
    
- **Evolução das Versões:**
	- MongoDB 4.0: Suporte em Replica Sets.
	- MongoDB 4.2: Suporte em Sharded Clusters.
## Configuração do TransactionManager no Spring Boot
Para habilitar o suporte declarativo a transações através da anotação `@Transactional` no Spring Data MongoDB, é obrigatório registrar um gerenciador de transações explicitamente. Sem esse Bean no contexto do Spring, a anotação `@Transactional` é **ignorada silenciosamente**, sem lançar erros, impossibilitando os rollbacks.
### Classe de Configuração (`TransactionConfig.java`)
```
@Configuration
public class TransactionConfig{
    @Bean
    public MongoTransactionManager transactionManager(MongoDatabaseFactory dbFactory){
        return new MongoTransactionManager(dbFactory);
    }
}
```
### Fluxo de Execução Interceptado pelo Spring
1. O Spring intercepta a chamada de um método anotado com `@Transactional` via AOP (Aspect-Oriented Programming).
2. O `MongoTransactionManager` entra em ação e abre uma sessão de cliente (`ClientSession`).
3. As operações de banco são executadas sob o escopo dessa sessão.
4. **Sucesso:** Se o método terminar sem exceções, ocorre o `commit` automático.
5. **Falha:** Se uma `RuntimeException` for lançada, ocorre o `rollback` automático.

> **Dica de Debug:** Para visualizar o comportamento de abertura, commit e rollback de transações no console, adicione a seguinte propriedade ao seu arquivo de logs:
> 
> `logging.level.org.springframework.transaction: DEBUG`
## Exemplo Prático: Cenário de Transferência Bancária
Abaixo está o modelo de dados e a implementação do caso clássico de transferência financeira, que exige ACID para evitar inconsistências (como um saldo ser debitado e não ser creditado no destino).
### Entidade de Exemplo (`Conta.java`)
```
@Data
@Builder
@NoArgsConstructor
@AllArgsConstructor
@Document(collection = "contas")
public class Conta{
    @Id
    private String id;
    private String titular;
    private BigDecimal saldo;
    private Instant updatedEm;
}
```
### Implementação do Serviço de Transferência
O método abaixo demonstra o uso correto da transação em múltiplas coleções (`contas` e `historico_transferencias`).
```
@Transactional
public void transferir(String contaOrigemId, String contaDestinoId, BigDecimal valor){
    // 1. Verifica a existência e suficiência de saldo do remetente
    Conta origem = mongoTemplate.findById(contaOrigemId, Conta.class);
    if (origem == null || origem.getSaldo().compareTo(valor) < 0) {
        throw new RuntimeException("Saldo insuficiente → ROLLBACK automático!");
    }
    // 2. Debita o valor da conta de origem
    Query queryOrigem = Query.query(Criteria.where("_id").is(contaOrigemId));
    mongoTemplate.updateFirst(queryOrigem,
            new Update().inc("saldo", valor.negate()).set("atualizadoEm", Instant.now()),
            Conta.class);
    // 3. Credita o valor na conta de destino
    Query queryDestino = Query.query(Criteria.where("_id").is(contaDestinoId));
    mongoTemplate.updateFirst(queryDestino,
            new Update().inc("saldo", valor).set("atualizadoEm", Instant.now()),
            Conta.class);
    // 4. Registra a operação em uma terceira coleção dentro da mesma transação
    Document historico = new Document()
            .append("de", contaOrigemId)
            .append("para", contaDestinoId)
            .append("valor", valor)
            .append("realizadoEm", Instant.now());
    mongoTemplate.getCollection("historico_transferencias").insertOne(historico);
}
```
**Atenção ao comportamento do Proxy do Spring:** A anotação `@Transactional` baseia-se em proxies dinâmicos. Isso significa que ela só funcionará se o método `transferir` for invocado a partir de uma classe externa gerenciada pelo Spring. Chamadas internas (auto-invocação dentro da própria classe) farão com que a transação seja ignorada.
## Tópicos Relevantes para a Prova de Certificação
Ao realizar exames oficiais do MongoDB, atente-se às seguintes regras de comportamento de transações de múltiplos documentos:
1. **Gargalo e Overhead:** Transações mantêm travas (_locks_) nos documentos afetados enquanto estiverem abertas. Isso impacta a performance sob alta concorrência. Prefira modelar os dados utilizando documentos incorporados (_embedded documents_) para resolver o problema em nível de único documento sempre que viável.
2. **Timeout Padrão:** Transações possuem um tempo limite de execução padrão de **60 segundos**. Esse limite pode ser modificado no servidor através do parâmetro `transactionLifetimeLimitSeconds`.
3. **Write Concern Padrão:** Dentro de transações, o _Write Concern_ padrão é `majority`. Isso assegura que os dados sejam propagados para a maioria dos nós do Replica Set, mantendo a durabilidade em cenários de substituição do nó primário (_failover_).
4. **Read Concern Padrão:** O _Read Concern_ adotado internamente é o `snapshot`. Ele garante que todas as leituras feitas dentro da transação enxerguem uma versão perfeitamente consistente e isolada dos dados no início da operação.