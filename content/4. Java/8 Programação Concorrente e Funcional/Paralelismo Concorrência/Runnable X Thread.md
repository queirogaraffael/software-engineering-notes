Em Java, `**Runnable**` e `**Thread**` estão diretamente relacionados à criação e execução de **threads (processos leves de execução paralela)**, mas cada um tem um papel diferente:
---
### **Runnable**
- `**Runnable**` é uma **interface funcional** com um único método:
```java
void run();
```
- Serve para **definir o que a thread vai executar**. Você implementa a lógica dentro do método `run()`.
- Permite que a lógica de execução seja **separada da estrutura da thread em si**.
### **Thread**
- `**Thread**` é uma **classe** que representa a própria thread de execução.
- Pode ser usada de duas formas:
	1. **Estendendo a classe** `**Thread**` e sobrescrevendo o método `run()`.
	2. **Passando uma implementação de** `**Runnable**` para o construtor de `Thread`:
```java
Runnable tarefa = new MinhaClasseQueImplementaRunnable();
Thread thread = new Thread(tarefa);
thread.start();  // inicia a execução em paralelo
```
---
### **Resumo da Relação**
- A **classe** `**Thread**` é responsável por criar e controlar a execução de uma thread.
- O `**Runnable**` define o **código que a thread irá executar**.
- Essa separação permite que a lógica de execução (`Runnable`) seja independente da mecânica de gerenciamento de threads (`Thread`).
---
### **Exemplo Prático**
```java
public class MinhaTarefa implements Runnable {
    @Override
    public void run() {
        System.out.println("Executando em paralelo!");
    }
}
public class Exemplo {
    public static void main(String[] args) {
        Runnable tarefa = new MinhaTarefa();
        Thread thread = new Thread(tarefa);
        thread.start();
    }
}
```
---
### **Vantagem**
Usar `Runnable` é preferível quando:
- Sua classe já herda de outra (Java não permite herança múltipla).
- Você quer **separar o que será executado de como a execução será gerenciada**.