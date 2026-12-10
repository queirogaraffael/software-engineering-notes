![[1. Engenharia de Software/attachments/ad4527ad-5a85-418c-8dc8-07eaf20accb9/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/a4244a37-2a70-4d2c-880a-d6f24b0a70b4/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/94f857f3-8282-4165-ae09-d34716f02909/Attachments/image.png|image.png]]
O padrão **IEEE 802.11ac**, comercialmente conhecido como **Wi-Fi 5**, representou uma evolução significativa para as redes sem fio. Lançado em duas fases (Wave 1 e Wave 2), ele focou exclusivamente na faixa de **5 GHz** para oferecer velocidades muito mais altas e menos interferência, introduzindo tecnologias essenciais como MU-MIMO e consolidando o uso do Beamforming.
---
## Especificações Técnicas
O padrão foi aprimorado ao longo do tempo, com a "Wave 2" trazendo recursos mais avançados.
|   |   |   |
|---|---|---|
|Característica|Wave 1 (2013)|Wave 2 (2016)|
|**Faixa de Frequência**|5 GHz, apenas|5 GHz, apenas|
|**Largura dos Canais**|20 MHz, 40 MHz, 80 MHz|Adiciona **80+80 MHz** e **160 MHz**|
|**MIMO**|Até 3 fluxos espaciais|Até 4 fluxos espaciais|
|**MU-MIMO**|Não suportado|Suportado (downlink), até 4 fluxos|
|**Recursos Adicionais**|-|Gerenciamento dinâmico de banda (opcional)|
- **Velocidades:** As taxas de dados são muito variáveis (conforme tabela de modulação e codificação - MCS), podendo ultrapassar 1 Gbit/s em condições ideais na Wave 2.
---
## Tecnologias Chave do Wi-Fi 5
### MU-MIMO (Multi-User, Multiple-Input, Multiple-Output)
Esta foi a grande inovação da **Wave 2**. Antes, os roteadores usavam SU-MIMO (Single-User), comunicando-se com um dispositivo por vez (ainda que de forma muito rápida). Com o **MU-MIMO**, o roteador pode usar seus múltiplos fluxos para **transmitir dados para múltiplos dispositivos simultaneamente**.
Isso aumenta drasticamente a eficiência da rede, especialmente em ambientes com muitos aparelhos conectados.
### Beamforming
Embora opcional no padrão anterior, o Beamforming se tornou um recurso padrão e muito mais eficaz no Wi-Fi 5. Em vez de transmitir o sinal de Wi-Fi em todas as direções igualmente, essa tecnologia permite que o roteador **concentre e direcione o sinal diretamente para os dispositivos conectados**.
O resultado é um sinal mais forte, estável e com maior alcance para cada aparelho.
---
## Observações Importantes sobre o MIMO
Para aproveitar todo o potencial do Wi-Fi 5, é crucial entender como o MIMO funciona na prática.
- **Dispositivos (Clientes):** A maioria das estações (smartphones, notebooks, smart TVs, etc.) possui apenas **uma ou duas antenas**. Modelos topo de linha podem ter três, mas clientes com quatro antenas são praticamente inexistentes. Isso significa que um único dispositivo raramente consegue usar todos os fluxos que um roteador potente oferece.
- **Pontos de Acesso (Roteadores):** Um roteador pode ter quatro antenas (MIMO 4x4), mas isso não garante que ele suporte quatro fluxos espaciais simultâneos. É essencial verificar as especificações técnicas do aparelho. A notação **"MIMO 2x2, 3x3 ou 4x4"** indica o número de antenas de transmissão e recepção, que geralmente corresponde ao número de fluxos suportados.