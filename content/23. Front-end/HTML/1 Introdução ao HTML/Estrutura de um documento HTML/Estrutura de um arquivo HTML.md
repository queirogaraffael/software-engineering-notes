### Extensão do Arquivo
Antes de mais nada, seu arquivo **HTML precisa ter a extensão** `**.html**` no nome, por exemplo:
`index.html`
---
### `<!DOCTYPE html>`
- Informa ao navegador que a versão do HTML utilizada é o **HTML5**.
- Deve ser sempre a **primeira linha** do documento.
```html
<!DOCTYPE html>
```
---
### `<html>`
- **Elemento raiz** de todo o documento.
- Todos os outros elementos são **descendentes** dele.
```html
<html lang="pt-br">
  ...
</html>
```
---
### `lang`
- Atributo do elemento `<html>`.
- Define o **idioma do conteúdo** textual da página.
- Exemplo: `lang="pt-br"` para português do Brasil.
---
### `<head>`
- Contém **informações sobre a página**, como:
	- Codificação de caracteres
	- Título da aba
	- Links de estilos (CSS)
	- Scripts
- **Não exibe conteúdo diretamente no corpo do site.**
```html
<head>
  ...
</head>
```
---
### `<meta charset="UTF-8">`
- Define a codificação de caracteres como **UTF-8**.
- Garante que **acentos, símbolos e caracteres especiais** de vários idiomas sejam exibidos corretamente.
```html
<meta charset="UTF-8">
```
---
### `<title>`
- Define o **título da página**, que aparece na **aba do navegador**.
```html
<title>Minha Página</title>
```
---
### `<body>`
- Envolve todos os **elementos visíveis** pelos usuários:
    
	**textos, imagens, listas, botões, links, etc.**
    
- É o corpo principal da página.
```html
<body>
  ...
</body>
```