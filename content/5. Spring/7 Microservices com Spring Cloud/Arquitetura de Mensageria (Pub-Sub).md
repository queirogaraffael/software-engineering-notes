![[1. Engenharia de Software/attachments/96439fa3-0a2c-4e3e-9ea6-b67757d8fee7/Attachments/Screenshot_2025-09-14_140749.png]]
Esta arquitetura é um padrão de design que permite que diferentes sistemas se comuniquem de forma **desacoplada**. Em vez de se conectarem diretamente, eles trocam informações através de uma camada central, conhecida como **Broker**.
Essa abordagem aumenta a resiliência, escalabilidade e flexibilidade de uma aplicação.
---
### O Papel de Cada Componente
### 1. Publisher (`Sistema 1`)
O **Publisher** é a fonte da mensagem. Ele cria e envia uma mensagem para o Broker sem se preocupar com quem irá recebê-la ou como ela será processada. A comunicação é assíncrona, ou seja, o Publisher envia a mensagem e pode seguir com outras tarefas imediatamente.
### 2. Broker (RabbitMQ, Kafka, etc.)
O **Broker** é o sistema central que gerencia todas as mensagens. Ele atua como uma "caixa postal" inteligente, recebendo as mensagens dos Publishers e garantindo que sejam entregues de forma confiável aos Consumers. O diagrama cita exemplos populares como **RabbitMQ** (que usa o protocolo **AMQP**), **Apache Kafka** e **Google Pub/Sub**.
### 3. Exchange
O **Exchange** é um componente interno do Broker (no caso do RabbitMQ) que recebe a mensagem e a roteia para uma ou mais filas. Ele age como um roteador de mensagens, decidindo para quais filas a mensagem será enviada com base em regras específicas.
### 4. Consumer (`Sistema 2`)
O **Consumer** é o sistema que recebe e processa as mensagens. Ele "se inscreve" para receber mensagens de uma fila de interesse. O diagrama mostra múltiplas instâncias do `Sistema 2`, o que é um padrão comum para processar mensagens em paralelo e aumentar a taxa de transferência.
---
### O Fluxo da Mensagem
O diagrama ilustra o fluxo de uma mensagem nesta arquitetura:
1. O **Publisher** (`Sistema 1`) envia uma mensagem para o **Broker**.
2. O **Broker** recebe a mensagem e a encaminha para o **Exchange**.
3. O **Exchange** roteia a mensagem para as filas (não mostradas, mas localizadas entre o Exchange e os Consumers).
4. As múltiplas instâncias do **Consumer** (`Sistema 2`) consomem as mensagens das filas, processando-as. A mensagem pode ser entregue a todos os Consumers, dependendo do tipo de Exchange.
### Vantagens da Mensageria
- **Desacoplamento**: O Publisher não precisa saber nada sobre o Consumer. Isso facilita a manutenção e a evolução dos sistemas independentemente.
- **Resiliência**: Se um Consumer estiver temporariamente fora do ar, o Broker armazena as mensagens com segurança até que ele retorne e possa processá-las.
- **Escalabilidade**: É muito fácil aumentar a capacidade de processamento adicionando mais Consumers para processar as mensagens em paralelo.
- **Assincronicidade**: A comunicação é não bloqueante. O Publisher não precisa esperar por uma resposta do Consumer, o que torna o sistema mais rápido e responsivo.