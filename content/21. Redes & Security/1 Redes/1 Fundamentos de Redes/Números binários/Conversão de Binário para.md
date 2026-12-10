Enquanto a conversão de decimal para binário nos ajuda a entender como os computadores representam números, a **conversão de binário para decimal** é essencial para interpretarmos os dados binários que os sistemas digitais processam. Esta conversão é, na verdade, mais direta e intuitiva do que o processo inverso.
### O Princípio da Conversão
A conversão de binário para decimal baseia-se no conceito de **valor posicional**. Em um número binário, cada dígito (bit) tem um peso que é uma potência de 2, dependendo de sua posição.
- Começando da direita para a esquerda (do bit menos significativo para o mais significativo), o primeiro bit tem um peso de 20 (ou 1), o segundo bit tem um peso de 21 (ou 2), o terceiro de 22 (ou 4), e assim por diante.
- Para converter, basta multiplicar cada bit binário pelo seu peso posicional correspondente e somar todos os resultados.
### Passos para a Conversão:
1. **Identificar os Pesos:** Escreva o número binário e, acima de cada bit, anote a potência de 2 correspondente à sua posição, começando com 20 na posição mais à direita.
2. **Multiplicar e Somar:** Para cada bit que for '1', adicione o valor da sua potência de 2 correspondente à soma total. Para cada bit que for '0', o resultado da multiplicação será zero, então ele não contribuirá para a soma.
3. **Resultado Final:** A soma total é o valor decimal equivalente.
### Exemplo: Converter 1001111 (Binário) para Decimal
Vamos usar o número binário que obtivemos na conversão anterior, **1001111**, e convertê-lo de volta para decimal.
1. **Escrever o número binário e seus pesos:**
    
	| Bit Posição: | 6 | 5 | 4 | 3 | 2 | 1 | 0 |
    
	| :----------- | :------- | :------- | :------- | :------- | :------- | :------- | :------- |
    
	| Valor Binário: | 1 | 0 | 0 | 1 | 1 | 1 | 1 |
    
	| Peso (2n): | 26 | 25 | 24 | 23 | 22 | 21 | 20 |
    
	| Valor Decimal do Peso: | 64 | 32 | 16 | 8 | 4 | 2 | 1 |
    
2. **Multiplicar cada bit pelo seu peso e somar:**
    
	- Bit na posição 6 (valor 1): 1×64=64
	- Bit na posição 5 (valor 0): 0×32=0
	- Bit na posição 4 (valor 0): 0×16=0
	- Bit na posição 3 (valor 1): 1×8=8
	- Bit na posição 2 (valor 1): 1×4=4
	- Bit na posição 1 (valor 1): 1×2=2
	- Bit na posição 0 (valor 1): 1×1=1
    
	**Soma Total:** 64+0+0+8+4+2+1=79
    
Portanto, o número binário **1001111** é igual a **79** em decimal.
### Considerações Adicionais
- **Bits Zero:** Os bits que são '0' contribuem com zero para a soma, mas são cruciais para manter o valor posicional dos outros bits.
- **Aplicações Práticas:** Essa conversão é fundamental para entender:
	- **Endereçamento IP:** A interpretação de endereços IP binários.
	- **Máscaras de Sub-rede:** O funcionamento das máscaras de sub-rede.
	- **Flags de Protocolos:** A leitura de bits de controle (flags) em cabeçalhos de pacotes.
	- **Valores em Registradores:** Entender o que um valor binário em um registrador de hardware representa.
Dominar a conversão entre binário e decimal (e também hexadecimal) é um pilar para a compreensão profunda de como os dados são manipulados e transmitidos em qualquer sistema digital.