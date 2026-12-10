### Por que pensar em estratégias de versionamento?
Organizar o fluxo de trabalho com Git é fundamental para garantir:
- Colaboração eficaz.
- Controle sobre o que vai para produção.
- Facilidade para revisão e teste de código.
---
### Git Flow
Uma estratégia clássica e estruturada para projetos com **releases planejadas**.
### Como funciona:
- **Branches principais**:
	- `main` (versão em produção)
	- `develop` (código preparado para o próximo release)
- **Branches auxiliares**:
	- `feature/` – novas funcionalidades
	- `release/` – preparação para uma nova versão
	- `hotfix/` – correções emergenciais direto da `main`
### Fluxo resumido:
```mermaid
gitGraph
   commit id: "main"
   branch develop
   commit id: "develop"
   branch feature
   commit id: "feature"
   checkout develop
   merge feature
   branch release
   commit id: "release"
   checkout main
   merge release
   branch hotfix
   commit id: "hotfix"
   checkout main
   merge hotfix
   checkout develop
   merge hotfix
```

> Ótimo para equipes que fazem releases em datas específicas, com maior controle sobre QA e homologação.
---
### Trunk-Based Development
Uma estratégia moderna, centrada em integração contínua e entregas frequentes.
### Como funciona:
- Quase todo o trabalho é feito diretamente no `main` (ou `trunk`).
- Branches são curtos, de vida curta (no máximo alguns dias).
- Merges rápidos, com **integração diária**.
- Combinado com CI/CD e **feature toggles**.

> Ideal para equipes ágeis e produtos com deploys frequentes e automatizados.
---
### Comparativo
|   |   |   |   |   |
|---|---|---|---|---|
|Estratégia|Controle de Release|Frequência de Deploy|Complexidade|Ideal para...|
|**Git Flow**|Alta|Baixa a média|Alta|Times tradicionais, ciclos longos|
|**Trunk-Based**|Baixo (releases contínuos)|Alta|Baixa|Times DevOps, ciclos curtos|
---
### Qual estratégia usar?
|   |   |
|---|---|
|Situação|Melhor escolha|
|Releases programados e testes longos|Git Flow|
|Times ágeis com CI/CD|Trunk-Based|
|Equipes grandes que exigem revisão formal|Git Flow com Pull Requests|
|Startups e produtos em evolução constante|Trunk-Based|
---

> Escolher a estratégia certa depende do seu time, do tipo de projeto e da maturidade com automação e entrega contínua.