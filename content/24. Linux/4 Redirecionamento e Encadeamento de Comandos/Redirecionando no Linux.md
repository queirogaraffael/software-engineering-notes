### Echo
O comando `echo` no Bash é utilizado para exibir uma linha de texto ou variáveis no terminal. Ele é bastante útil para exibir mensagens, variáveis ou resultados de comandos. Aqui estão alguns exemplos de como você pode usar o `echo`:
1. **Exibir uma Mensagem Simples**:
    
	```bash
	echo "Olá, mundo!"
	```
    
	Isso exibe `Olá, mundo!` no terminal.
    
2. **Exibir o Valor de uma Variável**:
    
	```bash
	nome="Rafael"
	echo "Olá, $nome!"
	```
    
	Isso exibirá `Olá, Rafael!`, substituindo `$nome` pelo valor da variável.
    
3. **Exibir Texto com Quebras de Linha**:
    
	```bash
	echo -e "Linha 1\\nLinha 2"
	```
    
	A opção `-e` permite que o `echo` interprete caracteres especiais, como `\\n` para nova linha. Sem `-e`, o texto será exibido literalmente.
    
4. **Adicionar Texto a um Arquivo**:
    
	```bash
	echo "Nova linha de texto" >> arquivo.txt
	```
    
	Isso adiciona `Nova linha de texto` ao final do arquivo `arquivo.txt`. Usar `>` substituirá o conteúdo do arquivo.
    
5. **Desativar a Quebra de Linha Final**:
    
	```bash
	echo -n "Texto sem quebra de linha"
	```
    
	A opção `-n` faz com que o `echo` não adicione uma nova linha no final do texto exibido.
    
O `echo` é uma ferramenta simples, mas muito útil para scripts e tarefas de automação. Se precisar de mais exemplos ou tiver dúvidas específicas, é só perguntar!