  
![[1. Engenharia de Software/attachments/269a6278-e7ab-4c54-93f3-dc159fb7b774/Attachments/Untitled.png|Untitled.png]]
  
1. `**git status**`:
    
	- Mostra o estado atual do repositório.
	- Exibe informações sobre quais arquivos estão modificados, quais estão no índice (stage), e quais não estão rastreados(coisas que você fez no seu repositorio desde o último commit).
	- Ajuda a entender o que precisa ser adicionado ou comprometido.
    
      
    
2. `**git add**`:
    
	- Adiciona mudanças de arquivos ao índice (stage).
	- Pode adicionar arquivos individuais (`git add arquivo.txt`) ou todos os arquivos modificados (`git add .`).
	- Prepara os arquivos para o próximo commit, mas não faz o commit.
    
      
    
3. **Stage**:
    
	- Também conhecido como índice.
	- Stage é uma área intermediária onde você coloca as alterações que deseja incluir no próximo commit.
	- É uma área temporária onde você coloca as mudanças que deseja incluir no próximo commit.
	- O comando `git add` move as mudanças de arquivos para essa área.
	- Ajuda a controlar exatamente o que será incluído no próximo commit.
    
      
    
Essencialmente, você usa `git status` para verificar o que mudou, `git add` para preparar as mudanças, e o stage é a área onde essas mudanças ficam até você fazer o commit.
# Operações no stage
Para remover arquivos ou mudanças do stage no Git, você pode usar o comando `git reset`. Aqui estão alguns exemplos:
  
1. **Remover um arquivo específico do stage**:
    
	```
	git reset HEAD <arquivo>
	```
    
	Substitua `<arquivo>` pelo nome do arquivo que você deseja remover do stage. Isso desfaz o `git add` para aquele arquivo específico.
    
      
    
2. **Remover todos os arquivos do stage**:
    
	```
	git reset
	```
    
	Isso remove todos os arquivos do stage, desfazendo o `git add` para todos eles.
    
      
    
Esses comandos ajudam a controlar quais mudanças você quer realmente incluir no próximo commit, permitindo ajustar o conteúdo do stage conforme necessário.