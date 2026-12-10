### **1. Propriedades do Container Flex (o "pai")**
São regras aplicadas ao elemento que envolve os itens que você quer organizar.
### `**display: flex**`
- **O que faz:** Ativa o Flexbox no container.
- **Exemplo:**
    
	```css
	.container {
	  display: flex;
	}
	```
    
### `**flex-direction**` (Direção dos itens)
- **O que faz:** Define se os itens ficam em **linha (row)** ou **coluna (column)**.
- **Valores possíveis:**
    
	- `row` → Padrão. Itens na horizontal (esquerda para direita).
    
	![[1. Engenharia de Software/attachments/35490e72-9036-45ef-acf6-482d58b2e847/Attachments/image.png|image.png]]
    
	- `row-reverse` → Itens na horizontal, mas invertidos (direita para esquerda).
	- `column` → Itens na vertical (de cima para baixo).
    
	![[1. Engenharia de Software/attachments/06c9dabc-abf5-4895-9bb3-1dd281ba903c/Attachments/image.png|image.png]]
    
	- `column-reverse` → Itens na vertical invertidos (de baixo para cima).
### `**justify-content**` (Alinhamento **horizontal** ou **na direção principal**)
- **O que faz:** Controla como os itens são **distribuídos ao longo do eixo principal** (linha ou coluna).
- **Valores mais usados:**
    
	- `flex-start` → Alinha no início (padrão).
    
	![[1. Engenharia de Software/attachments/cef09c5e-afca-4261-93d7-b798a690c70b/Attachments/image.png|image.png]]
    
	- `flex-end` → Alinha no final.
    
	![[1. Engenharia de Software/attachments/d7a02b23-c302-47e9-8d7c-6c9eae662313/Attachments/image.png|image.png]]
    
	- `center` → Centraliza.
    
	![[1. Engenharia de Software/attachments/c0b0c25c-8b30-440a-a0a9-7ba19add7f66/Attachments/image.png|image.png]]
    
	- `space-between` → Espaço **igual entre os itens** (sem espaço nas pontas).
    
	![[1. Engenharia de Software/attachments/e506e79b-a6da-42d5-9e52-65fa6ad4539a/Attachments/image.png|image.png]]
    
	- `space-around` → Espaço **igual ao redor** de cada item.
	- `space-evenly` → Espaço **totalmente igual** entre tudo.
### `**align-items**` (Alinhamento **vertical** ou **no eixo cruzado**)
- **O que faz:** Alinha os itens **perpendicularmente** à direção principal.
- **Valores mais usados:**
    
	- `flex-start` → Topo (se for linha) / Esquerda (se for coluna).
    
	![[1. Engenharia de Software/attachments/ba354011-bc2d-4e38-a218-bb8a04004411/Attachments/image.png|image.png]]
    
	- `flex-end` → Base (se for linha) / Direita (se for coluna).
    
	![[1. Engenharia de Software/attachments/48fee7a8-53d4-48dd-9249-f7c3b6cd8648/Attachments/image.png|image.png]]
    
	- `center` → Centraliza.
    
	![[1. Engenharia de Software/attachments/0d1553f4-e575-4757-b7bd-221dcafdbb75/Attachments/image.png|image.png]]
    
	- `stretch` → Estica os itens para preencher o container (padrão).
	- `baseline` → Alinha pela base do texto.
### `**flex-wrap**` (Quebra de linha)
- **O que faz:** Permite (ou não) que os itens **quebrem para a próxima linha** se não couberem.
- **Valores:**
    
	- `nowrap` → Padrão. Itens ficam numa só linha (podem ficar espremidos).
    
	![[1. Engenharia de Software/attachments/2ec107a6-e133-47f9-9283-f8d629ff39bb/Attachments/image.png|image.png]]
    
	- `wrap` → Itens quebram para a próxima linha se necessário.
    
	![[1. Engenharia de Software/attachments/c4e15759-d8b2-42ba-b0f1-41a1bc9181ad/Attachments/image.png|image.png]]
    
	- `wrap-reverse` → Quebra, mas na ordem inversa.
### `**gap**` (Espaço entre itens)
![[1. Engenharia de Software/attachments/6da284ab-49f1-4b08-9c9c-2f8e939e1af9/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/8ca91407-e6a1-434e-9bd7-7cdd1336801d/Attachments/image.png|image.png]]
- **O que faz:** Define um **espaço fixo** entre os itens (sem precisar de margens).
- **Exemplo:**
    
	```css
	.container {
	  gap: 10px; /* Espaço de 10px entre todos os itens */
	}
	```
    
---
### **2. Propriedades dos Itens Flex (os "filhos")**
São regras aplicadas aos elementos **dentro** do container flex.
### `**flex-grow**` (Crescimento)
- **O que faz:** Define **quanto um item pode crescer** se houver espaço extra.
- **Valor:** Número (ex: `1`, `2`). Padrão é `0` (não cresce).
- **Exemplo:**
    
	```css
	.item {
	  flex-grow: 1; /* Ocupa todo espaço disponível */
	}
	```
    
### `**flex-shrink**` (Encolhimento)
- **O que faz:** Define **quanto um item pode encolher** se faltar espaço.
- **Valor:** Número (padrão é `1`). `0` = não encolhe.
### `**flex-basis**` (Tamanho base)
- **O que faz:** Define o **tamanho inicial** do item antes de distribuir espaço extra.
- **Valor:** Pode ser `auto`, `px`, `%`, etc.
### `**flex**` **(Atalho para grow, shrink e basis)**
- **O que faz:** Une `flex-grow`, `flex-shrink` e `flex-basis` em uma linha.
- **Exemplo comum:**
    
	```css
	.item {
	  flex: 1; /* Equivale a flex-grow: 1; flex-shrink: 1; flex-basis: 0; */
	}
	```
    
### `**align-self**` (Alinhamento individual)
- **O que faz:** Permite que **um item específico** tenha um alinhamento diferente do `align-items` do container.
- **Valores:** Igual ao `align-items` (`flex-start`, `center`, `flex-end`, etc.).
### `**order**` (Ordem manual)
- **O que faz:** Muda a **ordem** do item sem alterar o HTML.
- **Valor:** Número (padrão é `0`). Quanto maior, mais para o final.
---
### **Resumo Visual**
|   |   |
|---|---|
|**Container (Pai)**|**Itens (Filhos)**|
|`display: flex`|`flex-grow` / `flex-shrink`|
|`flex-direction`|`flex-basis` / `flex` (atalho)|
|`justify-content`|`align-self`|
|`align-items`|`order`|
|`flex-wrap`||
|`gap`||
---
### **Dica Final**
- **Container Flex** controla **como os itens se organizam juntos**.
- **Itens Flex** controlam **como cada um se comporta individualmente**.