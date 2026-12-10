Este documento aborda o uso de volumes no Docker, desde a criação e gerenciamento até a montagem em contêineres. Os volumes são fundamentais para persistir dados e compartilhar informações entre contêineres ou entre o contêiner e o sistema hospedeiro.
---
## 1. Criar e Gerenciar Volumes
### docker volume create
- **Descrição:**
    
	Cria um novo volume para ser utilizado pelos contêineres, permitindo armazenar dados de forma persistente.
    
- **Exemplo de Uso:**
    
	```bash
	docker volume create meu_volume
	```
    
### docker volume ls
- **Descrição:**
    
	Lista todos os volumes existentes no sistema, facilitando a verificação dos volumes disponíveis.
    
- **Exemplo de Uso:**
    
	```bash
	docker volume ls
	```
    
### docker volume rm
- **Descrição:**
    
	Remove um ou mais volumes que não estão mais em uso.
    
- **Exemplo de Uso:**
    
	```bash
	docker volume rm meu_volume
	```
    
	> Nota:
	> 
	> Certifique-se de que o volume não esteja sendo utilizado por nenhum contêiner ativo antes de removê-lo.
    
---
## 2. Montar Volumes em Contêineres
### Uso do Parâmetro `v` ou `-mount`
- **Descrição:**
    
	Ao iniciar um contêiner, você pode montar um volume para que os dados sejam persistidos e compartilhados. Existem duas formas principais de especificar o mapeamento de volumes:
    
### Com o Parâmetro `v`
- **Sintaxe:**
    
	`docker run -v [nome_do_volume]:[caminho_no_contêiner]`
    
- **Exemplo de Uso:**
    
	```bash
	docker run -d -v meu_volume:/app/data --name meu_container nome_da_imagem
	```
    
	_Neste exemplo, o volume `meu_volume` é montado no diretório `/app/data` dentro do contêiner._
    
### Com o Parâmetro `-mount`
- **Sintaxe:**
    
	`docker run --mount source=[nome_do_volume],target=[caminho_no_contêiner]`
    
- **Exemplo de Uso:**
    
	```bash
	docker run -d --mount source=meu_volume,target=/app/data --name meu_container nome_da_imagem
	```
    
	_Esta abordagem oferece uma sintaxe mais explícita e flexível, ideal para configurações mais complexas._
    
---
## Conclusão
O uso de volumes no Docker é essencial para garantir a persistência dos dados, mesmo após a remoção ou reinicialização dos contêineres. Ao dominar os comandos de criação e gerenciamento (`docker volume create`, `docker volume ls`, `docker volume rm`) e as opções de montagem (`-v` e `--mount`), você pode configurar ambientes que preservem os dados críticos das suas aplicações e facilitam a manutenção e a escalabilidade do seu ambiente Docker.