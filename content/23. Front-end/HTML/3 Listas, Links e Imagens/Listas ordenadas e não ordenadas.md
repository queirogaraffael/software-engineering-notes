## O que são listas?
Listas são estruturas usadas em HTML para **agrupar informações** relacionadas, como itens, etapas ou tópicos. Existem dois principais tipos:
---
## Lista Não Ordenada (`<ul>`)
- Usada quando **a ordem dos itens não importa**.
- Os itens aparecem com marcadores (bolinhas, quadrados, etc.).
- Utiliza a tag `<ul>` (unordered list).
### Sintaxe:
```html
<ul>
  <li>Item 1</li>
  <li>Item 2</li>
  <li>Item 3</li>
</ul>
```
### Resultado:
- Item 1
- Item 2
- Item 3
---
## Lista Ordenada (`<ol>`)
- Usada quando **a ordem dos itens é importante** (ex: passo a passo, rankings).
- Os itens aparecem numerados (1, 2, 3...) por padrão.
- Utiliza a tag `<ol>` (ordered list).
### Sintaxe:
```html
<ol>
  <li>Primeiro passo</li>
  <li>Segundo passo</li>
  <li>Terceiro passo</li>
</ol>
```
### Resultado:
1. Primeiro passo
2. Segundo passo
3. Terceiro passo
---
## Tag `<li>` — List Item
- A tag `<li>` (list item) é usada para **criar cada item da lista**, seja em listas ordenadas (`<ol>`) ou não ordenadas (`<ul>`).
---
## Dica de Estilização com CSS
Você pode estilizar listas com CSS para mudar marcadores, números, espaçamento, etc.
```css
// GLOBAL
ul {
  list-style-type: square;
}
ol {
  list-style-type: upper-roman;
}
```
---
## Resumo
|   |   |   |   |
|---|---|---|---|
|Tipo de Lista|Tag|Ordem importa?|Exibição Padrão|
|Lista Não Ordenada|`<ul>`|Não|Marcadores|
|Lista Ordenada|`<ol>`|Sim|Números|