- `**rm**`: Remove arquivos.
    
	```bash
	rm nome_do_arquivo.txt
	```
    
	Para remover vários arquivos ao mesmo tempo:
    
	```bash
	rm arquivo1.txt arquivo2.txt
	```
    
	Para forçar a remoção sem pedir confirmação (atenção, pois isso não pedirá confirmação antes de deletar):
    
	```bash
	rm -f nome_do_arquivo.txt
	```
    
- `**rm**` **com opções**:
	- `i`: Pede confirmação antes de remover cada arquivo.
        
		```bash
		rm -i nome_do_arquivo.txt
		```
        
### Exemplos
1. **Remover um arquivo chamado** `**documento.txt**`**:**
    
	```bash
	rm documento.txt
	```
    
2. **Remover vários arquivos:**
    
	```bash
	rm arquivo1.txt arquivo2.txt
	```