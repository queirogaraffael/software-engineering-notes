## **1. Por Que Criar um Usuário?**
Executar containers como **root** (usuário padrão) é uma má prática de segurança. Criar um usuário dedicado:
- Reduz riscos de ataques (privilege escalation).
- Segue o princípio do menor privilégio.
- É exigido em ambientes restritos (ex: Kubernetes com políticas de segurança).
---
## **2. Instruções Principais no Dockerfile**
### `**RUN useradd**` **ou** `**RUN adduser**`
Usado para criar um usuário e grupo no sistema Linux da imagem.
- `**useradd**`: Mais comum em distribuições baseadas em Debian/Ubuntu.
- `**adduser**`: Mais amigável em Alpine ou outras distros (oferece opções interativas).
### `**USER**`
Define o usuário padrão que executará os próximos comandos e o processo do container.
---
## **3. Passos Básicos**
### **3.1 Criar um Usuário e Grupo**
Exemplo em uma imagem **Debian/Ubuntu**:
```
RUN useradd -m -u 1001 -s /bin/bash meuusuario
```
- `**m**`: Cria o diretório home (`/home/meuusuario`).
- `**u 1001**`: Define um UID específico (evita conflitos com o host).
- `**s /bin/bash**`: Define o shell padrão.
Exemplo em **Alpine**:
```
RUN adduser -D -u 1001 meuusuario
```
- `**D**`: Não cria um diretório home (use `h /caminho` para definir).
---
### **3.2 Definir Permissões**
Antes de alternar para o usuário, garanta que ele tenha acesso aos arquivos necessários:
```
COPY --chown=meuusuario:meuusuario . /app
WORKDIR /app
```
---
### **3.3 Alternar para o Usuário**
```
USER meuusuario
```
- Todos os comandos após `USER` serão executados como `meuusuario`.
---
## **4. Exemplo Completo de Dockerfile**
```
FROM ubuntu:22.04
# Atualiza pacotes e instala dependências
RUN apt-get update && apt-get install -y python3
# Cria um usuário e grupo
RUN useradd -m -u 1001 -s /bin/bash appuser
# Copia os arquivos da aplicação com permissões corretas
COPY --chown=appuser:appuser . /app
WORKDIR /app
# Alterna para o usuário não-root
USER appuser
# Comando padrão
CMD ["python3", "app.py"]
```
---
## **5. Considerações Importantes**
### **5.1 UID/GID Fixos**
Defina UID/GID explícitos (ex: `-u 1001`) para evitar conflitos de permissão ao montar volumes.
### **5.2 Diretórios do Sistema**
Alguns diretórios (como `/var/lib`) podem exigir permissões especiais. Use `RUN chown` se necessário:
```
RUN mkdir /dados && chown appuser:appuser /dados
```
### **5.3 Executando Serviços**
Se o processo precisar de portas privilegiadas (ex: porta 80), ajuste:
- Use `setcap` para dar permissões específicas.
- Ou exponha uma porta acima de 1024 (ex: 8080).
---
## **6. Melhores Práticas**
1. **Nunca execute como root**: Sempre defina `USER` antes de `CMD`/`ENTRYPOINT`.
2. **Use imagens oficiais**: Muitas já incluem usuários não-root (ex: `node:alpine` usa usuário `node`).
3. **Evite usar** `**sudo**`: Se precisar de privilégios temporários, revise a arquitetura da aplicação.
---
## **7. Problemas Comuns**
### **Erro de Permissão ao Copiar Arquivos**
Se você copiar arquivos antes de criar o usuário, use `--chown` no `COPY`:
```
COPY --chown=appuser:appuser . /app
```
### **Diretório Home Não Existente**
Em imagens como Alpine, use `-h` para definir o diretório home:
```
RUN adduser -D -u 1001 -h /app appuser
```
---
## **8. Exemplo com Multi-Stage Build**
```
# Estágio de build (usa root para instalar dependências)
FROM maven:3.8.6 AS build
COPY . /src
WORKDIR /src
RUN mvn package
# Estágio final (usa usuário não-root)
FROM openjdk:17-jdk-slim
RUN useradd -m -u 1001 appuser
USER appuser
COPY --from=build --chown=appuser:appuser /src/target/app.jar /app/app.jar
CMD ["java", "-jar", "/app/app.jar"]
```
---