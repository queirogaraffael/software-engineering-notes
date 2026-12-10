Para nomear um contêiner no Docker, você pode usar a opção `--name` ao iniciar o contêiner com o comando `docker run`. Aqui está um exemplo básico:
```bash
docker run --name meu_container -d imagem
```
Neste comando:
- `-name meu_container` especifica o nome do contêiner como "meu_container".
- `d` executa o contêiner em segundo plano (detached mode).
- `imagem` é o nome da imagem Docker que você deseja usar para criar o contêiner.
Se o contêiner já estiver em execução e você quiser renomeá-lo, pode usar o comando `docker rename`:
```bash
docker rename nome_antigo novo_nome
```
Por exemplo:
```bash
docker rename meu_container meu_novo_container
```
Isso mudará o nome do contêiner de "meu_container" para "meu_novo_container".