Este documento aborda os principais comandos do Docker Compose, uma ferramenta que simplifica a definição e execução de aplicações multi-contêiner. Com o Docker Compose, é possível iniciar, parar, construir e gerenciar serviços de forma integrada, facilitando o desenvolvimento e a manutenção de ambientes complexos.
---
## 1. Iniciar e Parar Serviços
### docker-compose up
- **Descrição:**
    
	Este comando inicia e monta os serviços definidos em um arquivo `docker-compose.yml`. Ele cria contêineres, redes e volumes necessários, além de iniciar os contêineres em sequência.
    
- **Exemplo de Uso:**
    
	```bash
	docker-compose up
	```
    
- **Opção Útil:**
	- `d`: Inicia os serviços em modo "detached" (em segundo plano), liberando o terminal.
        
		```bash
		docker-compose up -d
		```
        
### docker-compose down
- **Descrição:**
    
	Para e remove os contêineres, redes e volumes criados pelo `docker-compose up`. É útil para limpar o ambiente e liberar recursos.
    
- **Exemplo de Uso:**
```bash
docker-compose down
```
[[Remover imagens e volumes]]
---
## 2. Listar, Construir e Remover Serviços
### docker-compose build
- **Descrição:**
    
	Constrói ou reconstrói as imagens dos serviços definidos no `docker-compose.yml`. Esse comando é utilizado quando há alterações no Dockerfile ou na configuração dos serviços.
    
- **Exemplo de Uso:**
    
	```bash
	docker-compose build
	```
    
### docker-compose rm
- **Descrição:**
    
	Remove os contêineres parados associados aos serviços definidos no Docker Compose. Isso ajuda a manter o ambiente limpo, removendo contêineres que não estão mais em uso.
    
- **Exemplo de Uso:**
    
	```bash
	docker-compose rm
	```
    
- **Opção Útil:**
	- `f`: Força a remoção sem pedir confirmação.
        
		```bash
		docker-compose rm -f
		```
        
---
## 3. Executar Comandos em Contêineres Gerenciados pelo Compose
### docker-compose exec
- **Descrição:**
    
	Permite executar comandos dentro de um contêiner em execução gerenciado pelo Docker Compose. É ideal para tarefas de depuração, manutenção ou execução de scripts específicos sem precisar acessar diretamente o terminal do contêiner.
    
- **Exemplo de Uso:**
    
	```bash
	docker-compose exec nome_servico bash
	```
    
	_Nesse exemplo, o comando inicia uma sessão interativa (`bash`) no contêiner do serviço especificado._
    
---
## Conclusão
O Docker Compose simplifica o gerenciamento de ambientes multi-contêiner, permitindo:
- **Iniciar e parar serviços:** Com `docker-compose up` e `docker-compose down`, você pode configurar rapidamente todo o ambiente e, em seguida, desativá-lo de forma organizada.
- **Construir e limpar serviços:** Com `docker-compose build` e `docker-compose rm`, você mantém as imagens atualizadas e o ambiente livre de contêineres desnecessários.
- **Interagir com os contêineres:** O comando `docker-compose exec` oferece flexibilidade para acessar e gerenciar individualmente os serviços, facilitando tarefas de manutenção e depuração.
Esses comandos formam a base para um gerenciamento eficiente de aplicações em contêineres, garantindo que o ambiente se mantenha consistente e facilmente reproduzível em diferentes estágios do ciclo de desenvolvimento e produção.
[[Atualizando a Imagem da API no Docker Compose (Sem Parar Tudo)]]