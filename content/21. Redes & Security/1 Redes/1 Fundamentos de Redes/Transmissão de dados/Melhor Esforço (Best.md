O "melhor esforço" é uma característica fundamental das redes por comutação de pacotes. O conceito central é que a rede tenta entregar os dados, mas não oferece qualquer tipo de garantia sobre essa entrega.
---
### **A Falta de Garantias**
Em um modelo de melhor esforço, não há garantias sobre:
- **Entrega:** Os pacotes podem não chegar ao destino.
- **Desempenho:** A velocidade da transmissão não é garantida.
- **Atraso:** Os pacotes podem chegar atrasados.
- **Perda de Pacotes:** Pacotes podem ser perdidos durante o envio.
- **Duplicidade:** Pacotes podem ser recebidos em duplicidade pelo destinatário.
- **Ordem:** Os pacotes podem ser entregues fora da ordem em que foram enviados.
---
### **Como Melhorar os Problemas do Melhor Esforço**
É possível criar mecanismos sobre as redes de comutação de pacotes para minimizar ao máximo esses problemas. As duas principais abordagens são:
1. **Mecanismo de Confirmação de Entrega:** Utilizar sistemas que confirmam se um pacote foi recebido corretamente pelo destino.
2. **Implementação de Qualidade de Serviço (QoS):** Implementar QoS permite gerenciar o tráfego da rede para priorizar certos tipos de dados e oferecer um serviço mais previsível.
A Qualidade de Serviço pode envolver diversos parâmetros para assegurar o funcionamento adequado de diferentes aplicações.