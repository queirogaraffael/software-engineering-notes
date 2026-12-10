No Bash, você pode executar múltiplos comandos de várias maneiras. Aqui estão algumas das formas mais comuns:
### 1. **Separar Comandos com** `**;**`:
Comandos separados por `;` serão executados sequencialmente, um após o outro, independentemente do sucesso ou falha do comando anterior.
```bash
comando1; comando2; comando3
```
Exemplo:
```bash
echo "Início"; ls -l; echo "Fim"
```
### 2. **Usar** `**&&**` **para Condicional de Sucesso**:
Comandos separados por `&&` só serão executados se o comando anterior for bem-sucedido (retornar um status de saída 0).
```bash
comando1 && comando2 && comando3
```
Exemplo:
```bash
mkdir nova_pasta && cd nova_pasta && touch arquivo.txt
```
Neste exemplo, `cd nova_pasta` só será executado se `mkdir nova_pasta` for bem-sucedido, e `touch arquivo.txt` só será executado se `cd nova_pasta` for bem-sucedido.
### 3. **Usar** `**||**` **para Condicional de Falha**:
Comandos separados por `||` serão executados se o comando anterior falhar (retornar um status de saída diferente de 0).
```bash
comando1 || comando2
```
Exemplo:
```bash
mkdir nova_pasta || echo "Falha ao criar a pasta"
```
### 4. **Usar** `**()**` **para Agrupar Comandos**:
Agrupar comandos entre parênteses executa todos os comandos em um subshell. Isso é útil se você quiser que a execução dos comandos não afete o ambiente atual.
```bash
(comando1; comando2; comando3)
```
Exemplo:
```bash
(cd nova_pasta; touch arquivo.txt; ls)
```
Aqui, o diretório `nova_pasta` será mudado, `arquivo.txt` será criado e listado, mas o diretório atual não será alterado após a execução.
### 5. **Usar** `**{}**` **para Agrupar Comandos**:
Agrupar comandos entre chaves `{}` executa todos os comandos no mesmo shell atual. Você deve usar `;` para separar os comandos e colocar um espaço antes e depois das chaves.
```bash
{ comando1; comando2; comando3; }
```
Exemplo:
```bash
{ echo "Início"; ls -l; echo "Fim"; }
```
Neste caso, todos os comandos são executados no mesmo shell, e você pode usar variáveis definidas por um comando em outros comandos no grupo.
### 6. **Usar** `**|**` **para Encadeamento de Comandos**:
O pipe (`|`) é usado para direcionar a saída de um comando para a entrada de outro comando.
```bash
comando1 | comando2
```
Exemplo:
```bash
ls -l | grep ".txt"
```
Aqui, a saída de `ls -l` é passada para `grep` para filtrar apenas os arquivos com extensão `.txt`.
Essas técnicas permitem que você combine e controle a execução de múltiplos comandos de maneira eficiente no Bash. Se você tiver uma situação específica em mente, posso fornecer um exemplo mais detalhado!