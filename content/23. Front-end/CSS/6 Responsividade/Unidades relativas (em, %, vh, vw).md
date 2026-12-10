Segue um documento detalhado e estruturado sobre o tema:
---
# **Unidades Relativas no CSS:** `**em**`**,** `**%**`**,** `**vh**`**,** `**vw**`
## **O que são Unidades Relativas?**
Unidades relativas são medidas em CSS que se adaptam ao contexto onde são aplicadas. Ao contrário das unidades absolutas (como `px`, `cm`, `in`), elas se ajustam dinamicamente às dimensões do elemento ou do viewport, proporcionando maior flexibilidade e responsividade no layout.
---
## **Principais Unidades Relativas**
### **1.** `**em**`
- **Definição:**
    
	O `em` representa o tamanho atual da fonte do elemento (ou de seu elemento pai, se não houver fonte definida no elemento atual).
    
- **Uso comum:**
    
	Ideal para definir espaçamentos (`padding`, `margin`) e tamanhos de fonte, pois se adapta ao contexto.
    
- **Exemplo:**
    
	```css
	p {
	  font-size: 16px;
	}
	.title {
	  font-size: 2em; /* 2 * 16px = 32px */
	}
	```
    
- **Observação:**
    
	Como o `em` se baseia no elemento pai, ele pode "empilhar" se usado em elementos aninhados.
    
---
### **2.** `**rem**` **(root em)**
- **Definição:**
    
	O `rem` se baseia no tamanho de fonte do elemento raiz (`html`), independentemente do elemento pai.
    
- **Uso comum:**
    
	Muito usado para tamanhos de fonte e espaçamentos, pois mantém consistência.
    
- **Exemplo:**
    
	```css
	html {
	  font-size: 16px;
	}
	h1 {
	  font-size: 2rem; /* 2 * 16px = 32px */
	}
	```
    
- **Vantagem:**
    
	Evita problemas de empilhamento que ocorrem com `em`.
    
---
### **3.** `**%**` **(Porcentagem)**
- **Definição:**
    
	A unidade de `%` indica uma proporção em relação ao elemento pai ou ao container de referência.
    
- **Uso comum:**
    
	Muito utilizada para larguras (`width`), alturas (`height`) e margens (`margin`).
    
- **Exemplo:**
    
	```css
	.container {
	  width: 100%;
	}
	```
    
- **Observação:**
    
	No caso de altura, a altura do elemento pai precisa estar definida para a porcentagem ter efeito.
    
---
### **4.** `**vh**` **e** `**vw**` **(Viewport Height e Viewport Width)**
- **Definição:**
	- `1vh` equivale a 1% da altura da área visível da tela (viewport).
	- `1vw` equivale a 1% da largura da área visível da tela (viewport).
- **Uso comum:**
    
	Muito útil para criar elementos que se ajustam ao tamanho da janela do navegador.
    
- **Exemplo:**
    
	```css
	.hero {
	  height: 100vh; /* Ocupa toda a altura do viewport */
	  width: 100vw;  /* Ocupa toda a largura do viewport */
	}
	```
    
---
## **Vantagens das Unidades Relativas**
Adaptam-se a diversos tamanhos de tela, melhorando a **responsividade**.
Facilitam o ajuste de layout em diferentes resoluções
Tornam a interface mais acessível ao respeitar as preferências do usuário (por exemplo, `em` e `rem` respeitam configurações de acessibilidade de tamanho de fonte).
---
## **Boas Práticas no Uso**
- Utilize `**rem**` para tamanhos de fonte globais e consistentes.
- Use `**em**` para espaçamentos internos e externos que precisam se adaptar ao tamanho da fonte do elemento.
- Use `**vh**` e `**vw**` para elementos que devem ocupar o viewport, como seções de destaque ou full-screen.
- Prefira **unidades relativas** para responsividade em vez de **unidades absolutas** como `px` quando possível.
---
## **Conclusão**
As unidades relativas são fundamentais para um **layout flexível e responsivo**. Elas permitem que seu design se ajuste de forma elegante a diferentes dispositivos e preferências de usuários, tornando a experiência mais fluida e consistente.