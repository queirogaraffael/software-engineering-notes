As redes Wi-Fi, baseadas no padrão IEEE 802.11, podem ser configuradas de diferentes maneiras para atender a diversas necessidades, desde uma simples conexão entre dois dispositivos até a cobertura de grandes escritórios. Essas configurações são conhecidas como arquiteturas ou modos de operação.
## O que é SSID (Service Set ID)?
Antes de explorar os modos, é importante entender o que é o SSID.
O **SSID (Service Set ID)** é simplesmente o **"nome" da rede** sem fio. É o identificador que você vê na lista de redes disponíveis em seu celular ou computador quando tenta se conectar.
---
## Modos Fundamentais de Operação
Existem duas arquiteturas básicas que definem como os dispositivos se comunicam em uma rede Wi-Fi.
### 1. Modo Infraestrutura (BSS - Basic Service Set)
![[1. Engenharia de Software/attachments/ab42adca-1acf-499e-8882-0de135e360ba/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/f712bd12-9bd3-4d0c-a964-48a93a41afc4/Attachments/image.png|image.png]]
Este é o modo de operação mais comum, utilizado em residências, escritórios e locais públicos.
- **Característica Principal:** A comunicação entre os dispositivos é sempre mediada por um **Ponto de Acesso** (Access Point - AP), que geralmente é o seu roteador Wi-Fi.
- **Funcionamento:** Os notebooks, smartphones e outros dispositivos não se conectam diretamente entre si, mas sim ao Ponto de Acesso.
- **Conectividade:** Quando o Ponto de Acesso está conectado a outras redes, como a Internet, ele provê essa conexão para todos os dispositivos associados a ele. Essa configuração é formalmente chamada de **Infrastructure BSS**.
|   |   |
|---|---|
|BSS (Conceito Básico)|Infrastructure BSS (Com Internet)|
|||
|**Presença de um ponto de acesso sem fio.**|**Conexão com outras redes e/ou Internet.**|
### 2. Modo Ad-hoc (IBSS - Independent Basic Service Set)
![[1. Engenharia de Software/attachments/4fef5d1f-ff4a-40e6-9042-d37103c4a900/Attachments/image.png|image.png]]
Este modo permite a criação de uma rede temporária sem a necessidade de uma infraestrutura central.
- **Característica Principal:** Os dispositivos se conectam diretamente uns aos outros. **Não há um Ponto de Acesso sem fio**.
- **Uso:** É ideal para situações em que você precisa conectar dois ou mais dispositivos rapidamente para compartilhar arquivos, por exemplo, quando não há um roteador disponível.
---
## Modos de Expansão para Cobertura de Rede
Quando a área de cobertura de um único Ponto de Acesso não é suficiente, podemos utilizar modos de operação que expandem o alcance da rede.
### 1. ESS (Extended Service Set)
![[1. Engenharia de Software/attachments/9e8345d9-900e-4087-81d9-d7b8907fdf40/Attachments/image.png|image.png]]
O modo ESS é a solução profissional para criar uma rede Wi-Fi ampla e unificada, como em um campus universitário ou em um grande escritório.
- **Funcionamento:** Utiliza **mais de um Ponto de Acesso** para expandir o alcance da rede. Todos os Pontos de Acesso são conectados por um sistema de distribuição com fio (geralmente uma rede Ethernet com um switch).
- **Roaming:** Os APs são configurados com o mesmo SSID, permitindo que os usuários se desloquem pela área de cobertura sem perder a conexão (roaming).
- **Otimização:** Para evitar interferência, os Pontos de Acesso adjacentes são configurados em canais diferentes e não sobrepostos (ex: Canais 1, 6 e 11 na faixa de 2,4 GHz).
### 2. MBSS (Mesh Basic Service Set) - Rede em Malha
![[1. Engenharia de Software/attachments/d4966e91-c4ae-4d59-9cc2-bebce8ac4247/Attachments/image.png|image.png]]
A rede Mesh (ou malha) é uma forma inteligente e flexível de expandir a cobertura sem a necessidade de passar cabos para todos os Pontos de Acesso.
- **Funcionamento:** Utiliza múltiplos pontos de acesso que se comunicam entre si sem fio (usando um **Wireless Distribution System - WDS**).
- **Topologia:** Um dos pontos, chamado de **"Portal"**, se conecta à Internet. Os outros pontos, chamados de **"Nós"**, retransmitem o sinal inteligentemente, escolhendo o melhor caminho para enviar os dados.
- **Vantagem:** Facilidade de instalação e capacidade de auto-reorganização. Se um "Nó" falhar, a rede pode redirecionar o tráfego através de outros "Nós" para manter a conexão.
|   |   |
|---|---|
|Visão Geral do Mesh|Detalhe da Topologia Mesh|
|||
### ⚠️ Repetidor Sem Fio (Não Recomendado)
![[1. Engenharia de Software/attachments/06dff1f7-59a1-4dd7-b178-2f278b7a844a/Attachments/image.png|image.png]]
Uma forma mais simples, porém menos eficiente, de expandir o sinal é usar um repetidor.
- **Funcionamento:** O repetidor capta o sinal Wi-Fi existente e o retransmite, geralmente criando uma nova rede com o sufixo `_EXT`.
- **Desvantagem:** Este tipo de equipamento **não é recomendado** porque, na maioria dos casos, ele reduz pela metade a velocidade da internet para os dispositivos conectados a ele.

> Recomendação: Se precisar expandir uma rede sem fio, utilize os modos ESS ou Mesh, que oferecem um desempenho muito superior.