Existem várias bibliotecas e frameworks ORM disponíveis em diversas linguagens de programação. Alguns exemplos populares incluem:
1. **Hibernate (Java):**
    
	- Hibernate é uma poderosa e amplamente usada biblioteca de mapeamento objeto-relacional para Java. Ele permite que você mapeie classes Java para tabelas de banco de dados e vice-versa. O Hibernate oferece recursos como lazy loading, caching, e consultas HQL (Hibernate Query Language).
    
	Benefícios do uso de ORM incluem:
    
	- **Abstração do Banco de Dados:** Permite que desenvolvedores interajam com o banco de dados usando objetos e consultas na linguagem de programação, sem a necessidade de SQL direto.
	- **Portabilidade:** O código pode ser mais portátil entre diferentes sistemas de gerenciamento de banco de dados, já que o ORM gerencia as diferenças de SQL.
	- **Manutenção Simplificada:** Facilita a manutenção do código, pois as mudanças no esquema do banco de dados podem ser refletidas de forma mais transparente nas classes do modelo.
	- **Desenvolvimento Rápido:** Reduz a quantidade de código necessário para interagir com o banco de dados, acelerando o desenvolvimento.
    
	Apesar dos benefícios, é importante entender o comportamento do ORM escolhido, otimizar consultas quando necessário e considerar as implicações de desempenho associadas ao uso de mapeamento objeto-relacional.
    
	# 1) Visão geral sobre mapeamento objeto-relacional
    
	- O mapeamento objeto-relacional (ORM) é uma técnica que permite a representação de objetos em linguagens de programação orientadas a objetos em um banco de dados relacional.
	- Outros problemas que devem ser tratados:
		- Contexto de persistência (objetos que estão ou não atrelados a uma conexão em um dado momento)
		- Mapa de identidade (cache de objetos já carregados)
		- Carregamento tardio (lazy loading)
    
	# JPA
    
	- Para trabalhar com JPA é preciso incluir no projeto uma implementação da API (ex: Hibernate)
    
	![[1. Engenharia de Software/attachments/d6d57f4d-7c5b-4df8-8900-7add2ded9fe3/Attachments/Untitled.png|Untitled.png]]
    
	## Principais classes:
    
	### EntityManager
    
	Um objeto EntityManager encapsula uma conexão com a base de dados e serve para efetuar operações de acesso a dados (inserção, remoção, deleção, atualização) em entidades (clientes, produtos, pedidos, etc.) por ele monitoradas em um mesmo contexto de persistência.
    
      
	Escopo: tipicamente mantem-se uma instância única de EntityManager para cada thread do sistema (no caso de aplicações web, para cada requisição ao sistema)
    
	### EntityManagerFactory
    
	Um objeto EntityManagerFactory é utilizado para instanciar objetos EntityManager.  
    
	Escopo: tipicamente mantem-se uma instância única de EntityManagerFactory para toda aplicação.
    
	# Implementação do projeto
    
	Muda a perspectiva do STS para java, cria o novo projeto desse modelo e transfere a pasta src para o projeto maven →
    
	![[1. Engenharia de Software/attachments/a221fb69-5fa6-4f27-8bf7-06777a2fb2a0/Attachments/Untitled.png|Untitled.png]]
    
      
    
	## Programa
    
	```java
	package aplicacao;
	
	import javax.persistence.EntityManager;
	import javax.persistence.EntityManagerFactory;
	import javax.persistence.Persistence;
	
	import dominio.Pessoa;
	
	public class Programa {
	
		public static void main(String[] args) {
	
			Pessoa p1 = new Pessoa(null, "Carlos da Silva", "carlos@gmail.com");
			Pessoa p2 = new Pessoa(null, "Joaquim Torres", "joaquim@gmail.com");
			Pessoa p3 = new Pessoa(null, "Ana Maria", "ana@gmail.com");
			
			EntityManagerFactory emf = Persistence.createEntityManagerFactory("exemplo-jpa");
			EntityManager em = emf.createEntityManager();
			
			/*Pessoa p = em.find(Pessoa.class, 2);
			
			em.getTransaction().begin();
			em.remove(p);
			em.getTransaction().commit(); */
			
			//System.out.print(p);
			
			em.getTransaction().begin();
			
			em.persist(p1);
			em.persist(p2);
			em.persist(p3);
			em.getTransaction().commit();
			
	
			
			System.out.println("Pronto!");
			
			em.close();
			emf.close();
		}
	
	}
	```
    
	# Incluindo JPA para persistir os objetos em banco de dados
    
	![[1. Engenharia de Software/attachments/d02b72ed-8428-461d-9483-0beab6819979/Attachments/Untitled.png|Untitled.png]]
    
      
    
	```java
	<properties>
	<maven.compiler.source>17</maven.compiler.source>
	<maven.compiler.target>17</maven.compiler.target>
	</properties>
	```
    
	## Inclua as dependências Maven a serem baixadas:
    
	```java
	<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 https://maven.apache.org/xsd/maven-4.0.0.xsd">
	  <modelVersion>4.0.0</modelVersion>
	  <groupId>com.educandoweb</groupId>
	  <artifactId>aulajpamaven</artifactId>
	  <version>0.0.1-SNAPSHOT</version>
	  
	 <properties>
	<maven.compiler.source>17</maven.compiler.source>
	<maven.compiler.target>17</maven.compiler.target>
	</properties>
	
	
	
	<dependencies>
		<!-- https://mvnrepository.com/artifact/org.hibernate/hibernate-core -->
		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-core</artifactId>
			<version>5.4.12.Final</version>
	</dependency>
	
		<!-- https://mvnrepository.com/artifact/org.hibernate/hibernate-entitymanager -->
		<dependency>
			<groupId>org.hibernate</groupId>
			<artifactId>hibernate-entitymanager</artifactId>
			<version>5.4.12.Final</version>
		</dependency>
		
		<!-- https://mvnrepository.com/artifact/mysql/mysql-connector-java -->
		<dependency>
			<groupId>mysql</groupId>
			<artifactId>mysql-connector-java</artifactId>
			<version>8.0.19</version>
		</dependency>
		
		
		
	</dependencies>
	
	</project>
	```
    
      
    
	## Configure o JPA no seu projeto por meio do arquivo persistence.xml
    
	- Crie uma pasta "META-INF" a partir da pasta "resources"
	- Dentro da pasta META-INF crie um arquivo "persistence.xml"
	- Conteúdo do arquivo persistence.xml
    
      
    
	```java
	<?xml version="1.0" encoding="UTF-8"?>
	<persistence xmlns="http://xmlns.jcp.org/xml/ns/persistence"
		xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
		xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/persistence http://xmlns.jcp.org/xml/ns/persistence/persistence_2_1.xsd"
		version="2.1">
		
		<persistence-unit name="exemplo-jpa" transaction-type="RESOURCE_LOCAL">
			<properties>
				<property name="javax.persistence.jdbc.url"
					value="jdbc:mysql://localhost:3306/aulajpa?useSSL=FALSE&amp;serverTimezone=UTC" />
				
				<property name="javax.persistence.jdbc.driver"
					value="com.mysql.jdbc.Driver" />
					
				<property name="javax.persistence.jdbc.user" value="root" />
				<property name="javax.persistence.jdbc.password" value="" />
				<property name="hibernate.hbm2ddl.auto" value="update" />
				
				<property name="hibernate.dialect"
					value="org.hibernate.dialect.MySQL8Dialect" />
			</properties>
		</persistence-unit>
	</persistence>
	```
    
	## Inclua os MAPEAMENTOS na classe de domínio:
    
	```java
	package dominio;
	
	import java.io.Serializable;
	
	import javax.persistence.Entity;
	import javax.persistence.GeneratedValue;
	import javax.persistence.GenerationType;
	import javax.persistence.Id;
	
	@Entity
	public class Pessoa implements Serializable {
		private static final long serialVersionUID = 1L;
		
		@Id
		@GeneratedValue(strategy=GenerationType.IDENTITY)
		
		private Integer id;
		private String nome;
		private String email;
	
		public Pessoa() {
		}
	
		public Pessoa(Integer id, String nome, String email) {
	
			this.id = id;
			this.nome = nome;
			this.email = email;
		}
	
		public Integer getId() {
			return id;
		}
	
		public void setId(Integer id) {
			this.id = id;
		}
	
		public String getNome() {
			return nome;
		}
	
		public void setNome(String nome) {
			this.nome = nome;
		}
	
		public String getEmail() {
			return email;
		}
	
		public void setEmail(String email) {
			this.email = email;
		}
	
		public static long getSerialversionuid() {
			return serialVersionUID;
		}
	
		@Override
		public String toString() {
			return "Pessoa [id=" + id + ", nome=" + nome + ", email=" + email + "]";
		}
		
		
	
	}
	```
    
      
    
      
    
	![[1. Engenharia de Software/attachments/b4d242cf-0c63-4b9b-8538-7e6877c9e331/Attachments/Untitled.png|Untitled.png]]
    
      
    
	ORM (Object-Relational Mapping) é uma técnica que permite mapear objetos de um sistema orientado a objetos para tabelas de um banco de dados relacional e vice-versa. O principal objetivo do ORM é facilitar o desenvolvimento de aplicativos, eliminando a necessidade de escrever consultas SQL diretamente e fornecendo uma abstração mais natural entre o código Java (ou outra linguagem orientada a objetos) e o banco de dados relacional.