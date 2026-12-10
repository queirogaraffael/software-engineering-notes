A técnica **Two Pointer** é uma abordagem eficiente para resolver problemas envolvendo **arrays** ou **listas ordenadas**, usando dois ponteiros (índices) que percorrem a estrutura de forma otimizada.
## **Quando Usar?**
- Encontrar **pares** em um array (ex: soma de dois números igual a um valor).
- Remover **duplicatas** em uma lista ordenada.
- Verificar **palíndromos**.
- Problemas de **junção/merge** de arrays.
---
## **Tipos de Two Pointer em Java**
### **1. Dois Ponteiros em Extremidades Diferentes**
- Um ponteiro começa no **início** (`left`) e outro no **fim** (`right`).
- Eles se movem em direção ao centro.
**Exemplo:** Encontrar dois números em um array ordenado que somam um valor alvo (`target`).
```java
public int[] twoSum(int[] nums, int target) {
    int left = 0;                  // Ponteiro esquerdo (início)
    int right = nums.length - 1;    // Ponteiro direito (fim)
    while (left < right) {
        int currentSum = nums[left] + nums[right];
        if (currentSum == target) {
            return new int[]{nums[left], nums[right]};  // Par encontrado!
        } else if (currentSum < target) {
            left++;  // Aumenta a soma movendo o ponteiro da esquerda
        } else {
            right--; // Diminui a soma movendo o ponteiro da direita
        }
    }
    return new int[]{};  // Nenhum par encontrado
}
```
### **2. Dois Ponteiros no Mesmo Sentido (Fast & Slow)**
- Um ponteiro (**lento**) e outro (**rápido**) percorrem o array.
- Útil para remover duplicatas ou detectar ciclos.
**Exemplo:** Remover duplicatas em um array ordenado.
```java
public int removeDuplicates(int[] nums) {
    if (nums.length == 0) return 0;
    int slow = 0;  // Ponteiro lento (guarda a posição única)
    for (int fast = 1; fast < nums.length; fast++) {
        if (nums[fast] != nums[slow]) {
            slow++;
            nums[slow] = nums[fast];  // Armazena o valor único
        }
    }
    return slow + 1;  // Tamanho do array sem duplicatas
}
```
---
## **Vantagens da Técnica Two Pointer**
- **Eficiência:** Muitos problemas são resolvidos em **O(n)** (tempo linear).
- **Redução de complexidade:** Evita loops aninhados (que seriam **O(n²)**).
- **Simplicidade:** Código mais limpo e fácil de entender.
---
### **Exemplo Prático: Verificar Palíndromo**
```java
public boolean isPalindrome(String s) {
    int left = 0;
    int right = s.length() - 1;
    while (left < right) {
        // Ignora caracteres não alfanuméricos
        while (left < right && !Character.isLetterOrDigit(s.charAt(left))) {
            left++;
        }
        while (left < right && !Character.isLetterOrDigit(s.charAt(right))) {
            right--;
        }
        // Compara os caracteres (ignorando maiúsculas/minúsculas)
        if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
            return false;
        }
        left++;
        right--;
    }
    return true;
}
```
---
## **Conclusão**
A técnica **Two Pointer** é **poderosa** para resolver problemas de arrays/listas de forma **eficiente**. Pratique com exemplos como:
- Soma de dois números (`Two Sum`).
- Remoção de duplicatas.
- Verificação de palíndromos.
Quanto mais você treinar, mais natural será aplicar essa técnica!