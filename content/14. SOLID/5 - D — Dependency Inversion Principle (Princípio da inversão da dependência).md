- Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de abstrações.

> Módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender da abstração.

> Abstrações não devem depender de detalhes. Detalhes devem depender de abstrações.
_**Importante:**_ Inversão de Dependência _**não é igual** a_ Injeção de Dependência, _**fique ciente disso**! A I_nversão de Dependência _é um princípio (Conceito) e a I_njeção de Dependência _é um padrão de projeto (D_esign Pattern_)._
```java
public class PasswordReminder {
    private MySQLConnection dbConnection;
    public PasswordReminder() {
        this.dbConnection = new MySQLConnection();
    }
    // Faz alguma coisa
}
```
- Nesse pequeno trecho de código temos um **alto nível de acoplamento,** isso acontece porque a classe `PasswordReminder` tem a responsabilidade de criar uma instância da classe `MySQLConnection`_! S_e quiséssemos reaproveitar essa classe em outro sistema**,** teriamos obrigatoriamente de levar a classe `MySQLConnection` junto, portanto, temos um forte acoplamento aqui.
```java
public class PasswordReminder {
    private MySQLConnection dbConnection;
    public PasswordReminder(MySQLConnection dbConnection) {
        this.dbConnection = dbConnection;
    }
    // Faz alguma coisa
}
```
- Com o código refatorado, a criação do objeto `MySQLConnection` deixa de ser uma responsabilidade da classe `PasswordReminder`_,_ a classe de conexão com o banco de dados virou uma dependência que deve ser injetada via método construtor. Olha o que apareceu para nós: **Injeção de Dependência!**
- Apesar de termos usado a injeção de dependência para melhorar o nível de  
	acoplamento do nosso código, ele ainda viola o princípio da inversão de  
	dependência! — lembre-se, um não é igual ao outro.
- Além de violar o **DIP**, se você prestar atenção na forma que o exemplo foi codificado irá perceber que ele também viola o **Open-Closed Principle.** Por exemplo, se precisarmos alterar o banco de dados de _MySQL_ para _Oracle_ teríamos que editar a classe `PasswordReminder`.
### **Por que nosso exemplo refatorado viola o Dependency Inversion Principle?**
- Porque estamos dependendo de uma implementação e não de uma abstração, simples assim.
- _**Um módulo de alto nível não deve depender de módulos de baixo nível, ambos devem depender da abstração**_. Então, a primeira coisa que precisamos fazer é identificar no nosso código qual é o módulo de alto nível e qual é o módulo de baixo nível. Módulo de alto nível é um módulo que depende de outros módulos.
- No nosso exemplo ,`PasswordReminder` depende da classe `MySQLConnection`. Sendo assim, `PasswordReminder` é o módulo de alto nível e `MySQLConnection` é o módulo de baixo nível. Mas, `MySQLConnection` é uma implementação e não uma abstração!
### **Como refatoramos nosso exemplo para utilizar o DIP?**

> “Programe para uma interface e não para uma implementação.”
```java
interface DBConnectionInterface
{
    public function connect();
}
```
```java
interface DBConnectionInterface {
    void connect();
}
class MySQLConnection implements DBConnectionInterface {
    @Override
    public void connect() {
        // ...
    }
}
class OracleConnection implements DBConnectionInterface {
    @Override
    public void connect() {
        // ...
    }
}
public class PasswordReminder {
    private DBConnectionInterface dbConnection;
    public PasswordReminder(DBConnectionInterface dbConnection) {
        this.dbConnection = dbConnection;
    }
    // Faz alguma coisa
}
```
- Agora a classe `PasswordReminder` não tem a mínima ideia de qual banco de dados a aplicação irá utilizar. Dessa forma, não estamos mais violando o **DIP**, ambas as classes estão desacopladas e dependendo de uma abstração. Além disso, estamos favorecendo a reusabilidade do código e como _“bônus”_ também estamos respeitando o **SRP** e o **OCP**.
### Qual a diferença entre inversão de dependência, inversão de controle e injeção de dependência?
A inversão de dependência, a inversão de controle e a injeção de dependência são conceitos relacionados, mas distintos, no desenvolvimento de software. Aqui está uma explicação de cada um:
1. **Inversão de Dependência (Dependency Inversion Principle - DIP)**:
	- **Definição**: É um dos princípios do SOLID, proposto por Robert C. Martin. Ele sugere que módulos de alto nível não devem depender de módulos de baixo nível. Ambos devem depender de abstrações. Além disso, as abstrações não devem depender de detalhes. Detalhes devem depender de abstrações.
	- **Objetivo**: Reduzir o acoplamento entre diferentes partes do sistema, tornando o código mais flexível e fácil de manter.
	- **Exemplo**: Em vez de uma classe de alto nível criar uma instância de uma classe de baixo nível diretamente, ela depende de uma interface ou uma classe abstrata que a classe de baixo nível implementa.
2. **Inversão de Controle (Inversion of Control - IoC)**:
	- **Definição**: É um princípio de design que sugere que a execução de uma tarefa é delegada a um componente externo, em vez de ser controlada pela própria aplicação.
	- **Objetivo**: Separar a execução de tarefas da lógica de negócios, permitindo que o comportamento do programa seja determinado externamente.
	- **Exemplo**: Um framework ou container que gere a criação e gerenciamento de objetos, como o Spring Framework em Java. O controle sobre a criação de objetos e a execução de tarefas é "invertido" para o framework.
3. **Injeção de Dependência (Dependency Injection - DI)**:
	- **Definição**: É uma técnica para implementar a Inversão de Controle, onde um componente externo (como um container ou framework) injeta as dependências necessárias em uma classe.
	- **Objetivo**: Facilitar a gestão de dependências e melhorar a testabilidade, ao permitir que as dependências sejam passadas para uma classe de fora, em vez de a própria classe instanciar suas dependências.
	- **Exemplo**: No Spring Framework, um objeto pode ser configurado para receber suas dependências através de construtores, setters ou interfaces, que são injetadas pelo framework durante a execução.
### Resumo das Diferenças
- **Inversão de Dependência**: É um princípio de design que sugere a dependência em abstrações, não em concretos, visando um código menos acoplado.
- **Inversão de Controle**: É um princípio mais amplo onde o controle do fluxo de um programa é delegado a um framework ou container, não gerido internamente pela aplicação.
- **Injeção de Dependência**: É uma técnica específica para implementar a inversão de controle, injetando dependências em vez de as criar internamente.
Esses conceitos são frequentemente usados juntos em frameworks de injeção de dependência, como o Spring Framework, onde a inversão de controle é alcançada através da injeção de dependências, em conformidade com o princípio da inversão de dependência.