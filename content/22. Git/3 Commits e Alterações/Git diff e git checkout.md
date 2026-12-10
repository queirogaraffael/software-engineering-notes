# Git diff
- Comando que mostra a diferença entre arquivos modificados
- Dica: utilizar o VS Code, que mostra graficamente as diferenças
# Git checkout(duas finalidades)
- Permite modificar temporariamente os arquivos do projeto para o estado de um dado commit ou branch.
	- IMPORTANTE: Antes de fazer o checkout para voltar para HEAD, certifique-se de que não haja mudanças nos arquivos. Se você acidentalmente mudou alguma coisa, desfaça as modificações usando os comandos apropriados.
- Permite apagar mudanças feitas no ultimo commit.
- Código do Commit e HEAD:
	- Cada commit possui um código único que pode ser utilizado para referenciá-lo.
	- O último commit do branch corrente pode ser referenciado pela palavra HEAD.
	- É possível referenciar um commit N versões antes de HEAD usando a notação ~N. Por exemplo:
        
		- HEAD~1 (penúltimo commit)
		- HEAD~2 (antepenúltimo commit)
        
          
        
[[Exemplo- git checkout para reverter mudanças em todos os arquivos]]
[[Exemplo- para voltar o repositório ao estado de um commit ou branch específico]]
[[Exemplo- Se você tiver modificado o commit mais recente]]