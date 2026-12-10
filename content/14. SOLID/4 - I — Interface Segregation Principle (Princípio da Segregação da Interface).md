- Muitas interfaces específicas são melhores do que uma interface geral.
- Em um cenário fictício para criação de um game de animais, teremos algumas aves que serão tratadas como personagens dentro do jogo. Sendo assim, criaremos uma interface `Aves` para abstrair o comportamento desses animais, depois faremos que nossas classes implementem essa interface
### **Vamos ver o ISP na prática através de códigos:**
```java
interface Aves {
    void setLocalizacao(double longitude, double latitude);
    void setAltitude(double altitude);
    void renderizar();
}
class Papagaio implements Aves {
    @Override
    public void setLocalizacao(double longitude, double latitude) {
        // Faz alguma coisa
    }
    
    @Override
    public void setAltitude(double altitude) {
        // Faz alguma coisa   
    }
    
    @Override
    public void renderizar() {
        // Faz alguma coisa
    }
}
class Pinguim implements Aves {
    @Override
    public void setLocalizacao(double longitude, double latitude) {
        // Faz alguma coisa
    }
    
    // Pinguins são aves que não voam, portanto não implementamos este método
    @Override
    public void setAltitude(double altitude) {
        // Não faz nada... Pinguins são aves que não voam!
    }
    
    @Override
    public void renderizar() {
        // Faz alguma coisa
    }
}
```
- Percebam que ao criar a interface `Aves`, atribuímos comportamentos genéricos e isso acabou forçando a classe `Pinguim` a implementar o método `setAltitude()`do qual ela não deveria ter, pois pinguins não voam! Dessa forma, estamos violando o _Interface Segregation Principle_ — E o **LSP** também!
```java
interface Aves {
    void setLocalizacao(double longitude, double latitude);
    void renderizar();
}
interface AvesQueVoam extends Aves { // HERANÇA DE INTERFACE
    void setAltitude(double altitude);
}
class Papagaio implements AvesQueVoam {
    @Override
    public void setLocalizacao(double longitude, double latitude) {
        // Faz alguma coisa
    }
    
    @Override
    public void setAltitude(double altitude) {
        // Faz alguma coisa   
    }
    
    @Override
    public void renderizar() {
        // Faz alguma coisa
    }
}
class Pinguim implements Aves {
    @Override
    public void setLocalizacao(double longitude, double latitude) {
        // Faz alguma coisa
    }
    
    @Override
    public void renderizar() {
        // Faz alguma coisa
    }
}
```
- No exemplo acima, retiramos o método `setAltitude()` da interface `Aves` e adicionamos em uma interface derivada `AvesQueVoam`_._ Isso nos permitiu isolar os comportamentos das aves de maneira correta dentro do jogo, respeitando o princípio da segregação das interfaces.