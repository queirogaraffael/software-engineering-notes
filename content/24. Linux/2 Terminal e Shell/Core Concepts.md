# A Ideia Central: “Tudo é um Arquivo”
## O Conceito Principal
No Linux, muitos recursos diferentes são expostos através da mesma interface usada para ler e escrever arquivos.
Isso significa que você pode usar as mesmas ferramentas (`cat`, `echo`, `read`, `write`, redirecionamento `>`, etc.) para interagir com:
- Arquivos de texto
- Dispositivos
- Processos
- Informações do kernel
- Interfaces de rede
---
## Por Que o Linux Faz Isso
Porque isso torna tudo uniforme.
Em vez de aprender:
- API de disco
- API de rede
- API de hardware
- API de processos
Você apenas usa:
- `open()`
- `read()`
- `write()`
- `close()`
A mesma interface.
Isso simplifica:
- O design do kernel
- Scripts
- Automação
- Pipelines
---
# Hierarquia do Sistema de Arquivos
```
/
├── etc     → configurações
├── var     → logs e dados
├── proc    → informações do sistema (virtual)
├── usr     → programas
├── home    → arquivos do usuário
```
Outros diretórios importantes:
```
/dev               → dispositivos do container
/run               → docker.sock
/tmp               → arquivos temporários do container
/opt               → aplicações opcionais dentro do container
/var/lib/docker    → armazenamento do Docker
```
Especialmente o `/proc` — ele expõe informações internas dos processos como arquivos.
Isso é muito “Unix”.
---
# O Que Você Realmente Precisa Entender Sobre Linux
Para “realmente entender Linux”, foque nesses pilares principais:
---
## A) A Filosofia do Linux
Linux é construído em torno de:
- Tudo é um arquivo
- Programas pequenos que fazem uma coisa bem
- Programas compostos através de pipes
- Texto como interface universal
Se você entender profundamente essas 4 ideias, seu modelo mental melhora drasticamente.
---
## B) O Modelo de Processos
Você precisa entender:
- O que é um processo
- PID
- Processos pai/filho
- Sinais (`SIGTERM`, `SIGKILL`, etc.)
- STDIN, STDOUT, STDERR
- Exit codes
Isso é crítico para pipelines.
Exemplo:
```bash
cat file.txt | grep "error" | sort
```
Isso não é “mágica”. São:
- 3 processos
- Conectados através de file descriptors
- Fazendo streaming de bytes através de pipes
Isso é pensamento sistêmico.
---
## C) A Hierarquia do Sistema de Arquivos (Entendimento Conceitual)
Você deve entender:
- `/etc`
- `/var`
- `/proc`
- `/usr`
- `/home`
- `/dev`
Especialmente o `/proc` — ele expõe informações internas dos processos como arquivos.
Isso é muito “Unix”.
---
# No Que Você Deve Focar Para Escrever Bons Scripts de Pipeline
(Importante especialmente se você é focado em backend.)
---
## A) Fundamentos de Shell
Domine:
- Expansão de variáveis (`$VAR`, `${VAR}`)
- Regras de aspas (`"`, `'`, crases)
- Substituição de comandos `$(...)`
- Exit codes `$?`
- `set -e`
- `set -u`
- `set -o pipefail`
Esses pontos são críticos para scripts confiáveis.
---
## B) Ferramentas de Processamento de Texto
É aqui que está o verdadeiro poder:
- `grep`
- `awk`
- `sed`
- `cut`
- `sort`
- `uniq`
- `xargs`
Se você dominar `awk`, você se torna extremamente poderoso (no bom sentido).
---
## C) Entendimento de Processos e Pipes
Você deve entender profundamente:
- `|`
- `>`
- `>>`
- `2>`
- `&`
- `&&`
- `||`
Exemplo:
```bash
build.sh && deploy.sh || echo "failed"
```
Isso é controle de fluxo usando exit codes.
Muito Unix.
---
## D) Escrevendo Scripts Limpos
Estruture scripts assim:
```bash
#!/usr/bin/env bash
set -euo pipefail
main() {
  validate_input "$@"
  build
  test
  deploy
}
main "$@"
```
Isso já te separa de 80% dos usuários de shell.
---
# Qual Nível de Conhecimento em Linux É “Suficiente”?
Para um engenheiro com foco em backend/DevOps, você deve estar confortável com:
- Conceitos básicos de `systemd`
- Permissões (`chmod`, `chown`)
- Usuários/grupos
- Conceitos básicos de rede (portas, localhost, DNS)
- SSH
- Interação com Docker
- Variáveis de ambiente
- Inspeção de processos (`ps`, `top`, `lsof`)
Se você consegue debugar:
- “Por que meu serviço não está iniciando?”
- “Por que essa porta está bloqueada?”
- “Por que esse container está falhando?”
Então você está alcançando uma fluência real em Linux.
---
# Se Seu Objetivo É CI/CD Pipelines
Foque em:
- Escrever scripts idempotentes
- Tratamento de erros
- Logging claro
- Disciplina com exit codes
- Variáveis de ambiente
- Docker CLI
- Git CLI
- `curl`
---
# Consideração Final
Você não precisa “saber tudo sobre Linux”.
Você precisa entender profundamente:
- Modelo de processos
- Pipes
- Processamento de texto
- Exit codes
- Mentalidade de automação
É isso que separa:
“Eu uso Linux”
de
“Eu penso em Unix”.