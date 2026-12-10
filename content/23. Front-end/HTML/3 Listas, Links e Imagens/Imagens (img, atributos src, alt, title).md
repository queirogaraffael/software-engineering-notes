## A tag `<img>`
A tag `<img>` é usada para **inserir imagens** em páginas HTML.
### Características:
- É uma **tag auto fechada**, ou seja, **não possui uma tag de fechamento** (`</img>` não existe).
- Requer **atributos obrigatórios e opcionais** para funcionar corretamente.
---
## Principais Atributos
### 1. `src` (source = fonte)
Define o **caminho da imagem**, seja local ou externo.
```html
<img src="caminho/da/imagem.jpg">
```
### Exemplos:
- Imagem local:
    
	```html
	<img src="imagens/logo.png">
	```
    
- Imagem da internet:
    
	```html
	<img src="https://exemplo.com/imagem.jpg">
	```
    
---
### 2. `alt` (alternative text)
Texto alternativo exibido **caso a imagem não carregue**.
Também é essencial para **acessibilidade**, pois leitores de tela o utilizam.
```html
<img src="logo.png" alt="Logotipo da empresa">
```
---
### 3. `title` (título da imagem)
Texto que aparece ao **passar o mouse** sobre a imagem (tooltip).
```html
<img src="logo.png" alt="Logo" title="Este é o logotipo oficial">
```
---
## Exemplo Completo:
```html
<img src="imagens/techconnect.png"
     alt="Logo do evento TechConnect 2025"
     title="TechConnect 2025 - Inovação para o Futuro">
```
---
## Tamanhos e Estilo
Você pode usar CSS ou atributos HTML para definir o tamanho da imagem:
### Com atributos HTML:
```html
<img src="logo.png" alt="Logo" width="200" height="100">
```
### Com CSS:
```html
<img src="logo.png" alt="Logo" style="width: 200px; height: 100px;">
```

> Dê preferência ao uso de CSS para manter o HTML mais limpo.
---
## Boas Práticas
- Sempre use o atributo `alt` para acessibilidade.
- Evite usar imagens gigantescas se não forem necessárias.
- Use formatos leves e otimizados (como `.webp`, `.jpg` compactado).
- Centralize ou ajuste o tamanho com CSS conforme o layout da sua página.
---
## Resumo
|   |   |
|---|---|
|Atributo|Função|
|`src`|Define o caminho da imagem|
|`alt`|Texto alternativo (acessibilidade)|
|`title`|Dica/flutuante exibida ao passar o mouse|
|`width`|Largura da imagem (em px ou %)|
|`height`|Altura da imagem (em px ou %)|