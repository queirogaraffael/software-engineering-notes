Este documento explora o uso do modificador **synchronized** para controlar a concorrência em Java. Aborda os diversos aspectos relacionados ao uso de sincronização no nível de método, de bloco, em contextos **static** e também discute as desvantagens e aplicações práticas na vida real. Além disso, há uma explicação detalhada sobre o uso de locks dedicados para otimizar o acesso concorrente ao código.
A ementa que orienta nosso estudo é:
- **SYNCHRONIZED**
- **---------------**
- **Concorrência**
- **Método**
- **Bloco**
- **Static**
- **Desvantagens**
- **Na vida real**
---
## 1. Introdução à Sincronização
Em ambientes multithread, problemas de concorrência podem levar à execução incorreta de tarefas simultâneas.
O uso do modificador **synchronized** permite controlar o acesso a determinados blocos de código ou métodos, garantindo que apenas uma thread execute a seção crítica por vez.
---
## 2. Sincronização em Métodos
Quando o método é declarado como _synchronized_, o objeto (ou a classe, no caso de métodos estáticos) atua como um lock. Assim, somente uma thread pode executar o método de cada vez.
### Exemplo: Synchronized_1
```java
public class Synchronized_1 {
  static int i = -1;
  public static void main(String[] args) {
    MeuRunnable runnable = new MeuRunnable();
    Thread t0 = new Thread(runnable);
    Thread t1 = new Thread(runnable);
    Thread t2 = new Thread(runnable);
    Thread t3 = new Thread(runnable);
    Thread t4 = new Thread(runnable);
    t0.start();
    t1.start();
    t2.start();
    t3.start();
    t4.start();
  }
  public static class MeuRunnable implements Runnable {
    @Override
    public synchronized void run() {
      i++;
      String name = Thread.currentThread().getName();
      System.out.println(name + ":" + i);
    }
  }
}
```
_Detalhes:_
- Ao declarar o método `run()` como _synchronized_, o lock é obtido sobre a instância de `MeuRunnable`.
- Isso garante que mesmo com múltiplas threads executando o mesmo objeto, o acesso à variável `i` ocorra de forma ordenada.
---
## 3. Sincronização em Bloco de Código
Utilizar blocos sincronizados permite definir regiões críticas específicas dentro de um método, oferecendo maior flexibilidade.
Em vez de sincronizar o método inteiro, sincronizamos apenas a parte que manipula dados compartilhados.
### Exemplo de Bloco Sincronizado
```java
public void run() {
  int j;
  synchronized (this) { // Apenas o incremento e a multiplicação são sincronizados
    i++;
    j = i * 2;
  }
  // Processamento fora da região crítica
  double jElevadoA100 = Math.pow(j, 100);
  double sqrt = Math.sqrt(jElevadoA100);
  System.out.println(sqrt);
}
```
_Detalhes:_
- O código dentro do bloco `synchronized (this)` é executado por apenas uma thread de cada vez.
- As operações pesadas (cálculos matemáticos) são realizadas fora do bloco, otimizando o desempenho.
---
## 4. Uso de Locks Dedicados
Uma abordagem avançada para controle de concorrência é o uso de objetos dedicados como locks, permitindo uma sincronização mais granular.
Em vez de sincronizar métodos inteiros ou utilizar o lock da instância (representado por `this`), podemos usar objetos específicos para sincronizar partes críticas do código.
### Vantagens dos Locks Dedicados
- **Granularidade:** Permite sincronizar apenas as partes do código que realmente necessitam de proteção, deixando outras partes executarem concorrentemente.
- **Evitar Bloqueios Desnecessários:** Ao usar locks diferentes para diferentes partes do código, reduz-se a chance de um bloqueio geral que prejudique a performance.
- **Flexibilidade:** É possível escolher quais recursos ou seções devem ser sincronizados independentemente, possibilitando um design mais modular e eficiente.
### Exemplo Comentado com Locks Dedicados
No código a seguir, observa-se a ideia de usar objetos de lock (por exemplo, `lock1` e `lock2`) para sincronizar partes diferentes do método:
```java
public void run() {
  // Exemplo utilizando locks dedicados (comentado para ilustração)
  // static Object lock1 = new Object();
  // static Object lock2 = new Object();
  // Primeira seção crítica
  // synchronized (lock1) {
  //   i++;
  //   System.out.println("Parte 1: " + i);
  // }
  // Segunda seção crítica
  // synchronized (lock2) {
  //   i++;
  //   System.out.println("Parte 2: " + i);
  // }
}
```
_Observação:_

> A ideia de usar objetos dedicados como locks (por exemplo, lock1 e lock2) é permitir que diferentes partes do código possam ser executadas concorrentemente, sem bloquear todo o método ou a instância inteira da classe.
Dessa forma, se duas seções do código não tiverem dependência direta e utilizarem locks diferentes, elas podem ser executadas em paralelo por diferentes threads, otimizando a concorrência e minimizando gargalos.
---
## 5. Sincronização com Bloco e Operações Pesadas
Em casos onde, após a seção crítica, há operações computacionais intensas (ex.: cálculos pesados), recomenda-se sincronizar somente o trecho que altera variáveis compartilhadas e realizar os cálculos fora da região sincronizada.
### Exemplo: Synchronized_2
```java
public class Synchronized_2 {
  private static int i = 0;
  public static void main(String[] args) {
    MeuRunnable runnable = new MeuRunnable();
    Thread t0 = new Thread(runnable);
    Thread t1 = new Thread(runnable);
    Thread t2 = new Thread(runnable);
    Thread t3 = new Thread(runnable);
    Thread t4 = new Thread(runnable);
    t0.start();
    t1.start();
    t2.start();
    t3.start();
    t4.start();
  }
public static class MeuRunnable implements Runnable {
    @Override
    public void run() {
        int j;
        // Seção crítica: acesso e modificação da variável compartilhada 'i'.
        // Como 'i' é static (compartilhada entre threads), precisa ser protegida por sincronização.
        // O uso de 'synchronized' aqui garante que o incremento de 'i' e o cálculo de 'j'
        // ocorram de forma atômica e segura.
        synchronized (this) {
            i++;
            j = i * 2;
        }
        // A partir daqui, só usamos variáveis locais à thread ('j', 'jElevadoA100', 'sqrt'),
        // sem acessar nenhum recurso compartilhado entre threads.
        // Portanto, essas operações são thread-safe por natureza e não precisam de sincronização.
        // Métodos como Math.pow e Math.sqrt são puros (não mantêm estado interno) e são seguros
        // para uso simultâneo por múltiplas threads.
        double jElevadoA100 = Math.pow(j, 100);
        double sqrt = Math.sqrt(jElevadoA100);
        System.out.println(sqrt);
    }
}
  }
}
```
_Detalhes:_
- Apenas a manipulação da variável compartilhada `i` é realizada dentro do bloco sincronizado.
- Os cálculos intensivos são efetuados fora desse bloco para liberar o lock o mais rápido possível.
---
## 6. Considerações Sobre Static, Desvantagens e Aplicações na Vida Real
### Static e Sincronização
- **Métodos estáticos sincronizados** utilizam o lock da classe, e não da instância. Dessa forma, todas as threads que invocarem métodos estáticos sincronizados competem pelo mesmo lock, mesmo que sejam instâncias diferentes.
### Desvantagens do Uso Excessivo de synchronized
- Pode causar gargalos de desempenho, especialmente se muitas threads ficarem bloqueadas esperando pela liberação do lock.
- Um uso inadequado ou exagerado pode levar a condições de deadlock (impasse entre threads) ou starvation (algumas threads nunca progridem).
- Sincronização global (por exemplo, sincronizar um método inteiro) pode ser ineficiente se apenas uma pequena parte do código realmente necessita de proteção.
### Aplicações Práticas na Vida Real
- **Sistemas Críticos:** Em sistemas financeiros, servidores web e controle de inventário, a sincronização correta é vital para evitar inconsistências e garantir a integridade dos dados.
- **Desempenho e Escalabilidade:** Em aplicações com alto volume de acessos concorrentes, o design apropriado de locks (utilizando blocos sincronizados e locks dedicados) pode melhorar a performance e a escalabilidade.
- **Organização de Códigos Concorrentes:** Dividir as áreas críticas em seções menores e usar diferentes locks torna o código mais modular e fácil de manter.
---
## Conclusão
O uso do **synchronized** em Java é uma ferramenta indispensável para controlar a concorrência, mas deve ser empregada com cuidado para evitar problemas de desempenho.
- **Métodos e blocos sincronizados:** Oferecem exclusão mútua, mas podem limitar a performance se usados de forma ampla.
- **Locks dedicados:** Permitem uma abordagem mais granular, possibilitando a execução concorrente de diferentes seções do código, desde que não existam dependências entre elas.
- **Considerações práticas:** É essencial conhecer as vantagens e desvantagens do uso de sincronização para projetar aplicações robustas e eficientes.
Com essa abordagem, você pode desenvolver soluções mais seguras e performáticas em ambientes multithread, utilizando o melhor dos mecanismos de sincronização do Java.