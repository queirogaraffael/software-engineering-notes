![[1. Engenharia de Software/attachments/fa5e0d27-9603-452b-8b6b-f50e45ef6845/Attachments/R4U8XL0.png]]
No contexto de redes e computação, o conceito de "zeros à esquerda" (ou "padding") é fundamental para garantir que os dados se encaixem corretamente nas estruturas de transporte que os levarão através da rede.
### O Problema do "Casamento" de Bits
Normalmente, quando estamos lidando com a transmissão de dados, queremos que o número de bits dos dados que temos para enviar "case" perfeitamente com o número de bits do campo (ou da estrutura) que será utilizado para transportá-los.
Imagine que você tem uma "caixa" (a estrutura de transporte) com um tamanho fixo, por exemplo, de 16 bits. Se os dados que você deseja colocar nessa caixa têm apenas 8 bits, o que fazer com os 8 bits restantes da caixa? É aqui que entra o conceito de preenchimento.
### Preenchimento (Padding)
**Preenchimento (padding)** é o processo de adicionar bits extras (geralmente zeros) a um bloco de dados para que ele atinja um tamanho predefinido. Isso é feito para alinhar os dados com o tamanho esperado de um campo ou para preencher um bloco até uma quantidade específica de bits ou bytes.
- **Finalidade Principal:** Garantir que os dados preencham completamente uma estrutura de tamanho fixo, padronizando o formato e facilitando o processamento por dispositivos de rede.
- **Exemplo Prático (16 bits):**
	- Considere uma estrutura de transporte de 16 bits (como mostrado na imagem, representado por `-----------`).
	- Se você tem um dado, por exemplo, o valor hexadecimal `13h` (que em binário seria `0001 0011` - 8 bits), ele não preenche os 16 bits completos da estrutura.
	- Para "casar" os 8 bits de `13h` com a estrutura de 16 bits, adicionamos zeros à esquerda:
		- `0000 0000 0001 0011` (16 bits). Agora o dado `13h` está "preenchido" para se encaixar na estrutura de 16 bits.
- **Exemplo com Hexadecimal (4 Dígitos):**
	- Se a estrutura de 16 bits for representada por 4 dígitos hexadecimais (cada dígito hexadecimal representa 4 bits), um valor como `13h` seria preenchido para se tornar `0013h`.
### Importância dos "Zeros à Esquerda" e Ordenação de Bits
A posição onde os zeros são adicionados (à esquerda ou à direita) depende da **ordenação de bits** (bit ordering) ou da **ordenação de bytes** (byte ordering/endianness) que o sistema ou protocolo está utilizando.
- **MSB 0 (Most Significant Bit 0):** No sistema de ordenamento **MSB 0**, o bit mais significativo (o que tem o maior valor posicional) é numerado como 0, e os bits de menor valor são numerados progressivamente.
	- Nesse sistema, quando se fala em "zeros à esquerda", eles são colocados no lado de maior valor posicional, ou seja, à frente do número. No entanto, é importante notar que em sistemas de ordenamento MSB 0, os zeros de preenchimento que são semanticamente "à direita" (ou seja, completando a parte final da representação) para um _campo_ podem ser interpretados como "à direita" na representação visual.
	- A imagem faz uma observação importante: "No sistema de ordenamento msb 0 os zeros serão colocados à direita." Isso sugere que, para um dado específico que não preenche o campo, os bits _menos significativos_ do _campo_ são preenchidos com zeros, efetivamente estendendo o número para o lado direito da representação, ou seja, adicionando zeros que representam valores menores. **Este é um ponto crucial e será detalhado na aula "Ordenação de bits"**, que explicará como a numeração dos bits influencia a interpretação e o posicionamento do preenchimento.
### Aplicações de Padding em Redes:
- **Campos de Cabeçalho:** Muitos cabeçalhos de protocolos (IP, TCP, Ethernet, etc.) têm campos de tamanho fixo. Se um valor não preenche todo o campo, ele é preenchido com zeros.
- **Segmentos de Dados:** Em algumas situações, o tamanho dos segmentos de dados em um quadro pode precisar ser um múltiplo de um determinado número de bytes, e o padding é usado para alcançar esse tamanho.
- **Criptografia:** Algoritmos criptográficos frequentemente operam em blocos de dados de tamanho fixo. O padding é usado para garantir que a entrada para o algoritmo tenha o tamanho correto do bloco.
O preenchimento com zeros (padding) é uma técnica fundamental em redes e computação para garantir o alinhamento de dados e a compatibilidade com estruturas de tamanho fixo, embora a forma exata como os zeros são adicionados possa depender da convenção de ordenação de bits do protocolo em questão.