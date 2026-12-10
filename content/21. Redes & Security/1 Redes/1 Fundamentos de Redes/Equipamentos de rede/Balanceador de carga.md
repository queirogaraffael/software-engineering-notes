Um balanceador de carga é um equipamento de hardware ou uma solução de software que atua como um "controlador de tráfego" para servidores. Sua principal função é distribuir de forma eficiente as solicitações de rede ou de aplicações entre um conjunto de servidores, conhecido como _farm_ de servidores ou _pool_ de servidores.
---
### **Principais Objetivos e Benefícios**
O uso de balanceadores de carga é fundamental em arquiteturas de sistemas que precisam de alta performance e confiabilidade. Os principais benefícios são:
- **Alta Disponibilidade e Redundância:** Ao distribuir o tráfego entre múltiplos servidores, o balanceador de carga garante que, se um dos servidores falhar ou precisar ser retirado do ar para manutenção, as solicitações dos usuários sejam automaticamente redirecionadas para os servidores restantes que estão operacionais. Isso evita a interrupção do serviço.
- **Melhoria de Desempenho:** Impede que um único servidor fique sobrecarregado, o que poderia causar lentidão ou falhas. A distribuição da carga de trabalho resulta em tempos de resposta mais rápidos e uma melhor experiência para o usuário final.
- **Escalabilidade:** Facilita a escalabilidade horizontal, ou seja, a adição de mais servidores ao _pool_ para lidar com o aumento da demanda. O balanceador de carga simplesmente começa a incluir os novos servidores em sua rotação de distribuição, sem a necessidade de reconfigurar os clientes.
- **Manutenção Simplificada:** Permite que as equipes de TI realizem manutenções, atualizações ou testes em servidores individuais, retirando-os temporariamente do _pool_ de servidores ativos sem impactar a disponibilidade geral do serviço.
---
### **Como Funciona?**
1. Um usuário tenta acessar um serviço, e sua solicitação chega ao endereço IP do balanceador de carga.
2. O balanceador de carga recebe a solicitação e, com base em um algoritmo pré-configurado, escolhe o servidor mais adequado dentro do seu _pool_ para atender àquela requisição.
3. Antes de encaminhar, o balanceador de carga realiza **verificações de saúde (**_**health checks**_**)** contínuas para garantir que está enviando tráfego apenas para servidores que estão operacionais e respondendo corretamente.
4. A solicitação do usuário é então encaminhada para o servidor escolhido. Para o usuário, todo esse processo é transparente, como se ele estivesse se comunicando com um único servidor.
---
### **Algoritmos Comuns de Balanceamento**
Os balanceadores de carga utilizam diferentes métodos para decidir como distribuir o tráfego. Alguns dos mais comuns são:
- **Round Robin (Alternância Simples):** As solicitações são distribuídas sequencialmente para cada servidor do _pool_, um após o outro. Ao chegar ao último servidor, o ciclo recomeça pelo primeiro. É simples e eficaz quando todos os servidores possuem capacidades semelhantes.
- **Least Connections (Menos Conexões):** A nova solicitação é enviada para o servidor que, no momento, possui o menor número de conexões ativas. Este método é útil quando as sessões dos usuários têm durações variadas.
- **IP Hash:** O endereço IP do cliente é usado para gerar um _hash_, que determina qual servidor receberá a solicitação. Isso garante que as solicitações de um mesmo usuário sejam sempre direcionadas para o mesmo servidor, o que é crucial para serviços que precisam manter o estado da sessão.
- **Least Response Time (Menor Tempo de Resposta):** Envia a solicitação para o servidor que está respondendo mais rapidamente e tem o menor número de conexões ativas.