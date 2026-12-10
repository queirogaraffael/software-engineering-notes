O comando `docker build` é usado para criar uma imagem Docker a partir de um Dockerfile. A sintaxe básica do comando `docker build` é a seguinte:
```
docker build [opções] caminho_do_contexto
```
Vamos explorar a sintaxe e os componentes `opções` e `caminho_do_contexto`, juntamente com exemplos práticos.
### Sintaxe do Comando
- `docker build`: O comando básico para construir uma imagem Docker.
- `[opções]`: Várias opções que podem ser usadas para personalizar o processo de construção.
- `caminho_do_contexto`: O caminho para o diretório contendo o Dockerfile e outros arquivos necessários para a construção da imagem.
### Exemplos de Opções
Aqui estão algumas das opções mais comuns:
- `t` ou `-tag`: Define uma tag (nome) para a imagem construída.
- `f` ou `-file`: Especifica um Dockerfile alternativo (por padrão, o Dockerfile no diretório atual é usado).
- `-no-cache`: Constrói a imagem sem usar o cache.
- `-build-arg`: Define variáveis de ambiente que podem ser usadas durante a construção.
## Exemplo Detalhado
Vamos analisar alguns exemplos detalhados para entender como usar o comando `docker build`.
### 1. Construir uma imagem com uma tag específica
Este comando cria uma imagem a partir do Dockerfile no diretório atual e a nomeia como `minha_imagem:v1`:
```
docker build -t minha_imagem:v1 .
```
- `t minha_imagem:v1`: Nomeia a imagem como `minha_imagem` com a tag `v1`.
- `.`: Indica que o contexto de construção é o diretório atual.
### 2. Usar um Dockerfile alternativo
Este comando especifica um Dockerfile localizado em um caminho diferente (`Dockerfile.dev`):
```
docker build -f Dockerfile.dev -t minha_imagem_dev:v1 .
```
- `f Dockerfile.dev`: Usa `Dockerfile.dev` em vez do Dockerfile padrão.
- `t minha_imagem_dev:v1`: Nomeia a imagem como `minha_imagem_dev` com a tag `v1`.
- `.`: Indica que o contexto de construção é o diretório atual.
### 3. Construir uma imagem sem usar o cache
Este comando cria uma imagem a partir do Dockerfile no diretório atual sem utilizar o cache:
```
docker build --no-cache -t minha_imagem:v2 .
```
- `-no-cache`: Força a reconstrução de todas as camadas sem usar o cache existente.
- `t minha_imagem:v2`: Nomeia a imagem como `minha_imagem` com a tag `v2`.
- `.`: Indica que o contexto de construção é o diretório atual.
### 4. Passar argumentos de construção
Este comando define um argumento de construção (`ENV_VAR`) que pode ser usado no Dockerfile:
```
docker build --build-arg ENV_VAR=valor -t minha_imagem:v3 .
```
- `-build-arg ENV_VAR=valor`: Define a variável de ambiente `ENV_VAR` com o valor `valor` durante a construção.
- `t minha_imagem:v3`: Nomeia a imagem como `minha_imagem` com a tag `v3`.
- `.`: Indica que o contexto de construção é o diretório atual.
### Dockerfile Exemplo
Aqui está um exemplo simples de Dockerfile para ilustrar os conceitos:
```
# Usar uma imagem base oficial do Node.js
FROM node:14
# Definir o diretório de trabalho dentro do contêiner
WORKDIR /app
# Copiar o package.json e o package-lock.json
COPY package*.json ./
# Instalar as dependências
RUN npm install
# Copiar o código da aplicação
COPY . .
# Expor a porta da aplicação
EXPOSE 3000
# Definir o comando padrão a ser executado
CMD ["node", "app.js"]
```
Para construir uma imagem usando este Dockerfile, você poderia usar o comando:
```
docker build -t minha_app_node .
```
Esse comando cria uma imagem Docker nomeada `minha_app_node` usando o Dockerfile e os arquivos no diretório atual.
Estas são as noções básicas do comando `docker build` e como você pode utilizá-lo para criar imagens Docker personalizadas.