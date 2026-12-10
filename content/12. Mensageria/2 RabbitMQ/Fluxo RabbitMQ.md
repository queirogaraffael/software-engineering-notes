![[1. Engenharia de Software/attachments/ac60b5bc-2633-4c03-8f5a-453522ae6823/Attachments/image.png|image.png]]
### Explicando cada etapa:
1. **Producer (Produtor)**
    
	Envia uma mensagem para o broker RabbitMQ.
    
2. **Exchange (Trocador)**
    
	Recebe a mensagem do producer e decide **para qual fila** (ou filas) ela deve ser enviada, **com base no tipo de exchange e na routing key**.
    
3. **Binding (Vínculo)**
    
	É a ligação entre uma **exchange** e uma **queue**. Contém as regras que determinam **quais mensagens vão para quais filas**.
    
4. **Queue (Fila)**
    
	Armazena as mensagens até que um **consumer** as consuma.
    
5. **Consumer (Consumidor)**
    
	Recebe e processa as mensagens da fila.
    
---
### Fluxo resumido:
1. `Producer` envia uma mensagem com uma **routing key** para uma **exchange**.
2. A **exchange** usa o **binding** para decidir qual **queue** deve receber a mensagem.
3. A **queue** armazena a mensagem.
4. O **consumer** pega a mensagem da fila e a processa.