![[1. Engenharia de Software/attachments/b5e4c40b-1aab-4c7b-bfd3-8111de298206/Attachments/image.png|image.png]]
Esta arquitetura é um padrão comum em sistemas de microserviços, projetado para resolver problemas de **escalabilidade, resiliência e complexidade**. Ela garante que as múltiplas instâncias de um serviço possam ser gerenciadas de forma eficiente, enquanto a comunicação externa permanece simples.
---
### O Papel de Cada Componente
### 1. Discovery Server (Porta 8761)
O Discovery Server, como o **Eureka** no ecossistema Spring, atua como um **catálogo de serviços**.
- **Registro**: Cada instância de um microserviço, ao iniciar, registra-se no Discovery Server, informando seu endereço (IP e porta).
- **Descoberta**: Outros serviços ou o Gateway podem consultar o Discovery Server para descobrir quais instâncias de um determinado serviço estão disponíveis e onde elas estão localizadas.
### 2. Microservices (Portas 8080, 8081, etc.)
Essas são as múltiplas instâncias de um mesmo serviço. Executá-las em portas diferentes permite:
- **Escalabilidade**: Adicionar novas instâncias de um serviço para lidar com mais tráfego.
- **Resiliência**: Se uma instância falhar, as outras continuam funcionando, garantindo a disponibilidade do sistema.
### 3. Gateway (Spring Cloud Gateway)
O Gateway é o **único ponto de entrada** para todas as requisições externas. Ele esconde a complexidade da arquitetura de microserviços do cliente.
Suas principais responsabilidades são:
- **Roteamento**: Encaminha a requisição do cliente para o microserviço correto.
- **Load Balancing**: Distribui o tráfego entre as múltiplas instâncias de um serviço para evitar sobrecarga.
- **Autenticação/Segurança**: Pode centralizar a lógica de segurança para todas as requisições.
---
### O Fluxo da Requisição
O diagrama mostra como uma requisição de um cliente (`http://empresa.com/api/clientes`) é processada:
1. **Registro**: As 4 instâncias do `Microservice Cliente` (portas 8080-8083) registram seus endereços no **Discovery Server**.
2. **Requisição**: O cliente faz uma requisição para a URL pública do Gateway. Ele não precisa saber das portas internas `8080` ou `8081`.
3. **Consulta**: O **Gateway** consulta o **Discovery Server** para encontrar todas as instâncias disponíveis do serviço `clientes`.
4. **Roteamento e Balanceamento**: O Gateway seleciona uma das instâncias (ex: `8082`) e roteia a requisição para ela. Na próxima requisição, ele pode escolher outra instância, distribuindo o tráfego de forma uniforme.
### Vantagens dessa Arquitetura
- **Simplifica o Cliente**: O cliente só precisa saber o endereço do Gateway. Ele não se preocupa com a complexidade interna dos microserviços.
- **Melhora a Resiliência**: A falha de uma instância não derruba o sistema.
- **Permite Escalabilidade Dinâmica**: É fácil adicionar ou remover instâncias de um serviço em tempo real para se adaptar à demanda.
- **Centraliza a Lógica Comum**: Funções como segurança e monitoramento podem ser aplicadas em um único ponto (o Gateway).