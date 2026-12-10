![[1. Engenharia de Software/attachments/3de5e2c5-c431-4ccb-b653-ab1e6925ad59/Attachments/image.png|image.png]]
A conversão entre hexadecimal e binário é uma das mais diretas e frequentemente utilizadas em computação e redes. Isso se deve à relação matemática perfeita entre as duas bases: cada dígito hexadecimal corresponde exatamente a um grupo de quatro bits binários (também conhecido como _nibble_). Essa correspondência facilita a representação compacta de longas cadeias binárias.
### O Princípio da Conversão
A base da conversão de hexadecimal para binário reside na equivalência direta de cada dígito hexadecimal a quatro bits binários.
- **Cada dígito hexadecimal (0-9, A-F) pode ser representado por um número binário de 4 bits.**
- Para converter um número hexadecimal para binário, basta converter cada dígito hexadecimal individualmente para seu equivalente binário de 4 bits e, em seguida, concatenar (juntar) esses grupos de bits.
### Tabela de Conversão Hexadecimal para Binário
É útil ter em mente ou memorizar a seguinte tabela:
|   |   |   |
|---|---|---|
|**Hexadecimal**|**Decimal**|**Binário (4 bits)**|
|0|0|0000|
|1|1|0001|
|2|2|0010|
|3|3|0011|
|4|4|0100|
|5|5|0101|
|6|6|0110|
|7|7|0111|
|8|8|1000|
|9|9|1001|
|A|101|1010|
|B|11|1011|
|C|12|1100|
|D|13|1101|
|E|14|1110|
|F|15|1111|
### Passos para a Conversão:
1. **Separar os Dígitos:** Pegue o número hexadecimal e separe cada um de seus dígitos.
2. **Converter Cada Dígito:** Para cada dígito hexadecimal, encontre seu equivalente binário de 4 bits na tabela de conversão. Lembre-se de preencher com zeros à esquerda se o binário resultante tiver menos de 4 bits (por exemplo, 2 em binário é `10`, mas em 4 bits é `0010`).
3. **Concatenar os Resultados:** Junte todos os grupos de 4 bits na ordem em que os dígitos hexadecimais apareceram.
### Exemplo: Converter 4A3 (Hexadecimal) para Binário
Vamos converter o número hexadecimal `4A3` para binário, conforme ilustrado na imagem.
1. **Separar os Dígitos:**
	- 4
	- A
	- 3
2. **Converter Cada Dígito para Binário de 4 bits:**
	- **4 (Hexadecimal):** Corresponde a **0100** em binário.
		- _Verificação:_ 0×8+1×4+0×2+0×1=4
	- **A (Hexadecimal):** Corresponde a 10 em decimal, que é **1010** em binário.
		- _Verificação:_ 1×8+0×4+1×2+0×1=10
	- **3 (Hexadecimal):** Corresponde a **0011** em binário.
		- _Verificação:_ 0×8+0×4+1×2+1×1=3
3. Concatenar os Resultados:
    
	Juntando os grupos de 4 bits na ordem:
    
	0100 1010 0011
    
Portanto, o número hexadecimal **4A3** é igual a **010010100011** em binário.
### Aplicações em Redes e Computação
Essa conversão é extremamente útil e comum para:
- **Endereços MAC:** Endereços MAC são frequentemente representados em hexadecimal, mas o hardware os processa em binário.
- **Endereços IPv6:** São endereços longos representados em hexadecimal para facilitar a leitura.
- **Valores de Registradores e Memória:** Em programação de baixo nível e depuração, valores de memória e registradores são exibidos em hexadecimal.
- **Análise de Pacotes:** Ao inspecionar o conteúdo de pacotes de rede (capturas de tráfego), os dados brutos são frequentemente mostrados em hexadecimal para compactação e legibilidade, mas internamente são binários.
A facilidade dessa conversão torna o hexadecimal uma ponte importante entre a linguagem humana e a linguagem da máquina, especialmente ao lidar com grandes quantidades de bits.