### Exemplo: Alternando entre Commits
1. **Verifique o histórico de commits**:
    
	```
	git log --oneline
	```
    
	Isso mostrará uma lista de commits com seus códigos (hashes) abreviados.
    
2. **Escolha um commit e faça checkout para esse commit**:
    
	```
	git checkout <commit-hash>
	```
    
	Substitua `<commit-hash>` pelo código do commit ao qual você deseja voltar.
    
### Exemplo Completo
Vamos supor que o histórico de commits é o seguinte:
```
$ git log --oneline
d1e2f3a Add new feature
a1b2c3d Fix bug
4e5f6g7 Initial commit
```
Se você quiser voltar para o commit "Fix bug" (hash `a1b2c3d`):
```
# Verifique o histórico de commits
$ git log --oneline
d1e2f3a Add new feature
a1b2c3d Fix bug
4e5f6g7 Initial commit
# Faça checkout para o commit "Fix bug"
$ git checkout a1b2c3d
Note: switching to 'a1b2c3d'.
You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.
# Estado do repositório agora está no commit "Fix bug"
```
### Exemplo: Alternando entre Branches
1. **Liste todas as branches**:
    
	```
	git branch
	```
    
	Isso mostrará todas as branches locais.
    
2. **Faça checkout para a branch desejada**:
    
	```
	git checkout <branch-name>
	```
    
	Substitua `<branch-name>` pelo nome da branch para a qual você deseja alternar.
    
### Exemplo Completo
Suponha que você tenha duas branches: `main` e `feature-branch`.
```
# Liste todas as branches
$ git branch
* main
  feature-branch
# Faça checkout para a branch "feature-branch"
$ git checkout feature-branch
Switched to branch 'feature-branch'
# Estado do repositório agora está na branch "feature-branch"
```
### Observação Importante
Quando você faz checkout para um commit específico, o Git entra em um estado de "HEAD destacado" ("detached HEAD"), o que significa que você não está em nenhuma branch específica. Isso é útil para explorar o estado de um commit antigo, mas quaisquer commits que você fizer neste estado não estarão vinculados a nenhuma branch até que você os mova manualmente.
Para voltar ao estado normal (uma branch específica), você pode fazer checkout para a branch desejada:
```
git checkout main
```
Isso trará o repositório de volta ao estado da branch `main`.