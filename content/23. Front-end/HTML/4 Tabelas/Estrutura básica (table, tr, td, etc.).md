As tabelas em HTML são utilizadas para organizar dados em linhas e colunas. Elas são compostas por diferentes tags que definem a estrutura da tabela.
---
### Tags Principais
|   |   |
|---|---|
|Tag|Descrição|
|`<table>`|Define o início de uma tabela|
|`<tr>` (table row)|Define uma linha da tabela|
|`<td>` (table data)|Define uma célula com **dados**|
|`<th>` (table header)|Define uma célula de **cabeçalho** (negrito e centralizado por padrão)|
---
### Exemplo Básico de Tabela
```html
<table>
  <tr>
    <th>Nome</th>
    <th>Idade</th>
    <th>Cidade</th>
  </tr>
  <tr>
    <td>Ana</td>
    <td>25</td>
    <td>São Paulo</td>
  </tr>
  <tr>
    <td>João</td>
    <td>30</td>
    <td>Rio de Janeiro</td>
  </tr>
</table>
```
**Explicação**:
- A primeira `<tr>` contém os cabeçalhos da tabela com `<th>`.
- As linhas seguintes contêm os dados com `<td>`.
---
### Atributos Comuns
|   |   |   |
|---|---|---|
|Atributo|Aplicação|Exemplo|
|`border`|Adiciona borda à tabela|`<table border="1">`|
|`colspan`|Une **colunas**|`<td colspan="2">`|
|`rowspan`|Une **linhas**|`<td rowspan="3">`|
|`align`|Alinhamento horizontal (deprecated, prefira CSS)|`<td align="center">`|
---
### Exemplo com `colspan` e `rowspan`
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
  <tr>
    <td rowspan="2">Maria</td>
    <td>maria@email.com</td>
    <td>1234-5678</td>
  </tr>
  <tr>
    <td>maria@gmail.com</td>
    <td>9999-0000</td>
  </tr>
</table>
```
---
### Boas Práticas
- Sempre feche as tags corretamente.
- Use `<th>` apenas para cabeçalhos.
- Prefira usar CSS para bordas, espaçamentos e cores.
- Tabelas **não devem** ser usadas para layout (uso comum no passado, mas está obsoleto).