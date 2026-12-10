Este documento foi elaborado para auxiliar na sua preparação para a prova de Front-end, revisando os principais tópicos abordados na aula: HTML, CSS, Box Model e Flexbox1.
---
### 1. Revisão HTML Básico 2
HTML (HyperText Markup Language) é a linguagem de marcação padrão para criar páginas web. Ele define a estrutura e o conteúdo da página.
**Tags principais:** 3
- `<html>`: A raiz de todo documento HTML.
    
	4
    
- `<head>`: Contém metadados sobre o documento, como o título da página e links para arquivos CSS.
    
	5
    
- `<body>`: Contém todo o conteúdo visível da página web.
    
	6
    
- `<div>`: Um contêiner genérico para agrupar outros elementos HTML. Usado para organizar o layout.
    
	7
    
- `<h1>` (e `<h2>` a `<h6>`): Tags de título para definir cabeçalhos de diferentes níveis de importância.
    
	8
    
- `<p>`: Define um parágrafo de texto.
    
	9
    
- `<a>`: Cria um hiperlink para outras páginas ou recursos.
    
	10
    
- `<img>`: Incorpora uma imagem na página.
    
	11
    
**Exemplo de Estrutura HTML:** 12
HTML
`<!DOCTYPE html> <html> <head> <title>Meu Perfil</title> </head> <body> <div> <h1>Meu Perfil</h1> <p>Desenvolvedor Front-end</p> </div> </body> </html>`
### 2. Revisão CSS Básico 13
CSS (Cascading Style Sheets) é uma linguagem de estilo usada para descrever a apresentação de um documento escrito em HTML.14 Ele controla cores, fontes, layout e outros aspectos visuais.
**Sintaxe CSS:** 15
CSS
`seletor { propriedade: valor; }`
- **Seletor:** Aponta para o(s) elemento(s) HTML que você deseja estilizar.
    
	16
    
- **Propriedade:** O atributo CSS que você deseja mudar (ex: `color`, `width`).
    
	17
    
- **Valor:** O valor para a propriedade (ex: `blue`, `300px`).
    
	18
    
**Propriedades comuns:** 19
- `color`: Define a cor do texto.
    
	20
    
- `background-color`: Define a cor de fundo de um elemento.
    
	21
    
- `width`: Define a largura de um elemento.
    
	22
    
- `height`: Define a altura de um elemento.
    
	23
    
- `font-size`: Define o tamanho da fonte do texto.
    
	24
    
- `text-align`: Alinha o texto dentro de um elemento (ex: `center`, `left`, `right`).
    
	25
    
### 3. Box Model (Modelo de Caixa) 26
Todo elemento HTML é tratado como uma caixa retangular pelo navegador. O Box Model descreve como essa caixa é composta por quatro partes, do centro para fora: Content, Padding, Border e Margin27.
http://googleusercontent.com/image_generation_content/4
**Componentes:** 28
1. **Content (Conteúdo):** 29
	- É onde o texto, imagem ou outro conteúdo realmente aparece.
        
		30
        
	- Exemplo: o texto dentro de um `<div>`.
        
		31
        
2. **Padding (Preenchimento Interno):** 32
	- É o espaço entre o conteúdo e a borda.
        
		33
        
	- Ele empurra a borda para longe do conteúdo.
        
		34
        
	- A cor de fundo se aplica também ao padding.
        
		35
        
	- **Exemplo visual:** `padding: 20px;` O conteúdo continua no centro, mas há 20px de espaço ao redor dele, antes da borda.
        
		36
        
3. **Border (Borda):** 37
	- É a linha ao redor do padding e do conteúdo.
        
		38
        
	- Pode ter cor, espessura e estilo.
        
		39
        
	- **Exemplo:** `border: 2px solid black;` Isso adiciona uma borda preta contínua ao redor do conteúdo + padding.
        
		40
        
4. **Margin (Margem Externa):** 41
	- É o espaço entre o elemento e outros elementos ao redor.
        
		42
        
	- Não tem cor. É completamente "transparente".
        
		43
        
	- Serve para afastar o elemento de fora, sem afetar o tamanho da caixa.
        
		44
        
	- **Exemplo:** `margin: 10px;` Isso cria um espaço de 10px fora da borda do elemento.
        
		45
        
**Dica:** Use `box-sizing: border-box` para facilitar o controle do tamanho dos elementos46. Quando `box-sizing: border-box` é aplicado, a largura e a altura definidas incluem o padding e a borda do elemento, simplificando o cálculo do layout.
**Exemplo de Box Model em CSS:** 47
CSS
`.card { width: 300px; padding: 20px; border: 2px solid black; margin: 10px; box-sizing: border-box; /* Importante para o controle do tamanho */ }`
### 4. Flexbox - Conceitos 48
Flexbox (CSS Flexible Box Layout) é um módulo de layout CSS que permite organizar e distribuir itens em um contêiner de forma eficiente, mesmo quando o tamanho de alguns itens é desconhecido ou dinâmico49.
Ativação: 50
Para ativar o Flexbox em um elemento, defina a propriedade display como flex: 51
CSS
`.container { display: flex; }`
**Principais propriedades do contêiner Flex (pai):** 52
- `flex-direction`: Define a direção dos itens flex (linha ou coluna).
    
	53
    
	- `row` (padrão): Itens dispostos em linha (horizontal).
	- `column`: Itens dispostos em coluna (vertical).
- `justify-content`: Alinha os itens flex ao longo do eixo principal (o eixo definido por `flex-direction`).
    
	54
    
	- `flex-start`: Itens no início do contêiner.
	- `flex-end`: Itens no final do contêiner.
	- `center`: Itens centralizados no contêiner.
        
		55
        
	- `space-between`: Itens distribuídos com espaço igual entre eles.
	- `space-around`: Itens distribuídos com espaço igual ao redor deles.
- `align-items`: Alinha os itens flex ao longo do eixo transversal (perpendicular ao `flex-direction`).
    
	56
    
	- `flex-start`: Itens no início do eixo transversal.
	- `flex-end`: Itens no final do eixo transversal.
	- `center`: Itens centralizados no eixo transversal.
        
		57
        
	- `stretch`: Itens esticam para preencher o contêiner.
	- `baseline`: Itens alinhados pela linha de base do conteúdo.
**Exemplo de Flexbox:** 58
**HTML:** 59
HTML
`<div class="container"> <div class="box">A</div> <div class="box">B</div> <div class="box">C</div> </div>`
**CSS:** 60
CSS
`.container { display: flex; justify-content: center; /* Centraliza horizontalmente */ align-items: center; /* Centraliza verticalmente */ }`
### 5. Atividade Prática: Criar um Cartão de Perfil 61
A aula propôs uma atividade prática para criar um Cartão de Perfil, aplicando os conceitos de HTML, CSS com Box Model e Layout com Flexbox62.
**Requisitos do Cartão:** 63
- Imagem
    
	64
    
- Nome
    
	65
    
- Frase
    
	66
    
- Botão de contato
    
	67
    
**Estrutura do Cartão (HTML):** 68
HTML
`<div class="card"> <img src="foto.jpg" alt="Foto"> <h2>Nome</h2> <p>Frase</p> <button>Contato</button> </div>`
**Estilização do Cartão (CSS):** 69
CSS
`.card { width: 300px; /* Largura do cartão */ padding: 20px; /* Espaçamento interno */ border: 1px solid #ccc; /* Borda leve */ text-align: center; /* Texto centralizado */ display: flex; /* Ativa Flexbox */ flex-direction: column; /* Itens em coluna */ align-items: center; /* Alinha itens ao centro no eixo transversal */ }`
---
**Revisamos:** 70
- HTML (estrutura)
    
	71
    
- CSS (estilo)
    
	72
    
- Box Model (espaçamentos)
    
	73
    
- Flexbox (alinhamento)
    
	74
    
Espero que este material seja útil para seus estudos!