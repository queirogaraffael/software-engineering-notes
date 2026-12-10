![[1. Engenharia de Software/attachments/0068ae60-9e3e-42c8-b77f-6d8f5a4324f4/Attachments/image.png|image.png]]
A topologia totalmente conectada, também conhecida como topologia em malha (ou _mesh_), é uma configuração de rede na qual cada nó (dispositivo, como um computador ou servidor) está diretamente conectado a todos os outros nós da rede.
Isso cria uma rede com múltiplos caminhos redundantes para a comunicação entre quaisquer dois pontos, como pode ser visto na imagem abaixo.
---
### **Vantagens**
As principais vantagens da topologia em malha derivam de sua alta interconectividade:
- **Alta Confiabilidade e Redundância:** Esta é a sua maior vantagem. Se um cabo ou um nó falhar, o tráfego de dados pode ser facilmente redirecionado por uma das muitas outras rotas disponíveis. Não há um ponto único de falha.
- **Alto Desempenho:** Como existem links dedicados entre os nós, a comunicação pode ser muito rápida, e problemas de congestionamento ou colisão de dados são minimizados.
- **Segurança e Privacidade:** A comunicação ponto a ponto torna a interceptação de dados mais difícil em comparação com topologias onde os dados são transmitidos por um meio compartilhado.
---
### **Desvantagens**
Apesar de suas vantagens, a topologia totalmente conectada possui desvantagens significativas que limitam seu uso prático:
- **Alto Custo e Complexidade:** A quantidade de cabos e portas de rede necessários cresce exponencialmente com o número de nós. O número de conexões necessárias para `n` nós é calculado pela fórmula n(n−1)/2. Por exemplo, uma rede com 10 nós exigiria 45 cabos.
- **Difícil Escalabilidade:** Adicionar um novo dispositivo à rede é uma tarefa complexa, pois requer a instalação de um novo cabo para cada um dos nós já existentes.
- **Manutenção:** O gerenciamento da grande quantidade de cabos pode ser extremamente complicado.
---
### **Aplicações**
Devido ao seu alto custo e complexidade, a topologia totalmente conectada raramente é usada para redes locais (LANs) inteiras. No entanto, o princípio da malha é aplicado em cenários onde a confiabilidade é crítica, como:
- **Backbones de Redes:** O núcleo da internet e de grandes redes de longa distância (WANs) frequentemente utiliza uma topologia em malha para conectar os principais roteadores, garantindo a robustez do sistema.
- **Computação de Alto Desempenho (HPC):** Supercomputadores e clusters podem usar topologias de malha para a comunicação entre processadores, onde a baixa latência e a alta performance são cruciais.
- **Redes Mesh Sem Fio:** Redes Wi-Fi do tipo mesh aplicam este conceito, onde os pontos de acesso se comunicam entre si para encontrar a melhor rota para os dados, criando uma rede sem fio resiliente e com ampla cobertura.