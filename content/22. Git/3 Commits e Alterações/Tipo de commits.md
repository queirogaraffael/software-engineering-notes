Existem vários tipos de commits usados para descrever o propósito de uma mudança no código. Seguir um padrão facilita a comunicação entre desenvolvedores e mantém o histórico do projeto mais organizado. Um dos padrões mais populares é o **Conventional Commits**, que segue uma convenção clara para nomes de commits. Aqui estão alguns dos tipos de commits mais comuns:
1. **feat**: Usado para adicionar uma nova funcionalidade ao projeto.
	- Exemplo: `feat: adicionar funcionalidade de login`
2. **fix**: Para corrigir bugs ou erros no código.
	- Exemplo: `fix: corrigir bug de carregamento na página inicial`
3. **refactor**: Usado quando o código é reestruturado ou melhorado sem mudar sua funcionalidade.
	- Exemplo: `refactor: reorganizar a lógica de autenticação`
4. **docs**: Para mudanças na documentação do projeto.
	- Exemplo: `docs: atualizar o README com novas instruções`
5. **style**: Para alterações que não afetam a lógica do código, como formatação ou ajustes de estilo (espaços, ponto e vírgula, etc.).
	- Exemplo: `style: corrigir indentação em código HTML`
6. **test**: Quando você adiciona ou modifica testes, sem mudar a funcionalidade do código.
	- Exemplo: `test: adicionar testes unitários para a função de login`
7. **chore**: Para tarefas rotineiras que não afetam a funcionalidade ou o código de produção, como atualização de dependências.
    
	- Exemplo: `chore: atualizar versão do pacote lodash`
	- Docker
    
	[[chore]]
    
8. **perf**: Usado para melhorar o desempenho do código.
	- Exemplo: `perf: otimizar o carregamento de imagens`
9. **build**: Para mudanças que afetam o sistema de build ou dependências externas (como configuração de compiladores ou pacotes).
	- Exemplo: `build: atualizar configuração do webpack`
	- Docker
        
		[[build]]
        
10. **ci**: Para alterações nos arquivos de integração contínua ou scripts de automação.
	- Exemplo: `ci: configurar pipeline de CI para testes automatizados`
Esses commits ajudam a manter o histórico do projeto mais legível, facilitando o entendimento sobre o que foi feito em cada mudança.