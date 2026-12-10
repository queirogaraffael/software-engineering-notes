### **Objetivo**
Este guia ensinará você a containerizar uma aplicação simples de lista de tarefas (todo list) desenvolvida em Node.js, utilizando Docker. Não é necessário conhecimento prévio em JavaScript ou Node.js.
---
### **Pré-requisitos**
1. **Docker Desktop** instalado (versão mais recente).
2. **Git Client** instalado.
3. **IDE ou editor de texto** (recomendado: Visual Studio Code).
---
### **Passo a Passo**
### **1. Obter o Código-Fonte da Aplicação**
Primeiro, clone o repositório da aplicação em sua máquina:
```bash
git clone https://github.com/docker/getting-started-app.git
```
**Estrutura do diretório clonado**:
```
getting-started-app/
├── .dockerignore
├── package.json
├── README.md
├── spec/
├── src/
└── yarn.lock
```
---
### **2. Criar o Dockerfile**
O Dockerfile é um arquivo de texto que define as etapas para construir a imagem do container.
- No diretório `getting-started-app`, crie um arquivo chamado **Dockerfile** com o conteúdo abaixo:
```
# syntax=docker/dockerfile:1
FROM node:lts-alpine
WORKDIR /app
COPY . .
RUN yarn install --production
CMD ["node", "src/index.js"]
EXPOSE 3000
```
**Explicação das instruções**:
- `FROM node:lts-alpine`: Usa uma imagem base leve do Node.js com Alpine Linux.
- `WORKDIR /app`: Define o diretório de trabalho dentro do container.
- `COPY . .`: Copia todos os arquivos do diretório atual para o container.
- `RUN yarn install --production`: Instala as dependências da aplicação.
- `CMD ["node", "src/index.js"]`: Comando padrão para iniciar a aplicação.
- `EXPOSE 3000`: Expõe a porta 3000 do container.
---
### **3. Construir a Imagem Docker**
Execute o comando abaixo no terminal, dentro do diretório `getting-started-app`:
```bash
cd /caminho/para/getting-started-app  # Substitua pelo caminho correto
docker build -t getting-started .
```
**Detalhes**:
- `t getting-started`: Nomeia a imagem como `getting-started`.
- O `.` no final indica que o Dockerfile está no diretório atual.
---
### **4. Executar o Container**
Inicie a aplicação em um container com o comando:
```bash
docker run -d -p 127.0.0.1:3000:3000 getting-started
```
**Flags explicadas**:
- `d`: Executa o container em segundo plano (_detached mode_).
- `p 127.0.0.1:3000:3000`: Mapeia a porta 3000 do container para `localhost:3000` na sua máquina.
---
### **5. Acessar a Aplicação**
Abra seu navegador e acesse:
```
http://localhost:3000
```
**Funcionalidades da aplicação**:
- Adicione, marque como concluído ou remova itens da lista.
- Os dados são armazenados em um backend simulado.
---
### **6. Verificar o Container em Execução**
No terminal, execute:
```bash
docker ps
```
A saída mostrará algo como:
```
CONTAINER ID   IMAGE             COMMAND                  STATUS         PORTS                      NAMES
df784548666d   getting-started   "docker-entrypoint.s…"   2 minutes ago   Up 2 minutes   127.0.0.1:3000->3000/tcp   NOME_DO_CONTAINER
```
---
### **Resumo**
1. Clone o repositório.
2. Crie um Dockerfile para definir a imagem.
3. Construa a imagem com `docker build`.
4. Execute o container com `docker run`.
5. Acesse a aplicação via navegador.
**Pronto! Sua aplicação está containerizada e funcionando localmente.**
---
**Notas Adicionais**:
- Para parar o container, use `docker stop <CONTAINER_ID>`.
- Para remover a imagem, utilize `docker rmi getting-started`. (o container precisa ser excluido primeiro)
_Fonte adaptada de: [Documentação Oficial do Docker](https://docs.docker.com/get-started/workshop/02_our_app/)_