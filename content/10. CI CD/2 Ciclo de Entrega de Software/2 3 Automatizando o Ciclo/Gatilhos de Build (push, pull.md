Automatizar a execução de pipelines a partir de eventos no repositório é uma das maiores vantagens do CI/CD. Esses eventos são chamados de **gatilhos de build**.
---
### O que são gatilhos?
Gatilhos são **eventos que disparam automaticamente o início de um pipeline** de CI/CD. São configurados na ferramenta de automação (como GitHub Actions, GitLab CI/CD, Jenkins, etc.) e atuam como ponto de entrada do fluxo automatizado.
---
### Tipos de gatilhos comuns
### Push
- Dispara o pipeline quando há um **push de código** para um branch.
- Muito usado para rodar testes após cada envio de código.
- Pode ser restrito a branches específicos (ex: `main`, `develop`).

> Exemplo: “Toda vez que alguém envia código para develop, roda testes automatizados.”
---
### Pull Request (ou Merge Request)
- Executa o pipeline ao abrir ou atualizar uma **solicitação de pull/merge**.
- Útil para validar código **antes da fusão com o branch principal**.
- Ajuda a manter a qualidade e impedir que códigos quebrados cheguem à `main`.

> Exemplo: “Ao abrir uma pull request, roda build e testes para garantir que a mudança está estável.”
---
### Merge
- Dispara após o merge ser **efetivado** no branch de destino.
- Pode ser usado para realizar tarefas como deploy em staging, atualizações de documentação ou geração de versões.
---
### Exemplos de ferramentas com suporte a gatilhos:
|   |   |
|---|---|
|Ferramenta|Gatilhos disponíveis|
|**GitHub Actions**|`on: push`, `on: pull_request`, `on: merge` (via workflows)|
|**GitLab CI/CD**|`only`, `rules`, `workflow:` para definir push, MR, etc|
|**Jenkins**|Webhooks e plugins para integração com Git|
|**CircleCI**|Baseado em VCS events (push, PR, tag)|