Permite **aplicar estilos comuns a múltiplos seletores**, reduzindo repetição:
### Antes:
```css
.read {
  color: white;
  background-color: black;
}
.unread {
  color: white;
  background-color: black;
}
```
### Depois (agrupado):
```css
.read, .unread {
  color: white;
  background-color: black;
}
.read {
  /* estilos exclusivos */
}
.unread {
  /* estilos exclusivos */
}
```
Reduz repetição de código.
Facilita manutenção futura.