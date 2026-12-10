CIDR (_Classless Inter-Domain Routing_) e a Máscara de Rede (ou Máscara de Sub-rede) são ferramentas essenciais e com o mesmo efeito prático para definir a estrutura de uma rede IP, especificamente quantos bits de um endereço IPv4 são usados para identificar a rede e quantos são usados para identificar as máquinas (_hosts_).
![[1. Engenharia de Software/attachments/c527510a-5af8-4cfa-893b-b4a52a07c353/Attachments/Screenshot_2025-11-16_141020.png]]
---
### 1. Métodos de Configuração do Endereçamento
Historicamente, o endereçamento IPv4 foi configurado usando dois métodos:
### A. Sistema de Classes (_Classful_)
- **Status: Não é mais utilizado desde 1993!**.
- **Funcionamento:** Dividia os endereços IPv4 disponíveis em cinco classes ou faixas (A, B, C, D e E).
- **Identificação da Rede:** O número de bits usados para identificar a rede dependia da classe do endereço IP. Havia apenas três configurações possíveis para o campo de "identificação da rede": 8 bits, 16 bits ou 24 bits.
### B. Sistema Sem Classe (_Classless_)
- **Status: Método atualmente utilizado**.
- **Funcionamento:** Permite configurar manualmente quantos bits do endereço IP são usados para identificar a rede e quantos bits são usados para identificar a máquina (_host_).
    
	- O Endereço IPv4 é composto por 32 bits, divididos entre a **Identificação da Rede** e a **Identificação da Máquina (**_**host**_**)**. * **Formas de Configuração:** Essa configuração flexível pode ser feita de duas formas:
    
	1. **Máscara de Rede (Máscara de Sub-rede)**
	2. **CIDR (**_**Classless Inter-Domain Routing**_**)**
---
### 2. Máscara de Rede (Sub-rede)
A Máscara de Rede é um endereço de 32 bits que é configurado separadamente do endereço IP e não o altera.
- **Função:** O objetivo é configurar a quantidade de bits do endereço IP que é utilizada para identificar a rede.
- **Representação:**
	- Colocamos o bit em **"1"** para os bits de **identificação da rede**.
	- Colocamos o bit em **"0"** para os bits de **identificação da máquina (**_**host**_**)**. * **Uso:** É mais usada na configuração de máquinas (hosts) em uma rede.
- **Regra de Validade:** Uma máscara de rede válida deve ter todos os bits "1" (identificação da rede) contíguos e seguidos por todos os bits "0" (identificação da máquina).
---
### 3. CIDR (_Classless Inter-Domain Routing_)
O CIDR é uma forma simplificada e mais compacta de expressar a mesma informação da Máscara de Rede.
- **Uso:** É mais usado em tabelas de roteamento e na divisão de blocos de endereçamento IP.
- **Representação:** Indicamos, em decimal, a quantidade de bits utilizada para identificar a rede, precedida de uma barra (`/`).
	- **Exemplo:** Se os 16 primeiros bits do endereço IPv4 são usados para identificar a rede, simplesmente indicamos **/16**.
---
### 4. Impacto na Divisão de Endereços
Tanto o CIDR quanto a Máscara de Rede determinam o equilíbrio entre o número de redes e o número de máquinas por rede.
- **Exemplo CIDR /16 (Máscara 255.255.0.0):**
	- Identificação da Rede: 16 bits.
	- Identificação da Máquina: $32 - 16 = 16$ bits.
	- Número de Redes Disponíveis: $2^{16} = 65.536$ redes.
	- Número Máximo de Máquinas por Rede: $2^{16} = 65.536$ máquinas.
- **Princípio de Equilíbrio:**
	- **Aumentando** o número de bits de identificação de rede: **Aumentamos** o número de redes disponíveis e **Diminuímos** o número de máquinas por rede.
	- **Diminuindo** o número de bits de identificação de rede: **Diminuímos** o número de redes disponíveis e **Aumentamos** o número de máquinas por rede.
## Exemplos Práticos de Endereçamento e Sub-redes IPv4
Este documento reúne e detalha os exemplos práticos de endereçamento IPv4 e sub-redes, demonstrando como o CIDR (_Classless Inter-Domain Routing_) e a Máscara de Rede são usados para definir a faixa de endereços, o endereço da rede e o endereço de _broadcast_.
### 1. Princípios Fundamentais
Antes dos exemplos, é crucial entender os elementos de um endereço IPv4:
- **Estrutura do IPv4:** O endereço IPv4 tem 32 bits, dividido em **Identificação da Rede** e **Identificação da Máquina (**_**host**_**)**. O número de bits para cada parte é definido pela Máscara de Rede ou CIDR.
- **Método Atual:** O método atualmente utilizado é o **Sistema Sem Classe (**_**Classless**_**)**, onde a quantidade de bits da rede e do _host_ é configurada manualmente. O antigo **Sistema de Classes (**_**Classful**_**) não é mais utilizado desde 1993**.
- **Reservados:** O **primeiro** e o **último** endereços de uma rede TCP/IP são reservados e não podem ser usados por máquinas:
	- **Primeiro Endereço:** Endereço da **Rede** (todos os bits de _host_ são 0).
	- **Último Endereço:** Endereço de **Broadcast** (todos os bits de _host_ são 1).
- **Cálculo de** _**Hosts**_ **Disponíveis:** O número de endereços IP disponíveis para uso por máquinas (_hosts_) em uma rede é dado por $2^n - 2$, onde $n$ é o número de bits utilizados para a identificação da máquina (_host_).
### 2. Exemplos de Sub-redes IPv4 (CIDR)
### Exemplo 1: Sub-rede /24 (Classe C)
|   |   |
|---|---|
|**Característica**|**Valor**|
|**Rede**|192.168.0.0/24|
|**Máscara de Rede**|255.255.255.0|
|**Identificação da Rede (bits)**|24 bits|
|**Identificação da Máquina (bits)**|8 bits|
|**Primeiro Endereço (Rede)**|192.168.0.0|
|**Último Endereço (**_**Broadcast**_**)**|192.168.0.255|
|**Endereços Disponíveis**|$2^8 - 2 = 256 - 2 = 254$ endereços|
- Para pertencerem a esta rede, máquinas precisam ter um endereço dentro desta faixa (192.168.0.1 a 192.168.0.254).
### Exemplo 2: Sub-rede /8 (Classe A)
|   |   |
|---|---|
|**Característica**|**Valor**|
|**Rede**|10.0.0.0/8|
|**Máscara de Rede**|255.0.0.0|
|**Identificação da Rede (bits)**|8 bits|
|**Identificação da Máquina (bits)**|24 bits|
|**Faixa de Endereçamento**|10.0.0.0 a 10.255.255.255|
- **Endereços Válidos na Faixa:** 10.0.0.32, 10.123.145.14, 10.255.32.14
### Exemplo 3: Sub-rede /16 (Classe B)
|   |   |
|---|---|
|**Característica**|**Valor**|
|**Rede**|172.16.0.0/16|
|**Máscara de Rede**|255.255.0.0|
|**Identificação da Rede (bits)**|16 bits|
|**Identificação da Máquina (bits)**|16 bits|
|**Faixa de Endereçamento**|172.16.0.0 a 172.16.255.255|
- **Endereços Válidos na Faixa:** 172.16.0.132, 172.16.1.2, 172.16.255.3
- **Consequência da /16:** A configuração /16 resulta em $2^{16} = 65.536$ redes disponíveis e $2^{16} = 65.536$ máquinas por rede.
	- _Nota:_ Aumentar o número de bits de rede diminui o número de máquinas por rede, e vice-versa.
### Exemplo 4: Sub-rede /22 (Exemplo de Subnetting)
|   |   |
|---|---|
|**Característica**|**Valor**|
|**Endereço da Máquina**|200.147.11.3/22|
|**Máscara de Rede**|255.255.252.0|
|**Identificação da Rede (bits)**|22 bits|
|**Identificação da Máquina (bits)**|10 bits|
|**Faixa de Endereçamento**|200.147.8.0 a 200.147.11.255|
|**Endereço da Rede**|200.147.8.0|
- O endereço **200.147.11.3** é o endereço de uma máquina dentro da rede **200.147.8.0/22**.
- A representação binária mostra o limite de 22 bits para a rede:
	- **Endereço da Rede (200.147.8.0):** (11001000.10010011.000010**00**.00000000)
	- **Endereço de** _**Broadcast**_ **(200.147.11.255):** (11001000.10010011.000010**11**.11111111)
### 3. Máscaras de Rede Inválidas
Uma Máscara de Rede válida deve ter todos os bits de identificação da rede ("1") contíguos e seguidos por todos os bits de identificação da máquina (_host_) ("0").
- **Exemplo Inválido:** Uma máscara como **255.255.233.0** (que em binário é **11111111.11111111.11101001.00000000**) é **inválida** porque possui bits "0" seguidos por bits "1" e depois por bits "0" novamente, quebrando a contiguidade dos "1".