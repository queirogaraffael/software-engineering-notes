## 1. Listar Imagens Existentes
Para começar, listamos as imagens Docker existentes no sistema para identificar a imagem que queremos marcar. Use o seguinte comando:
```bash
docker images
```
Exemplo de saída:
```
REPOSITORY      TAG       IMAGE ID       CREATED          SIZE
meuapp          latest    abc123456789   2 days ago       200MB
```
Aqui, `meuapp` é o nome do repositório, `latest` é a tag atual, e `abc123456789` é o ID da imagem.
## 2. Adicionar uma Nova Tag
Para adicionar uma nova tag a uma imagem, usamos o comando `docker tag`. Suponha que queremos adicionar a tag `v1.0` à imagem com o ID `abc123456789`.
```bash
docker tag abc123456789 meuapp:v1.0
```
Isso adiciona a tag `meuapp:v1.0` à imagem com o ID `abc123456789`.
## 3. Verificar as Tags da Imagem
Para verificar se a nova tag foi adicionada corretamente, listamos novamente as imagens:
```bash
docker images
```
Exemplo de saída:
```
REPOSITORY      TAG       IMAGE ID       CREATED          SIZE
meuapp          latest    abc123456789   2 days ago       200MB
meuapp          v1.0      abc123456789   2 days ago       200MB
```
Agora, a imagem `abc123456789` possui duas tags: `latest` e `v1.0`.
## 4. Adicionar Múltiplas Tags
Podemos adicionar outras tags, como `stable`, à mesma imagem:
```bash
docker tag abc123456789 meuapp:stable
```
Listando as imagens novamente:
```bash
docker images
```
Exemplo de saída:
```
REPOSITORY      TAG       IMAGE ID       CREATED          SIZE
meuapp          latest    abc123456789   2 days ago       200MB
meuapp          v1.0      abc123456789   2 days ago       200MB
meuapp          stable    abc123456789   2 days ago       200MB
```
Agora, a imagem `abc123456789` tem três tags: `latest`, `v1.0`, e `stable`.
## 5. Taguear a Imagem para um Repositório Remoto
Para empurrar uma imagem para um registro remoto, como o Docker Hub, é necessário taguear a imagem com o nome do repositório remoto. Suponha que seu nome de usuário no Docker Hub é `usuario` e você deseja empurrar a imagem `meuapp` com a tag `v1.0`.
```bash
docker tag abc123456789 usuario/meuapp:v1.0
```
Isso cria uma nova tag para a imagem com o formato necessário para o Docker Hub (`usuario/meuapp:v1.0`).
## 6. Login no Docker Hub
Antes de empurrar a imagem, é necessário fazer login no Docker Hub:
```bash
docker login
```
Isso solicitará seu nome de usuário e senha. Após o login, você poderá empurrar a imagem.
## 7. Empurrar a Imagem para o Docker Hub
Agora, empurre a imagem tagueada para o Docker Hub:
```bash
docker push usuario/meuapp:v1.0
```
Isso envia a imagem `usuario/meuapp:v1.0` para o Docker Hub.
## 8. Taguear e Empurrar Múltiplas Tags
Para empurrar múltiplas tags para a mesma imagem, repita o processo de tagueamento e empurre cada tag:
```bash
docker tag abc123456789 usuario/meuapp:latest
docker push usuario/meuapp:latest
docker tag abc123456789 usuario/meuapp:stable
docker push usuario/meuapp:stable
```
Neste exemplo, a imagem com o ID `abc123456789` é tagueada e empurrada com as tags `latest` e `stable` para o Docker Hub.