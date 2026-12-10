![[1. Engenharia de Software/attachments/ff75529d-ddcf-465a-b4aa-e956386ca291/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/aaf44b40-20e8-4855-9c1f-ff2dda2f64f0/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/0a9754a7-345e-4119-8369-6e5c0e4f262b/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/5ded9d8e-5bca-442a-9b2b-b0a31fa88503/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/a2a02ff4-1634-4a10-aaf6-bc74fb8c5ed5/Attachments/image.png|image.png]]
A **ordenação de bytes**, ou **endianness**, é uma convenção que define a ordem em que os bytes de um dado multibyte (como um número inteiro de 16, 32 ou 64 bits) são armazenados na memória de um computador ou transmitidos através de uma rede. Esta é uma consideração crucial para a interoperabilidade entre diferentes sistemas e arquiteturas.
### O Problema da Ambiguidade de Bytes
Assim como a ordenação de bits, a ordenação de bytes lida com como um valor maior que um byte é interpretado. Por exemplo, o número hexadecimal `0x12345678` é um valor de 4 bytes. Como esses 4 bytes (`12`, `34`, `56`, `78`) são organizados na memória ou enviados pelo fio? A resposta depende da endianness.
### Termos Chave:
- **Byte Mais Significativo (MSB - Most Significant Byte):** O byte que contém os bits de maior valor posicional em um dado multibyte.
- **Byte Menos Significativo (LSB - Least Significant Byte):** O byte que contém os bits de menor valor posicional em um dado multibyte.
### Convenções de Ordenação de Bytes:
Existem duas principais convenções de ordenação de bytes: Big-Endian e Little-Endian.
### 1. Big-Endian (Network Byte Order)
Em sistemas **Big-Endian**, o **byte mais significativo (MSB) é armazenado (ou transmitido) primeiro**, no endereço de memória mais baixo (ou no início da transmissão). A ordem dos bytes é do mais significativo para o menos significativo.
- **Lógica:** Similar à forma como lemos números na escrita humana (da esquerda para a direita, do dígito mais significativo para o menos significativo).
- Exemplo Visual:
    
	Para o valor 0x1668F16A (binário 00010110 01101000 11110001 01101010):
    
	- **Byte 0 (MSB):** `16` (00010110)
	- **Byte 1:** `68` (01101000)
	- **Byte 2:** `F1` (11110001)
	- **Byte 3 (LSB):** `6A` (01101010)
- **Uso:**
	- É a ordem de bytes **usada em redes** (daí o apelido "Network Byte Order"). Todos os protocolos na pilha TCP/IP (IP, TCP, UDP, etc.) utilizam a ordem Big-Endian para campos multibyte em seus cabeçalhos. Isso garante que dispositivos com diferentes arquiteturas (internamente Little-Endian ou Big-Endian) possam se comunicar e interpretar os dados corretamente.
	- Processadores PowerPC, Motorola 68k, e muitos outros processadores RISC tradicionalmente usam Big-Endian.
	- Sistemas de arquivos como JFS e HFS+.
### 2. Little-Endian
Em sistemas **Little-Endian**, o **byte menos significativo (LSB) é armazenado (ou transmitido) primeiro**, no endereço de memória mais baixo (ou no início da transmissão). A ordem dos bytes é do menos significativo para o mais significativo.
- **Lógica:** O oposto da leitura humana. Pode parecer contraintuitivo, mas é mais simples para algumas operações de hardware, como incremento de endereços.
- Exemplo Visual:
    
	Para o mesmo valor 0x1668F16A:
    
	- **Byte 0 (LSB):** `6A` (01101010)
	- **Byte 1:** `F1` (11110001)
	- **Byte 2:** `68` (01101000)
	- **Byte 3 (MSB):** `16` (00010110)
- **Uso:**
	- É a ordem de bytes **usada por processadores x86** (Intel e AMD), que dominam o mercado de PCs e servidores.
	- Sistemas de arquivos como NTFS.
### Comparativo Visual de Armazenamento/Transmissão:
Imagine que o número `0x1668F16A` precisa ser armazenado em 4 posições de memória ou transmitido em 4 "pacotes" sequenciais:
|   |   |   |
|---|---|---|
|**Posição/Ordem**|**Big-Endian (usado em redes)**|**Little-Endian (usado por processadores x86)**|
|**0** (Primeiro)|`16` (MSB)|`6A` (LSB)|
|**1**|`68`|`F1`|
|**2**|`F1`|`68`|
|**3** (Último)|`6A` (LSB)|`16` (MSB)|
### A Importância da Endianness em Redes:
A diferença na ordenação de bytes é uma causa comum de bugs de interoperabilidade em redes. Se um sistema Little-Endian envia um valor para um sistema Big-Endian sem conversão, os bytes serão interpretados na ordem errada, resultando em um valor completamente diferente.
- **Network Byte Order (Big-Endian):** Para garantir que todos os dispositivos em uma rede interpretem os dados da mesma forma, a ordem Big-Endian foi padronizada para a maioria dos protocolos de rede. Isso significa que, antes de enviar dados pela rede, um sistema Little-Endian precisa converter seus dados para Big-Endian, e vice-versa ao receber.
- **Funções de Conversão:** Linguagens de programação e bibliotecas de rede fornecem funções específicas (como `htons`, `htonl` para "host to network short/long" e `ntohs`, `ntohl` para "network to host short/long") para auxiliar nessa conversão, garantindo que os dados sejam corretamente ordenados antes e depois da transmissão.
Compreender a ordenação de bytes é essencial para qualquer pessoa que trabalhe com programação de rede, análise de protocolos ou desenvolvimento de sistemas embarcados, pois ela dita como os dados são serializados e deserializados em diferentes plataformas.