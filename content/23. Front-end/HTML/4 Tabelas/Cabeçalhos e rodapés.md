Em HTML, podemos estruturar melhor nossas tabelas utilizando elementos que definem **cabeçalho (**`**<thead>**`**)**, **corpo (**`**<tbody>**`**)** e **rodapé (**`**<tfoot>**`**)** da tabela. Esses elementos ajudam tanto na organização do código quanto na **acessibilidade e estilização com CSS**.
---
### Estrutura Semântica
|   |   |
|---|---|
|Tag|Descrição|
|`<thead>`|Agrupa o conteúdo do **cabeçalho** da tabela|
|`<tbody>`|Agrupa o **corpo principal** da tabela|
|`<tfoot>`|Agrupa o **rodapé**, normalmente usado para totais ou notas finais|

> Observação: Todos esses elementos devem estar dentro da tag <table>.
---
### Exemplo Completo
```html
<table border="1">
  <thead>
    <tr>
      <th>Produto</th>
      <th>Quantidade</th>
      <th>Preço</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Pão</td>
      <td>10</td>
      <td>R$ 2,00</td>
    </tr>
    <tr>
      <td>Leite</td>
      <td>5</td>
      <td>R$ 4,50</td>
    </tr>
  </tbody>
  <tfoot>
    <tr>
      <td colspan="2"><strong>Total</strong></td>
      <td><strong>R$ 29,50</strong></td>
    </tr>
  </tfoot>
</table>
```
---
### Vantagens de Usar `<thead>`, `<tbody>` e `<tfoot>`
- **Melhor organização** do código
- **Facilidade para estilizar com CSS**
- **Melhor compatibilidade com leitores de tela e tecnologias assistivas**
- Navegadores podem **repetir o** `**<thead>**` **automaticamente** em tabelas que se estendem por várias páginas (em impressão, por exemplo)
---
### Exemplo com CSS
```html
<style>
  thead {
    background-color: \#f0f0f0;
  }
  tfoot {
    background-color: \#ddd;
    font-weight: bold;
  }
</style>
```
---
### Boas Práticas
- Use `<thead>` e `<tfoot>` para dar mais **semântica** à tabela.
- Utilize `<th>` dentro do `<thead>` para melhorar a **acessibilidade**.
- O `<tfoot>` pode vir **antes do** `**<tbody>**` no código, mas será exibido depois. Isso é útil para renderizar rodapés mais rapidamente.