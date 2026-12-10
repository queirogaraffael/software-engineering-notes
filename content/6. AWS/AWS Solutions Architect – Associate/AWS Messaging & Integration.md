## 1. Introdução a Messaging
Em uma arquitetura tradicional, um serviço pode chamar diretamente outro:
```
Application A → Application B
```
Isso cria um forte acoplamento. Se a Application B estiver indisponível ou sobrecarregada, a Application A também pode ser afetada.
Sistemas de **Messaging** permitem desacoplar componentes:
```
Application A → Messaging Service → Application B
```
Assim, o produtor e o consumidor não precisam estar disponíveis exatamente ao mesmo tempo.
### Principais benefícios
- Desacoplamento entre aplicações
- Maior tolerância a falhas
- Escalabilidade
- Processamento assíncrono
- Absorção de picos de tráfego
- Maior disponibilidade
Os principais serviços abordados são:
- **Amazon SQS**
- **Amazon SNS**
- **Amazon Kinesis Data Streams**
- **Amazon Data Firehose**
- **Amazon MQ**
---
# 2. Amazon SQS
**Amazon Simple Queue Service (SQS)** é um serviço de **filas de mensagens**.
A ideia básica é:
```
Producer
   |
   v
[SQS Queue]
   |
   v
Consumer
```
O produtor envia uma mensagem para a fila.
O consumidor posteriormente pega essa mensagem e processa.
### Exemplo
Imagine um e-commerce:
```
Cliente
   |
   v
API
   |
   v
SQS
   |
   v
Servidor de processamento
```
O cliente faz uma compra e a API coloca uma mensagem na SQS:
```
"Processar pedido #123"
```
O servidor pode processar essa mensagem posteriormente.
Isso evita que a API precise executar todo o processamento antes de responder ao cliente.
---
# 3. SQS Standard Queue
A **Standard Queue** é o tipo padrão de fila SQS.
Suas principais características são:
- Altíssimo throughput
- Escalabilidade automática
- Entrega **at-least-once**
- Ordem das mensagens **não garantida**
- Possibilidade de mensagens duplicadas
### At-least-once delivery
Significa que uma mensagem será entregue **pelo menos uma vez**.
Porém, ela pode ser entregue mais de uma vez.
Exemplo:
```
Producer
   |
   v
SQS
   |
   +----> Consumer
   |
   +----> Consumer novamente
```
Por isso, aplicações que utilizam SQS Standard devem ser **idempotentes**.
### Idempotência
Uma operação idempotente pode ser executada várias vezes sem causar um efeito incorreto.
Por exemplo:
```
Processar pedido #123
```
Se a mensagem for recebida duas vezes, o sistema deve perceber que o pedido #123 já foi processado e não duplicar a operação.
### Quando usar Standard?
Quando você precisa de:
- Alta escala
- Alto throughput
- Processamento assíncrono
- E não depende de ordem estrita das mensagens
---
# 4. Visibility Timeout
O **Visibility Timeout** é um dos conceitos mais importantes do SQS.
Quando um consumidor recebe uma mensagem, ela **não é imediatamente removida da fila**.
Ela fica temporariamente invisível para outros consumidores.
```
SQS
 |
 | mensagem
 v
Consumer
 |
 | processando
 v
Visibility Timeout
```
Durante esse período, outros consumidores não devem receber a mesma mensagem.
Depois de processar com sucesso, o consumidor precisa deletar a mensagem:
```
ReceiveMessage
      ↓
Processamento
      ↓
DeleteMessage
      ↓
Mensagem removida
```
### E se o processamento falhar?
Se o consumidor falhar antes de deletar a mensagem, o Visibility Timeout expira.
A mensagem volta a ficar disponível.
```
SQS
 ↓
Consumer
 ↓
Falha
 ↓
Visibility Timeout expira
 ↓
Mensagem volta para SQS
 ↓
Outro Consumer pode processar
```
Isso aumenta a tolerância a falhas.
### Atenção
Se o processamento demora mais que o Visibility Timeout, a mensagem pode voltar a ficar disponível antes de terminar o processamento.
Por isso, o timeout deve ser configurado adequadamente.
---
# 5. SQS Long Polling
Normalmente, um consumidor consulta a fila:
```
"Tem mensagem?"
```
Se não houver mensagem, ele pode fazer outra requisição imediatamente.
Isso pode gerar muitas chamadas desnecessárias.
O **Long Polling** permite que o consumidor espere por mensagens durante um período antes de receber uma resposta vazia.
```
Consumer
   |
   | espera
   v
SQS
   |
   | mensagem chegou
   v
Consumer
```
### Benefícios
- Reduz chamadas vazias
- Reduz custos
- Reduz latência
- Mais eficiente que polling constante
Para SQS, **Long Polling é geralmente preferível ao Short Polling**.
---
# 6. SQS FIFO
FIFO significa:
**First-In, First-Out**
A fila FIFO é utilizada quando a **ordem das mensagens é importante**.
Exemplo:
```
Mensagem 1
Mensagem 2
Mensagem 3
```
O processamento deve respeitar:
```
1 → 2 → 3
```
Em vez de:
```
2 → 1 → 3
```
### Características
SQS FIFO oferece:
- Ordem das mensagens
- Processamento mais controlado
- Deduplicação de mensagens
- Exactly-once processing dentro das condições suportadas pelo serviço
### Standard vs FIFO
|Característica|Standard|FIFO|
|---|---|---|
|Ordem garantida|Não|Sim|
|Mensagens duplicadas|Podem ocorrer|Deduplicação|
|Throughput|Muito alto|Mais controlado|
|Caso de uso|Escala geral|Ordem importante|
### Exemplo FIFO
Sistema bancário:
```
Depositar R$100
Sacar R$50
Depositar R$200
```
A ordem pode ser fundamental.
---
# 7. SQS + Auto Scaling Group
SQS combina muito bem com **EC2 Auto Scaling Groups**.
Imagine:
```
                +--> EC2
                |
Producer → SQS -+--> EC2
                |
                +--> EC2
```
A fila acumula mensagens quando existe muita demanda.
O ASG pode aumentar o número de instâncias para processar mais mensagens.
```
Poucas mensagens
      ↓
Poucas EC2
Muitas mensagens
      ↓
Mais EC2
```
Uma métrica importante para esse cenário é a quantidade de mensagens aguardando processamento, como **ApproximateNumberOfMessagesVisible**.
### Padrão
```
Producer
   ↓
 SQS
   ↓
ASG
   ↓
EC2 Workers
```
Esse é um excelente exemplo de **desacoplamento + escalabilidade**.
---
# 8. Amazon SNS
**Amazon Simple Notification Service (SNS)** é um serviço de **Pub/Sub (Publish/Subscribe)**.
Em vez de uma mensagem ser destinada a apenas um consumidor, um produtor publica uma mensagem em um **SNS Topic**.
```
Publisher
    |
    v
 SNS Topic
   / | \
  /  |  \
 v   v   v
A    B    C
```
Os consumidores fazem **subscribe** no Topic.
### Exemplo
Uma empresa precisa avisar vários sistemas quando um pedido é criado.
```
Order Service
     |
     v
 SNS Topic
  /  |  \
 /   |   \
v    v    v
Email ERP Analytics
```
Uma única publicação pode chegar a vários destinos.
---
# 9. SNS + SQS — Fan Out Pattern
Esse é um padrão muito importante para a prova.
O **Fan Out Pattern** utiliza SNS para distribuir uma mensagem para várias filas SQS.
```
                 +--> SQS → Service A
                 |
Producer → SNS --+--> SQS → Service B
                 |
                 +--> SQS → Service C
```
O produtor publica **uma única mensagem** no SNS.
O SNS distribui a mensagem para várias SQS.
Cada serviço pode consumir a mensagem de maneira independente.
### Por que usar SQS junto com SNS?
SNS sozinho é excelente para distribuição.
SQS é excelente para armazenamento temporário e processamento assíncrono.
Combinando os dois:
```
SNS = distribuição
SQS = fila + desacoplamento + processamento assíncrono
```
### Exemplo
Quando um pedido é criado:
```
Order Service
      |
      v
    SNS
   / | \
  /  |  \
 v   v   v
SQS SQS SQS
 |   |   |
 v   v   v
Email Inventory Analytics
```
Cada sistema pode processar a mensagem no seu próprio ritmo.
---
# 10. Amazon Kinesis Data Streams
O **Amazon Kinesis Data Streams** é utilizado para trabalhar com **streaming de dados em tempo real**.
É especialmente útil quando existe um fluxo contínuo de dados:
```
Data Producers
      |
      v
Kinesis Data Streams
      |
      v
Consumers
```
Exemplos:
- Logs
- Eventos de aplicações
- Clickstream
- IoT
- Métricas
- Dados de sensores
### Exemplo
Um site recebe milhares de eventos:
```
Usuário acessou página
Usuário clicou
Usuário adicionou produto
Usuário comprou
```
Esses eventos podem ser enviados para Kinesis.
---
# 11. Kinesis Data Streams — Conceito de Shards
Kinesis utiliza **shards** para permitir escalabilidade.
Simplificando:
```
              Kinesis Stream
             /      |      \
          Shard   Shard   Shard
```
Os dados são distribuídos entre os shards.
Quanto maior a quantidade de dados, maior pode ser a necessidade de capacidade de shards.
### Característica importante
Kinesis Data Streams mantém os registros por um período de retenção configurável, permitindo que consumidores leiam e processem os dados dentro desse período.
Isso é diferente de simplesmente enviar um evento e descartá-lo imediatamente.
---
# 12. Amazon Data Firehose
Atualmente chamado **Amazon Data Firehose**, ele é utilizado para **entregar dados de streaming para destinos**.
A ideia é:
```
Data Sources
     |
     v
Data Firehose
     |
     v
Destination
```
Ele pode entregar dados para destinos como:
- Amazon S3
- Amazon Redshift
- Amazon OpenSearch Service
- Alguns destinos de terceiros
O Firehose pode realizar processamento e transformação dos dados antes da entrega.
### Principal característica
O Firehose é muito utilizado quando você quer:

> Capturar dados de streaming e entregá-los automaticamente para um destino para armazenamento ou análise.
---
# 13. Kinesis Data Streams vs Data Firehose
Essa diferença é importante.
|Característica|Kinesis Data Streams|Data Firehose|
|---|---|---|
|Streaming|Sim|Sim|
|Processamento customizado|Sim|Mais limitado|
|Consumidores próprios|Sim|Não é o foco|
|Retenção dos dados|Sim|Não é o objetivo principal|
|Entrega automática|Não é o foco|Sim|
|S3|Pode ser usado via consumidor|Destino direto|
|Controle sobre consumo|Alto|Menor|
|Caso principal|Processamento em tempo real|Entrega/carregamento de dados|
Uma forma simples de memorizar:
```
Kinesis Data Streams
        ↓
"Quero processar o stream"
Firehose
        ↓
"Quero entregar o stream"
```
---
# 14. SQS vs SNS vs Kinesis
Essa é uma das comparações mais importantes.
|Serviço|Principal finalidade|
|---|---|
|**SQS**|Fila de mensagens|
|**SNS**|Publicação e distribuição|
|**Kinesis Data Streams**|Streaming de dados em tempo real|
|**Firehose**|Entrega de streaming para destinos|
|**Amazon MQ**|Message brokers tradicionais|
### SQS
```
Producer → Queue → Consumer
```
Use quando precisa de **fila e processamento assíncrono**.
### SNS
```
Publisher → Topic → Subscribers
```
Use quando precisa de **distribuir uma mensagem para vários consumidores**.
### Kinesis
```
Producers → Stream → Consumers
```
Use quando trabalha com **fluxos contínuos de dados e processamento em tempo real**.
### Firehose
```
Stream → Firehose → Destination
```
Use quando quer **entregar dados de streaming para um destino**.
---
# 15. Amazon MQ
**Amazon MQ** é um serviço gerenciado de **message brokers tradicionais**.
Ele suporta tecnologias/protocolos como:
- ActiveMQ
- RabbitMQ
A grande diferença é que SQS e SNS são serviços de mensageria próprios da AWS, enquanto Amazon MQ é destinado principalmente a aplicações que dependem de **message brokers tradicionais e protocolos/APIs compatíveis**.
### Quando utilizar Amazon MQ?
Imagine que uma empresa já possui uma aplicação usando:
```
RabbitMQ
```
Migrar tudo para SQS poderia exigir mudanças significativas na aplicação.
Nesse cenário, Amazon MQ pode facilitar a migração para AWS mantendo tecnologias tradicionais de messaging.
---
# 16. Comparação geral
|Serviço|Modelo|Principal uso|
|---|---|---|
|**SQS Standard**|Queue|Mensageria assíncrona e escalável|
|**SQS FIFO**|Queue|Mensageria com ordem|
|**SNS**|Pub/Sub|Distribuição de mensagens|
|**SNS + SQS**|Fan Out|Distribuir mensagens para múltiplos consumidores|
|**Kinesis Data Streams**|Streaming|Processamento de dados em tempo real|
|**Data Firehose**|Streaming delivery|Entregar dados para destinos|
|**Amazon MQ**|Message Broker|Compatibilidade com brokers tradicionais|
---
# 17. Como memorizar para a prova
Uma forma simples:
### SQS = "Tenho uma fila"
```
Producer → SQS → Consumer
```
Mensagem fica esperando até um consumidor processá-la.
### SNS = "Quero avisar vários"
```
Publisher → SNS → vários Subscribers
```
Excelente para **Pub/Sub**.
### SNS + SQS = "Quero avisar vários e cada um processa no seu ritmo"
```
             → SQS → Serviço A
Producer → SNS → SQS → Serviço B
             → SQS → Serviço C
```
Esse é o **Fan Out Pattern**.
### Kinesis = "Tenho um fluxo contínuo de dados"
```
Producers → Kinesis → Consumers
```
Ideal para **streaming e processamento em tempo real**.
### Firehose = "Quero entregar o streaming"
```
Streaming → Firehose → S3/Redshift/OpenSearch/etc.
```
### Amazon MQ = "Já uso RabbitMQ/ActiveMQ"
```
Aplicação → Amazon MQ
```
Principalmente quando você quer **compatibilidade com tecnologias tradicionais de message broker**.
---
# 18. Visão geral da arquitetura
Todos esses serviços podem aparecer juntos em uma arquitetura:
```
                    +--> SQS --> Worker
                    |
Application --> SNS +--> SQS --> Email Service
                    |
                    +--> SQS --> Analytics
Application --> Kinesis --> Data Processing
                          |
                          v
                       Firehose
                          |
                          v
                    S3 / Redshift
```
A ideia central é **desacoplar sistemas e escolher o mecanismo de comunicação adequado para cada necessidade**.
## O que eu mais recomendo memorizar para a SAA
1. **SQS = Queue**
2. **SQS Standard = alta escala, ordem não garantida, at-least-once**
3. **SQS FIFO = ordem + deduplicação**
4. **Visibility Timeout = impede que uma mensagem recebida fique imediatamente disponível para outro consumidor**
5. **Long Polling = reduz chamadas vazias e custo**
6. **SQS + ASG = escala workers conforme a quantidade de mensagens**
7. **SNS = Pub/Sub**
8. **SNS + SQS = Fan Out**
9. **Kinesis Data Streams = processamento de streaming em tempo real**
10. **Firehose = entrega de streaming para destinos**
11. **Amazon MQ = RabbitMQ/ActiveMQ e compatibilidade com brokers tradicionais**
12. **SQS vs SNS:** SQS é uma fila; SNS é um mecanismo de distribuição.
13. **Kinesis vs SQS:** Kinesis é focado em **streaming contínuo**; SQS em **mensagens/fila assíncrona**.