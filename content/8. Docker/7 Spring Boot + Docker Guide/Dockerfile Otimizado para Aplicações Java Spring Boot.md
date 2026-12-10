## Dockerfile Avançado
```
# Imagem base otimizada para Java (Alpine Linux + Eclipse Temurin JDK 17)
FROM eclipse-temurin:17-jdk-alpine
# Configura o diretório de trabalho
WORKDIR /app
# Copia o JAR da aplicação (renomeando para um nome padrão)
COPY target/mercado-0.0.1-SNAPSHOT.jar app.jar
# Adiciona usuário não-root para segurança
RUN addgroup -S spring && adduser -S spring -G spring
USER spring:spring
# Documenta a porta padrão (Spring Boot usa 8080 por padrão)
EXPOSE 8080
# Configuração de saúde da aplicação
HEALTHCHECK --interval=30s --timeout=3s \\
  CMD curl -f <http://localhost:8080/actuator/health> || exit 1
# Comando de inicialização otimizado
ENTRYPOINT ["java", "-jar", "app.jar"]
```
## Explicação Detalhada das Melhorias
1. **Imagem Base Aprimorada**
	- `eclipse-temurin:17-jdk-alpine` é a distribuição recomendada pela comunidade Java
	- Imagem oficial mantida pela Eclipse Foundation
	- Versão Alpine reduz significativamente o tamanho da imagem final
2. **Segurança Reforçada**
	- Criação de usuário dedicado (`spring`) para execução
	- Evita executar a aplicação como root (prática recomendada)
	- Reduz superfície de ataque
3. **Monitoramento de Saúde**
	- Verificação automática de saúde a cada 30 segundos
	- Integração com endpoints do Spring Actuator
	- Permite reinicialização automática em caso de falha
4. **Boas Práticas Adicionais**
	- Nome padrão para o arquivo JAR (`app.jar`)
	- `ENTRYPOINT` em vez de `CMD` para comportamento mais consistente
	- Documentação clara da porta exposta
## Como Utilizar
### Build da Imagem
```bash
# Na raiz do projeto (onde está o Dockerfile)
docker build -t mercado-app .
```
### Execução Básica
```bash
docker run -d -p 8080:8080 --name mercado-container mercado-app
```
### Execução Avançada
```bash
docker run -d \\
  -p 9090:8080 \\
  -e "SPRING_PROFILES_ACTIVE=prod" \\
  -e "JAVA_OPTS=-Xmx512m" \\
  --restart unless-stopped \\
  --name mercado-prod \\
  mercado-app
```
## Comparação com a Versão Original
|   |   |   |
|---|---|---|
|Característica|Versão Original|Versão Melhorada|
|Segurança (usuário)|❌ Root|✅ Usuário dedicado|
|Monitoramento|❌ Ausente|✅ Healthcheck|
|Tamanho da Imagem|✅ Boa|⭐ Melhor (Alpine)|
|Resilência|❌ Básica|✅ Auto-restart|
|Documentação|✅ Básica|✅ Completa|
## Dicas de Produção
1. **Para ambientes cloud:**
    
	```bash
	docker run -d \\
	  --log-driver=gcplogs \\
	  --memory="512m" \\
	  --cpus="1.0" \\
	  mercado-app
	```
    
2. **Para desenvolvimento:**
    
	```bash
	docker run -it -p 8080:8080 \\
	  -v "$(pwd)"/target:/app/target \\
	  --env-file .env.dev \\
	  mercado-app
	```
    
3. **Para troubleshooting:**
    
	```bash
	docker exec -it mercado-container sh
	```
    
Esta versão otimizada oferece melhor segurança, monitoramento e desempenho, seguindo as melhores práticas para containers em produção.