### O que são?
São **mensagens automáticas enviadas ao time** após a execução de um pipeline, informando o resultado (sucesso ou falha). Essas notificações mantêm todos cientes do estado do projeto e ajudam na colaboração.
---
### Sucesso no pipeline
- Indica que todos os passos do pipeline foram concluídos corretamente:
	- Build passou
	- Testes passaram
	- Deploy (se houver) executado com sucesso
### Exemplo de mensagem:

> “Pipeline ‘build-main’ finalizado com sucesso no commit abc123. Todos os testes passaram.”
---
### Falha no pipeline
- Alerta que algum estágio falhou (build, testes, deploy, etc).
- Normalmente inclui detalhes da etapa que falhou.
- Permite que o responsável corrija rapidamente.
### Exemplo de mensagem:

> “Pipeline falhou na etapa test. Erro: NullPointerException em UserService.java:42.”
---
### Onde essas notificações aparecem?
- **Slack / Discord / Microsoft Teams**
- **E-mails automáticos**
- **Alertas na própria ferramenta (GitHub, GitLab, Jenkins UI, etc)**
- **Logs com destaque visual (ex: check verde/vermelho)**
---
### Boas práticas
- Notifique apenas canais relevantes (evite ruído).
- Inclua link direto para o pipeline/logs.
- Automatize alertas apenas para falhas importantes ou merges principais.
- Pode-se configurar **notificações diferentes por branch** ou tipo de evento.
---
### Benefícios
|   |   |
|---|---|
|Vantagem|Impacto|
|Feedback rápido|Equipe reage imediatamente a falhas|
|Transparência|Todos acompanham o status dos builds|
|Qualidade contínua|Correções ocorrem antes de afetar produção|