No mundo da computação e das redes, a forma como os números são representados é fundamental. As **bases numéricas** definem a quantidade de símbolos distintos que são utilizados para representar valores. As bases mais comuns e importantes neste contexto são a Base 2 (Binária), Base 10 (Decimal) e Base 16 (Hexadecimal).
### O que é uma Base Numérica?
Uma base numérica (ou radiz) é o número de dígitos únicos, incluindo o zero, que um sistema numérico utiliza para representar um valor. A posição de cada dígito em um número indica uma potência da base.
- **Exemplo Geral:** Em um número dndn−1…d1d0 na base B, o valor decimal é calculado como:  
	dn×Bn+dn−1×Bn−1+⋯+d1×B1+d0×B0
### 1. Base 10 (Decimal)
A Base 10 é o sistema numérico que utilizamos no dia a dia.
- **Símbolos:** 0, 1, 2, 3, 4, 5, 6, 7, 8, 9 (10 símbolos no total).
- **Representação:** Geralmente, não se adiciona um sufixo ou prefixo quando se trata de Base 10, mas para clareza em contextos de programação, pode-se usar 'd' como sufixo.
- **Exemplo:**
	- (10)10
	- Equivale a: `10d`
	- Valor: 1×101+0×100=10+0=10 em decimal.
### 2. Base 2 (Binária)
A Base 2 é o sistema fundamental para computadores e dispositivos digitais, pois representa diretamente os estados "ligado" (1) e "desligado" (0) ou "verdadeiro" e "falso".
- **Símbolos:** 0, 1 (2 símbolos no total).
- **Representação:**
	- Comumente indicada com um subscrito `2` (e.g., (10)2).
	- Pode ser indicada com um sufixo `b` (e.g., `10b`).
	- Em linguagens de programação (como C/C++/Java), pode ser prefixada com `0b` (e.g., `0b10`).
- **Exemplo:**
	- (10)2
	- Equivale a: `10b` ou `$10` (em algumas notações antigas ou assembly)
	- Valor: 1×21+0×20=2+0=2 em decimal.
### 3. Base 16 (Hexadecimal)
A Base 16 é amplamente utilizada em computação e redes para representar grandes sequências de bits de forma mais compacta e legível do que a binária. Cada dígito hexadecimal representa exatamente 4 bits.
- **Símbolos:** 0, 1, 2, 3, 4, 5, 6, 7, 8, 9, A, B, C, D, E, F (16 símbolos no total).
	- A = 10 em decimal
	- B = 11 em decimal
	- C = 12 em decimal
	- D = 13 em decimal
	- E = 14 em decimal
	- F = 15 em decimal
- **Representação:**
	- Comumente indicada com um subscrito `16` (e.g., (10)16).
	- Pode ser indicada com um sufixo `h` (e.g., `10h`).
	- Em linguagens de programação, é comum o prefixo `0x` (e.g., `0x10`).
- **Exemplo:**
	- (10)16
	- Equivale a: `10h` ou `0x10`
	- Valor: 1×161+0×160=16+0=16 em decimal.
### Por que essas Bases são Importantes em Redes?
- **Binário (Base 2):** É a linguagem nativa dos dispositivos de rede. Todos os dados são transmitidos como sequências de 0s e 1s.
- **Decimal (Base 10):** É a base que usamos para ler e interpretar números, incluindo endereços IP (IPv4) em sua forma usual (e.g., 192.168.1.1).
- **Hexadecimal (Base 16):**
	- Usado para representar endereços MAC (Media Access Control) (e.g., `00:1A:2B:3C:4D:5E`).
	- Utilizado para endereços IPv6 (e.g., `2001:0db8:85a3:0000:0000:8a2e:0370:7334`).
	- Comum na representação de bytes de dados em depuração de pacotes e análise de protocolos devido à sua concisão (1 byte = 2 dígitos hexadecimais).
Compreender essas bases numéricas é essencial para qualquer pessoa que estude redes, pois elas são a base para a representação e manipulação de informações digitais.