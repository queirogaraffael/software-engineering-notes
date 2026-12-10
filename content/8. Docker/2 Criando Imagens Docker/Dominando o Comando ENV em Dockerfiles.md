O comando `ENV` é essencial para criar imagens Docker configuráveis e adaptáveis a diferentes ambientes. Ele define variáveis de ambiente que podem ser usadas tanto **durante a construção da imagem** quanto **na execução do container**. Vamos explorar seu uso em detalhes com exemplos práticos para Spring Boot.
---
## **1. O que é o** `**ENV**`**?**
**Finalidade:**
- Define variáveis de ambiente **persistentes** no container.
- Pode ser usado em dois momentos:
	- **Build time**: Durante a construção da imagem (ex: definir versões de dependências).
	- **Runtime**: Quando o container é executado (ex: configurações da aplicação).
---
## **2. Sintaxe Básica**
```
ENV <KEY>=<VALOR>
```
ou
```
ENV <KEY> <VALOR>
```
**Exemplo:**
```
ENV SPRING_PROFILES_ACTIVE=prod
ENV DB_URL jdbc:mysql://db-host:3306/app
```
---
## **3. Casos de Uso Comuns (Spring Boot)**
### **a. Definindo o Profile Ativo**
```
ENV SPRING_PROFILES_ACTIVE=test
```
- A aplicação carrega automaticamente `application-test.properties`.
### **b. Configurando Banco de Dados**
```
ENV DB_HOST=mysql-prod
ENV DB_PORT=3306
ENV SPRING_DATASOURCE_URL=jdbc:mysql://${DB_HOST}:${DB_PORT}/app
```
### **c. Configurações de Porta e Memória**
```
ENV SERVER_PORT=8080
ENV JAVA_OPTS="-Xmx512m -Xms256m"
```
---
## **4. Exemplo Completo (Dockerfile para Spring Boot)**
```
FROM openjdk:17-jdk-slim
# Variáveis de build time
ENV APP_VERSION=1.0.0
ENV BUILD_DIR=/app
# Variáveis de runtime
ENV SPRING_PROFILES_ACTIVE=dev
ENV SERVER_PORT=8080
ENV EUREKA_SERVER_URL=http://discovery-service:8761/eureka
WORKDIR ${BUILD_DIR}
COPY target/app-${APP_VERSION}.jar app.jar
EXPOSE ${SERVER_PORT}
CMD ["sh", "-c", "java ${JAVA_OPTS} -jar app.jar"]
```
---
## **5. Boas Práticas**
### **a. Hierarquia de Variáveis**
```
# 1. Variáveis de infraestrutura
ENV APP_HOME=/app
# 2. Variáveis de configuração
ENV SPRING_CLOUD_CONFIG_URI=http://config-server:8888
# 3. Variáveis de execução
ENV JAVA_OPTS="-Djava.security.egd=file:/dev/./urandom"
```
### **b. Segurança**
```
# ❌ Evite (expõe credenciais na imagem)
ENV DB_PASSWORD=senha_secreta
# ✅ Use (defina no runtime)
# docker run -e DB_PASSWORD=...
```
### **c. Substituição em Runtime**
```bash
docker run -e "SPRING_PROFILES_ACTIVE=prod" -e "SERVER_PORT=9090" minha-app
```
---
## **6. Técnicas Avançadas**
### **a. Combinando com** `**.env**`
Crie um arquivo `.env`:
```
SPRING_PROFILES_ACTIVE=prod
SERVER_PORT=9090
```
Execute:
```bash
docker run --env-file .env minha-app
```
### **b. Variáveis Dependentes**
```
ENV APP_VERSION=2.3.1
ENV JAR_NAME=app-${APP_VERSION}.jar
```
### **c. Uso em Scripts**
```
COPY entrypoint.sh .
RUN chmod +x entrypoint.sh
ENV INIT_SCRIPT=/entrypoint.sh
CMD ["sh", "-c", "${INIT_SCRIPT}"]
```
---
## **7. Erros Comuns e Soluções**
|   |   |   |
|---|---|---|
|Erro|Causa|Solução|
|`Variável não encontrada`|Escopo incorreto|Defina `ENV` antes de usar|
|`Valor não substituído`|Uso em estágio errado|Use `${VAR}` no CMD/ENTRYPOINT|
|`Persistência de valores`|Variáveis são imutáveis|Recrie a imagem com novos valores|
---
## **8. Diferença Entre** `**ENV**` **e** `**ARG**`
|   |   |   |
|---|---|---|
|Característica|`ENV`|`ARG`|
|**Disponibilidade**|Build time + runtime|Apenas build time|
|**Sobrescrita**|`docker run -e`|`docker build --build-arg`|
|**Uso Típico**|Configurações da aplicação|Parâmetros de construção|
---
## **9. Exemplo de Configuração Multiambiente**
**Dockerfile:**
```
FROM openjdk:17-jdk
ENV APP_PORT=8080
ENV SPRING_CONFIG_LOCATION=classpath:/,file:/config/
COPY target/app.jar .
COPY src/main/resources/application-*.properties /config/
CMD ["java", "-jar", "app.jar", "--server.port=${APP_PORT}"]
```
**Execução para Produção:**
```bash
docker run -e "APP_PORT=9090" -e "SPRING_PROFILES_ACTIVE=prod" minha-app
```
---
## **Principais Pontos**
- Use `ENV` para parametrizar configurações da aplicação.
- Combine com `.env` files para gerenciar múltiplos ambientes.
- Nunca armazene segredos diretamente no Dockerfile.
- Prefira variáveis de ambiente a arquivos de configuração estáticos.
Com `ENV`, você cria imagens únicas que se adaptam a diferentes cenários sem necessidade de rebuild!