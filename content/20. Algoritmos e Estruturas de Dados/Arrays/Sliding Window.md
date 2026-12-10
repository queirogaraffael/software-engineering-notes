### **O que é a Técnica Sliding Window?**
Imagine que você tem uma fileira de caixas (elementos de um array/lista) e quer analisar um grupo específico de caixas de cada vez, sem precisar verificar todas as possíveis combinações. A técnica consiste em criar uma "janela" virtual que desliza sobre os dados, permitindo analisar subconjuntos contíguos de forma eficiente.
![[1. Engenharia de Software/attachments/d1ef61c6-481c-4704-878a-7317dce6352f/Attachments/sliding-window-1.webp]]
### **Para que Serve?**
- **Problemas de Subarray/Substring:** Encontrar o maior/menor subarray, soma máxima, caracteres únicos, etc.
- **Eficiência:** Reduz a complexidade de tempo de algoritmos (ex: de O(n²) para O(n)).
### **Tipos de Janelas:**
1. **Janela Fixa:** Tamanho fixo (ex: subarrays de tamanho 3).
2. **Janela Dinâmica:** Tamanho varia conforme as condições (ex: maior substring sem caracteres repetidos).
### **Exemplo 1: Soma Máxima de Subarray de Tamanho Fixo (k)**
**Objetivo:** Encontrar a maior soma de subarray com **3 elementos** em um array.
```java
public class SlidingWindow {
    public static void main(String[] args) {
        int[] array = {2, 1, 5, 1, 3, 2};
        int k = 3; // Tamanho fixo da janela
        int maxSoma = 0;
        int somaAtual = 0;
        // Inicializa a janela nos primeiros 'k' elementos
        for (int i = 0; i < k; i++) {
            somaAtual += array[i];
        }
        maxSoma = somaAtual;
        // Desliza a janela para a direita
        for (int i = k; i < array.length; i++) {
            somaAtual += array[i] - array[i - k]; // Adiciona próximo elemento e remove o mais à esquerda(primeiro 2, depois 1, depois 5...)
            maxSoma = Math.max(maxSoma, somaAtual);
        }
        System.out.println("Soma máxima: " + maxSoma); // Saída: 9 (5+1+3)
    }
}
```
### **Exemplo 2: Maior Substring Sem Repetição (Janela Dinâmica)**
**Objetivo:** Encontrar o tamanho da maior substring sem caracteres repetidos.
```java
import java.util.HashSet;
public class SlidingWindowDinamica {
    public static void main(String[] args) {
        String s = "abcabcbb";
        HashSet<Character> chars = new HashSet<>();
        int maxTamanho = 0;
        int inicio = 0; // Início da janela
        for (int fim = 0; fim < s.length(); fim++) {
            char c = s.charAt(fim);
            // Remove caracteres do início até não haver repetição
            while (chars.contains(c)) {
                chars.remove(s.charAt(inicio));
                inicio++;
            }
            chars.add(c);
            maxTamanho = Math.max(maxTamanho, fim - inicio + 1);
        }
        System.out.println("Tamanho máximo: " + maxTamanho); // Saída: 3 ("abc")
    }
}
```
### **Como Funciona?**
1. **Janela Fixa:**
	- Mantém o tamanho constante.
	- A cada passo, adiciona o próximo elemento e remove o mais antigo.
	- Exemplo: Cálculo de médias móveis.
2. **Janela Dinâmica:**
	- Ajusta o início (`inicio`) conforme as condições.
	- Usa estruturas como `HashSet` ou `HashMap` para rastrear elementos.
	- Exemplo: Substrings sem caracteres repetidos.
### **Pontos-Chave:**
- **Dois Ponteiros:** `inicio` e `fim` definem os limites da janela.
- **Eficiência:** Processa cada elemento no máximo duas vezes (O(n)).
- **Uso Ideal:** Problemas com subarrays/substrings contíguos.
  
## Questões:
### LeetCode:
- 1 - https://leetcode.com/problems/longest-substring-without-repeating-characters/
- 2 -
### HackerRank:
- 1 -