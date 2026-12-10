# Como desfazer o último commit
- Desfazer último commit sem desfazer as modificações nos arquivos:
```java
git status
git reset --soft HEAD~1
```
### Voltar o projeto ao estado do penúltimo commit:
```java
git status
git reset --hard HEAD~1
```
- ATENÇÃO: ação destrutiva!
# Como deletar commits e também modificações nos arquivos
### Voltar o projeto ao estado de um dado commit (deletar commits e alterações  
posteriores a esse commit)
```java
git status
git reset --hard <código do commit>
```
# Exemplo
- Voltar ao commit específico
```docker
git reset --mixed <codigo do commit>
```
- Verificar o estado do repositório
```docker
git status
```
- (Opcional) Adicionar e commitar novamente as mudanças desejadas
```docker
git add .
git commit -m "Descrição do novo commit"
```
- Forçar o push para atualizar o repositório remoto
```docker
git push origin main --force
```