- Considere que seu ambiente já está todo configurado (usuário e email, visualização de arquivos ocultos, chave SSH).
# Primeiro commit
```java
git init
git add .
git commit -m "Mensagem explicativa"
git branch -M main
git remote add origin git@github.com:seuusuario/seurepositorio.git
git push -u origin main
```
- `**origin**`: Esse é o nome padrão para o repositório remoto. Quando você clona um repositório, o Git automaticamente chama o repositório remoto de `origin`.
- `**main**`: Essa é a branch para a qual você está enviando os commits. Tradicionalmente, a branch principal era chamada de `master`, mas muitos projetos modernos usam `main` como a branch padrão.
# Passo a passo: salvar uma nova versão
```java
git status
git add .
git commit -m "Mensagem explicativa"
git push
```