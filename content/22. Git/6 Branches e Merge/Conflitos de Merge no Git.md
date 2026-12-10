## O Problema Central: Conflitos de Merge entre Branches
Conflitos de merge ocorrem quando o Git não consegue integrar automaticamente as alterações de duas branches que evoluíram em paralelo. O cenário mais comum é quando dois desenvolvedores alteram o **mesmo arquivo, na mesma linha ou em áreas muito próximas**.
O Git é excelente em fusão automática, mas não tem a capacidade de **adivinhar a intenção humana**. Quando há uma divergência, ele "pausa" o processo e entrega a responsabilidade de decisão ao desenvolvedor.
### Exemplo Prático de Conflito
|   |   |   |   |
|---|---|---|---|
|**Cenário**|**Branch A**|**Branch B**|**Ação do Git**|
|**Ponto Inicial**|`function log(message) {`|`function log(message) {`|(Igual)|
|**Alteração**|**Linha 10:** `console.log("A: " + message);`|**Linha 10:** `console.error("B: " + message);`|(Diferente)|
|**Resultado do Merge**|Conflito! O Git não sabe se deve usar `console.log` ou `console.error`.|**Resolução Manual Necessária**||
---
## A Solução: Resolução Manual de Conflitos
Quando o Git detecta um conflito, ele insere marcadores especiais nos arquivos afetados. Seu trabalho é abrir o arquivo e editar manualmente para ter a versão final e correta.
### Marcadores de Conflito
O Git usa os seguintes marcadores para delimitar as áreas em disputa:
|   |   |
|---|---|
|**Marcador**|**Significado**|
|`<<<<<<< HEAD`|O início da alteração que está na **sua** branch atual.|
|`=======`|O divisor entre a sua versão e a versão de entrada (do merge).|
|`>>>>>>> feature-B`|O final da alteração vinda da branch que você está mesclando (ex: `feature-B`).|
**Para resolver, você deve:**
1. **Excluir** os três marcadores (`<<<<<<<`, `=======`, `>>>>>>>`).
2. **Editar** o código para combinar, manter apenas um, ou criar uma nova lógica.
3. **Salvar** o arquivo.
4. **Marcar como resolvido** com `git add <arquivo-conflitante>`.
5. **Finalizar** o merge com `git commit`.
---
## Estratégias para Gerenciar Conflitos (Merge vs. Rebase)
Existem duas filosofias principais para integrar código, cada uma com seus prós e contras em relação à resolução de conflitos.
### 1. Merge Tradicional (`git merge`)
Esta é a abordagem **padrão e mais segura**, pois não reescreve o histórico.
### Prós do Merge
- **Segurança e Rastreabilidade:** Preserva o histórico exato, incluindo todas as ramificações. O **Merge Commit** atua como um registro explícito da união.
- **Visão Geral do Conflito:** Apresenta **todos os conflitos de uma só vez** em uma única sessão de resolução, permitindo uma visão completa dos problemas de integração.
### Prática Recomendada: Sincronização Antecipada
Para evitar conflitos no merge final para a `main` (ou `development`):
1. Mude para sua branch de feature: `git checkout feature-X`
2. Traga as mudanças da branch principal: `git merge main`
3. **Resolva os conflitos localmente.**
4. Commit as resoluções e continue trabalhando.
5. O merge final de `feature-X` em `main` será geralmente um **Fast-Forward** e sem problemas.
---
### 2. Rebase Estratégico (`git rebase`)
O `rebase` (re-base) move ou **reaplica** seus commits na ponta da branch de destino, criando um histórico **linear**.
### Prós do Rebase
- **Histórico Limpo e Linear:** Evita _merge commits_ extras, tornando o `git log` mais fácil de ler, como se seu trabalho tivesse começado no commit mais recente da `main`.
- **Conflitos Isolados:** Se houver conflitos, o Git os apresenta **commit por commit** durante a reaplicação. Isso facilita a resolução em pedaços menores.
### Regra de Ouro do Rebase
**NUNCA use** `**git rebase**` **em branches que já foram publicadas** e que outros desenvolvedores estão usando.
- O `rebase` **reescreve o histórico**. Se você reescrever o histórico de uma branch pública, isso causará problemas de sincronização graves (desalinhamento de históricos) para todos os seus colegas.
- **Use o rebase apenas em branches de recurso locais e privadas.**
---
### 3. Abordagem Híbrida: Squash Merge
Comum em plataformas como GitHub/GitLab, esta opção combina os benefícios de ambos:
- **Ação:** Todos os commits da sua branch (`feature-X`) são **condensados em um único commit**.
- **Resultado:** Esse _único commit_ é então aplicado na `main`.
- **Benefício:** A `main` permanece limpa, com apenas um commit por funcionalidade, enquanto o histórico detalhado da feature (se for importante) permanece na branch original.
---
## Melhores Práticas para Prevenção de Conflitos
A melhor estratégia é **evitar** o conflito através de hábitos de trabalho:
1. **Commits Pequenos e Frequentes:** Commits focados tornam os conflitos menores e mais fáceis de resolver, se ocorrerem.
2. **Sincronização Frequente:** Periodicamente, faça um `git merge main` ou `git rebase main` em sua branch para incorporar mudanças recentes.
3. **Comunicação da Equipe:** Se souber que você e um colega estão trabalhando no mesmo arquivo, **conversem** para coordenar as alterações.
4. **Use** `**git diff**`**:** Antes de qualquer merge, use `git diff main...feature-X` para ver o escopo exato das alterações que serão mescladas.