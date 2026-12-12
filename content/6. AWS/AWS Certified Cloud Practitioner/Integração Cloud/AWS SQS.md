![[Attachments/e999465c-c7f5-45dc-ad9a-d9c13b035806/Attachments/Untitled.png|Untitled.png]]
![[Attachments/738bff62-3794-40d9-894d-977bc1c820e4/Attachments/Untitled.png|Untitled.png]]
AWS SQS (Amazon Simple Queue Service) é um serviço de fila de mensagens totalmente gerenciado oferecido pela Amazon Web Services (AWS). Ele permite que você envie, armazene e receba mensagens entre componentes de sistemas distribuídos, facilitando a comunicação assíncrona entre esses componentes.
Aqui estão algumas características e benefícios do AWS SQS:
1. **Mensagens Assíncronas:** SQS permite que diferentes partes de um sistema se comuniquem de forma assíncrona, o que significa que o emissor e o receptor não precisam estar ativos ao mesmo tempo.
2. **Escalabilidade:** SQS é altamente escalável e pode lidar com um grande número de mensagens, tanto em termos de volume quanto de taxa de processamento.
3. **Durabilidade:** As mensagens são armazenadas de forma redundante em vários servidores, garantindo que elas não sejam perdidas mesmo em caso de falhas de hardware.
4. **Segurança:** Oferece integração com o AWS Identity and Access Management (IAM) para controle de acesso, além de suportar criptografia de mensagens em trânsito e em repouso.
5. **Visibilidade de Mensagens:** Você pode controlar o tempo que uma mensagem permanece "oculta" após ser lida por um consumidor, impedindo que a mesma mensagem seja processada várias vezes.
6. **Modelos de Fila:** SQS oferece dois tipos de filas: Standard e FIFO (First-In-First-Out). As filas padrão garantem alta disponibilidade e throughput, mas não garantem a ordem das mensagens. As filas FIFO garantem que as mensagens sejam processadas exatamente na ordem em que foram enviadas e que cada mensagem seja processada uma única vez.
AWS SQS é amplamente utilizado em arquiteturas de microsserviços e sistemas distribuídos para desacoplar componentes, melhorar a resiliência e a escalabilidade dos sistemas.