Este documento explica os principais comandos de um Dockerfile usando uma aplicação Java básica como exemplo. Vamos criar uma imagem Docker para uma aplicação simples que inicia um servidor HTTP na porta 8080.
---
## Exemplo de Aplicação Java
Suponha que temos um arquivo `Main.java` com o seguinte código:
```java
import com.sun.net.httpserver.HttpServer;
import java.io.IOException;
import java.net.InetSocketAddress;
public class Main {
    public static void main(String[] args) throws IOException {
        HttpServer server = HttpServer.create(new InetSocketAddress(8080), 0);
        server.createContext("/", exchange -> {
            String response = "Olá do Docker!";
            exchange.sendResponseHeaders(200, response.length());
            exchange.getResponseBody().write(response.getBytes());
            exchange.close();
        });
        server.start();
        System.out.println("Servidor iniciado na porta 8080");
    }
}
```
---
## Dockerfile Explicado
### 1. `FROM` (Imagem Base)
**O que faz?**
Define a imagem base para construção. Todas as instruções seguintes serão executadas em cima dela.
**Exemplo:**
```
FROM openjdk:11
```
- Usamos a imagem oficial do OpenJDK 11 para garantir que o Java está disponível.
---
### 2. `WORKDIR` (Diretório de Trabalho)
**O que faz?**
Cria um diretório dentro do container e define-o como padrão para comandos subsequentes (como `COPY`, `RUN`).
**Exemplo:**
```
WORKDIR /app
```
- Todos os comandos serão executados no diretório `/app`.
---
### 3. `COPY` vs `ADD` (Copiar Arquivos)
**O que fazem?**
Ambos copiam arquivos do host para a imagem. Prefira `COPY` para simplicidade.
**Exemplo:**
```
COPY Main.java .
```
- Copia `Main.java` do diretório atual do host para `/app` no container.
---
### 4. `RUN` (Executar Comandos)
**O que faz?**
Executa comandos durante a construção da imagem.
**Exemplo:**
```
RUN javac Main.java
```
- Compila o arquivo `Main.java` para gerar `Main.class`.
---
### 5. `ENV` (Variáveis de Ambiente)
**O que faz?**
Define variáveis de ambiente disponíveis no container.
**Exemplo:**
```
ENV APP_NAME="Meu App Java"
```
- Define uma variável `APP_NAME` que pode ser acessada pela aplicação via `System.getenv("APP_NAME")`.
---
### 6. `EXPOSE` (Expor Portas)
**O que faz?**
Documenta a porta que a aplicação usa (não publica a porta automaticamente).
**Exemplo:**
```
EXPOSE 8080
```
- Indica que a aplicação escuta na porta 8080. Para mapear a porta, use `p 8080:8080` no `docker run`.
---
### 7. `USER` (Definir Usuário)
**O que faz?**
Define o usuário que executará os próximos comandos (melhora segurança).
**Exemplo:**
```
RUN adduser --disabled-password appuser
USER appuser
```
- Cria um usuário `appuser` e muda para ele, evitando executar o container como `root`.
---
### 8. `CMD` vs `ENTRYPOINT` (Comando Padrão)
**O que fazem?**
Definem o comando executado ao iniciar o container.
- `**CMD**`: Permite substituir o comando ao executar o container.
- `**ENTRYPOINT**`: Define um comando fixo (pode ser combinado com `CMD`).
**Exemplo com** `**CMD**`**:**
```
CMD ["java", "Main"]
```
- Inicia a aplicação Java quando o container for executado.
---
## 🚀 Dockerfile Completo
```
# Imagem base com Java 11
FROM openjdk:11
# Define o diretório de trabalho
WORKDIR /app
# Copia o arquivo fonte para o container
COPY Main.java .
# Compila o código Java
RUN javac Main.java
# Define variáveis de ambiente
ENV APP_NAME="Meu App Java"
# Expõe a porta 8080
EXPOSE 8080
# Cria e muda para um usuário não-root
RUN adduser --disabled-password appuser
USER appuser
# Comando para executar a aplicação
CMD ["java", "Main"]
```
---
## Como Usar
1. Salve o Dockerfile e `Main.java` no mesmo diretório.
2. Construa a imagem:
    
	```bash
	docker build -t meu-app-java .
	```
    
3. Execute o container:
    
	```bash
	docker run -p 8080:8080 meu-app-java
	```
    
4. Acesse `http://localhost:8080` no navegador.
---
## Principais Pontos
- Use `FROM` para escolher uma imagem base adequada ao seu projeto.
- `WORKDIR` organiza o ambiente e evita conflitos de caminhos.
- Prefira `COPY` para clareza, a menos que precise de funcionalidades específicas do `ADD`.
- `USER` melhora a segurança ao evitar executar como `root`.
- `CMD` é ideal para comandos padrão, enquanto `ENTRYPOINT` é útil para comandos fixos.