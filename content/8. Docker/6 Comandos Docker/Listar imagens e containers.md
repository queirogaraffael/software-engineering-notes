Para listar contêineres e imagens Docker, você pode usar os comandos `docker ps` e `docker images`, respectivamente. Aqui estão os detalhes sobre como usar cada um desses comandos:
### Listar Contêineres
O comando `docker ps` é usado para listar contêineres em execução. A sintaxe básica é:
```
docker ps [opções]
```
### Opções Comuns do `docker ps`:
- `a`: Mostra todos os contêineres, incluindo os que estão parados.
- `q`: Apenas mostra os IDs dos contêineres.
- `f`: Filtra os contêineres com base em condições específicas.
### Exemplos:
1. Listar todos os contêineres em execução:
    
	```
	docker ps
	```
    
2. Listar todos os contêineres, incluindo os parados:
    
	```
	docker ps -a
	```
    
3. Mostrar apenas os IDs dos contêineres:
    
	```
	docker ps -q
	```
    
  
  
### Listar Imagens
O comando `docker images` é usado para listar imagens Docker disponíveis localmente. A sintaxe básica é:
```
docker images [opções]
```
### Opções Comuns do `docker images`:
- `a`: Mostra todas as imagens, incluindo as intermediárias.
- `q`: Apenas mostra os IDs das imagens.
- `-digests`: Mostra os digestos das imagens.
### Exemplos:
1. Listar todas as imagens:
    
	```
	docker images
	```
    
2. Listar todas as imagens, incluindo as intermediárias:
    
	```
	docker images -a
	```
    
3. Mostrar apenas os IDs das imagens:
    
	```
	docker images -q
	```
    
### Resumo
- `docker ps`: Lista os contêineres em execução.
- `docker images`: Lista as imagens Docker disponíveis localmente.
Esses comandos são fundamentais para gerenciar contêineres e imagens Docker em seu ambiente de desenvolvimento ou produção.