A **Agregação de Rotas** é uma técnica essencial no roteamento IP que visa reduzir o tamanho das Tabelas de Roteamento nos roteadores. Ela se torna possível graças ao uso do endereçamento **Sem Classe (**_**Classless**_**)** e da notação **CIDR (**_**Classless Inter-Domain Routing**_**)**.
---
### 1. O Conceito de Agregação
- **Objetivo:** A agregação de rotas, também chamada de sumarização de rotas, combina múltiplas sub-redes em uma única rota resumida.
- **Benefício:** Ao reduzir o número de entradas na Tabela de Roteamento, os roteadores consomem menos memória e o processo de busca de rotas é acelerado, melhorando a eficiência e estabilidade da rede.
### 2. Exemplo Prático de Agregação
Considere um cenário onde um roteador (**Roteador 1**) tem que enviar tráfego para duas redes distintas, ambas conectadas ao **Roteador 2**:
---
### A. Roteamento Original (Sem Agregação)
A Tabela de Roteamento do **Roteador 1** precisaria de duas entradas separadas para alcançar as redes, ambas apontando para o **Roteador 2**:
1. `200.200.0.0/24` Roteador 2
2. `200.200.1.0/24` Roteador 2
### B. Roteamento Agregado (Com Agregação)
Usando a notação CIDR de forma flexível (VLSM), é possível encontrar uma única máscara de rede que englobe ambas as sub-redes:
- **Rede 1:** 200.200.0.0/24 (Faixa: 200.200.0.0 a 200.200.0.255)
- **Rede 2:** 200.200.1.0/24 (Faixa: 200.200.1.0 a 200.200.1.255)
Ao analisar os bits em comum, é possível agregá-las em um bloco maior: **/23**.
- **Bloco Agregado:** 200.200.0.0/23
- **Faixa do Bloco /23:** 200.200.0.0 a 200.200.1.255
A Tabela de Roteamento do **Roteador 1** agora tem apenas uma entrada, representando as duas redes:
1. `200.200.0.0/23` → Roteador 2
### 3. Relacionamento com VLSM e CIDR
A agregação de rotas é a aplicação prática inversa do VLSM:
- **VLSM (**_**Variable-Length Subnet Masking**_**):** É a técnica de **dividir** um bloco grande em sub-redes de tamanhos diferentes (máscaras mais longas, como /24, /25, /26, etc.) para otimizar o uso de IPs.
	- **Exemplo de Segmentação VLSM:** A divisão do bloco 10.0.0.0/8 em blocos /9, /10, etc.
- **Agregação de Rotas:** É a técnica de **combinar** sub-redes menores em um bloco maior (máscara mais curta, como /23, /22, /16, etc.) para simplificar a Tabela de Roteamento.
- **Impacto no Balanceamento:**
	- **Aumentando** o número de bits de identificação de rede (VLSM): Aumenta o número de redes, diminui o número de máquinas por rede.
	- **Diminuindo** o número de bits de identificação de rede (Agregação): Diminui o número de redes na tabela, aumenta o tamanho da faixa agregada.
---
### 4. Máscara de Rede Válida
É crucial que, ao realizar a agregação, a máscara de rede resultante seja válida, ou seja, todos os bits de identificação da rede devem ser contíguos e seguidos por todos os bits de identificação da máquina (host). Uma máscara de rede com "buracos" de bits seria inválida.