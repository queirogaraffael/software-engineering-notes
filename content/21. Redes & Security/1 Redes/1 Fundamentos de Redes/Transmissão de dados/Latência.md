Latência, em redes de computadores, é o tempo que um pacote de dados leva para viajar de seu ponto de origem até o seu destino. Em termos simples, é uma medida de atraso (delay) na comunicação. A latência é um dos fatores mais importantes para a percepção da "velocidade" de uma conexão, especialmente em aplicações interativas.
Geralmente, a latência é medida como **RTT (Round-Trip Time)**, que é o tempo total para um pacote ir da origem ao destino e para uma resposta voltar à origem.
---
### **Fatores que Influenciam a Latência**
Vários fatores podem contribuir para o tempo de latência de uma conexão:
- **Distância Física:** A distância geográfica entre a origem e o destino é um dos principais fatores. Os dados viajam na velocidade da luz através dos cabos, mas mesmo essa velocidade leva um tempo mensurável para cruzar grandes distâncias.
- **Meio de Transmissão:** O tipo de meio físico utilizado (fibra óptica, cabos de cobre, satélite, redes móveis) impacta a latência. Conexões de fibra óptica geralmente oferecem a menor latência.
- **Congestionamento da Rede:** Assim como em uma rodovia, se a rede estiver com muito tráfego, os pacotes podem ficar "presos" em filas nos roteadores e switches, aumentando o tempo total da viagem.
- **Número de Saltos (Hops):** Um pacote de dados passa por vários equipamentos (roteadores) em seu caminho até o destino. Cada um desses "saltos" adiciona um pequeno tempo de processamento, e quanto mais saltos, maior a latência acumulada.
---
### **Como Medir a Latência: O Comando Ping**
A ferramenta mais comum para medir a latência de uma rede é o utilitário **Ping**.
O comando Ping funciona da seguinte maneira:
1. Ele envia um pequeno pacote de teste (chamado _ICMP Echo Request_) para um endereço de destino (por exemplo, `ping www.google.com`).
2. O servidor de destino, ao receber o pacote, responde imediatamente com um _ICMP Echo Reply_.
3. O utilitário mede o tempo total que levou para a "viagem de ida e volta" do pacote, exibindo o resultado em milissegundos (ms).
Uma latência baixa (ex: abaixo de 30 ms) é ideal para aplicações sensíveis ao tempo, como jogos online e chamadas de vídeo, enquanto uma latência alta (ex: acima de 150 ms) pode tornar essas atividades frustrantes ou inviáveis.