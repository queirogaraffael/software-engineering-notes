Toda URL é como um endereço completo na internet. Para que o navegador e os servidores web possam entendê-la, ela é dividida em partes com funções específicas. As duas partes mais importantes para o dia a dia de um desenvolvedor são o **Path** e a **Query**.
---
## 1. O que é Path?
O **Path** (ou "caminho") é a parte fixa e principal da URL. Ele identifica de forma única um recurso específico no servidor. Pense nele como o endereço exato de um arquivo ou de uma página.
- **Característica:** É a parte obrigatória da URL, que vem logo após o domínio.
- **Sintaxe:** Geralmente é uma sequência de segmentos separados por barras (`/`).
- **Exemplo:** Na URL `https://api.exemplo.com**/usuarios/123/perfil**`, o Path é `/usuarios/123/perfil`.
- **Em Java/Spring:** Para capturar um valor variável dentro do Path (como o `123`), utilizamos a anotação `**@PathVariable**`.
---
## 2. O que é Query?
A **Query** (ou "consulta") é a parte opcional da URL, usada para passar parâmetros adicionais. Ela permite que você filtre, ordene ou personalize a requisição para um recurso específico, sem alterar o recurso em si.
- **Característica:** É a parte opcional, que vem após o caractere de ponto de interrogação (`?`).
- **Sintaxe:** Consiste em pares de chave-valor (`key=value`), separados por um e comercial (`&`).
- **Exemplo:** Na URL `https://api.exemplo.com/produtos/busca**?sort=desc&page=2**`, a Query é `?sort=desc&page=2`.
- **Em Java/Spring:** Para obter os valores dos parâmetros da Query, utilizamos a anotação `**@RequestParam**`.
---
## 3. Path vs. Query: Tabela Comparativa
Para resumir as principais diferenças e facilitar a consulta, veja a tabela abaixo:
|   |   |   |
|---|---|---|
|Característica|Path|Query|
|**Função Principal**|Identifica a **localização** do recurso.|Fornece **parâmetros opcionais** para o recurso.|
|**Natureza**|Obrigatória e fixa para o recurso.|Opcional e variável.|
|**Sintaxe**|Separado por `/`. Vem antes do `?`.|Separado por `?` (início) e `&` (entre parâmetros).|
|**Uso Comum**|Acesso a recursos específicos (e.g., `/usuarios/10`).|Filtragem, paginação, ordenação (e.g., `?categoria=livros`).|
|**Exemplo**|`/produtos/eletronicos`|`?cor=vermelho&tamanho=G`|
|**Spring Framework**|`@PathVariable`|`@RequestParam`|
---
### Dica Rápida
Pense assim:
- **Path** responde à pergunta **"O que eu estou buscando?"** (um usuário, um produto, um post).
- **Query** responde à pergunta **"Como eu quero que essa busca seja feita?"** (ordenada, filtrada por cor, na página 2).