![[1. Engenharia de Software/attachments/bf1500d6-c2ca-4e42-b8c9-99d39428256d/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/ca616807-8bf6-4d2b-aa69-f7d578fa31a1/Attachments/image.png|image.png]]
Em qualquer rede, seja com ou sem fio, é preciso haver um método para organizar quem "fala" e quando, a fim de evitar o caos. Esse método é chamado de controle de acesso ao meio. Em redes Wi-Fi, o meio de transmissão — as ondas de rádio — é compartilhado por todos os dispositivos conectados, o que torna esse controle especialmente importante.
## A Diferença Fundamental: Ethernet vs. Wi-Fi
Para entender como o Wi-Fi gerencia o acesso, é útil compará-lo com a tecnologia de rede cabeada, a Ethernet.
### Ethernet: CSMA/CD (Detecção de Colisão)
- **Nome:** Carrier Sense Multiple Access/Collision Detection (Acesso Múltiplo com Detecção de Portadora/Detecção de Colisão).
- **Como funciona:** Um dispositivo **envia o quadro (pacote de dados) sem verificar antes se o meio está livre**. Se dois dispositivos enviarem dados ao mesmo tempo, ocorre uma colisão. A eletrônica da rede detecta essa colisão, interrompe a transmissão e ambos os dispositivos esperam um tempo aleatório antes de tentar novamente. É como uma conversa onde as pessoas falam quando querem e pedem desculpas se interrompem alguém.
### Wi-Fi: CSMA/CA (Prevenção de Colisão)
- **Nome:** Carrier Sense Multiple Access/Collision Avoidance (Acesso Múltiplo com Detecção de Portadora/Prevenção de Colisão).
- **Como funciona:** A filosofia aqui é **evitar a colisão** em primeiro lugar. Antes de enviar um quadro, o dispositivo "escuta" o meio para **verificar se ele está livre**. Se estiver ocupado, ele aguarda. É como uma conversa educada onde cada pessoa espera o outro terminar de falar antes de começar.
## Por que o Wi-Fi Evita Colisões em Vez de Apenas Detectá-las?
A detecção de colisão (CSMA/CD) não é prática em redes sem fio por dois motivos principais:
1. **O Problema do Terminal Oculto:** Uma estação (STA) pode não "ouvir" outra estação que está transmitindo para o mesmo ponto de acesso por estar fora de alcance, causando uma colisão no receptor (o ponto de acesso).
2. **Custo e Complexidade:** Para detectar colisões, um dispositivo precisaria transmitir e receber ao mesmo tempo, o que exigiria um hardware mais complexo e caro.
Devido a esses desafios, as redes Wi-Fi adotaram uma abordagem proativa para **evitar** colisões.
## O Desafio do Meio Compartilhado
Em uma rede Wi-Fi, todos os dispositivos (estações ou STAs) conectados a um ponto de acesso (AP) compartilham o mesmo "espaço aéreo" para comunicação.
Se todos tentassem transmitir dados ao mesmo tempo para o ponto de acesso, ocorreria uma colisão de sinais, e nenhuma das informações chegaria corretamente. O meio se torna um ponto de contenção.
É exatamente para organizar esse tráfego e garantir que cada dispositivo tenha sua chance de transmitir de forma ordenada que o **CSMA/CA** é utilizado, garantindo a integridade e a eficiência da comunicação na rede sem fio.