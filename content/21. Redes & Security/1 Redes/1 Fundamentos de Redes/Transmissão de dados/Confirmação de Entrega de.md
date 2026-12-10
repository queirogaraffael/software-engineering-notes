![[1. Engenharia de Software/attachments/191b21ec-8985-4e87-a88b-ddbe08afc507/Attachments/image.png|image.png]]
Em redes de computadores, os protocolos podem ser classificados como "confiáveis" ou "não confiáveis" com base na existência de um mecanismo de confirmação de entrega de dados.
---
### **Protocolos Confiáveis**
Protocolos com confirmação de entrega de dados são considerados confiáveis. Eles garantem que os dados enviados de uma origem cheguem corretamente ao destino.
### **Características**
- **Maior Complexidade:** Exigem mecanismos adicionais para rastrear pacotes e confirmações.
- **Maior Custo de Processamento:** Requerem mais poder de processamento para gerenciar o estado da conexão.
- **Mais Lentos (Maior "Overhead"):** O envio de pacotes de confirmação adiciona um "peso" à comunicação, tornando-a mais lenta.
### **Mecanismos de Confirmação**
- **Acknowledge (ACK):** É uma mensagem de confirmação positiva enviada pelo receptor para informar ao transmissor que os dados foram recebidos com sucesso.
- **Negative Acknowledge (NACK):** É uma mensagem que informa ao transmissor sobre pacotes que **não** foram recebidos, solicitando o seu reenvio.
### **Exemplos de Uso**
São essenciais em aplicações onde a integridade dos dados é crítica.
- **Protocolo Exemplo:** TCP.
- **Aplicações:** E-mail, navegação na web e transmissão de arquivos.
---
### **Protocolos Não Confiáveis**
Protocolos que não possuem um mecanismo de confirmação de entrega de dados são considerados não confiáveis. Eles enviam os dados sem garantir ou verificar se eles chegaram ao destino.
### **Características**
- **Menor Complexidade:** São mais simples, pois não precisam gerenciar confirmações.
- **Menor Custo de Processamento:** Exigem menos recursos da máquina.
- **Mais Ágeis (Menor "Overhead"):** A ausência de pacotes de confirmação torna a comunicação mais rápida e leve.
### **Exemplos de Uso**
São ideais para aplicações em tempo real, onde a velocidade é mais importante do que a entrega garantida de cada pacote individual.
- **Protocolo Exemplo:** UDP.
- **Aplicações:** Jogos online e videoconferência.