![[1. Engenharia de Software/attachments/af579cd8-ce2d-4aad-a72b-3accfa11df99/Attachments/Screenshot_2025-07-15_092657.png]]
![[1. Engenharia de Software/attachments/e2715667-97d2-419b-9103-b6836524d434/Attachments/Screenshot_2025-07-15_092646.png]]
Este documento descreve um fluxo de trabalho e versionamento para projetos Git, garantindo organização, paralelismo no desenvolvimento e segurança para o código em produção.
---
## Estrutura das Branches
O modelo se baseia em diferentes tipos de branches, cada uma com um propósito específico. As branches principais armazenam o histórico oficial do projeto, enquanto as branches de suporte auxiliam no desenvolvimento de novas funcionalidades e na correção de bugs.
### Branches Principais
São as branches centrais do repositório, com tempo de vida infinito.
### `master`
Esta branch é a mais importante, pois reflete nosso código 100% produtivo e estável. Todo commit na master é, por definição, uma nova release.

> Tipo: Principal
> 
> Tempo de Vida: Infinito
> 
> Criada de: N/A
> 
> Pode ir Para: develop
### `develop`
Contém os códigos do próximo release. É a branch que integra todas as novas funcionalidades que estão sendo desenvolvidas. Quando a `develop` estiver estável e pronta para entrar em produção, um `merge` pode ser feito para a branch `master`, gerando uma nova versão.

> Tipo: Principal
> 
> Tempo de Vida: Infinito
> 
> Criada de: master (uma única vez)
> 
> Pode ir Para: master
---
### Branches de Suporte
São branches auxiliares, utilizadas para tarefas específicas como o desenvolvimento de novas funcionalidades, preparação de releases e correções urgentes. Elas possuem um tempo de vida finito e devem ser removidas após cumprirem seu propósito.
### `feature`
Criada para desenvolver uma nova funcionalidade. Ela só deverá existir neste espaço de tempo, sendo removida após o `merge` com a `develop`.

> Tipo: Suporte
> 
> Tempo de Vida: Finito
> 
> Criada de: develop
> 
> Pode ir Para: develop
### `release`
Auxilia na preparação de uma nova versão de produção. Permite correções de bugs menores (`minor bugs`) e a preparação de metadados da versão (número, data, etc.). É criada a partir da `develop` e, ao ser finalizada, é mesclada tanto na `master` (gerando a nova versão) quanto na `develop` (garantindo que as correções feitas nela não se percam).

> Tipo: Suporte
> 
> Tempo de Vida: Finito
> 
> Criada de: develop
> 
> Pode ir Para: develop & master
### `hotfix`
Surge da necessidade de agir imediatamente sobre uma situação indesejada (um bug crítico) na versão de produção ativa. Pode ser criada a partir da branch `master` para uma correção rápida. Ao ser finalizada, assim como a `release`, ela deve ser mesclada tanto na `master` quanto na `develop`.

> Tipo: Suporte
> 
> Tempo de Vida: Finito
> 
> Criada de: master
> 
> Pode ir Para: master & develop
### Exemplo Visual do Fluxo
O diagrama abaixo ilustra como essas branches interagem ao longo do tempo. A linha `master` (rosa) representa o código em produção, a `develop` (laranja) o desenvolvimento contínuo, e as outras linhas são as branches de suporte que são criadas e mescladas conforme a necessidade.
---
## Tag
As tags são usadas para demarcar um ponto específico na história do repositório, geralmente para marcar um ponto de release (versão).
**Descrição:** Demarca um ponto (commit) na `master` que representa uma versão efetiva para produção.

> Tipo: Principal
> 
> Tempo de Vida: Infinito
> 
> Criada de: master
---
## Versionamento Semântico
O versionamento semântico apresenta um formato simples e objetivo para numerar a versão do código, seguindo o padrão `MAJOR.MINOR.PATCH`.
- **MAJOR (Incompatibilidade):** Incrementado quando são feitas alterações incompatíveis na API (breaking changes). Indica uma grande mudança no software.
- **MINOR (Novas Funcionalidades):** Incrementado quando novas funcionalidades são adicionadas de forma retrocompatível.
- **PATCH (Correções de Bugs):** Incrementado para correções de bugs que também são retrocompatíveis.