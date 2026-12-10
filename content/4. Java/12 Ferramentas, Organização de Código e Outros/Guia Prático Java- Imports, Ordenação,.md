### 1. Imports e Configurações Iniciais
---
**Imports básicos:**
```sql
import java.util.ArrayList;
import java.util.Collections;
import java.util.Arrays;
import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;
import java.util.*;
```
### 2. Ordenação (Sorts)
---
### Ordenação de Listas e Arrays
- Ordenar uma lista em ordem natural:
    
	```java
	Collections.sort(pares);
	```
    
- Ordenar uma lista em ordem reversa:
    
	```java
	Collections.sort(impares, Collections.reverseOrder());
	Collections.sort(lista, Collections.reverseOrder());
	```
    
- Ordenação customizada de objetos (exemplo com pessoas pela idade):
    
	```sql
	Collections.sort(pessoas, Comparator.comparingInt(p -> p.idade));
	```
    
### Ordenação de Arrays de Strings por Comprimento
- **Função que ordena strings pelo comprimento** (do maior para o menor):Java
    
	```sql
	public static String ordenaStrings(String[] frase){
	    Arrays.sort(frase, Comparator.comparingInt(String::length).reversed());
	    return String.join(" ", frase);
	}
	```
    
### 3. Manipulação de Strings
---
### Métodos e Operações
- Substring:
    
	```sql
	substring(dentro, fora)
	```
    
- **Juntar um array de strings em uma única frase:**Java
    
	```sql
	String[] palavras = {"Olá", "mundo"};
	String frase = String.join(" ", palavras);
	System.out.println(frase);
	```
    
- **Dividindo uma string:**Java
    
	```sql
	// Segunda linha
	String[] palavras = entrada.split("\\W+");
	```
    
	- **Passo a passo:**
		- `split("\W+")`: Quebra a string em palavras usando qualquer coisa que não seja letra ou número como separador. `\W` representa qualquer caractere que não seja letra, número ou `_`. O `+` indica "um ou mais".
- **Extraindo substrings:**Java
    
	- `substring(int beginIndex)` e `substring(int beginIndex, int endIndex)`
	- O `endIndex` é exclusivo.
    
	```sql
	String texto = "Programação Java";
	String parte1 = texto.substring(0, 6); // "Progra"
	String parte2 = texto.substring(12); // "Java"
	
	System.out.println(parte1);
	System.out.println(parte2);
	```
    
- **Iterando sobre uma string de trás para frente:**Java
    
	```sql
	String palavra = "ola";
	for (int i = palavra.length() - 1; i >= 0; i--) {
	    System.out.println(palavra.charAt(i));
	}
	```
    
### 4. Conversões e Constantes
---
- Conversão de String para inteiro e manipulação:
    
	```sql
	hora = String.valueOf(Integer.parseInt(hora) + 12);
	```
    
- Constantes inteiras:
    
	```sql
	Integer.MAX_VALUE;
	Integer.MIN_VALUE;
	```
    
- Conversão de tipo Float:
    
	```sql
	Float proporcao = (float) quantidade / arr.size();
	```
    
- **Conversão de tempo de 12 para 24 horas:**Java
    
	```sql
	import java.time.LocalTime;
	import java.time.format.DateTimeFormatter;
	
	public class TimeConversion {
	    public static String timerConverter(String s) {
	        String timeString = s.substring(0, 8) + " " + s.substring(8);
	        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("hh:mm:ss a");
	        LocalTime time = LocalTime.parse(timeString, formatter);
	        return time.toString();
	    }
	    public static void main(String[] args) {
	        System.out.println(timerConverter("07:05:45PM"));
	    }
	}
	```
    
### 5. Operações Matemáticas
---
- Valor absoluto da diferença entre duas somas (exemplo, diagonais de uma matriz):
    
	```sql
	Math.abs(somaDiagonal1 - somaDiagonal2);
	```
    
### 6. Estruturas de Dados: Listas e Arrays
---
### Criação e Manipulação
- **Criando listas com valores padrão:**Java
    
	```sql
	List<Integer> quantidades = new ArrayList<>(Arrays.asList(0,0,0));
	// ou
	List<Integer> quantidades = Arrays.asList(0,0,0); // Note: lista imutável
	```
    
- Ordenando os valores coletados:
```sql
valores.sort(Integer::compareTo);
```
- **Construindo uma nova lista ligada com os valores ordenados:**Java
    
	```sql
	ListNode resultado = new ListNode();
	ListNode nodeAtual = resultado;
	for (int valor : valores) {
	    nodeAtual.next = new ListNode(valor);
	    nodeAtual = nodeAtual.next;
	}
	```
    
      
    
- **Frequência de um elemento em uma lista:**Java
    
	```sql
	// Conta quantas vezes o número 2 aparece
	int freq = Collections.frequency(lista, 2);
	System.out.println(freq); // saída: 3
	```
    
- **Encontrando o valor máximo em uma lista:**Java
    
	```sql
	int maior = Collections.max(lista);
	System.out.println(maior); // saída: 9
	```
    
- **Iterando sobre um** `**Map**`**:**Java
    
	```sql
	for (Map.Entry<String, Integer> entry : map.entrySet()) {
	    String chave = entry.getKey();
	    Integer valor = entry.getValue();
	    System.out.println(chave + " => " + valor);
	}
	```
    
- Incrementando a frequência de um valor em um Map:
    
	```sql
	frequencias.put(valor, frequencias.getOrDefault(valor, 0) + 1);
	```
    
### 7. Algoritmos e Estruturas de Controle
---
### Remoção de Elementos/Duplicatas
- **Removendo elementos de um array:**Java
    
	```sql
	for (int i = 0; i < nums.length; i++) {
	    if (nums[i] != val) {
	        nums[k] = nums[i];
	        k++;
	    }
	}
	```
    
- **Removendo duplicatas em array** (usando índice auxiliar):
    
	```sql
	for (int i = 1; i < nums.length; i++) {
	    if (nums[i] != nums[k]) {
	        k++;
	        nums[k] = nums[i];
	    }
	}
	```
    
### Estruturas de Repetição e Condicionais
- **Exemplo de condição envolvendo operações aritméticas e módulo:**Java
    
	```sql
	if ((v1 > v2) && (x2 - x1) % (v1 - v2) == 0) {
	    // lógica
	}
	```
    
- **Laço para processar uma string** (exemplo com algarismos romanos):Java
    
	```sql
	for (int i = s.length() - 1; i >= 0; i--) {
	    int valorAtual = romanNumerals.get(s.charAt(i));
	    // processamento...
	}
	```
    
- **Leitura contínua de expressões com** `**Scanner**`**:**Java
    
	```sql
	while (scanner.hasNext()) {
	    String expressao = scanner.nextLine();
	    System.out.println(avaliaExpressao(expressao));
	}
	```
    
### 8. Métodos Específicos e Lógica de Funções
---
### Inversão de Números
- **Exemplo de função que inverte um número utilizando** `**StringBuilder**`**:**Java
    
	```sql
	public int reverse(int x) {
	    StringBuilder sb = new StringBuilder();
	    sb.append(Math.abs(x)).reverse();
	    try {
	        int reversed = Integer.parseInt(sb.toString());
	        return x < 0 ? -reversed : reversed;
	    } catch (NumberFormatException e) {
	        return 0;
	    }
	}
	```
    
- Outra abordagem para inverter um número utilizando Long:
    
	```sql
	Long numeroInvertido = Long.parseLong(new StringBuilder(String.valueOf(x)).reverse().toString());
	```
    
### Operação de Soma (Exemplo de janela deslizante)
- Atualização da soma em um laço:
    
	```sql
	somaAtual += s.get(i) - s.get(i - m);
	```
    
- **Divisão de subarray** (problema HackerRank):Java
    
	```sql
	public class SubarrayDivision {
	    public static int birthday(List<Integer> s, int d, int m) {
	        int contador = 0;
	        int somaAtual = 0;
	        for (int i = 0; i < m; i++) {
	            somaAtual += s.get(i);
	        }
	        if (somaAtual == d) {
	            contador += 1;
	        }
	        for (int i = m; i < s.size(); i++) {
	            somaAtual += s.get(i) - s.get(i - m);
	            if (somaAtual == d) {
	                contador += 1;
	            }
	        }
	        return contador;
	    }
	}
	```
    
### Encontrando o prefixo comum mais longo
- **Solução para o LeetCode 14:**Java
    
	```sql
	public class LongestCommonPrefix_14 {
	    class Solution {
	        public String longestCommonPrefix(String[] strs) {
	            if (strs.length == 0 || strs == null) {
	                return "";
	            }
	            String prefixo = strs[0];
	            for (int i = 1; i < strs.length; i++) {
	                while (!strs[i].startsWith(prefixo)) {
	                    prefixo = prefixo.substring(0, prefixo.length() - 1);
	                    if (prefixo.isEmpty()) {
	                        return "";
	                    }
	                }
	            }
	            return prefixo;
	        }
	    }
	}
	```
    
### 9. Outros Detalhes
---
- Exemplo de formatação com printf:
    
	```sql
	System.out.printf("%s, %s, %s", 1, 2, 3);
	```