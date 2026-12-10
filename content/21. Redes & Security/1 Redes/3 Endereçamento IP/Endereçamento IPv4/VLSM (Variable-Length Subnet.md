O **VLSM (Variable-Length Subnet Masking)**, ou Máscara de Sub-rede de Tamanho Variável, é a técnica fundamental que permite aos administradores de rede dividir um único bloco de endereços IP em sub-redes de tamanhos diferentes, otimizando o uso de endereços.
![[1. Engenharia de Software/attachments/1babad09-0bc2-41fc-a7d6-d92870895cff/Attachments/Screenshot_2025-11-16_155013.png]]
---
### 1. O Conceito de VLSM
O VLSM é uma consequência direta do método de endereçamento **Sem Classe (**_**Classless**_**)**.
- **Flexibilidade:** Ao contrário do antigo _Sistema de Classes_ (_Classful_), que só permitia 3 configurações fixas (8, 16 ou 24 bits para a rede), o VLSM e o CIDR permitem configurar manualmente quantos bits são usados para a **Identificação da Rede** e quantos para a **Identificação da Máquina (**_**host**_**)**.
- **Definição:** O VLSM permite que diferentes sub-redes, originárias do mesmo bloco principal, utilizem máscaras de sub-rede de tamanhos diferentes, ou seja, diferentes valores CIDR (por exemplo, **/24** e **/28**).
---
### Vantagem do VLSM
A principal vantagem é a **eficiência** no uso de endereços IP. Em vez de desperdiçar milhares de endereços em um link ponto-a-ponto que só precisa de 2 IPs, pode-se usar uma máscara mais longa (como **/30**), enquanto uma rede com muitos _hosts_ pode usar uma máscara mais curta (como **/24**).
---
### 2. Exemplo Prático de Segmentação com VLSM
A técnica de VLSM envolve a divisão sucessiva de um bloco de rede maior em blocos menores e mais gerenciáveis, como ilustrado na segmentação do bloco 10.0.0.0/8:
### A. Bloco Inicial
- **Rede:** 10.0.0.0/8 (Máscara 255.0.0.0)
- **Faixa Total:** 10.0.0.0 a 10.255.255.255
### B. Primeira Divisão (Exemplo /9)
O bloco /8 é dividido em dois blocos /9:
|   |   |   |   |
|---|---|---|---|
|**Bloco Segmentado**|**CIDR**|**Máscara**|**Faixa de Endereçamento**|
|**Primeiro Bloco**|10.0.0.0/9|255.128.0.0|10.0.0.0 a 10.127.255.255|
|**Segundo Bloco**|10.128.0.0/9|255.128.0.0|10.128.0.0 a 10.255.255.255|
### C. Divisão Sequencial (Exemplo /10)
O primeiro bloco /9 (10.0.0.0/9) é dividido em dois blocos /10:
|   |   |   |   |
|---|---|---|---|
|**Bloco Segmentado**|**CIDR**|**Máscara**|**Faixa de Endereçamento**|
|**10.0.0.0/10**|10.0.0.0/10|255.192.0.0|10.0.0.0 a 10.63.255.255|
|**10.64.0.0/10**|10.64.0.0/10|255.192.0.0|10.64.0.0 a 10.127.255.255|
### Exemplo de Endereço em Segmentação
- O endereço **10.195.3.123** com máscara 255.192.0.0 (CIDR /10) pertence à rede **10.192.0.0/10**.
---
---
### 3. Exemplo de Sub-rede Mais Longa (Subnetting)
Um exemplo prático de subnetting, onde um bloco maior é dividido em um menor (como em VLSM), é o do endereço 200.147.11.3/22:
|   |   |
|---|---|
|**Característica**|**Valor**|
|**Máscara de Rede**|255.255.252.0|
|**Faixa de Endereçamento**|200.147.8.0 a 200.147.11.255|
|**Endereço da Rede**|200.147.8.0/22|
- O endereço **200.147.11.3** é um endereço de máquina dentro da faixa dessa sub-rede.
### 4. Relacionamento com Outros Protocolos
O sucesso do VLSM e do endereçamento Sem Classe dependem da capacidade dos roteadores de entenderem e processarem máscaras de rede de tamanhos diferentes, utilizando a notação CIDR:
- **CIDR (/N):** É a notação compacta que indica o número de bits da rede. É mais usada em tabelas de roteamento e na divisão de blocos, o cerne do VLSM.
- **Roteamento:** Roteadores conectam **redes diferentes**. O VLSM permite que as redes conectadas (como Rede 10 e Rede 14) tenham tamanhos otimizados para sua necessidade.