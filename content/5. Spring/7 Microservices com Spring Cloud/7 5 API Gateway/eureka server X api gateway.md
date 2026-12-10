A diferença entre **Eureka Server** e **API Gateway** em uma arquitetura de microserviços é clara, pois cada um resolve um problema específico:
---
### ✅ **Eureka Server (Service Discovery)**
- **Função:** Atua como um **registro de serviços (Service Registry)**.
- **Responsabilidade:** Permitir que os microserviços **descubram uns aos outros dinamicamente**, sem depender de endereços fixos.
- **Como funciona:**
	- Cada microserviço, ao iniciar, se registra no Eureka com seu nome e endereço (host + porta).
	- Quando um serviço precisa se comunicar com outro, ele pergunta ao Eureka qual o endereço atual do serviço desejado.
- **Uso típico:** Em ambientes de **escala dinâmica** (Kubernetes, cloud), onde os serviços sobem e descem, mudando de endereço.

> Exemplo: Um serviço A quer falar com o serviço B, mas não sabe o IP. Ele consulta o Eureka para saber onde o serviço B está rodando.
---
### ✅ **API Gateway**
- **Função:** Atua como uma **porta única de entrada (Single Entry Point)** para o ecossistema de microserviços.
- **Responsabilidade:**
	- **Encaminhar requisições externas** para o serviço correto.
	- Pode realizar outras funções como:
		- Autenticação e autorização
		- Rate limiting (controle de tráfego)
		- Logging e monitoramento
		- Transformação de protocolos ou formatos
- **Como funciona:**
	- O cliente externo não se comunica diretamente com os microserviços.
	- O cliente faz uma requisição ao Gateway, que então:
		- Decide para qual microserviço enviar.
		- Pode consultar o Eureka para descobrir o endereço do serviço alvo.

> Exemplo: Um cliente quer acessar /api/clientes. O gateway encaminha essa requisição para o microserviço responsável por clientes.
---
### ✅ **Resumo Visual**
||**Eureka Server**|**API Gateway**|
|---|---|---|
|**Função**|Descoberta de serviços|Entrada única para clientes|
|**Público Alvo**|Comunicação **entre serviços**|Comunicação de **clientes externos**|
|**Conhecimento de Endereço**|Sim (mapeia serviços para IPs)|Não, depende de Eureka ou configs|
|**Extras**|Não faz autenticação ou segurança|Pode implementar segurança, logs etc|
---
### ✅ **Eles se complementam**
Em uma arquitetura completa:
- O **Gateway consulta o Eureka** para saber o endereço dos serviços.
- Os **microserviços também consultam o Eureka** para se comunicar entre si.
Assim, você tem:
1. Entrada centralizada e segura via Gateway.
2. Descoberta automática de serviços via Eureka.