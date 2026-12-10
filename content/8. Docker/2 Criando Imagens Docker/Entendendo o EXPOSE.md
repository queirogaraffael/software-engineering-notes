![[1. Engenharia de Software/attachments/23b73425-a258-428d-bdb3-aa72f85ed9ee/Attachments/Untitled.png|Untitled.png]]
## O que é o `EXPOSE`?
Imagine que seu container é uma casa:
- `EXPOSE` é como avisar "nesta casa tem uma porta na sala (porta 8080)"
- Mas isso **não** significa que a porta da rua está aberta para entrar
## Exemplo Básico
```
FROM openjdk:17
COPY app.jar .
EXPOSE 8080   # Avisa que o app dentro do container usa a porta 8080
CMD ["java", "-jar", "app.jar"]
```
## Como realmente liberar o acesso?
Precisamos de 2 passos:
1. No Dockerfile (só avisa):
```
EXPOSE 8080
```
1. Ao rodar o container (libera de verdade):
```bash
docker run -p 8080:8080 minha-app
```
## Diferença Fácil
|   |   |   |
|---|---|---|
|Comando|Onde usa|O que faz|
|`EXPOSE`|No Dockerfile|Só avisa qual porta o app usa|
|`-p`|No `docker run`|Libera a porta para acessar de fora|
## Exemplo Real com Spring Boot
1. Seu app Spring roda na porta 8080
2. No Dockerfile:
```
FROM openjdk:17
COPY target/app.jar .
EXPOSE 8080   # Documenta que o app usa porta 8080
CMD ["java", "-jar", "app.jar"]
```
1. Para acessar pelo seu computador:
```bash
docker build -t minha-app .
docker run -p 8080:8080 minha-app
```
Agora você pode acessar em: [http://localhost:8080](http://localhost:8080/)
## Resumo Simples
1. `EXPOSE` = Documentação (avisa qual porta o app usa)
2. `p` = Permissão (libera a porta para acesso externo)
3. Sem o `p`, mesmo com `EXPOSE`, ninguém de fora acessa
Pronto! Agora você já sabe o essencial sobre `EXPOSE`