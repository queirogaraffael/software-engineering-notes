O comando `RUN` é essencial para personalizar sua imagem Docker durante a construção. Ele executa comandos no sistema de arquivos da imagem, permitindo instalar dependências, compilar código e configurar ambientes. Vamos explorar seu uso em detalhes, com foco em uma aplicação Java.
---
## **1. O que é o** `**RUN**`**?**
**Finalidade:**
- Executa comandos **durante a construção da imagem** (build time).
- Cada `RUN` cria uma nova camada na imagem.
- Ideal para: instalar pacotes, compilar código, gerenciar permissões.
**Exemplo Básico (Java):**
```
RUN javac Main.java  # Compila Main.java para Main.class
```
---
## **2. Sintaxe: Shell vs. Exec**
### **Forma Shell**
```
RUN <comando>  # Executado via /bin/sh -c
```
**Exemplo:**
```
RUN apt-get update && apt-get install -y maven
```
### **Forma Exec**
```
RUN ["executável", "param1", "param2"]  # Evita o shell
```
**Exemplo:**
```
RUN ["/bin/bash", "-c", "echo 'Compilando...' && javac Main.java"]
```
---
## **3. Boas Práticas com** `**RUN**`
### **a. Minimize Camadas**
Combine comandos com `&&` e `\\` para reduzir o número de camadas:
```
RUN apt-get update \\
    && apt-get install -y openjdk-17-jdk maven \\
    && rm -rf /var/lib/apt/lists/*  # Limpa o cache
```
### **b. Controle o Cache**
- O Docker reusa camadas de `RUN` se o comando não mudar.
- Ordene os comandos do **menos ao mais frequente alterado**:
```
# 1. Instala dependências (muda raramente)
RUN apt-get update && apt-get install -y maven
# 2. Copia código (muda frequentemente)
COPY src/ /app/src/
# 3. Compila (depende do código)
RUN mvn package
```
### **c. Evite Executar como Root**
```
RUN adduser --system appuser \\
    && chown -R appuser /app
USER appuser
```
---
## **4. Exemplo Completo (Java + Maven)**
```
FROM openjdk:17-slim
WORKDIR /app
# 1. Instala Maven e limpa cache
RUN apt-get update \\
    && apt-get install -y maven \\
    && rm -rf /var/lib/apt/lists/*
# 2. Copia código e pom.xml
COPY src/ ./src/
COPY pom.xml .
# 3. Compila o projeto e remove dependências temporárias
RUN mvn package \\
    && rm -rf /root/.m2/repository  # Opcional: limpa cache do Maven
# 4. Expõe a porta e executa
EXPOSE 8080
CMD ["java", "-jar", "target/app.jar"]
```
---
## **5. Erros Comuns e Soluções**
|   |   |   |
|---|---|---|
|Erro|Causa|Solução|
|`Package not found`|Repositórios não atualizados|Use `apt-get update` antes de instalar|
|`Permissão negada`|Arquivos pertencentes ao root|Use `chown` ou defina `USER`|
|`A imagem fica muito grande`|Cache ou arquivos temporários|Limpe caches após instalações (`apt-get clean`, `rm -rf /var/lib/apt/lists/*`)|
---
## **6. Quando Usar** `**RUN**` **vs Outros Comandos**
|   |   |   |
|---|---|---|
|Comando|Quando Usar?|Exemplo Java|
|`RUN`|Durante a construção da imagem|Compilar código, instalar JDK|
|`CMD`|Ao iniciar o container|Executar `java -jar app.jar`|
|`ENTRYPOINT`|Comando fixo do container|Definir o runtime Java|
---
## **7. Dicas Avançadas**
### **a. Usando Variáveis de Ambiente**
```
ENV MAVEN_VERSION=3.9.6
RUN apt-get install -y maven=$MAVEN_VERSION
```
### **b. Executando Testes**
```
RUN mvn test  # Executa testes durante o build
```
### **c. Multi-Stage Builds**
```
# Estágio de build
FROM maven:3.9 AS builder
COPY . .
RUN mvn package
# Estágio final
FROM openjdk:17-jre-slim
COPY --from=builder /app/target/app.jar .
CMD ["java", "-jar", "app.jar"]
```
---
## **Principais Pontos**
- Use `RUN` para preparar o ambiente da imagem (instalações, compilações).
- Combine comandos para otimizar camadas e tamanho da imagem.
- Sempre limpe caches e arquivos temporários após instalações.
- Prefira a forma **exec** para comandos complexos ou quando precisar de controle preciso.
Teste cada etapa do `RUN` para garantir que a imagem final seja eficiente e segura!