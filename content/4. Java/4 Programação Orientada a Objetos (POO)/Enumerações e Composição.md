## Enumerações
- É um tipo especial que serve para especificar de forma literal um  
	conjunto de constantes relacionadas
- Palavra chave em Java: enum
- Vantagem: melhor semântica, código mais legível e auxiliado pelo  
	compilador
![[1. Engenharia de Software/attachments/048f80d4-314a-4e7c-af0a-09b0c22e8a5d/Attachments/Untitled.png|Untitled.png]]
### Programa principal
```java
package application;
import java.util.Date;
import entities.Order;
import entities.enums.OrderStatus;
public class Program {
	public static void main(String[] args) {
		Order order = new Order(1080, new Date(), OrderStatus.PENDING_PAYMENT);
		
		System.out.println(order);
		
		OrderStatus os1 = OrderStatus.DELIVERED;
		
		OrderStatus os2 = OrderStatus.valueOf("DELIVERED");
		
		System.out.println(os1);
		System.out.println(os2);
	}
}
```
### Order
```java
package entities;
import java.util.Date;
import entities.enums.OrderStatus;
public class Order {
	private Integer id;
	private Date moment;
	private OrderStatus status;
	
	public Order() {
	}
	public Order(Integer id, Date moment, OrderStatus status) {
		this.id = id;
		this.moment = moment;
		this.status = status;
	}
	public Integer getId() {
		return id;
	}
	public void setId(Integer id) {
		this.id = id;
	}
	public Date getMoment() {
		return moment;
	}
	public void setMoment(Date moment) {
		this.moment = moment;
	}
	public OrderStatus getStatus() {
		return status;
	}
	public void setStatus(OrderStatus status) {
		this.status = status;
	}
	@Override
	public String toString() {
		return "Order [id=" + id + ", moment=" + moment + ", status=" + status + "]";
	}
}
```
### OrderStatus
```java
package entities.enums;
public enum OrderStatus {
	PENDING_PAYMENT,
	PROCESSING,
	SHIPPED,
	DELIVERED;
}
```
## Conversão de String para enum
```java
OrderStatus os1 = OrderStatus.DELIVERED;
OrderStatus os2 = OrderStatus.valueOf("DELIVERED");
```
### Notação UML
![[1. Engenharia de Software/attachments/a53e7b26-12cb-4583-b68d-b6e909bcdcac/Attachments/Untitled.png|Untitled.png]]
## Vamos falar um pouco de design
### Categorias de classes
- Em um sistema orientado a objetos, de modo geral "tudo" é objeto.
- Por questões de design tais como organização, flexibilidade, reuso,  
	delegação, etc., há várias categorias de classes:
![[1. Engenharia de Software/attachments/a3db2b40-6975-4e0b-9a00-693768f162ca/Attachments/Untitled.png|Untitled.png]]
![[1. Engenharia de Software/attachments/9a9c4e85-979e-4315-bd21-609b49d36fe6/Attachments/Untitled.png|Untitled.png]]
## Composição
- É um tipo de associação que permite que um objeto contenha outro
- Relação "tem-um" ou "tem-vários"
- Vantagens
	- Organização: divisão de responsabilidades
	- Coesão
	- Flexibilidade
	- Reuso
- Nota: embora o símbolo UML para composição (todo-parte) seja o diamante  
	preto, neste contexto estamos chamando de composição qualquer associação  
	tipo "tem-um" e "tem-vários".
![[1. Engenharia de Software/attachments/9b5cdc49-ad41-4ca3-8928-da9bc1056dae/Attachments/Untitled.png|Untitled.png]]
- List<HourContract> dentro de Worker