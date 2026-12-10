## O que é a tag `<a>`?
A tag `<a>` é usada para **criar links** em páginas HTML.
A sigla "a" vem de **anchor** (âncora), e ela precisa **obrigatoriamente** do atributo `href`, que significa **Hypertext REFerence** (referência de hipertexto).
### Estrutura básica:
```html
<a href="URL">Texto clicável</a>
```
### Exemplo:
```html
<a href="https://www.google.com">Ir para o Google</a>
```
- `<a>`: início da tag de link
- `href="..."`: URL ou destino do link
- Texto entre `<a>` e `</a>`: será exibido como **clicável**
---
## Tipos de Hiperlinks
### 1. Link Externo (para outro site)
Leva o usuário para **fora do seu site**.
```html
<a href="https://www.wikipedia.org">Visitar a Wikipédia</a>
```
---
### 2. Abrir Link em Nova Aba
Use o atributo `target="_blank"` para **abrir em nova aba ou janela**.
```html
<a href="https://www.example.com" target="_blank">Abrir em nova aba</a>
```
---
### 3. Link Interno (entre páginas do mesmo site)
Usado para navegar entre páginas do **mesmo projeto ou site**.
```html
<a href="contato.html">Ir para a página de Contato</a>
```
---
### 4. Link como Âncora (navegação dentro da mesma página)
Permite **rolar até uma seção específica** da própria página.
### Exemplo:
```html
<!-- Link -->
<a href="\#sobre">Ir para a seção Sobre</a>
<!-- Seção de destino -->
<section id="sobre">
  <h2>Sobre o Evento</h2>
</section>
```

> A âncora funciona com o uso de id="..." no elemento de destino.
---
### 5. Link para E-mail
Usa o protocolo `mailto:` para abrir o cliente de e-mail do usuário já com o campo de destinatário preenchido.
```html
<a href="mailto:exemplo@email.com">Enviar um E-mail</a>
```
Também é possível adicionar **assunto e corpo de mensagem**:
```html
<a href="mailto:exemplo@email.com?subject=Contato&body=Olá!">Entrar em contato</a>
```
---
## Dicas Extras
- Você pode usar **imagens ou ícones** como links:
```html
<a href="https://github.com" target="_blank">
  <img src="github-logo.png" alt="GitHub">
</a>
```
- Também é possível aplicar **classes** e **IDs** em `<a>` para estilização com CSS.
---
## Resumo
|   |   |
|---|---|
|Tipo de Link|Código|
|Externo|`<a href="https://site.com">Texto</a>`|
|Nova aba|`<a href="..." target="_blank">Texto</a>`|
|Interno|`<a href="outra-pagina.html">Texto</a>`|
|Âncora|`<a href="#secao">Ir para seção</a>` + `<section id="secao">...</section>`|
|E-mail|`<a href="mailto:email@exemplo.com">Enviar E-mail</a>`|