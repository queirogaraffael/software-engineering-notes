![[1. Engenharia de Software/attachments/881f4bf1-e688-473f-a64d-eff573161867/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/ba212126-f4c6-437b-b6e6-47fe7564f57b/Attachments/Untitled.png|Untitled.png]]
O Elastic Load Balancing (ELB) é um serviço da Amazon Web Services (AWS) que distribui automaticamente o tráfego de entrada de uma aplicação entre várias instâncias de Amazon EC2, contêineres, ou outros destinos, aumentando a disponibilidade e a tolerância a falhas dos aplicativos. Existem diferentes tipos de load balancers oferecidos pela AWS, incluindo o Application Load Balancer (ALB) e o Classic Load Balancer (CLB), entre outros. Aqui, vamos focar principalmente no ELB e no ALB.
### Elastic Load Balancing (ELB)
**Elastic Load Balancing** é a solução geral da AWS para distribuição de carga, que pode funcionar em diferentes camadas do modelo OSI (Open Systems Interconnection). O ELB permite que você distribua automaticamente o tráfego de entrada de aplicativos por várias instâncias de Amazon EC2, contêineres, IPs e outras tecnologias.
**Características do ELB**:
- **Escalabilidade automática**: O ELB escala automaticamente sua capacidade de carga em resposta às mudanças no tráfego de entrada.
- **Alta disponibilidade**: Distribui o tráfego entre várias instâncias em uma ou mais zonas de disponibilidade (AZs).
- **Segurança**: Integra-se com o AWS Certificate Manager (ACM) para gerenciar certificados SSL/TLS e suportar conexões HTTPS.
- **Monitoramento e logs**: Integra-se com o Amazon CloudWatch para monitorar métricas de performance e registrar logs.
### Application Load Balancer (ALB)
O **Application Load Balancer (ALB)** é um dos tipos de load balancers disponíveis no serviço ELB e é ideal para distribuição de tráfego de aplicativos HTTP e HTTPS. O ALB opera na camada de aplicação (Camada 7 do modelo OSI), o que significa que ele pode tomar decisões de roteamento com base no conteúdo de uma solicitação.
**Características do ALB**:
1. **Roteamento Baseado em Conteúdo**:
	- Permite roteamento avançado baseado em informações como URL, cabeçalhos HTTP, métodos, e até mesmo conteúdo do corpo da solicitação. Isso é útil para criar aplicativos microservices ou baseados em contêineres, onde diferentes partes da aplicação podem ser servidas por diferentes serviços.
2. **Roteamento para Múltiplos Alvos**:
	- Pode distribuir tráfego para várias instâncias EC2, endereços IP, e contêineres. O ALB pode rotear o tráfego para diferentes grupos de destino com base em regras configuráveis.
3. **Integração com Auto Scaling**:
	- O ALB trabalha em conjunto com grupos de Auto Scaling para aumentar ou diminuir automaticamente o número de instâncias EC2, ajudando a manter a aplicação responsiva e econômica.
4. **Suporte para WebSocket e HTTP/2**:
	- Suporta tecnologias modernas de comunicação na web, como WebSocket e HTTP/2, para aplicações que precisam de comunicação bidirecional e de baixa latência.
5. **Health Checks (Verificações de Saúde)**:
	- O ALB pode monitorar a saúde dos destinos e só envia tráfego para aqueles que estão funcionando corretamente.
### Diferenças entre ELB e ALB
1. **Camada de Operação**:
	- **ELB**: Refere-se genericamente à oferta de balanceamento de carga, incluindo ALB, Network Load Balancer (NLB) e Classic Load Balancer (CLB).
	- **ALB**: Especificamente para a camada de aplicação (Camada 7).
2. **Roteamento Baseado em Conteúdo**:
	- O ALB pode fazer roteamento complexo com base em regras detalhadas, enquanto o CLB (Classic Load Balancer) opera apenas no nível de transporte (Camada 4), fazendo roteamento mais básico.
3. **Características Avançadas**:
	- O ALB suporta uma série de funcionalidades modernas como WebSocket, HTTP/2 e roteamento baseado em conteúdo. Essas funcionalidades não são suportadas pelo Classic Load Balancer.
4. **Usos Comuns**:
	- **ALB**: Ideal para aplicativos web que requerem roteamento baseado em conteúdo, microservices, APIs e aplicações de sites dinâmicos.
	- **CLB**: Usado para casos mais simples, onde roteamento de Camada 4 é suficiente.
### Conclusão
O Elastic Load Balancing (ELB) e o Application Load Balancer (ALB) são componentes essenciais para a construção de aplicações escaláveis e de alta disponibilidade na AWS. Eles permitem uma distribuição eficiente do tráfego, suportam múltiplos protocolos e tipos de tráfego, e oferecem uma variedade de opções de roteamento e segurança para atender às necessidades de diferentes tipos de aplicações.