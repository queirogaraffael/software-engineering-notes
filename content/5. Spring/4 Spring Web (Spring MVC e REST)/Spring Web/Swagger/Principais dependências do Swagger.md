O Swagger é amplamente utilizado para documentar APIs RESTful em Java. Atualmente, ele evoluiu para o OpenAPI Specification (OAS), e as principais dependências variam de acordo com o framework que você está usando. Aqui estão as mais comuns:
  
1. Spring Boot + Springfox (Descontinuado)
- Springfox Swagger foi popular, mas está descontinuado. Se ainda precisar, pode usar:
```java
<dependency>
	<groupId>io.springfox</groupId>
	<artifactId>springfox-boot-starter</artifactId>
	<version>3.0.0</version>
</dependency>
```
  
2. Spring Boot + Springdoc OpenAPI (Recomendado)
- Springdoc OpenAPI é a alternativa mais moderna e recomendada:
```java
<dependency>
	<groupId>org.springdoc</groupId>
	<artifactId>springdoc-openapi-starter-webmvc-ui</artifactId>
	<version>2.3.0</version>
</dependency>
```
- A URL padrão para acessar a documentação será:
http://localhost:8080/swagger-ui.html
  
3. Jakarta EE / MicroProfile OpenAPI
- Se estiver usando Jakarta EE (ex-Java EE), o MicroProfile OpenAPI é uma opção:
```java
<dependency>
	<groupId>org.eclipse.microprofile.openapi</groupId>
	<artifactId>microprofile-openapi-api</artifactId>
	<version>3.1.1</version>
</dependency>
```
  
4. Swagger Core (Usado sem Spring)
- Se precisar usar o Swagger diretamente sem Spring:
```java
<dependency>
	<groupId>io.swagger.core.v3</groupId>
	<artifactId>swagger-core</artifactId>
	<version>2.2.20</version>
</dependency>
```
  
Conclusão
Se estiver usando Spring Boot, a melhor escolha hoje é Springdoc OpenAPI. Caso utilize Jakarta EE, a opção é MicroProfile OpenAPI. Para projetos sem Spring, pode-se usar Swagger Core.