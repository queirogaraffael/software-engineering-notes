O Garbage Collector (GC) é uma das características mais poderosas e importantes da Java Virtual Machine (JVM). Ele é responsável por gerenciar a memória de uma aplicação Java, liberando automaticamente o espaço ocupado por objetos que não são mais necessários. Em linguagens como C e C++, o gerenciamento de memória é uma tarefa manual do desenvolvedor, o que pode levar a vazamentos de memória e outros erros difíceis de depurar. O GC em Java elimina essa preocupação, permitindo que os desenvolvedores se concentrem na lógica de negócio de suas aplicações.
## Como o Garbage Collector Funciona?
O processo de GC pode ser dividido em duas etapas principais: **marcação** e **coleta**.
### Marcação (Marking)
Nesta etapa, o GC percorre a memória a partir de um conjunto de **"raízes" (GC Roots)**. As raízes são referências que o GC sabe que estão em uso e, portanto, não podem ser coletadas. Exemplos de raízes incluem:
- Variáveis locais em métodos em execução.
- Parâmetros de métodos.
- Referências de classes carregadas.
- Threads ativas.
A partir dessas raízes, o GC segue todas as referências para outros objetos, marcando cada objeto que é "alcançável". Se um objeto não pode ser alcançado por nenhuma das raízes, ele é considerado "não alcançável" e, portanto, elegível para coleta.
### Coleta (Sweeping)
Após a fase de marcação, o GC remove os objetos que foram identificados como não alcançáveis, liberando o espaço que eles ocupavam na memória.
---
## O Conceito de Geração (Generational Garbage Collection)
A maioria dos GCs modernos em Java utiliza uma abordagem chamada **Coleta de Lixo Geracional**. A ideia é que a maioria dos objetos tem uma vida útil curta. Portanto, em vez de inspecionar a memória inteira a cada ciclo, a JVM divide a memória em diferentes "gerações" ou "espaços".
- **Espaço Jovem (Young Generation):** É onde os novos objetos são criados. A maioria dos objetos é coletada rapidamente nesse espaço. Ele é composto por:
	- **Eden Space:** Onde os objetos são alocados inicialmente.
	- **Survivor Spaces (S0 e S1):** Objetos que sobrevivem a um ciclo de GC no Eden são movidos para um dos espaços de sobrevivência. Eles são alternados em cada ciclo.
- **Espaço Antigo (Old Generation ou Tenured Generation):** Objetos que sobrevivem a vários ciclos de GC no Espaço Jovem são promovidos para o Espaço Antigo. A coleta de lixo neste espaço é menos frequente, mas mais demorada.
- **Espaço PermGen ou Metaspace:** Em versões mais antigas do Java, o PermGen armazenava metadados de classes. A partir do Java 8, ele foi substituído pelo Metaspace, que é mais dinâmico e pode crescer com a necessidade, usando a memória nativa do sistema operacional.
---
## Tipos de Garbage Collectors
Existem vários algoritmos de GC, cada um com suas próprias características de desempenho. A escolha do GC pode ser crucial para o desempenho de uma aplicação. Alguns dos mais comuns incluem:
- **Serial GC:** Simples, para aplicações de cliente e máquinas com um único processador. Ele "pausa" a aplicação por completo (conhecido como "Stop-the-World") para fazer a coleta de lixo.
- **Parallel GC (Throughput GC):** Padrão em muitas JVMs. Utiliza múltiplos threads para a coleta de lixo no Espaço Jovem, o que o torna mais rápido. Ainda assim, ele causa pausas "Stop-the-World", mas são mais curtas.
- **CMS (Concurrent Mark Sweep) GC:** Projetado para minimizar as pausas "Stop-the-World", especialmente para a coleta no Espaço Antigo. Ele tenta fazer a maior parte do trabalho de coleta de forma concorrente, ou seja, enquanto a aplicação continua a rodar.
- **G1 (Garbage-First) GC:** O G1 foi introduzido para substituir o CMS. Ele divide a memória em várias regiões e prioriza a coleta das regiões com mais "lixo", daí o nome "Garbage-First". Ele também foi projetado para ser mais previsível e limitar o tempo das pausas.
- **ZGC e Shenandoah:** Coletores de lixo mais recentes, de baixa latência e projetados para aplicações que precisam de pausas extremamente curtas, mesmo com grandes heaps de memória (centenas de gigabytes ou mais).
---
## Otimizando o Garbage Collector
Embora o GC seja automático, ele pode ser ajustado para melhorar o desempenho. Isso geralmente é feito através de parâmetros de linha de comando da JVM.
- `Xms<size>`: Define o tamanho inicial do heap de memória.
- `Xmx<size>`: Define o tamanho máximo do heap de memória.
- `XX:+UseG1GC`: Habilita o Garbage Collector G1.
A otimização avançada do GC geralmente envolve monitorar o comportamento da aplicação e ajustar os parâmetros do GC para atingir os objetivos de desempenho, como reduzir a latência ou aumentar a taxa de transferência.
---
## Exemplo Prático: Objetos Elegíveis para Coleta
Para entender melhor como o GC funciona, vamos ver alguns exemplos de código Java. O GC determina se um objeto pode ser coletado se ele não for mais alcançável por nenhuma referência ativa.
### Exemplo 1: Objeto Elegível para Coleta
Considere o seguinte código:
```jsx
public class ColetaExemplo {
    public static void main(String[] args) {
        String texto = "Olá, mundo!"; // Objeto 1: "Olá, mundo!"
        texto = null; // A referência 'texto' não aponta mais para o Objeto 1.
        // Neste ponto, o objeto "Olá, mundo!" não é mais acessível e se torna elegível para a coleta de lixo.
        System.out.println("O objeto 'Olá, mundo!' não tem mais referências ativas.");
        // O GC pode, a qualquer momento, decidir remover este objeto.
    }
}
```
Neste exemplo, a variável `texto` é a única referência para a String "Olá, mundo!". Quando a linha `texto = null;` é executada, a referência é removida. O objeto String não tem mais nenhuma variável apontando para ele, tornando-o elegível para a coleta de lixo.
### Exemplo 2: Referências Cruzadas e Acessibilidade
Vamos ver um caso um pouco mais complexo:
```jsx
class Pessoa {
    String nome;
    Pessoa parceiro;
    public Pessoa(String nome) {
        this.nome = nome;
    }
}
public class ColetaReferencias {
    public static void main(String[] args) {
        Pessoa joao = new Pessoa("João");
        Pessoa maria = new Pessoa("Maria");
        joao.parceiro = maria;
        maria.parceiro = joao;
        // As referências 'joao' e 'maria' são removidas.
        joao = null;
        maria = null;
        
        // Embora 'joao' e 'maria' apontem um para o outro, eles não são mais acessíveis
        // a partir das "raízes" da aplicação (neste caso, o método main).
        // Portanto, ambos os objetos (João e Maria) são elegíveis para a coleta de lixo.
    }
}
```
Aqui, `joao` e `maria` fazem referência um ao outro. No entanto, quando as variáveis `joao` e `maria` são setadas para `null`, as referências a partir do `main` são perdidas. O Garbage Collector é inteligente o suficiente para identificar que, apesar de `joao.parceiro` e `maria.parceiro` ainda existirem, eles não podem ser alcançados de nenhuma "raiz" ativa, e ambos os objetos se tornam elegíveis para a coleta de lixo.
---
## O Método finalize()
Em versões mais antigas do Java, era possível usar o método `finalize()` para executar um código de "limpeza" antes que um objeto fosse destruído pelo GC. No entanto, o seu uso é altamente desaconselhado e o método foi descontinuado no Java 9.
Problemas do `finalize()`:
- **Não Garantido:** O GC não garante quando (ou se) `finalize()` será chamado. A chamada depende do algoritmo do coletor e da carga da JVM.
- **Performance:** A execução de `finalize()` pode impactar negativamente a performance do GC.
- **Imprevisível:** O tempo de execução de `finalize()` é imprevisível, o que pode causar atrasos.
O uso de `try-with-resources` com classes que implementam a interface `AutoCloseable` é a maneira moderna e recomendada de gerenciar recursos externos (como arquivos e conexões de banco de dados), garantindo que eles sejam fechados de forma determinística.
### Exemplo de AutoCloseable
```jsx
import java.io.FileWriter;
import java.io.IOException;
public class RecursoExemplo {
    public static void main(String[] args) {
        // O FileWriter é automaticamente fechado, mesmo que ocorra uma exceção.
        try (FileWriter escritor = new FileWriter("exemplo.txt")) {
            escritor.write("Este é um texto de exemplo.");
        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```
Esses exemplos mostram como o Garbage Collector em Java simplifica o gerenciamento de memória, permitindo que o desenvolvedor se concentre em construir a lógica da aplicação, em vez de se preocupar com a alocação e liberação manual de memória.