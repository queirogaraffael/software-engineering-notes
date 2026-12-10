## O que é o Box Model?
O **Box Model** é o modelo que o CSS usa para representar cada elemento como uma **caixa retangular** composta por:
1. **Content (Conteúdo)**
    
	Onde vai o texto, imagem ou elementos filhos. Controlado por `width` e `height`.
    
2. **Padding (Preenchimento)**
    
	Espaço interno entre o conteúdo e a borda.
    
3. **Border (Borda)**
    
	Linha que envolve o conteúdo + padding.
    
4. **Margin (Margem)**
    
	Espaço externo entre o elemento e os elementos vizinhos.
    
---
## Estrutura Visual do Box Model:
```
+---------------------------+
|        Margin             |
|  +---------------------+  |
|  |      Border         |  |
|  |  +---------------+  |  |
|  |  |   Padding     |  |  |
|  |  |  +---------+  |  |  |
|  |  |  | Content |  |  |  |
|  |  |  +---------+  |  |  |
|  |  +---------------+  |  |
|  +---------------------+  |
+---------------------------+
```
---
## Exemplo prático em CSS:
```css
.box {
  width: 200px;
  height: 100px;
  padding: 20px;
  border: 5px solid blue;
  margin: 30px;
  background-color: lightyellow;
}
```
- Largura real: `200 + 2*20 (padding) + 2*5 (border)` = **250px**
- Altura real: `100 + 2*20 (padding) + 2*5 (border)` = **150px**
---
## box-sizing: O que faz?
### `box-sizing: content-box` (padrão)
- `width` e `height` **afetam só o conteúdo**
- Padding e bordas **são adicionados por fora**
- O tamanho **real da caixa aumenta**
### `box-sizing: border-box` (recomendado)
- `width` e `height` **incluem padding e borda**
- O conteúdo é **ajustado** para caber dentro do tamanho total
- Facilita muito o controle de layout!
### Exemplo com `border-box`:
```css
.box {
  width: 200px;
  padding: 20px;
  border: 5px solid;
  box-sizing: border-box;
}
```
Aqui, **tudo junto (conteúdo + padding + borda)** cabe dentro dos 200px.
---
## Dica: usar `box-sizing: border-box` globalmente
```css
* {
  box-sizing: border-box;
}
```
- Aplica essa lógica a **todos os elementos** da página
- É **boa prática moderna** e evita bugs de layout
---
## Resumo rápido:
|   |   |   |
|---|---|---|
|box-sizing|Como interpreta width/height|Quando usar|
|`content-box` (padrão)|Tamanho refere-se **apenas ao conteúdo**|Evite, a menos que tenha um motivo|
|`border-box`|Tamanho inclui **padding + borda**|Use para layouts mais previsíveis|