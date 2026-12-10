Este documento apresenta os principais comandos para o gerenciamento de imagens no Docker, incluindo a listagem, busca, transferência, criação e remoção de imagens. Com essas ferramentas, você poderá manipular as imagens de forma eficiente e manter seu ambiente organizado.
---
## 1. Listar e Buscar Imagens
### Listar Imagens
- **Comando:** `docker images`
- **Descrição:** Exibe todas as imagens disponíveis localmente, mostrando informações como repositório, tag, ID da imagem, data de criação e tamanho.
- **Exemplo de Uso:**
    
	```bash
	docker images
	```
    
### Buscar Imagens
- **Comando:** `docker search`
- **Descrição:** Permite pesquisar por imagens no Docker Hub ou em outros registries, facilitando encontrar a imagem desejada.
- **Exemplo de Uso:**
    
	```bash
	docker search nome-da-imagem
	```
    
---
## 2. Fazer Pull e Push de Imagens
### Pull de Imagens
- **Comando:** `docker pull`
- **Descrição:** Baixa uma imagem do repositório remoto para o ambiente local, possibilitando o uso offline.
- **Exemplo de Uso:**
    
	```bash
	docker pull nome-da-imagem:tag
	```
    
### Push de Imagens
- **Comando:** `docker push`
- **Descrição:** Envia uma imagem local para um repositório remoto, permitindo compartilhamento e versionamento.
- **Exemplo de Uso:**
    
	```bash
	docker push nome-da-imagem:tag
	```
    
---
## 3. Criar Novas Imagens
### Build (Construir Imagens)
- **Comando:** `docker build`
- **Descrição:** Constrói uma nova imagem a partir de um Dockerfile, que contém todas as instruções necessárias para configurar o ambiente da imagem.
- **Exemplo de Uso:**
    
	```bash
	docker build -t nome-da-imagem:tag .
	```
    
- `docker build` → Comando para construir uma imagem a partir de um `Dockerfile`.
- `t nome-da-imagem:tag` → Define o nome e a tag da imagem.
- `.` → Indica que o **contexto de build** é o diretório atual (onde está o `Dockerfile`).
### Commit (Criar Imagens a Partir de Contêineres)
- **Comando:** `docker commit`
- **Descrição:** Cria uma nova imagem a partir de um contêiner em execução ou parado, preservando as alterações realizadas.
- **Exemplo de Uso:**
    
	```bash
	docker commit id-do-container nome-da-imagem:tag
	```
    
### Tag (Marcar Imagens)
- **Comando:** `docker tag`
- **Descrição:** Atribui uma nova tag a uma imagem existente, facilitando a identificação e o versionamento.
- **Exemplo de Uso:**
    
	```bash
	docker tag id-da-imagem nome-do-repositorio/nome-da-imagem:tag
	```
    
---
## 4. Remover Imagens
- **Comando:** `docker rmi`
- **Descrição:** Remove uma ou mais imagens do ambiente local, liberando espaço e mantendo a organização.
- **Exemplo de Uso:**
    
	```bash
	docker rmi nome-da-imagem:tag
	```
    

> Nota:
> 
> Ao remover imagens, certifique-se de que elas não estão sendo utilizadas por nenhum contêiner ativo ou parados. Em caso de dependências, o Docker pode impedir a remoção para evitar erros.
---
## Conclusão
O gerenciamento de imagens é uma etapa crucial no uso do Docker. Ao dominar esses comandos, você será capaz de:
- **Localizar e organizar** as imagens disponíveis.
- **Transferir** imagens entre repositórios e ambientes.
- **Criar e customizar** novas imagens conforme suas necessidades.
- **Manter o ambiente limpo** removendo imagens obsoletas ou não utilizadas.
Essas práticas não só otimizam o uso do Docker, mas também contribuem para um ambiente mais seguro e eficiente. Em próximos documentos, podemos detalhar exemplos práticos e cenários avançados para cada um desses tópicos.