Este documento explica como criar uma imagem Docker otimizada para uma aplicação Spring Boot, permitindo:
- **Builds diferentes para cada ambiente** (dev, test, prod)
- **Configuração flexível em runtime** (portas, profiles, variáveis)
- **Boas práticas de segurança e otimização**
---
## **Estrutura do Projeto**
```
meu-app/
├── src/
├── pom.xml
├── Dockerfile
└── config.env (opcional)
```
---
## **Dockerfile Completo**
```
# 🔧 Estágio de Build (compila o aplicativo)
FROM maven:3.8-openjdk-17 AS builder
# 1. Copia os arquivos do projeto
COPY pom.xml .
COPY src ./src
# 2. Define o profile do Maven (dev/test/prod)
ARG SPRING_PROFILE=dev  # Valor padrão: dev
# 3. Executa o build
RUN mvn clean package -DskipTests -Dspring.profiles.active=${SPRING_PROFILE}
# 🚀 Estágio de Execução (imagem final leve)
FROM openjdk:17
# 4. Configurações padrão (podem ser sobrescritas)
ENV SERVER_PORT=8080
ENV SPRING_PROFILES_ACTIVE=dev
ENV JAVA_OPTS=""
# 5. Documenta a porta do container
EXPOSE ${SERVER_PORT}
# 6. Copia o JAR gerado no estágio anterior
COPY --from=builder /target/*.jar app.jar
# 7. Define o comando de execução
ENTRYPOINT ["sh", "-c"]
CMD ["java ${JAVA_OPTS} -jar app.jar --server.port=${SERVER_PORT} --spring.profiles.active=${SPRING_PROFILES_ACTIVE}"]
```
---
## **Como Usar (Passo a Passo)**
### **1. Build da Imagem**
### **Para produção:**
```bash
docker build --build-arg SPRING_PROFILE=prod -t meu-app-prod .
```
### **Para desenvolvimento (default):**
```bash
docker build -t meu-app-dev .  # Usa o profile 'dev' padrão
```
### **2. Executando o Container**
### **Em produção:**
```bash
docker run -d -p 8080:8080 \\
  -e SPRING_PROFILES_ACTIVE=prod \\
  -e JAVA_OPTS="-Xmx512m -Xms256m" \\
  meu-app-prod
```
### **Em desenvolvimento:**
```bash
docker run -d -p 8080:8080 \\
  -e SPRING_PROFILES_ACTIVE=dev \\
  meu-app-dev
```
### **Customizando a porta:**
```bash
docker run -d -p 9090:9090 \\
  -e SERVER_PORT=9090 \\
  -e SPRING_PROFILES_ACTIVE=test \\
  meu-app-prod
```
### **3. Usando um Arquivo** `**.env**` **(Opcional)**
Crie `config.env`:
```
SERVER_PORT=9090
SPRING_PROFILES_ACTIVE=prod
JAVA_OPTS=-Xmx512m
```
Execute:
```bash
docker run -d -p 9090:9090 --env-file config.env meu-app-prod
```
---
## **Boas Práticas**
### **1. Segurança**
❌ **Nunca faça isso no Dockerfile:**
```
ENV DB_PASSWORD=senha123  # 👎 Risco de vazamento
```
**Prefira passar em runtime:**
```bash
docker run -e DB_PASSWORD=$(cat /secrets/db_password) meu-app
```
### **2. Otimização**
✔ **Multi-stage builds** reduzem o tamanho da imagem final.
✔ **Cache do Maven** é preservado entre builds.
### **3. Organização**
✔ **Use variáveis em maiúsculas** (`SERVER_PORT`, não `serverPort`).
✔ **Documente as variáveis disponíveis** no `README.md`.
---
## **Fluxo Completo (Build + Runtime)**
|   |   |   |
|---|---|---|
|Passo|Comando|O que faz?|
|**1. Build local (opcional)**|`mvn clean package -DskipTests -Dspring.profiles.active=prod`|Gera o `.jar` antes do Docker|
|**2. Build da imagem**|`docker build --build-arg SPRING_PROFILE=prod -t meu-app .`|Cria a imagem com o profile escolhido|
|**3. Execução**|`docker run -e SPRING_PROFILES_ACTIVE=prod -p 8080:8080 meu-app`|Inicia o container com configurações customizadas|
---
## **Resumo Final**
✔ `**--build-arg**` → Define configurações **durante o build** (ex: `SPRING_PROFILE=prod`).
✔ `**-e**` → Sobrescreve variáveis **em runtime** (ex: `SPRING_PROFILES_ACTIVE=test`).
✔ `**EXPOSE**` → Documenta a porta **sem publicá-la** (use `-p` para mapear).
✔ **Multi-stage** → Imagem final **menor e mais segura**.
Pronto para implementar!