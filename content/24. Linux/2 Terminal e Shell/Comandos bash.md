|   |   |
|---|---|
|echo $PATH  <br>echo $PS1|O comando echo imprime o valor de uma variável do bash (que chamamos de variável de ambiente). Nestes exemplos, os comandos irão imprimir as variáveis PATH e PS1. Observe que pra acessar a variável é necessário usar um $ antes do nome da variável.|
|pwd|Imprime o diretório corrente, aquele em que o bash está atuando no momento. Nomes de arquivos relativos serão em relação a este diretório.|
|cd <dir>|Muda de diretório. Se usado sem argumento, vai para o home (do usuário ativo; ver comando id). Se usado com argumento, tenta mudar o diretório corrente (tenta, porque se não existir, dá erro). O argumento tem que ser um nome válido de diretório relativo ou absoluto.|
|. ..|[Não é um comando. Apenas mostrando o que são . e .. no bash]  <br>Nomes especiais de diretórios que existem em todos os diretórios e que se referem a o próprio diretório (o “.”) e ao diretório pai (o “..”). Permite que sejam usados nos nomes relativos.|
|ls|Imprime os arquivos de um diretório (apenas nomes).|
|ls -l|A flag -l faz o ls imprimir os arquivos de um diretório em formato longo (inclui tipo de arquivo, bits de permissão, usuário e grupo proprietário, tamanho em bytes, data da última modificação e nome do arquivo).|
|ls -a|A flag -a inclui os arquivos escondidos (em Unix, todo arquivo cujo nome se inicia com um ponto “.” é um arquivo escondido). Tipicamente, os arquivos escondidos são usados para configuração de aplicativos e programas.|
|cat <arq>|Imprime o conteúdo do arquivo (no terminal, se você estiver usando o comando diretamente ligado ao terminal).|
|xxd <arq>|Imprime o conteúdo de um arquivo (como um cat), mas imprime cada byte independentemente. É útil para depurar dados e para compreender detalhes do formato de arquivos a partir da linha de comando. Obviamente, neste momento, é útil para fins de aprendizado e compreensão do conceito de arquivos.|
|mkdir <dir>|Cria um novo diretório com nome <dir>. Se <dir> for um nome relativo, o diretório será criado a partir do diretório corrente. Mas pode ser um nome absoluto, também.|
|id|Imprime o identificador do usuário ativo no shell (o usuário logado). Também exibe o nome do grupo em que o usuário está ativo naquele momento.|
|xdg-open <arq>|Abre o arquivo <arq> com o aplicativo especificado pelo ambiente (tipicamente, o gnome-shell).|
|alias|Cria um alias (uma espécie de novo nome pra um comando). Permite criar comandos customizados. Tipicamente, são usados para simplificar a digitação de comandos longos.|
|tmux|Aplicativo de terminal que permite multiplexar um terminal a caracteres. Ele permite subdividir a tela do terminal em múltiplos pseudo-terminais, cada um rodando um shell independente. É extremamente útil quando precisamos realizar atividades que requerem múltiplas linhas de ação que precisam ser feitas em paralelo.|
|rmdir <dir>|Apaga o diretório <dir>. Contudo, só funciona se o diretório já estiver vazio.|
|rm <arq>|Apaga o arquivo <arq>.|
|rm -rf <dir>|Apaga o diretório <dir> e tudo que estiver dentro dele. CUIDADO: use com muito, muito cuidado este comando. No linux, apagar significa apagar mesmo! Logo, depois desse comando não há como recuperar os dados apagados.|
|Touch|Criar arquivo / tocar - modificar ultima vez visto\| teste/arquivo.txt|
|Tree -d|Ver apenas diretorios|
|PS1=’$ ‘|Histórico|
|xdg-open "[https://www.google.com](https://www.google.com/)"||
|echo $PWD|Variável|
|TESTE=teste  <br>echo $TESTE|//|
|Alias open=’xdg-open’||