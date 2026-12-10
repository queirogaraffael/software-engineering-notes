![[1. Engenharia de Software/attachments/f4cd55c9-6c26-4e7a-8178-66dac59d732f/Attachments/image.png|image.png]]
As Estações Rádio Base (ERBs) são o coração e a alma da rede de telefonia móvel. Elas formam uma teia de cobertura que nos permite fazer chamadas e usar dados em praticamente qualquer lugar. A área de cobertura de cada uma dessas estações é o que chamamos de **célula**.
## O que é uma Estação Rádio Base (ERB)?
A **Estação Rádio Base (ERB)**, também conhecida por sua sigla em inglês **BTS (Base Transceiver Station)**, é o equipamento da operadora que se comunica diretamente com o seu celular.
Fisicamente, ela é composta por:
- **Torre:** A estrutura que eleva as antenas.
- **Antenas:** Responsáveis por transmitir e receber os sinais de rádio.
- **Equipamentos:** A eletrônica que processa os sinais.
É comum que diferentes operadoras instalem seus próprios conjuntos de antenas na mesma torre, compartilhando a infraestrutura para reduzir custos, como mostra o exemplo abaixo.
### Tipos de Antena
As ERBs utilizam principalmente dois tipos de antenas para formar suas células:
- **Antenas Omnidirecionais:** Transmitem o sinal em 360 graus, cobrindo uma área circular ao redor da torre.
- **Antenas Direcionais:** Focam o sinal em uma direção específica, usadas para dividir uma área em setores e atender mais usuários com menos interferência.
## Mobilidade: Movendo-se entre Células
A rede celular é projetada para manter sua conexão ativa mesmo quando você está em movimento. Isso é possível graças a dois processos fundamentais:
- **Handover (ou Handoff):** É o processo de transferência da sua conexão de uma célula para outra, de forma automática e imperceptível, enquanto você se desloca (por exemplo, dirigindo).
- **Roaming:** Ocorre quando você sai da área de cobertura da sua operadora e passa a usar a rede de uma operadora parceira (comum em viagens internacionais).
## O Licenciamento de Frequências no Brasil
Diferente do Wi-Fi, que usa faixas de frequência livres, as redes de telefonia celular operam em **faixas licenciadas**.
### Vantagens e Desvantagens do Licenciamento
Este modelo possui pontos positivos e negativos claros:
- ✅ **Vantagem:** A operadora tem **exclusividade de uso** daquela faixa de frequência.
- ➡️ **Consequência:** Com a exclusividade, há **menos interferência** de outros sinais, o que resulta em uma conexão mais estável e **maior taxa de transferência** de dados.
- ❌ **Desvantagem:** Como a implementação de uma nova geração (4G, 5G, etc.) depende da liberação e licenciamento de novas faixas, o processo **não é imediato** e pode levar anos.
### O Papel da Anatel
No Brasil, o órgão responsável por gerenciar esse recurso público é a **Anatel (Agência Nacional de Telecomunicações)**. É ela quem organiza os **leilões** para que as operadoras possam adquirir o direito de usar as faixas de frequência.
Historicamente, o processo de leilões no país tem sido lento.

> No Brasil, a Anatel tradicionalmente demora muito para fazer novos leilões, trazendo um enorme atraso em relação aos demais países.
Essa demora na liberação de novas faixas impacta diretamente a velocidade com que as novas tecnologias de rede celular chegam e se expandem para os consumidores brasileiros.