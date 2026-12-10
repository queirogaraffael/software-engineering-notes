Quando você deseja fazer checkout de um commit específico, não é obrigatório limpar as mudanças feitas no commit mais recente. No entanto, se você tem mudanças não comitadas em seu diretório de trabalho, você deve estar ciente das seguintes opções:
1. **Guardar Temporariamente Suas Mudanças (Stash)**:
	- Você pode guardar temporariamente suas mudanças usando `git stash`. Isso permitirá que você volte ao commit específico sem perder suas alterações não comitadas.
	- Comando:
        
		```
		git stash
		git checkout <commit-hash>
		```
        
	- Para recuperar suas mudanças depois, use:
        
		```
		git stash pop
		```
        
2. **Fazer o Commit das Mudanças**:
	- Outra opção é fazer um commit das suas mudanças atuais antes de fazer checkout para um commit específico.
	- Comando:
        
		```
		git add .
		git commit -m "Salvar mudanças antes de checkout"
		git checkout <commit-hash>
		```
        
3. **Desfazer Mudanças Não Comitad**:
	- Se você deseja desfazer as mudanças não comitadas, pode usar `git checkout -- .` para desfazer mudanças nos arquivos rastreados e `git clean -df` para remover arquivos não rastreados.
	- Comando:
        
		```
		git checkout -- .
		git clean -df
		git checkout <commit-hash>
		```
        
### Exemplo Completo
### Cenário: Você tem mudanças não comitadas e deseja fazer checkout para um commit específico.
1. **Verifique o status do repositório**:
    
	```
	git status
	```
    
2. **Guardar temporariamente suas mudanças**:
    
	```
	git stash
	```
    
3. **Fazer checkout para um commit específico**:
    
	```
	git checkout <commit-hash>
	```
    
4. **Para recuperar suas mudanças depois**:
    
	```
	git stash pop
	```
    
### Passo a Passo com Comandos
### Suponha que seu histórico de commits seja o seguinte:
```
$ git log --oneline
d1e2f3a Add new feature
a1b2c3d Fix bug
4e5f6g7 Initial commit
```
### Você fez mudanças não comitadas e quer fazer checkout para o commit `a1b2c3d`:
```
# Verifique o status do repositório
$ git status
On branch master
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git checkout -- <file>..." to discard changes in working directory)
        modified:   file1.java
        modified:   file2.java
# Guardar temporariamente suas mudanças
$ git stash
Saved working directory and index state WIP on master: d1e2f3a Add new feature
# Fazer checkout para o commit específico
$ git checkout a1b2c3d
Note: switching to 'a1b2c3d'.
You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.
# Mais tarde, recuperar suas mudanças
$ git stash pop
```
### Conclusão
- **Use** `**git stash**` **para guardar mudanças temporariamente** se você quiser preservar seu trabalho não comitado antes de alternar para outro commit.
- **Comite suas mudanças** se elas estão prontas e você quer manter um histórico delas.
- **Desfaça mudanças não desejadas** se você não precisa preservá-las e quer um diretório de trabalho limpo.
Essas práticas ajudam a manter seu fluxo de trabalho organizado e garantem que você não perca trabalho importante ao alternar entre commits no Git.