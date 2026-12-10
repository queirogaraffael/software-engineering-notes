O `tfenv` é uma **ferramenta de gerenciamento de versões do Terraform**, similar ao `nvm` para Node.js ou `pyenv` para Python.
### O que o `tfenv` faz?
Ele permite que você:
- **Instale múltiplas versões do Terraform** no mesmo sistema.
- **Alterne facilmente entre versões** para diferentes projetos.
- **Defina uma versão padrão** de uso global.
- **Use versões específicas por projeto**, usando um arquivo `.terraform-version`.
---
### Por que usar `tfenv`?
Às vezes, diferentes projetos exigem **versões diferentes do Terraform**, por causa de mudanças na sintaxe, comportamento ou compatibilidade com provedores. O `tfenv` evita conflitos e facilita o gerenciamento desses ambientes.
---
### Comandos básicos
```bash
# Instalar uma versão específica
tfenv install 1.5.7
# Listar versões instaladas
tfenv list
# Usar uma versão instalada
tfenv use 1.5.7
# Definir versão global
tfenv use 1.5.7 --global
# Mostrar a versão atual
tfenv version
# Remover uma versão instalada
tfenv uninstall 1.5.7
```
---
### Como usar no projeto
Você pode criar um arquivo `.terraform-version` com a versão desejada:
```bash
echo "1.5.7" > .terraform-version
```
Quando você estiver no diretório do projeto, o `tfenv` automaticamente usará a versão definida nesse arquivo.