O Teorema CAP costuma gerar confusão porque as palavras "Consistency" e "Availability" não significam exatamente o que imaginamos no dia a dia. Vamos construir a ideia passo a passo.
---
# Imagine um banco com dois servidores
Suponha que um banco possui dois servidores.
```
          Cliente
              |
      -----------------
      |               |
  Servidor A     Servidor B
```
Para garantir alta disponibilidade, os dois armazenam uma cópia do saldo dos clientes.
Por exemplo:
```
Servidor A
João -> R$ 100
Servidor B
João -> R$ 100
```
Tudo funciona normalmente.
---
# Agora acontece uma falha de rede
Imagine que o cabo de rede entre os servidores seja rompido.
```
          Cliente
              |
      -----------------
      |               |
  Servidor A   X   Servidor B
             Rede quebrada
```
Agora eles não conseguem conversar.
Isso é chamado de **Network Partition** (partição de rede).
É exatamente o "P" do CAP.
Perceba que:
- nenhum servidor desligou;
- apenas perderam comunicação entre si.
Isso acontece o tempo todo em sistemas distribuídos.
---
# O problema
Agora João faz uma transferência.
Ele envia:
```
Saldo = 200
```
Essa requisição chega apenas ao Servidor A.
```
Servidor A
Saldo = 200
Servidor B
Saldo = 100
```
Como os servidores estão isolados, o Servidor B não sabe da atualização.
Agora aparece o dilema do CAP.
---
# Opção 1 — Priorizar Consistency (CP)
O sistema pode decidir:

> "Não posso responder enquanto não tiver certeza de que todos os servidores possuem o mesmo valor."
Então:
Servidor A recebe:
```
Saldo = 200
```
Mas o Servidor B está inacessível.
O sistema responde:
```
Erro
ou
Tente novamente mais tarde
```
Ou bloqueia algumas operações até a comunicação voltar.
Quando a rede voltar:
```
Servidor A -> envia atualização
Servidor B -> recebe
Saldo = 200
```
Agora ambos possuem exatamente o mesmo dado.
Isso garante:
- Consistency
- Partition Tolerance
Mas sacrifica:
- Availability
Porque alguns usuários ficam sem resposta.
---
# Opção 2 — Priorizar Availability (AP)
Agora imagine outro comportamento.
O sistema diz:

> "Mesmo sem comunicação, vou continuar atendendo."
Servidor A:
```
Saldo = 200
```
Servidor B:
```
Saldo = 100
```
Se João consultar pelo Servidor A:
```
Saldo = 200
```
Se Maria consultar pelo Servidor B:
```
Saldo = 100
```
Durante algum tempo, usuários diferentes veem valores diferentes.
Isso quebra a consistência.
Mas ninguém recebeu erro.
Todo mundo continua usando o sistema.
Quando a rede voltar:
```
Servidor A -> envia atualização
Servidor B -> sincroniza
```
Depois de alguns segundos:
```
Saldo = 200
```
Tudo fica consistente novamente.
Esse comportamento é chamado de **Eventual Consistency** (consistência eventual).
---
# O que significa cada letra?
## C — Consistency
Após uma escrita bem-sucedida, qualquer leitura retorna o dado mais recente.
Exemplo:
```
Escrevi:
Saldo = 200
↓
Qualquer servidor consultado
↓
Saldo = 200
```
Nunca existe:
```
Servidor A = 200
Servidor B = 100
```
---
## A — Availability
Toda requisição recebe uma resposta.
Mesmo que essa resposta contenha um dado desatualizado.
Não importa se a resposta está "perfeita".
O importante é:
```
Cliente fez requisição
↓
Servidor respondeu
```
Nunca:
```
Erro
Timeout
Servidor indisponível
```
---
## P — Partition Tolerance
O sistema continua funcionando mesmo quando os servidores não conseguem se comunicar.
```
Servidor A
      X
Servidor B
```
Essa situação é inevitável em sistemas distribuídos.
---
# Por que não podemos ter os três?
Imagine novamente:
```
Servidor A
Saldo = 200
Servidor B
Saldo = 100
```
A rede está quebrada.
Agora chega uma leitura ao Servidor B.
Ele tem apenas duas opções.
## Opção 1
Responder:
```
Saldo = 100
```
Resultado:
- Availability: sim
- Consistency: não
---
## Opção 2
Responder:
```
Não posso responder.
```
Resultado:
- Consistency: sim
- Availability: não
Não existe uma terceira opção.
Sem comunicação entre os servidores, é impossível garantir ao mesmo tempo que:
- toda requisição seja respondida (Availability); e
- todas as respostas reflitam o dado mais recente (Consistency).
É esse o "trade-off" descrito pelo Teorema CAP.
---
# Então o P é obrigatório?
Na prática, sim.
Em sistemas distribuídos reais, falhas de rede são inevitáveis.
Por isso, quando ocorre uma partição, o sistema precisa escolher entre:
```
CP
```
ou
```
AP
```
Não existe um sistema distribuído que consiga ser simultaneamente C, A e P durante uma partição.
---
# Exemplos
## MongoDB (CP)
Considere um Replica Set com três nós:
```
Primary
Secondary
Secondary
```
Se o Primary perder contato com a maioria dos nós, ele deixa de aceitar escritas.
Por quê?
Porque não consegue garantir que aquela escrita será reconhecida pela maioria (quórum).
O sistema prefere rejeitar a operação a correr o risco de dois clientes verem dados diferentes.
Isso prioriza **Consistency** em vez de **Availability** durante uma partição.
---
## Cassandra (AP)
No Cassandra, uma escrita pode ser aceita por um único nó.
Mesmo que outros nós estejam inacessíveis.
```
Cliente
↓
Nó A
↓
Escrita aceita
```
Os demais nós recebem essa atualização quando a comunicação é restabelecida.
Durante esse intervalo:
```
Nó A = 200
Nó B = 100
```
Clientes diferentes podem observar valores diferentes temporariamente.
O Cassandra aceita essa inconsistência temporária para manter o sistema sempre respondendo.
---
## DynamoDB
O DynamoDB também segue uma abordagem orientada a disponibilidade, oferecendo **consistência eventual** por padrão. Isso significa que uma leitura feita logo após uma escrita pode retornar um valor antigo por um curto período.
No entanto, para muitas operações, ele também permite solicitar uma **leitura fortemente consistente (Strongly Consistent Read)**. Nessa modalidade, a leitura garante o valor mais recente, mas pode envolver maior latência e está sujeita a limitações. Ou seja, o DynamoDB oferece flexibilidade para equilibrar consistência e desempenho conforme a necessidade da aplicação.
---
# Resumindo
|Situação durante uma falha de rede|Escolha|Consequência|
|---|---|---|
|Garantir que todos vejam exatamente o mesmo dado|CP|Algumas requisições podem falhar ou esperar.|
|Garantir que o sistema sempre responda|AP|Alguns usuários podem ver dados temporariamente desatualizados.|
A principal ideia do Teorema CAP é que **o conflito entre Consistency e Availability só aparece quando existe uma partição de rede**. Se não há falha de comunicação, um sistema distribuído pode ser ao mesmo tempo consistente e disponível. É justamente durante uma partição que ele precisa decidir qual das duas propriedades priorizar.