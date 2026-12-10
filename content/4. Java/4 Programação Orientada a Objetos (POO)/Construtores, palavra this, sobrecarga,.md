  
# Construtor
  
![[1. Engenharia de Software/attachments/94b36b6a-baa8-4d41-a51b-c39c280c03d6/Attachments/Untitled.png|Untitled.png]]
  
![[1. Engenharia de Software/attachments/341286a9-ec66-4ba1-a038-955b4428964c/Attachments/Untitled.png|Untitled.png]]
  
  
# Palavra this
  
- É uma referência para o próprio objeto.
- Usos comuns:  
	• Diferenciar atributos de variáveis locais.  
	• Passar o próprio objeto como argumento na chamada de um método ou  
	construtor.
  
## Passar o próprio objeto como argumento na  
chamada de um método ou construtor
  
```java
public class ChessMatch {
(...)
placeNewPiece('e', 1, new King(board, Color.WHITE, this));
(...)
```
  
# Sobrecarga
  
### É um recurso que uma classe possui de oferecer mais de uma operação com o mesmo nome, porém com diferentes listas de parâmetros.
  
![[1. Engenharia de Software/attachments/4bb0a22e-a626-439c-9386-6f1d69825de5/Attachments/Untitled.png|Untitled.png]]
  
# Encapsulamento
  
### É um princípio que consiste em esconder detalhes de implementação de uma classe, expondo apenas operações seguras e que mantenham os objetos em um estado consistente.
  
- Um objeto NÃO deve expor nenhum atributo (modificador de acesso  
	private).
- Os atributos devem ser acessados por meio de métodos get e set.
  
## Padrão para implementação de getters e setters
  
```java
private String name;
private double price;
public String getName() {
	return name;
}
public void setName(String name) {
	this.name = name;
}
public double getPrice() {
	return price;
}
public void setPrice(double price) {
	this.price = price;
}
```
  
- Você pode gerar construtores e getters e setters no eclipse.
  
## Modificadores de acesso
  
• private: o membro só pode ser acessado na própria classe  
• (nada): o membro só pode ser acessado nas classes do mesmo pacote  
• protected: o membro só pode ser acessado no mesmo pacote, bem como em  
subclasses de pacotes diferentes  
• public: o membro é acessado por todas classes (ao menos que ele resida em  
um módulo diferente que não exporte o pacote onde ele está)