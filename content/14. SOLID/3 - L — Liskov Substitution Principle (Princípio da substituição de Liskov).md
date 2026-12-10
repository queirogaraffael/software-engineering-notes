- Objetos de um programa devem ser substituíveis por instâncias de suas subclasses sem afetar a integridade do programa.
- **Uma classe derivada deve ser substituível por sua classe base**.

> Se S é um subtipo de T, então os objetos do tipo T, em um programa, podem ser substituídos pelos objetos de tipo S sem que seja necessário alterar as propriedades deste programa
```java
class A {
    public void getNome() {
        System.out.println("Meu nome é A");
    }
}
class B extends A {
    @Override
    public void getNome() {
        System.out.println("Meu nome é B");
    }
}
public class Main {
    public static void main(String[] args) {
        A objeto1 = new A();
        B objeto2 = new B();
        imprimeNome(objeto1); // Meu nome é A
        imprimeNome(objeto2); // Meu nome é B
    }
    public static void imprimeNome(A objeto) {
        objeto.getNome();
    }
}
```
- Estamos passando como parâmetro tanto a classe pai como a classe derivada e o código continua funcionando da forma esperada.
- Seguir o **LSP** nos permite usar o polimorfismo com mais confiança. Podemos chamar nossas classes derivadas referindo-se à sua classe base sem preocupações com resultados  
	inesperados.