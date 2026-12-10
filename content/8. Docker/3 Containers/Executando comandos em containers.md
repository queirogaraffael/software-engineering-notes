Para listar os arquivos e diretórios no sistema de arquivos de um container Docker, você pode usar o comando `docker exec` para executar um comando dentro do container. Aqui está um exemplo de como fazer isso:
1. **Obtenha o ID ou nome do container:**
    
	Você pode listar todos os containers em execução com:
    
	```bash
	docker ps
	```
    
	Isso retornará uma lista de containers em execução, incluindo seus IDs e nomes.
    
2. **Execute o comando** `**ls**` **no container:**
    
	Substitua `container_id` pelo ID ou nome do container que você obteve no passo anterior. Execute o seguinte comando para listar os arquivos e diretórios na raiz do sistema de arquivos do container:
    
	```bash
	docker exec container_id ls -l
	```
    
	Para listar arquivos e diretórios em um diretório específico dentro do container, você pode especificar o caminho:
    
	```bash
	docker exec container_id ls -l /caminho/do/diretório
	```
    
Se você precisar de mais detalhes ou de uma visualização mais profunda, pode usar o comando `bash` ou `sh` para abrir um shell no container e explorar interativamente:
```bash
docker exec -it container_id /bin/bash
```
ou, se o container não tiver o `bash`:
```bash
docker exec -it container_id /bin/sh
```
Depois de estar dentro do shell do container, você pode usar comandos como `ls`, `cd`, e `pwd` para navegar e listar arquivos e diretórios.