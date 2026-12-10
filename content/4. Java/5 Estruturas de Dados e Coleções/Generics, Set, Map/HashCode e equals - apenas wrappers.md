- São operações da classe Object utilizadas para comparar se um objeto  
	é igual a outro
- equals: lento, resposta 100%
- hashCode: rápido, porém resposta positiva não é 100%
- Tipos comuns (String, Date, Integer, Double, etc.) já possuem implementação  
	para essas operações. Classes personalizadas precisam sobrepô-las.
## Equals
- Método que compara se o objeto é igual a outro, retornando true ou false.
```java
String a = "Maria";
String b = "Alex";
System.out.println(a.equals(b));
\#Resultado: false
####################################
String a = "Maria";
String b = "Maria";
System.out.println(a.equals(b));
\#Resultado: true
Analisa o conteudo dentro
```
## HashCode - gera um código para cada objeto
- Método que retorna um número inteiro representando um código gerado a partir das informações do objeto. Todo objeto igual retorno um código igual. Você pode modificar para ele gerar um codigo especifico para apenas uma informação. Ex: Tem uma classe Pessoa e ele gerar um código apenas pelo cpf da pessoa. Hashcode e equals personalizados.
```java
String a = "Maria";
String b = "Alex";
System.out.println(a.hashCode());
System.out.println(b.hashCode());
```
![[1. Engenharia de Software/attachments/a5f84d7e-0caf-4b4b-b44e-5d12a7f62ea2/Attachments/Untitled.png|Untitled.png]]