Existem **três formas** principais de aplicar CSS:
### 1. Inline (na própria tag HTML)
```html
<div style="color: red;">Texto em vermelho</div>
```
### 2. Interno (dentro de uma tag `<style>` no HTML)
```html
<style>
  div {
    color: red;
  }
</style>
```
### 3. Externo (arquivo .css separado)
```html
<link rel="stylesheet" href="styles.css">
```
**Recomendado:** separa lógica de estilo, facilita manutenção e reaproveitamento.