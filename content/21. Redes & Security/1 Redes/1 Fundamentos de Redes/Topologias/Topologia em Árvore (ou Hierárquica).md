![[1. Engenharia de Software/attachments/6776d72a-21eb-4dd9-81e4-434c65dcaea0/Attachments/image.png|image.png]]
A topologia em árvore, também conhecida como hierárquica, é uma configuração de rede que combina características das topologias em estrela e em barramento. Ela é estruturada como uma árvore, com um "nó raiz" no topo, do qual se ramificam outros nós, criando uma hierarquia.
Essencialmente, a topologia em árvore é uma coleção de redes em estrela conectadas por um barramento principal. As imagens abaixo ilustram essa estrutura, onde um concentrador central se conecta a outros concentradores, que por sua vez se conectam aos computadores.
---
### **Como Funciona?**
A comunicação na topologia em árvore flui através da hierarquia. Os dados de um dispositivo em uma "folha" da árvore sobem pelos ramos até encontrarem um ponto comum no caminho para o dispositivo de destino e, em seguida, descem pela ramificação apropriada.
O comportamento da rede pode depender dos equipamentos utilizados como concentradores. Se forem usados **hubs**, a rede inteira pode se comportar como um grande domínio de broadcast, onde uma mensagem enviada por um computador (A) é replicada para todos os outros (B), como sugerido na imagem. Se forem usados switches, o tráfego é segmentado de forma mais inteligente.
---
### **Vantagens**
- **Escalabilidade:** A topologia em árvore é altamente escalável. É fácil expandir a rede adicionando novos ramos (novas redes em estrela) ao barramento principal.
- **Gerenciamento e Detecção de Falhas:** Por ser segmentada, é mais fácil gerenciar a rede e isolar falhas. Se um ramo da árvore apresentar problemas, os outros ramos não são afetados (a menos que a falha seja no tronco principal).
- **Flexibilidade:** Permite a combinação de diferentes tipos de redes e a organização hierárquica dos setores de uma empresa, por exemplo.
---
### **Desvantagens**
- **Ponto Central de Falha:** A maior desvantagem é a dependência do nó raiz. Se o concentrador principal (o topo da árvore) falhar, toda a rede fica inoperante.
- **Custo e Complexidade:** A instalação requer uma quantidade significativa de cabos e a manutenção pode ser mais complexa do que em topologias mais simples.
- **Possível Congestionamento:** O tráfego de toda a rede converge para o barramento principal, que pode se tornar um gargalo de desempenho à medida que a rede cresce.
---
### **Uso Atual**
A topologia em árvore é amplamente utilizada em grandes redes corporativas, onde é necessário conectar diferentes departamentos ou andares de um prédio de forma organizada e hierárquica.