# Introdução ao Dockerfile
O **Dockerfile** é um arquivo de instruções que permite definir, passo a passo, como construir uma imagem Docker. Cada comando presente no Dockerfile desempenha um papel específico na criação do ambiente de execução da sua aplicação. A seguir, veja os principais comandos e como eles colaboram para a criação de uma imagem:
### FROM
O comando **FROM** é o ponto de partida de qualquer Dockerfile. Ele define a imagem base a ser utilizada, que pode ser um sistema operacional ou uma imagem já customizada. Exemplo:
```
FROM ubuntu:20.04
```
Essa linha indica que a imagem será construída a partir do Ubuntu 20.04.
### WORKDIR
O comando **WORKDIR** define o diretório de trabalho dentro do container. É nesse diretório que os comandos seguintes serão executados, facilitando a organização dos arquivos e operações. Exemplo:
```
WORKDIR /app
```
Isso significa que todas as operações subsequentes ocorrerão dentro do diretório `/app`.
### COPY e ADD
Ambos os comandos são utilizados para copiar arquivos e diretórios para dentro da imagem.
- **COPY** é indicado para copiar arquivos locais para o container.
- **ADD** tem funcionalidades extras, como descompactar arquivos automaticamente ou fazer download de conteúdos via URL.
    
	Exemplo com COPY:
    
```
COPY . /app
```
Aqui, todo o conteúdo do diretório atual é copiado para `/app` dentro do container.
### RUN
O comando **RUN** executa comandos durante a construção da imagem, permitindo instalar pacotes, compilar códigos ou configurar o ambiente. Cada comando RUN cria uma nova camada na imagem. Exemplo:
```
RUN apt-get update && apt-get install -y python3
```
Esse comando atualiza os repositórios do sistema e instala o Python 3.
### ENV
O comando **ENV** define variáveis de ambiente que ficarão disponíveis dentro do container. Isso é útil para configurar parâmetros que a aplicação pode utilizar. Exemplo:
```
ENV PORT=8080
```
Dessa forma, a variável `PORT` será definida como `8080`.
### EXPOSE
O comando **EXPOSE** informa ao Docker quais portas o container vai utilizar, facilitando o mapeamento entre a máquina host e o container. Exemplo:
```
EXPOSE 8080
```
Isso indica que a aplicação estará ouvindo na porta 8080.
### USER
O comando **USER** define qual usuário o container utilizará para executar os processos. Essa prática melhora a segurança, evitando a execução de processos como root. Exemplo:
```
USER appuser
```
Aqui, o usuário `appuser` será utilizado para executar os comandos no container.
### CMD
O comando **CMD** especifica o comando padrão que será executado quando o container iniciar. Ele pode ser sobrescrito durante a criação do container com a opção `docker run`. Exemplo:
```
CMD ["python3", "app.py"]
```
Essa linha define que, por padrão, o container executará o script `app.py` com o Python 3.
### ENTRYPOINT
O comando **ENTRYPOINT** também define um comando padrão, mas difere do CMD por não ser facilmente sobrescrito. Ele é ideal para configurar o container para funcionar como um executável único. Pode ser utilizado em conjunto com o CMD, que passará argumentos para o ENTRYPOINT. Exemplo:
```
ENTRYPOINT ["python3", "app.py"]
```
Essa instrução garante que o comando principal do container seja sempre o script `app.py`.
---
**Resumo:**
Um Dockerfile permite criar imagens customizadas de forma automatizada. Iniciamos definindo uma imagem base com o **FROM**, configuramos o ambiente de trabalho com o **WORKDIR** e copiamos os arquivos necessários usando **COPY** ou **ADD**. Em seguida, instalamos dependências e realizamos configurações com **RUN** e **ENV**. Portas são expostas com **EXPOSE**, e a execução é definida por meio dos comandos **USER**, **CMD** e **ENTRYPOINT**.
Essa abordagem modular e organizada torna o Dockerfile uma ferramenta poderosa para padronizar e replicar ambientes de desenvolvimento e produção.
---
[[Introdução ao Dockerfile- Comandos Essenciais com Exemplo Java]]