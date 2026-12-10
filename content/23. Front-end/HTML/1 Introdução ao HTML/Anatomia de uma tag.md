## O que é uma tag HTML?
Em HTML, **tags** são **elementos usados para marcar e estruturar o conteúdo** de uma página web. Cada tag informa ao navegador como deve interpretar e exibir aquele conteúdo (texto, imagem, link, etc.).
---
## Estrutura Geral de uma Tag HTML
```html
<tag atributo="valor">Conteúdo</tag>
```
Ou, em algumas situações (como imagens ou quebras de linha):
```html
<tag atributo="valor" />
```
---
## Anatomia detalhada de uma tag
### Exemplo:
```html
<a href="https://exemplo.com" target="_blank">Visite nosso site</a>
```
### Partes da Tag:
|   |   |
|---|---|
|Parte|Descrição|
|`<a`|**Tag de abertura**. Neste caso, `a` significa "âncora" (link).|
|`href="https://..."`|**Atributo** que define o destino do link.|
|`target="_blank"`|**Atributo** que define como o link será aberto (neste caso, em nova aba).|
|`>`|Indica o fim da abertura da tag.|
|`Visite nosso site`|**Conteúdo interno** da tag (visível ao usuário).|
|`</a>`|**Tag de fechamento**, indicando o fim do elemento.|
---
## Atributos
- Atributos são usados para **adicionar informações extras** a uma tag.
- Sempre vêm dentro da **tag de abertura**.
- Formato: `atributo="valor"`
### Exemplos comuns de atributos:
|   |   |
|---|---|
|Atributo|Função|
|`href`|Define o link de destino (usado com `<a>`)|
|`src`|Define a fonte da imagem (usado com `<img>`)|
|`alt`|Texto alternativo para imagens|
|`id`|Identificador único para o elemento|
|`class`|Nome da(s) classe(s) CSS aplicadas ao elemento|
|`style`|Estilo CSS diretamente na tag|
---
## Tags de Autofechamento
Algumas tags **não têm conteúdo interno** e são **autofechadas**:
```html
<img src="logo.png" alt="Logo" />
<br />
<hr />
<input type="text" />
```

> Essas tags não precisam de uma tag de fechamento porque são elementos que se completam sozinhos.
---
## Boas práticas
- Sempre **feche as tags**, exceto as que são de autofechamento.
- Use **atributos relevantes** para o significado da tag.
- Prefira **HTML semântico**, usando tags como `<header>`, `<section>`, `<article>`, etc.
- **Indentação correta** facilita a leitura do código.
---
## Exemplo completo:
```html
<section id="contato" class="secao">
  <h2>Contato</h2>
  <p>Envie um email para <a href="mailto:contato@exemplo.com">contato@exemplo.com</a></p>
</section>
```
Neste exemplo:
- `<section>` é a tag semântica principal da área de contato;
- Tem dois atributos: `id` e `class`;
- Contém uma tag `<h2>` (título da seção) e uma tag `<a>` (link de email);
- Tudo está bem indentado e organizado.