A **idempotência** é um princípio importante no design de APIs.
Uma operação é considerada **idempotente** quando **executá-la uma ou várias vezes produz o mesmo resultado no servidor**.
Isso evita efeitos colaterais indesejados, principalmente em casos de _retries_ (reenvios automáticos de requisições) ou falhas de rede.
## Métodos HTTP e Idempotência
- **GET**: sempre idempotente (consulta dados sem alterar estado).
- **PUT**: idempotente por definição (atualiza/cria recurso de forma que requisições repetidas gerem o mesmo estado).
- **DELETE**: também idempotente (remover o mesmo recurso repetidas vezes não muda o resultado final).
- **POST**: **normalmente não idempotente**, pois cada requisição tende a criar um novo recurso.
Em operações de criação (POST), é comum precisar de **mecanismos extras** para evitar duplicidades quando o cliente reenviar a requisição.
---
## Estratégias Práticas
### Constraint de Unicidade
**Definição:**
Criar **restrições de unicidade (UNIQUE)** no banco de dados para campos que identificam de forma natural um recurso.
Exemplo: `CPF`, `e-mail`, `número do pedido`.
**Como funciona:**
- O banco impede automaticamente a inserção de valores repetidos.
- Se duas requisições tentarem criar um usuário com o mesmo CPF, a segunda falhará com erro de integridade.
**Benefícios:**
- É a **última linha de defesa** contra race conditions e duplicidades.
- Simples de implementar e extremamente confiável.
**Boas práticas:**
- Sempre tratar a exceção no back-end e retornar um código HTTP adequado (por exemplo, `409 Conflict`).
- Documentar para o cliente da API o que significa o retorno `409`.
---
### Idempotency-Key
**Definição:**
Um **cabeçalho HTTP enviado pelo cliente** para identificar uma operação única, garantindo que _retries_ não gerem efeitos duplicados.
**Fluxo de uso:**
1. O cliente (front-end, app mobile ou outro serviço) **gera um identificador único** (por exemplo, UUID).
2. Envia esse valor no cabeçalho da requisição:
    
	```
	Idempotency-Key: 550e8400-e29b-41d4-a716-446655440000
	```
    
3. O servidor:
	- Verifica se já existe uma resposta associada a essa key.
	- Se for a **primeira vez**, executa a criação e salva o resultado vinculado à key (em cache/banco).
	- Se for um **retry** com a mesma key, retorna a mesma resposta da primeira vez, sem recriar o recurso.
**Benefícios:**
- Protege contra _retries_ de rede ou timeouts, evitando criação duplicada em operações críticas (ex.: pagamentos, pedidos, reservas).
- Funciona mesmo quando não existe um identificador natural para o recurso.
**Boas práticas:**
- Definir tempo de expiração (TTL) para a chave (ex.: 24h).
- Retornar `409 Conflict` ou `422 Unprocessable Entity` se a mesma key for usada com um corpo de requisição diferente.
- Documentar na API que o cabeçalho é opcional, mas recomendado para operações não idempotentes.
---
## Combinação Recomendada
Muitas APIs utilizam **as duas técnicas juntas**:
- **Constraint de Unicidade**: garante consistência de dados no nível do banco, independentemente do cliente.
- **Idempotency-Key**: protege contra _retries_ acidentais ou falhas de rede no nível de aplicação.
Essa combinação fornece **defesa em profundidade**, reduzindo drasticamente a chance de dados duplicados ou inconsistentes.
---
### Exemplo de Design
**Cadastro de Usuário com CPF**
- **Banco de Dados:** índice `UNIQUE (cpf)`.
- **API:** cliente pode enviar `Idempotency-Key` no `POST /users`.
- **Servidor:**
	1. Se não existir a key → tenta inserir.
	2. Se a key já existir → retorna a mesma resposta da primeira criação.
	3. Se o CPF já existir → retorna `409 Conflict`.
---
## Resumo
|Técnica|Proteção principal|Onde age|
|---|---|---|
|**Constraint de Unicidade**|Duplicidade e concorrência no banco|Camada de persistência (DB)|
|**Idempotency-Key**|Reenvio da mesma requisição (retries)|Camada de aplicação / API|
**Mensagem-chave:**

> Use Constraint de Unicidade para garantir integridade de dados.
> 
> Use **Idempotency-Key** para tornar operações não idempotentes (ex.: POST) seguras contra _retries_.
Essas estratégias, aplicadas em conjunto, trazem robustez e confiabilidade para APIs RESTful, especialmente em sistemas que lidam com cadastros, transações financeiras ou qualquer processo crítico.