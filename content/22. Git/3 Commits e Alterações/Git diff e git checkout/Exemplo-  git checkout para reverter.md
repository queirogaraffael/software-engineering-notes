1. **Desfazer mudanças nos arquivos rastreados**:
    
	```
	git checkout -- .
	```
    
	Este comando restaura todos os arquivos rastreados ao estado do último commit.
    
2. **Remover arquivos não rastreados**:
    
	```
	git clean -df
	```
    
	Este comando remove todos os arquivos e diretórios não rastreados no diretório de trabalho.
    
### Exemplo Completo
Suponha que você tenha feito mudanças em vários arquivos e criou alguns novos arquivos não rastreados. Aqui está como desfazer todas essas mudanças:
1. **Verifique o status do repositório**:
    
	```
	git status
	```
    
	Isso mostrará os arquivos modificados e não rastreados.
    
2. **Desfazer mudanças nos arquivos rastreados**:
    
	```
	git checkout -- .
	```
    
3. **Remover arquivos não rastreados(novos arquivos adicionados)**:
    
	```
	git clean -df
	```
    
### Passo a Passo com Comandos
```
# Verifique o status do repositório
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)
        modified:   file1.java
        modified:   file2.java
        modified:   file3.java
Untracked files:
  (use "git add <file>..." to include in what will be committed)
        newfile1.java
        newfile2.java
# Desfazer mudanças nos arquivos rastreados
$ git checkout -- .
# Remover arquivos não rastreados
$ git clean -df
# Verifique novamente o status do repositório para confirmar que todas as mudanças foram desfeitas
$ git status
On branch master
nothing to commit, working tree clean
```
### Descrição dos Comandos
- `git checkout -- .`: Desfaz todas as mudanças não comitadas nos arquivos rastreados, restaurando-os ao estado do último commit.
- `git clean -df`: Remove todos os arquivos e diretórios não rastreados do diretório de trabalho. As opções `d` e `f` são usadas para forçar a remoção de diretórios e arquivos, respectivamente.
### Importante
- **Certifique-se de que não há mudanças importantes**: Antes de executar esses comandos, verifique se você realmente deseja desfazer todas as mudanças, pois esses comandos são irreversíveis e qualquer trabalho não comitado será perdido.
- **Use com cuidado**: Esses comandos são poderosos e podem resultar na perda de dados se usados incorretamente. Sempre verifique o que está sendo removido com `git status` antes de executar `git clean -df`.