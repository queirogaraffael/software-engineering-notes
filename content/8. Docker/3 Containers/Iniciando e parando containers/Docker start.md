O comando `docker start` é usado para iniciar um ou mais contêineres que estão parados. A sintaxe básica do comando `docker start` é a seguinte:
```
docker start [opções] contêiner [contêiner...]
```
Vamos explorar a sintaxe e os componentes `opções` e `contêiner`, juntamente com exemplos práticos.
### Sintaxe do Comando
- `docker start`: O comando básico para iniciar um contêiner.
- `[opções]`: Opções adicionais para personalizar o comportamento da inicialização.
- `contêiner`: O nome ou ID do contêiner que será iniciado.
- `[contêiner...]`: Pode especificar múltiplos contêineres separados por espaço para iniciar todos de uma vez.
### Exemplos de Opções
Aqui estão algumas das opções mais comuns:
- `a` ou `-attach`: Anexa a saída do contêiner ao terminal atual.
- `i` ou `-interactive`: Mantém o STDIN aberto mesmo que não esteja conectado.
### Exemplos Práticos
### 1. Iniciar um contêiner específico
Para iniciar um contêiner chamado `meu_contêiner` que está parado:
```
docker start meu_contêiner
```
### 2. Iniciar múltiplos contêineres
Para iniciar vários contêineres de uma vez, por exemplo, `cont1` e `cont2`:
```
docker start cont1 cont2
```
### 3. Iniciar um contêiner e anexar a saída
Para iniciar um contêiner chamado `meu_contêiner` e anexar a saída para ver o que está acontecendo dentro dele:
```
docker start -a -i meu_contêiner
```
### Resumo
O comando `docker start` é usado para iniciar contêineres Docker que foram previamente parados. Ele oferece opções para personalizar a forma como o contêiner é iniciado e como a saída é tratada, tornando-o flexível para diferentes cenários de uso.