![[1. Engenharia de Software/attachments/392f4e82-38fc-4fe2-a0a1-148702204da5/Attachments/RabbitMQ.jpg]]
![[1. Engenharia de Software/attachments/67018585-86dc-4a3a-ba6a-043c8ac85abe/Attachments/RabbitMQ.png]]
O **RabbitMQ** é um sistema de mensageria (_message broker_) open-source amplamente utilizado para permitir que diferentes partes de um sistema conversem de forma assíncrona. Ele atua como um intermediário, garantindo que mensagens sejam enviadas, roteadas e entregues corretamente.

> Resumo: Pense no RabbitMQ como uma agência de correios avançada. Ele aceita cartas (mensagens), verifica o endereço e o tipo de entrega, e as coloca na caixa postal correta (fila) para que o destinatário (consumidor) as pegue quando puder.
---
## 1. O Fluxo Básico de Mensagens
O fluxo de uma mensagem segue um caminho específico da esquerda para a direita, passando por 5 componentes principais:
### 1. Producer (Produtor)
É a aplicação que **envia** a mensagem (quem escreve a carta).
- **Detalhe importante:** O produtor **nunca** entrega a mensagem diretamente na Fila. Ele envia para o _Exchange_.
### 2. Exchange (Troca/Roteador)
É o "cérebro" do roteamento. Ele recebe as mensagens do produtor e decide para onde elas devem ir.
- **Função:** Funciona como o centro de triagem dos correios. Ele olha regras ou endereços para saber em qual caixa postal (Queue) a mensagem deve cair.
- **Relacionamento:** Um _Exchange_ pode estar ligado a várias _Queues_ ao mesmo tempo.
### 3. Binding (Ligação)
É o vínculo ou a **regra** que conecta um _Exchange_ a uma _Queue_.
- O Binding diz ao Exchange: _"Se uma mensagem chegar com este critério (routing key), mande-a para esta fila específica"_.
### 4. Queue (Fila)
É o buffer onde as mensagens ficam **guardadas** até serem processadas.
- Armazenamento em memória ou disco.
- Geralmente segue a ordem **FIFO** (First In, First Out - Primeiro a entrar, primeiro a sair).
### 5. Consumer (Consumidor)
É a aplicação que **recebe e processa** a mensagem.
- Ele fica "escutando" a fila. Assim que uma mensagem chega, ele a retira e executa a tarefa (ex: enviar um e-mail, gerar um PDF).
---
## 2. Tipos de Exchange e Roteamento
Como o Exchange decide para qual fila mandar a mensagem? Isso depende do **Tipo de Exchange** e da configuração do Binding.
|   |   |   |
|---|---|---|
|**Tipo de Exchange**|**Como funciona**|**Melhor uso**|
|**Direct**|Roteia pela **Routing Key exata**.|Quando a mensagem tem um destino específico (ex: `pedido.criado` vai apenas para a fila de notas fiscais).|
|**Fanout**|**Ignora** a Routing Key e envia para **todas** as filas conectadas.|Broadcast puro. Notificações globais ou invalidação de cache.|
|**Topic**|Usa **padrões** (`*` e `#`) na Routing Key.|Flexibilidade total. Ex: `pedido.*` ou `logs.erro.#`. Uma mensagem pode cair em várias filas dependendo do padrão.|
|**Headers**|Roteia com base nos cabeçalhos (metadata) da mensagem.|Menos usado, útil para regras complexas que não dependem da chave de roteamento.|

> Nota: É perfeitamente possível (e comum) que uma única mensagem enviada a um Exchange seja copiada para múltiplas filas diferentes (ex: um pedido criado dispara um e-mail E atualiza o estoque).
---
## 3. Tratamento de Falhas: DLX e DLQ
Quando algo dá errado no processamento, precisamos garantir que a mensagem não se perca e nem trave o sistema em um loop infinito. É aqui que entram o **DLX** e a **DLQ**.
### A Diferença Crucial
Muitos confundem, mas eles têm funções distintas:
1. **DLX (Dead Letter Exchange):** É uma exchange normal configurada para **receber** mensagens rejeitadas ou expiradas. Ele apenas roteia.
2. **DLQ (Dead Letter Queue):** É a **fila** ligada ao DLX que efetivamente **armazena** as mensagens com problema.
### Quando uma mensagem vai para a DLQ?
Uma mensagem é enviada ao DLX (e consequentemente à DLQ) quando:
- É **rejeitada** pelo consumidor (`basic.reject` ou `basic.nack`) sem a flag de requeue (`requeue=false`).
- O tempo de vida (**TTL**) da mensagem expira.
- A fila atinge seu limite máximo de tamanho (`x-max-length`).
### Configuração (Exemplo Java/Spring)
**Atenção:** O RabbitMQ não cria a DLQ automaticamente. Você precisa configurar o DLX, a DLQ e o Binding, e depois apontar sua fila principal para lá.
```jsx
// Exemplo de configuração da Fila Principal apontando para o DLX
Map<String, Object> args = new HashMap<>();
args.put("x-dead-letter-exchange", "pedido.dlx");
args.put("x-dead-letter-routing-key", "pedido.dlq");
Queue queue = new Queue("pedido.queue", true, false, false, args);
```
### Por que usar DLQ?
- Evita perda de dados em caso de erro.
- Permite inspeção manual e _retry_ (retentativa) seguro.
- Separa o fluxo de "sucesso" do fluxo de "erro", facilitando a observabilidade.
---
## 4. Por que usar RabbitMQ? (Benefícios)
- **Desacoplamento:** O Produtor não precisa saber quem é o Consumidor ou se ele está online.
- **Escalabilidade:** Se o trabalho aumentar, você pode adicionar mais Consumidores lendo da mesma fila para dividir a carga (Round Robin).
- **Resiliência:** Se o Consumidor cair, a mensagem fica segura na Fila até ele voltar.