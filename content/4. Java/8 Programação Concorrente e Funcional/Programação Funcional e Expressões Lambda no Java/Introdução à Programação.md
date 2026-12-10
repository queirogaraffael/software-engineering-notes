## 1. Funções Lambda
As expressões lambda foram introduzidas no Java 8 para permitir uma abordagem mais funcional na linguagem. Elas ajudam a reduzir a verbosidade do código, tornando-o mais conciso e legível.
### Exemplo com `Runnable`:
Antes do Java 8:
```java
new Thread(new Runnable() {
    @Override
    public void run() {
        System.out.println("Olá mundo!");
    }
}).run();
```
Com expressão lambda:
```java
new Thread(() -> System.out.println("Olá mundo!"))
    .run();
```
## 2. Uso de Lambda com Listeners
As expressões lambda também são muito utilizadas para lidar com eventos em interfaces gráficas.
Antes do Java 8:
```java
JButton jButton = new JButton();
jButton.addActionListener(new ActionListener() {
    @Override
    public void actionPerformed(ActionEvent e) {
        System.out.println("Olá mundo!");
    }
});
```
Com expressão lambda:
```java
JButton jButton2 = new JButton();
jButton2.addActionListener(e -> System.out.println("Olá mundo!"));
```
## 3. SAM (Single Abstract Method)
SAM significa "Single Abstract Method", ou seja, qualquer interface que tenha apenas um método abstrato pode ser usada com expressões lambda.
Exemplo:
```java
@FunctionalInterface
public interface Runnable {
    public abstract void run();
}
```
A anotação `@FunctionalInterface` não é obrigatória, mas é recomendada para indicar que a interface segue esse padrão.
## 4. API de Stream
As streams permitem manipulação eficiente de coleções de dados.
Antes do Java 8:
```java
List<Integer> asList = Arrays.asList(1,2,3,4);
asList.stream()
    .filter(new Predicate<Integer>() {
        @Override
        public boolean test(Integer e) {
            return e % 2 == 0;
        }
    })
    .forEach(new Consumer<Integer>() {
        @Override
        public void accept(Integer e) {
            System.out.println(e);
        }
    });
```
Com expressão lambda:
```java
List<Integer> asList = Arrays.asList(1,2,3,4);
asList.stream()
    .filter(e -> e % 2 == 0)
    .forEach(e -> System.out.println(e));
```
## 5. Características das Expressões Lambda
- Pode ou não ter parâmetros (`()` quando vazio ou diretamente o parâmetro, como `e ->`)
- Seguem o padrão SAM
- A anotação `@FunctionalInterface` não é obrigatória, mas é recomendada
- Facilitam o uso de Streams
- O objetivo não é apenas reduzir código, mas tornar a programação mais funcional e legível
## 6. Conclusão
As expressões lambda são um dos recursos mais poderosos introduzidos no Java 8. Elas permitem a escrita de código mais enxuto e expressivo, especialmente quando usadas em conjunto com a API de Streams. Compreender seu funcionamento e aplicabilidade é essencial para escrever código mais eficiente e moderno em Java.