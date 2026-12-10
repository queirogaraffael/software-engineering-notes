- Precisa estar rodando primeiro.
O comando `docker exec` é usado para executar um comando em um contêiner em execução. A sintaxe básica do comando `docker exec` é a seguinte:
```
docker exec [opções] contêiner comando [argumentos]
```
Vamos explorar a sintaxe e os componentes `opções`, `contêiner`, `comando` e `argumentos`, juntamente com exemplos práticos.
### Sintaxe do Comando
- `docker exec`: O comando básico para executar um comando em um contêiner.
- `[opções]`: Várias opções que podem ser usadas para personalizar a execução do comando.
- `contêiner`: O nome ou ID do contêiner onde o comando será executado.
- `comando`: O comando a ser executado no contêiner.
- `[argumentos]`: Os argumentos do comando a ser executado.
### Exemplos de Opções
Aqui estão algumas das opções mais comuns:
- `i` ou `-interactive`: Mantém o STDIN aberto mesmo que não esteja conectado.
- `t` ou `-tty`: Aloca um pseudo-TTY.
- `d` ou `-detach`: Executa o comando em segundo plano.
- `u` ou `-user`: Especifica o usuário para executar o comando.
### Exemplo Detalhado
Vamos analisar alguns exemplos detalhados para entender como usar o comando `docker exec`.
### 1. Executar um comando simples
Este comando executa `ls` no contêiner chamado `meu_contêiner`:
```
docker exec meu_contêiner ls
```
- `meu_contêiner`: Nome ou ID do contêiner onde o comando será executado.
- `ls`: O comando a ser executado no contêiner para listar os arquivos e diretórios.
### 2. Executar um comando interativo
Este comando abre um shell interativo (`/bin/bash`) no contêiner `meu_contêiner`:
```
docker exec -it meu_contêiner /bin/bash
```
- `it`: Combinação de `i` (modo interativo) e `t` (aloca um pseudo-TTY).
- `meu_contêiner`: Nome ou ID do contêiner.
- `/bin/bash`: O comando a ser executado, neste caso, um shell Bash.
### 3. Executar um comando como um usuário específico
Este comando executa `ls` como o usuário `www-data` no contêiner `meu_contêiner`:
```
docker exec -u www-data meu_contêiner ls
```
- `u www-data`: Especifica que o comando deve ser executado como o usuário `www-data`.
- `meu_contêiner`: Nome ou ID do contêiner.
- `ls`: O comando a ser executado.
### 4. Executar um comando em segundo plano
Este comando executa `sleep 60` em segundo plano no contêiner `meu_contêiner`:
```
docker exec -d meu_contêiner sleep 60
```
- `d`: Executa o comando em segundo plano.
- `meu_contêiner`: Nome ou ID do contêiner.
- `sleep 60`: O comando a ser executado, neste caso, `sleep` por 60 segundos.
### Exemplos Práticos
### 1. Verificar logs do aplicativo
Para verificar os logs do aplicativo em um contêiner chamado `meu_app` que escreve logs em `/var/log/app.log`:
```
docker exec meu_app cat /var/log/app.log
```
### 2. Reiniciar um serviço dentro do contêiner
Para reiniciar o serviço Nginx dentro de um contêiner chamado `web_server`:
```
docker exec web_server service nginx restart
```
### 3. Inspecionar o ambiente do contêiner
Para listar as variáveis de ambiente dentro de um contêiner chamado `meu_contêiner`:
```
docker exec meu_contêiner env
```
### Resumo
O comando `docker exec` é uma ferramenta poderosa para interagir com contêineres em execução, permitindo a execução de comandos, a inspeção do ambiente do contêiner, a reinicialização de serviços e muito mais. A flexibilidade das opções permite ajustar a execução dos comandos de acordo com suas necessidades específicas.