# **Media Queries e Breakpoints**
## **O que são Media Queries?**
Media Queries são recursos do CSS que permitem aplicar estilos de forma condicional, baseando-se nas características do dispositivo, como:
- Largura e altura da tela.
- Resolução.
- Orientação (retrato ou paisagem).
- Capacidade de hover e tipo de ponteiro.
Esses recursos são fundamentais para criar layouts responsivos e adaptáveis a diferentes telas.
---
## **Sintaxe Geral**
```css
@media media-type and (media-feature) {
  /* Estilos aplicados condicionalmente */
}
```
- `**media-type**`: normalmente "screen" para telas, mas pode ser "print", "all", etc.
- `**media-feature**`: condição como `max-width`, `min-width`, `orientation`, etc.
**Exemplo:**
```css
@media (max-width: 768px) {
  body {
    background-color: lightblue;
  }
}
```
Esse estilo só será aplicado se a largura da tela for **768px ou menor**.
---
## **O que são Breakpoints?**
Breakpoints são pontos no layout onde ocorre uma **quebra de estilo** para adaptar o design a diferentes tamanhos de tela. São definidos com base no conteúdo e não em dispositivos específicos.
**Exemplo prático de Breakpoints:**
```css
/* Estilo base */
body {
  font-size: 16px;
}
/* Ajuste para tablets */
@media (min-width: 768px) {
  body {
    font-size: 18px;
  }
}
/* Ajuste para desktops */
@media (min-width: 1024px) {
  body {
    font-size: 20px;
  }
}
```
Nesse exemplo, temos **dois breakpoints**:
- 768px para tablets.
- 1024px para desktops.
---
## **Mobile First vs. Desktop First**
Existem duas abordagens principais ao definir os breakpoints:
**Mobile First**
- Os estilos base são feitos para telas pequenas (mobile).
- Usa-se `min-width` para adicionar estilos para telas maiores.
- Favorece performance em dispositivos móveis e adere ao princípio de progressividade.
**Desktop First**
- Os estilos base são feitos para desktops.
- Usa-se `max-width` para adaptar estilos a telas menores.
---
## **Boas Práticas ao Trabalhar com Breakpoints**
- Defina breakpoints com base no **conteúdo**, não apenas em dispositivos.
- Use **poucos e estratégicos breakpoints** para facilitar manutenção.
- Agrupe Media Queries relacionadas ao componente que está sendo ajustado para melhor organização.
- Teste em **diferentes dispositivos e navegadores** para garantir a responsividade real.
- Combine Media Queries com **unidades relativas** (`em`, `rem`, `vw`, `vh`) para um layout mais fluido.
---
## **Conclusão**
Media Queries e breakpoints são essenciais para **layouts responsivos e adaptáveis**. Eles permitem que um site funcione de maneira fluida em qualquer dispositivo, melhorando a usabilidade e a experiência do usuário.