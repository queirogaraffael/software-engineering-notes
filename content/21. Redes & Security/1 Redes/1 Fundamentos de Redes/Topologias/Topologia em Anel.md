![[1. Engenharia de Software/attachments/ef821518-e43a-4250-be0d-9b72a0787e51/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/81e756f1-772b-4ec9-b23f-22af367f2fce/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/09b6ff6b-500c-4a36-9faa-8e1026e9a14f/Attachments/image.png|image.png]]
A topologia em anel é uma configuração de rede em que os dispositivos são conectados em um caminho circular, formando um anel fechado. Cada dispositivo é conectado diretamente a exatamente dois outros, um de cada lado.
As imagens abaixo ilustram a estrutura física de uma topologia em anel, com os computadores interligados em um circuito fechado.
---
### **Como Funciona?**
Na topologia em anel, os dados geralmente viajam em uma única direção. Um pacote é enviado de um nó para o próximo, e assim por diante, até atingir seu destino.
- **Método de Acesso (Token Passing):** O método de acesso ao meio mais comum em redes em anel é o "token passing" (passagem de permissão).
	1. Um pequeno pacote especial, chamado **token**, circula continuamente pelo anel.
	2. Um dispositivo só pode enviar dados pela rede se estiver com a posse do token.
	3. Após o dispositivo concluir sua transmissão, ele libera o token para o próximo nó no anel.
	4. Esse mecanismo garante que não ocorram colisões de dados, pois apenas um dispositivo pode transmitir por vez.
O círculo no diagrama pode ser visto como a representação de um pacote de dados ou do token circulando pela rede.
---
### **Vantagens**
- **Prevenção de Colisões:** O método de passagem de token elimina a possibilidade de colisões de dados.
- **Desempenho Estável:** O desempenho da rede tende a ser mais estável sob altas cargas de tráfego em comparação com topologias baseadas em contenção.
- **Identificação de Falhas:** É relativamente simples identificar um cabo ou dispositivo com defeito, pois a interrupção em qualquer ponto quebra o anel.
---
### **Desvantagens**
- **Ponto Único de Falha:** A maior desvantagem é que a falha de um único cabo ou dispositivo pode derrubar toda a rede, pois o caminho circular é interrompido.
- **Dificuldade de Reconfiguração:** Adicionar, mover ou remover um dispositivo da rede é uma tarefa complexa, pois exige que o anel seja aberto temporariamente, interrompendo a comunicação.
- **Latência:** Cada pacote de dados precisa passar por todos os nós intermediários até chegar ao seu destino, o que pode aumentar o atraso (latência) na comunicação.
---
### **Uso Atual**
Devido às suas desvantagens, a topologia em anel para redes locais (LANs), como a antiga tecnologia Token Ring, é hoje considerada obsoleta. A maioria das redes locais modernas utiliza a topologia em estrela com switches. No entanto, o conceito de anel ainda é aplicado em redes de fibra óptica de alta velocidade e em backbones de telecomunicações, geralmente em uma configuração de "anel duplo" para garantir redundância e alta confiabilidade.