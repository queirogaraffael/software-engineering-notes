> Nota de Relevância Histórica: > O sistema de classes de IP (Classful Network) não é mais utilizado na internet moderna. Ele foi substituído pelo sistema CIDR (Classless Inter-Domain Routing). Atualmente, este conteúdo é estudado principalmente para fins acadêmicos, certificações e concursos públicos.
---
## O Antigo Sistema de Classes (Classful)
Originalmente, o espaço de endereçamento IPv4 era dividido em cinco classes fixas. A classe era determinada pelos primeiros bits do endereço.
### Tabela Comparativa de Classes
|   |   |   |   |   |
|---|---|---|---|---|
|**Classe**|**Intervalo de Endereços**|**Prefixo Binário**|**Finalidade**|**Máscara Padrão**|
|**A**|`0.0.0.0` a `127.255.255.255`|`0`|Grandes Redes|`/8` (255.0.0.0)|
|**B**|`128.0.0.0` a `191.255.255.255`|`10`|Médias Redes|`/16` (255.255.0.0)|
|**C**|`192.0.0.0` a `223.255.255.255`|`110`|Pequenas Redes|`/24` (255.255.255.0)|
|**D**|`224.0.0.0` a `239.255.255.255`|`1110`|Multicast|N/A|
|**E**|`240.0.0.0` a `255.255.255.255`|`1111`|Experimental|N/A|
---
## Anatomia de um Endereço IP (Exemplo Classe A)
No sistema de classes, a divisão entre o que é **rede** (network) e o que é **máquina/host** era rígida.
- **Exemplo:** `14.3.14.5`
	- **14:** Parte da **Rede** (primeiro octeto).
	- **3.14.5:** Parte da **Máquina** (demais octetos).
---
## A Transição para o CIDR (Classless)
O **CIDR (Classless Inter-Domain Routing)** invalidou o sistema de classes para permitir uma alocação de IPs muito mais eficiente e flexível.
### Por que o CIDR é melhor?
- **Flexibilidade:** Permite criar blocos de qualquer tamanho, não apenas `/8`, `/16` ou `/24`.
- **Eficiência:** Evita o desperdício massivo de endereços. No sistema antigo, se você precisasse de 300 endereços, teria que pegar uma Classe B inteira (65.536 endereços), desperdiçando o restante.
- **Agregação de Rotas:** Diminui o tamanho das tabelas de roteamento na internet.
### Exemplo de Volume no CIDR
Um bloco **CIDR /12**, mencionado no material, é capaz de comportar **1.048.576 endereços**, algo impossível de definir com precisão usando apenas as classes antigas.
---
## Dicas para Estudos e Concursos
- **Classe A:** Lembre-se que o endereço `127.x.x.x` é reservado para _loopback_ (testes locais).
- **Identificação Rápida:** Olhe sempre para o primeiro octeto. Se estiver entre 192 e 223, é Classe C.
- **Cálculo de Hosts:** A fórmula para saber quantos dispositivos cabem em uma rede é $2^n - 2$, onde $n$ é o número de bits de host (os bits "zero" da máscara).