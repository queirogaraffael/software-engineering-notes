O comando `docker stop` é usado para parar um ou mais contêineres em execução de forma ordenada. A sintaxe básica do comando `docker stop` é a seguinte:
```
docker stop [opções] contêiner [contêiner...]
```
Vamos explorar a sintaxe e os componentes `opções` e `contêiner`, juntamente com exemplos práticos.
### Sintaxe do Comando
- `docker stop`: O comando básico para parar um contêiner.
- `[opções]`: Várias opções que podem ser usadas para personalizar o comportamento de parada.
- `contêiner`: O nome ou ID do contêiner que será parado.
- `[contêiner...]`: Pode especificar múltiplos contêineres separados por espaço para parar todos de uma vez.
### Exemplos de Opções
Aqui estão algumas das opções mais comuns:
- `t` ou `-time`: Tempo de espera para a parada (em segundos).
- `-time=10`: Define um tempo de espera de 10 segundos para que os contêineres sejam parados.