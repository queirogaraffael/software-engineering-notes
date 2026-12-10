Em HTML, às vezes precisamos que uma **célula ocupe mais de uma coluna ou linha** — e para isso usamos os atributos `colspan` e `rowspan` nas tags `<td>` ou `<th>`.
---
### `colspan` — Mesclar Colunas
O atributo `colspan` permite que uma **célula ocupe várias colunas**.
### Exemplo:
```html
<table border="1">
  <tr>
    <th>Nome</th>
    <th colspan="2">Contato</th>
  </tr>
  <tr>
    <td>Lucas</td>
    <td>Email</td>
    <td>Telefone</td>
  </tr>
</table>
```
A célula “Contato” ocupa duas colunas: uma para **Email** e outra para **Telefone**.
---
### `rowspan` — Mesclar Linhas
O atributo `rowspan` permite que uma **célula ocupe várias linhas**.
### Exemplo:
```html
<table border="1">
  <tr>
    <th rowspan="2">Produto</th>
    <th>Quantidade</th>
  </tr>
  <tr>
    <td>10</td>
  </tr>
</table>
```
A célula “Produto” se estende por duas linhas, enquanto a quantidade varia em cada linha.
---
### Exemplo Combinando `colspan` e `rowspan`
```html
<table border="1">
  <tr>
    <th rowspan="2">Nome</th>
    <th colspan="2">Notas</th>
  </tr>
  <tr>
    <th>Prova</th>
    <th>Trabalho</th>
  </tr>
  <tr>
    <td>Maria</td>
    <td>8.5</td>
    <td>9.0</td>
  </tr>
</table>
```
Neste exemplo:
- “Nome” ocupa **duas linhas** (rowspan)
- “Notas” ocupa **duas colunas** (colspan), que são “Prova” e “Trabalho”
---
### Cuidados ao Usar
- Garanta que a quantidade de **colunas por linha fique consistente**.
- Mesclagens incorretas podem quebrar a estrutura da tabela e dificultar leitura.
- Para casos muito complexos, considere o uso de CSS + elementos alternativos.
---
### Estilização com CSS (opcional)
```css
td, th {
  padding: 8px;
  text-align: center;
}
```
---
### Boas Práticas
- Use `colspan` e `rowspan` com **moderação**.
- Sempre verifique se a estrutura geral da tabela está mantida.
- Prefira `th` para títulos/cabeçalhos e `td` para dados.