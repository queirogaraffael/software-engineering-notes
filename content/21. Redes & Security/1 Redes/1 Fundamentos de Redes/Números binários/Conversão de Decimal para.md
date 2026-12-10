  
A conversão de números da base decimal (que usamos no dia a dia) para a base binária (a linguagem dos computadores) é uma habilidade fundamental no estudo de redes e computação. Existem vários métodos para realizar essa conversão, e um dos mais intuitivos envolve a utilização das potências de 2.
### O Método das Potências de 2 (ou Divisões Sucessivas)
Este método baseia-se em encontrar quais potências de 2 (e em que quantidade) compõem o número decimal.
### Passos para a Conversão:
1. **Listar as Potências de 2:** Comece listando as potências de 2 (20,21,22, etc.) e seus respectivos valores (1,2,4,8,16,32,64,128,…) em ordem decrescente, até encontrar uma potência que seja igual ou ligeiramente maior que o número decimal a ser convertido.
2. **Encontrar a Maior Potência que Cabe:** Começando da maior potência de 2 que seja menor ou igual ao número decimal, verifique se ela "cabe" no número.
3. **Subtrair e Registrar:** Se a potência de 2 "couber" (ou seja, for menor ou igual ao número restante), subtraia essa potência do número decimal e anote um `1` na posição correspondente a essa potência no seu resultado binário.
4. **Avançar para a Próxima Potência:** Prossiga para a próxima potência de 2 (a que é metade da anterior). Se ela couber no número restante (agora menor), repita o passo 3. Se não couber, anote um `0` na posição correspondente a essa potência e continue para a próxima.
5. **Repetir:** Repita os passos 3 e 4 até que o número decimal restante seja zero e você tenha chegado à potência 20 (que é 1).
### Exemplo: Converter 79 para Binário
Vamos converter o número decimal 79 para binário usando o método das potências de 2, conforme ilustrado na imagem.
1. **Listar Potências de 2:**
	- ... 128,64,32,16,8,4,2,1
2. **Começando com 79:**
	- **64:** A maior potência de 2 menor ou igual a 79 é 64.
		- 79−64=15
		- Resultado Binário Parcial: **1** (na posição do 64)  
			(No diagrama, isso é o `1` na caixa do 64)
	- **32:** 32 não cabe em 15.
		- Resultado Binário Parcial: **0** (na posição do 32)  
			(No diagrama, isso é o `0` na caixa do 32)
	- **16:** 16 não cabe em 15.
		- Resultado Binário Parcial: **0** (na posição do 16)  
			(No diagrama, isso é o `0` na caixa do 16)
	- **8:** 8 cabe em 15.
		- 15−8=7
		- Resultado Binário Parcial: **1** (na posição do 8)  
			(No diagrama, isso é o `1` na caixa do 8)
	- **4:** 4 cabe em 7.
		- 7−4=3
		- Resultado Binário Parcial: **1** (na posição do 4)  
			(No diagrama, isso é o `1` na caixa do 4)
	- **2:** 2 cabe em 3.
		- 3−2=1
		- Resultado Binário Parcial: **1** (na posição do 2)  
			(No diagrama, isso é o `1` na caixa do 2)
	- **1:** 1 cabe em 1.
		- 1−1=0
		- Resultado Binário Final: **1** (na posição do 1)  
			(No diagrama, isso é o `1` na caixa do 1)
3. Montando o Número Binário:
    
	Juntando os 1s e 0s das posições (da maior potência para a menor):
    
	1001111
    
Portanto, **79 em decimal é igual a 1001111 em binário.**
### Outro Método: Divisões Sucessivas por 2
Um método alternativo e igualmente válido é o das divisões sucessivas por 2.
1. Divida o número decimal por 2.
2. Anote o resto (que será 0 ou 1).
3. Continue dividindo o quociente por 2 e anotando o resto.
4. Repita até que o quociente seja 0.
5. O número binário é formado pelos restos, lidos de baixo para cima.
**Exemplo: 79 para Binário usando Divisões Sucessivas**
- 79÷2=39 Resto: **1**
- 39÷2=19 Resto: **1**
- 19÷2=9 Resto: **1**
- 9÷2=4 Resto: **1**
- 4÷2=2 Resto: **0**
- 2÷2=1 Resto: **0**
- 1÷2=0 Resto: **1**
Lendo os restos de baixo para cima: **1001111**
Ambos os métodos produzem o mesmo resultado e são cruciais para entender como os computadores representam e processam informações.
---
Espero que este documento seja muito útil para sua página no Notion!