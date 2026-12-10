### Como Remover um Container do Docker
1. **Liste os Containers:**
    
	```bash
	docker ps -a
	```
    
	Isso mostra todos os containers, incluindo os parados.
    
2. **Parar o Container (se necessário):**
    
	Se o container estiver em execução, pare-o com:
    
	```bash
	docker stop <container_id_or_name>
	```
    
3. **Remover o Container:**
    
	Remova o container com:
    
	```bash
	docker rm <container_id_or_name>
	```
    
	Se quiser parar e remover em uma só linha, use:
    
	```bash
	docker rm -f <container_id_or_name>
	```