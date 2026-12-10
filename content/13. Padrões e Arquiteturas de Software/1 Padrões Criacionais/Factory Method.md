O que é? Fornece uma interface para criar objetos sem especificar suas classes concretas.
Quando usar? Quando você precisa instanciar objetos sem expor sua implementação, como na criação de diferentes tipos de usuários (Admin, Cliente, Convidado).
Exemplo: Criar diferentes tipos de notificações (Email, SMS, Push) sem precisar modificar o código principal.
---
## Ementa
- **Formato simples**
- **Conceitos**
- **Formato 2**
- **Formato 3**
- **Formato 1 (padrão)**
- **Exemplo**
- **Vantagens**
- **Desvantagens**
---
## 1. Introdução
O padrão **Factory Method** é um dos design patterns da “Gang of Four” (GoF). Ele visa definir uma interface para criar um objeto, mas permite que as subclasses decidam qual classe instanciar. Esse padrão oferece flexibilidade para que a criação de objetos seja delegada a classes derivadas, promovendo baixo acoplamento e tornando o sistema facilmente extensível.
---
## 2. Formato Simples
No formato simples do Factory Method, um método de fábrica é definido para realizar a criação de objetos. Essa abordagem ajuda a centralizar e isolar a lógica de criação, evitando que o cliente precise conhecer os detalhes da implementação concreta.
---
## 3. Conceitos
Principais conceitos envolvidos no padrão Factory Method:
- **Criador Abstrato:** Define a interface da fábrica e declara o método de criação que retorna um objeto do tipo Produto.
- **Criador Concreto:** Subclasse do criador abstrato, que implementa o método de criação e retorna uma instância concreta.
- **Produto Abstrato:** Define a interface dos objetos que o criador fabrica.
- **Produto Concreto:** Implementação real dos produtos.
---
## 4. Formato 2
Neste formato, o método de fábrica é implementado como parte de uma classe concreta (categoria), sem a necessidade de definir uma hierarquia completa para categorias. Essa abordagem pode ser útil para cenários onde a complexidade do sistema é reduzida e não há necessidade de criar diversas subclasses de criadores.
---
## 5. Formato 3
O Formato 3 introduz a criação condicional de produtos com base em parâmetros passados para o método de fábrica. Essa abordagem permite que a mesma classe ou método defina diferentes tipos de objetos conforme a entrada. É uma alternativa interessante quando se tem múltiplos tipos de produtos a serem instanciados com base em critérios dinâmicos.
---
## 6. Formato 1 (Padrão GoF)
Este é o formato clássico do GoF. Nele, o criador abstrato define o método de criação, e cada subclasse (criador concreto) é responsável por instanciar um produto concreto. Esse formato facilita a extensão e manutenção do código, permitindo a adição de novos tipos de produtos sem modificar as classes existentes.
---
## 7. Exemplos de Código
### Exemplo 1: FactoryMethod_1 (Padrão GoF)
Neste exemplo, temos a implementação clássica onde:
- **Categoria** (Criador Abstrato) define o método `novoProduto()`.
- As classes **Digital** e **Fisico** (Criadores Concretos) implementam esse método para retornar, respectivamente, um **ProdutoDigital** e um **ProdutoFisico**.
```java
public class FactoryMethod_1 {
    // Criador Abstrato
    // Produto Abstrato
    // Criador Concreto
    // Produto Concreto
    @SuppressWarnings("unused")
    public static void main(String[] args) {
        Categoria categoria = new Digital();
        Produto produto = categoria.novoProduto();
    }
}
interface Produto {
}
class ProdutoDigital implements Produto {
}
class ProdutoFisico implements Produto {
}
interface Categoria {
    Produto novoProduto();
}
class Digital implements Categoria {
    @Override
    public Produto novoProduto() {
      // Lógica de criação
      return new ProdutoDigital();
    }
}
class Fisico implements Categoria {
    @Override
    public Produto novoProduto() {
      // Lógica de criação
      return new ProdutoFisico();
    }
}
```
### Exemplo 2: FactoryMethod_2
Neste exemplo o foco está na criação via uma classe concreta (_Categoria2_) que encapsula o método `novoProduto()`. Também é demonstrada a extensão com uma subclasse (_CategoriaDigital_) para a criação de um produto digital.
```java
public class FactoryMethod_2 {
    // Criador Concreto
    // Produto Abstrato
    // Produto Concreto
    @SuppressWarnings("unused")
    public static void main(String[] args) {
        Categoria2 categoria2 = new Categoria2();
        Produto2 produto2 = categoria2.novoProduto();
    }
}
interface Produto2 {
}
class ProdutoDigital2 implements Produto2 {
}
class ProdutoFisico2 implements Produto2 {
}
class Categoria2 {
    // Propriedades comentadas: nome, tipo, prioridade
    public Produto2 novoProduto() {
      // Lógica de criação
      return new ProdutoFisico2();
    }
}
class CategoriaDigital extends Categoria2 {
    @Override
    public Produto2 novoProduto() {
      // Lógica de criação alternativa
      return new ProdutoDigital2();
    }
}
```
### Exemplo 3: FactoryMethod_3
Este exemplo demonstra um método de fábrica que aceita um parâmetro para definir o tipo do produto a ser criado. A criação condicional é implementada via uma estrutura `switch`.
```java
public class FactoryMethod_3 {
    // Produto -> ProdutoFactory
    // ProcessadorPagamento -> ProcessadorPagamentoFactory
    // Criador concreto com parâmetro
    // Produto Abstrato
    // Produto concreto
    @SuppressWarnings("unused")
    public static void main(String[] args) {
        Categoria3 categoria3 = new Categoria3();
        Produto3 produto3 = categoria3.novoProduto(1);
    }
}
interface Produto3 {
}
class ProdutoPadrao3 implements Produto3 {
}
class ProdutoDigital3 extends ProdutoPadrao3 {
}
class ProdutoFisico3 extends ProdutoPadrao3 {
}
class Categoria3 {
    // Propriedades comentadas: nome, prioridade
    public Produto3 novoProduto(int tipoProduto) {
        switch (tipoProduto) {
            case 1:
                return new ProdutoPadrao3();
            case 2:
                return new ProdutoDigital3();
            case 3:
                return new ProdutoFisico3();
            default:
                throw new IllegalArgumentException();
        }
    }
}
```
### Exemplo 4: FactoryMethod_4 (Virtual Constructor)
Este exemplo não implementa um Factory Method tradicional, mas sim utiliza métodos de fábrica estáticos que são amplamente utilizados em Java, conhecidos como _virtual constructors_. Exemplos disso são os métodos `getInstance()` e `valueOf()` usados nas classes da API Java.
```java
public class FactoryMethod_4 {
    // Virtual constructor
    public static void main(String[] args) {
        // Static Factory Methods
        Calendar.getInstance();
        NumberFormat.getInstance();
        Stream.of(1, 2, 3, 4);
        List.of(1, 2, 3, 4);
        Integer valueOf = Integer.valueOf("1234");
    }
}
```
_Neste exemplo, nota-se que a criação dos objetos é encapsulada em métodos estáticos, oferecendo uma abordagem prática para a instância sem expor os construtores diretamente._
---
## 8. Vantagens
- **Isolamento da lógica de criação:** Facilita a manutenção e a extensão do código, pois a lógica de criação está centralizada.
- **Baixo acoplamento:** O cliente interage com a interface abstrata, sem depender das classes concretas.
- **Flexibilidade para extensão:** Novos tipos de produtos podem ser adicionados criando novas subclasses do criador sem afetar o código existente.
- **Encapsulamento da instância:** Possibilita a introdução de comportamentos específicos no momento da criação do objeto (ex.: caching, logging).
---
## 9. Desvantagens
- **Complexidade adicional:** Em sistemas muito simples, a implementação de um Factory Method pode aumentar a complexidade desnecessariamente.
- **Multiplicação de classes:** Pode levar à criação de muitas classes para gerenciar as variações de produtos, o que pode dificultar a navegação e manutenção do código em projetos muito grandes.
- **Sobrecarga na manutenção:** Em projetos onde os produtos mudam frequentemente, a manutenção das subclasses concretas pode se tornar mais trabalhosa.
---
## 10. Considerações Finais
O padrão **Factory Method** é uma poderosa ferramenta para o desenvolvimento orientado a objetos em Java. Ao adotar essa abordagem, os desenvolvedores conseguem manter o código flexível e organizado, facilitando futuras expansões e modificações. Os exemplos acima demonstram diferentes formas de implementação, desde a clássica abordagem GoF até variações mais específicas e adaptáveis a requisitos dinâmicos.