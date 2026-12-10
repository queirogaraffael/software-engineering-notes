## AtomicInteger, AtomicBoolean e AtomicReference
Este documento apresenta as classes atômicas disponibilizadas no pacote `java.util.concurrent.atomic`, fundamentais para operações de leitura-modificação-escrita de forma thread-safe sem a necessidade de sincronização explícita. A seguir, discutimos as principais classes:
- **AtomicInteger:** Para operações atômicas com inteiros.
- **AtomicBoolean:** Para operações atômicas com valores booleanos.
- **AtomicReference:** Para manipulação atômica de referências a objetos.
---
## 1. Introdução às Classes Atômicas
Em ambientes concorrentes, as classes atômicas fornecem operações que garantem a consistência de dados sem o overhead dos blocos `synchronized`. São ideais para casos onde é necessário incrementar, atualizar ou comparar valores de forma thread-safe.
**Principais características:**
- **Operações Atômicas:** Executam alterações de forma indivisível, evitando condições de corrida.
- **Desempenho:** Geralmente oferecem performance superior em comparação com a sincronização manual.
- **Leveza:** Elimina a necessidade de locks explícitos para operações simples.
---
## 2. Exemplos de Uso
A seguir, apresenta-se um exemplo de código que utiliza as classes atômicas. No exemplo, podemos observar o uso comentado de **AtomicInteger** e **AtomicBoolean**, e a utilização ativa de **AtomicReference**:
```java
import java.util.concurrent.atomic.AtomicReference;
public class ClassesAtomicas {
  // Exemplos comentados:
  // static AtomicLong i = new AtomicLong(-1);
  // static AtomicBoolean b = new AtomicBoolean(false);
  // Utiliza AtomicReference para armazenar e trocar uma referência a um objeto
  static AtomicReference<Object> r = new AtomicReference<>(new Object());
  public static void main(String[] args) {
    MeuRunnable runnable = new MeuRunnable();
    Thread t0 = new Thread(runnable);
    Thread t1 = new Thread(runnable);
    Thread t2 = new Thread(runnable);
    t0.start();
    t1.start();
    t2.start();
  }
  public static class MeuRunnable implements Runnable {
    @Override
    public void run() {
      String name = Thread.currentThread().getName();
      // Exemplos para AtomicInteger e AtomicBoolean:
      // System.out.println(name + ":" + i.incrementAndGet());
      // System.out.println(name + ":" + b.compareAndExchange(false, true));
      // Exibe a referência atual e, em seguida, troca a referência por um novo objeto de forma atômica
      System.out.println(name + ":" + r.getAndSet(new Object()));
    }
  }
}
```
### Detalhamento dos Comandos
- **AtomicInteger:**
	- `i.incrementAndGet()` incrementaria o valor armazenado atômicamente e retorna o novo valor.
	- Ideal para contadores que precisam ser compartilhados entre threads.
- **AtomicBoolean:**
	- `b.compareAndExchange(false, true)` realiza uma troca condicional: se o valor atual for `false`, será alterado para `true`, tudo de forma atômica.
	- Útil para flags ou indicadores em operações concorrentes.
- **AtomicReference:**
	- `r.getAndSet(new Object())` retorna a referência atual e, em seguida, atualiza-a para o novo objeto passado como parâmetro, tudo de forma atômica.
	- Permite trocar objetos complexos sem a necessidade de sincronização explícita.
---
## 3. Vantagens e Considerações
**Vantagens:**
- **Performance Melhorada:** Operações atômicas evitam a sobrecarga de locks, sendo geralmente mais rápidas em cenários de alta concorrência.
- **Simplicidade:** Para operações simples, o uso das classes atômicas torna o código mais legível e reduz a complexidade do gerenciamento manual de locks.
**Considerações:**
- As classes atômicas são recomendadas para operações simples e de curto prazo. Para blocos de código maiores ou operações mais complexas, pode ser necessário recorrer a métodos de sincronização mais robustos (como `synchronized` ou locks explícitos).
- Mesmo sendo thread-safe, a lógica de atualização dos dados deve ser cuidadosamente projetada para garantir a integridade global do sistema.
---
## 4. Conclusão
As classes atômicas são ferramentas poderosas para o desenvolvimento de aplicações concorrentes em Java. Elas proporcionam operações de leitura-modificação-escrita seguras e eficientes sem a necessidade de sincronização explícita com locks.
- **AtomicInteger** é excelente para contadores.
- **AtomicBoolean** serve para controle de flags e estados.
- **AtomicReference** permite a manipulação atômica de referências a objetos.
Com o uso adequado dessas classes, você pode reduzir a complexidade do código e melhorar o desempenho em ambientes multithread, garantindo a integridade dos dados de forma simples e eficiente.