Para que seu site se adapte a diferentes dispositivos e proporcione uma boa experiência ao usuário, as Media Queries em CSS são essenciais. Elas permitem aplicar estilos condicionais com base em características específicas do dispositivo.
### **Propriedades Comuns com Media Queries:**
As Media Queries utilizam diversas propriedades para definir as condições em que os estilos serão aplicados. As mais usadas incluem:
1. `**width**` **/** `**min-width**` **/** `**max-width**`:
    
	1
    
	- **Função**: Definem a largura da _viewport_ para aplicar estilos diferentes em dispositivos distintos.
        
		2
        
	- **Exemplo**:  
		CSS
        
		` @media (max-width: 600px) { body { background-color: lightblue; /* O fundo será azul claro se a largura da tela for no máximo 600px */ } } ``` `
        
2. `**height**` **/** `**min-height**` **/** `**max-height**`:
    
	3
    
	- **Função**: Definem a altura da _viewport_ para ajustar o layout conforme a altura da tela.
        
		4
        
	- **Exemplo**:  
		CSS
        
		` @media (min-height: 800px) { .container { padding: 50px; /* O padding do container será de 50px se a altura da tela for no mínimo 800px */ } } ``` `
        
3. `**orientation**`:
    
	5
    
	- **Função**: Aplica estilos com base na orientação do dispositivo, seja retrato (`portrait`) ou paisagem (`landscape`).
        
		6
        
	- **Exemplo**:  
		CSS
        
		` @media (orientation: landscape) { img { width: 70%; /* Imagens terão 70% da largura em modo paisagem */ } } ``` `
        
4. `**aspect-ratio**`:
    
	7
    
	- **Função**: Ajusta o estilo de acordo com a proporção entre largura e altura da tela.
        
		8
        
	- **Exemplo**:  
		CSS
        
		` @media (aspect-ratio: 16/9) { video { border: 3px solid green; /* Vídeos terão uma borda verde se a proporção for 16:9 */ } } ``` `
        
5. `**resolution**`:
    
	9
    
	- **Função**: Define estilos diferentes com base na densidade de pixels da tela.
6. `**pointer**`:
**Função**: Indica o tipo de dispositivo apontador (como mouse ou toque). `coarse` se refere a dispositivos com toque, onde a precisão é menor.
````jsx
@media (pointer: coarse) {
  button {
    padding: 20px; /* Botões terão 20px de padding para dispositivos de toque (como smartphones) */
  }
}
```
````