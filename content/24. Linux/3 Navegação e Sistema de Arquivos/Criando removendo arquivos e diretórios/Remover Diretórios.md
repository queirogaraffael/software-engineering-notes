- `**rmdir**`: Remove diretórios vazios.
    
	```bash
	rmdir nome_do_diretório
	```
    
	Para remover vários diretórios vazios:
    
	```bash
	rmdir diretório1 diretório2
	```
    
	Para forçar a remoção de diretórios vazios sem pedir confirmação:
    
	```bash
	rmdir -p caminho/para/diretório
	```
    
- `**rm -r**`: Remove diretórios e seu conteúdo recursivamente.
    
	```bash
	rm -r nome_do_diretório
	```
    
	Para forçar a remoção sem pedir confirmação (atenção, pois isso não pedirá confirmação antes de deletar):
    
	```bash
	rm -rf nome_do_diretório
	```
    
### Exemplos
1. **Remover um diretório vazio chamado** `**temp**`**:**
    
	```bash
	rmdir temp
	```
    
2. **Remover um diretório e todo o seu conteúdo chamado** `**backup**`**:**
    
	```bash
	rm -r backup
	```
    
3. **Remover um diretório e todo o seu conteúdo sem pedir confirmação:**
    
	```bash
	rm -rf backup
	```
    
### Observações
- **Usar** `**rmdir**`: Apenas se o diretório estiver vazio. Se o diretório contiver arquivos ou subdiretórios, você precisará usar `rm -r`.