- 2. A propriedade `order` em flex define... (1 Ponto) 1
	- a) a sequência de exibição dos itens 2
	- b) a altura mínima 3
	- c) a proporção de crescimento 4
	- d) o alinhamento vertical 5
	- e) o tipo de container 6
	- **Resposta correta:** a sequência de exibição dos itens 7
- 2. `position: sticky` requer... (2 Pontos) 8
	- a) `z-index 999` 9
	- b) `display flex` 10
	- c) um `top`/`bottom` e container com scroll 11
	- d) `overflow hidden` no body 12
	- e) `position relative` no body 13
	- **Resposta correta:** um `top`/`bottom` e container com scroll 14
- 3. O que caracteriza escalonamento vertical? (1 Ponto)15
	- a) Comprar mais computadores 16
	- b) Aumentar CPU/RAM da máquina 17
	- c) compartilhar recursos 18
	- d) Cache distribuído 19
	- e) Particionar por hash 20
	- **Resposta correta:** Aumentar CPU/RAM da máquina 21
- 3. No React, qual Hook é ideal para efeitos colaterais como chamadas de API? (1 Ponto)22
	- a) `useCallback` 23
	- b) `useMemo` 24
	- c) `useEffect` 25
	- **Resposta correta:** `useEffect` 26
- 4. `position: fixed` referencia o que do elemento atual? (1 Ponto)27
	- a) o ancestral posicionado 28
	- b) o body 29
	- c) a section pai 30
	- d) o elemento relativo 31
	- e) a `viewport` 32
	- **Resposta correta:** a `viewport` 33
        
- 4. Uma div deve grudar no canto superior direito de um card (`position: relative`). Qual configuração na div é correta? (1 Ponto)34
	- a) `position: static` 35
	- b) `position: absolute; right: 0; top: 0` 36
	- c) `position: fixed; right: 0` 37
	- d) `position: sticky` 38
	- e) `position: inherit` 39
	- **Resposta correta:** `position: absolute; right: 0; top: 0` 40
        
---
### **Página 2**
- 5. `ReactDOM.flushSync` é usado para... (1 Ponto) 41
	- a) desfazer updates 42
	- b) forçar atualização síncrona do DOM 43
	- c) adiar re-render 44
	- d) renderizar lazy 45
	- e) otimizar suspense 46
	- **Resposta correta:** forçar atualização síncrona do DOM 47
        
- 5. Em um grid de produtos, ao reduzir a tela, os itens devem quebrar linha. Qual propriedade Flex permite isso? (2 Pontos)48
	- a) `flex-direction: column` 49
	- b) `flex-grow: 1` 50
	- c) `flex-wrap: wrap` 51
	- d) `align-content: stretch` 52
	- e) `display: flex` 53
	- **Resposta correta:** `flex-wrap: wrap` 54
        
- 6. Em React, qual Hook armazena estado interno? (1 Ponto)55
	- a) `useMemo` 56
	- b) `useCallback` 57
	- c) `useState` 58
	- d) `useRef` 59
	- e) `useLayoutEffect` 60
	- **Resposta correta:** `useState` 61
        
- 6. No React, `await` junto com o `async` serve para... (1 Ponto) 62
	- a) prevenir memory leaks 63
	- b) sincronizar state 64
	- c) otimizar re-renderização 65
	- d) esperar carregamento de dados ou componentes 66
	- e) substituir Context 67
	- **Resposta correta:** esperar carregamento de dados ou componentes 68
        
- 7. `React.Fragment` serve para... (1 Ponto) 69
	- a) renderizar texto puro 70
	- b) substituir Context 71
	- c) adicionar atributos 72
	- d) gerar key automática 73
	- e) agrupar elementos sem criar nós extras no DOM 74
	- **Resposta correta:** agrupar elementos sem criar nós extras no DOM 75
        
- 7. Em React Router, qual Hook permite navegação imperativa? (1 Ponto)76
	- a) `useHistory` 77
	- b) `useNavigation` 78
	- c) `useNavigate` 79
	- d) `useRoute Match` 80
	- **Resposta correta:** `useNavigate` 81
        
- 8. Qual Hook memoriza o resultado de cálculos caros com dependências? (1 Ponto)82
	- a) `useEffect` 83
	- b) `useContext` 84
	- c) `useMemo` 85
	- d) `useReducer` 86
	- e) `useRef` 87
	- **Resposta correta:** `useMemo` 88
        
- 8. O Virtual DOM é... (Questão da imagem 3, opção A selecionada) 89
	- a) uma representação em memória usada pelo React 90
	- b) idêntico ao DOM real 91
	- c) executado no servidor 92
	- d) CSS do React 93
	- **Resposta correta:** uma representação em memória usada pelo React 94
        
- 9. Qual propriedade Flex alinha verticalmente ao centro? (1 Ponto)95
	- a) `justify-content: center` 96
	- b) `align-content: center` 97
	- c) `place-content: center` 98
	- d) `text-align: center` 99
	- e) `align-items: center` 100
	- **Resposta correta:** `align-items: center` 101
        
- 9. Um banner deve se posicionar 20px acima de um card (`position: relative`). Qual referência define o posicionamento absoluto? (2 Pontos)102
	- a) Viewport 103
	- b) Elemento ancestral com `position` que não seja `static` 104
	- c) Irmão anterior 105
	- d) Documento HTML 106
	- e) Elemento anterior 107
	- **Resposta correta:** Elemento ancestral com `position` que não seja `static` 108
        
- 10. Uma div deve grudar no canto superior direito de um card (`position: relative`). Qual configuração é correta? (1 Ponto)109
	- a) `position: absolute; right: 0; top: 0` 110
	- b) `position: static` 111
	- c) `position: fixed; right: 0` 112
	- d) `position: sticky` 113
	- e) `position: inherit` 114
	- **Resposta correta:** `position: absolute; right: 0; top: 0` 115
        
- 10. Um dev quer centralizar horizontalmente cartões em um container flex. Qual propriedade controla o eixo principal? (2 Pontos)116
	- a) `align-items` 117
	- b) `align-content` 118
	- c) `place-items` 119
- d) `justify-content` 120
	- e) `gap` 121
	- **Resposta correta:** `justify-content` 122
        
- 11. O Virtual DOM... (1 Ponto) 123
	- a) renderiza CSS 124
	- b) é o DOM real 125
	- c) executa no backend 126
	- d) é mais leve e rápido que o DOM real 127
	- e) não usa diff 128
	- **Resposta correta:** é mais leve e rápido que o DOM real 129
        
- 11. O que caracteriza escalonamento horizontal? (1 Ponto)130
	- a) Melhorar CPU/RAM de um único servidor 131
	- b) Replicar instâncias em mais nós 132
	- c) Migrar para WebAssembly 133
	- d) Mudar banco 134
	- **Resposta correta:** Replicar instâncias em mais nós 135
        
- 12. V/F: `align-items` em Flexbox alinha no eixo transversal. (1 Ponto)136
	- a) Verdadeiro 137
	- b) Falso 138
	- **Resposta correta:** Verdadeiro 139
        
- 12. Em aplicações web, o DOM é... (1 Ponto) 140
	- a) um banco de dados 141
	- b) um sistema de log 142
	- c) um contexto global React 143
	- d) um compilador de JSX 144
	- e) a árvore de nós que representa o documento HTML 145
	- **Resposta correta:** a árvore de nós que representa o documento HTML 146
        
- 13. V/F: `useRef` pode manter um valor mutável que não dispara re-render ao mudar. (1 Ponto)147
	- a) Verdadeiro 148
	- b) Falso 149
	- **Resposta correta:** Verdadeiro 150
        
- 13. `useId` é usado para... (1 Ponto) 151
	- a) controlar foco 152
	- b) restringir re-render 153
	- c) gerar IDs únicos entre renders 154
	- d) criar componentes 155
	- e) identificar rotas 156
	- **Resposta correta:** gerar IDs únicos entre renders
        
- 14. V/F: `gap` funciona com Flexbox e cria espaçamento entre itens. (1 Ponto)158
	- a) Verdadeiro 159
	- b) Falso 160
	- **Resposta correta:** Verdadeiro 161
        
- 14. Em Flexbox, qual propriedade define espaçamento entre itens? (1 Ponto)162
	- a) `margin` 163
	- b) `padding` 164
	- c) `gap` 165
	- d) `space-between` 166
	- e) `grid-gap` 167
	- **Resposta correta:** `gap` 168
        
- 15. V/F: `position: absolute` não remove o elemento do fluxo normal do documento. (1 Ponto)169
	- a) Verdadeiro 170
	- b) Falso 171
	- **Resposta correta:** Falso 172
        
- 15. Em um grid de produtos, ao reduzir a tela, os itens devem quebrar linha. Qual propriedade Flex permite isso? (1 Ponto)173
	- a) `flex-direction: column` 174
	- b) `flex-wrap: wrap` 175
	- c) `flex-grow: 1` 176
	- d) `align-content: stretch` 177
	- e) `order: 2` 178
	- **Resposta correta:** `flex-wrap: wrap` 179
        
- 16. V/F: `align-items` em Flexbox não alinha no eixo transversal. (1 Ponto)180
	- a) Verdadeiro 181
	- b) Falso 182
	- **Resposta correta:** Falso 183
        
- 16. Escalonar verticalmente recursos de um sistema significa... (1 Ponto) 184
	- a) adicionar instâncias 185
	- b) mover para microsserviços 186
	- c) replicar banco de dados 187
	- d) aumentar capacidade do servidor atual 188
	- e) usar load balancer 189
	- **Resposta correta:** aumentar capacidade do servidor atual 190
        
- 17. Um banner deve se posicionar 20px acima do card. Qual referência define o posicionamento absoluto? (1 Ponto)191
	- a) Elemento ancestral com `position` não-static 192
	- b) Viewport 193
	- c) Irmão anterior 194
	- d) Documento HTML 195
---
### **Página 6**
- e) Elemento anterior 196
	- **Resposta correta:** Elemento ancestral com `position` não-static 197
        
- 18. Um dev quer centralizar horizontalmente cartões em um container flex. Qual propriedade controla o alinhamento horizontal principal? (1 Ponto)198
	- a) `align-items` 199
	- b) `align-content` 200
	- c) `place-items` 201
	- d) `justify-content` 202
	- e) `gap` 203
	- **Resposta correta:** `justify-content` 204
        
- 19. `position: sticky` (é uma propriedade do CSS que faz um elemento se comportar como `position: relative` até atingir uma posição específica na tela durante a rolagem, quando então se torna `position: fixed` apenas na área de rolagem de seu contêiner pai.) requer... (1 Ponto) 205
	- a) `z-index 999` 206
	- b) `display flex` 207
	- c) `overflow hidden` no body 208
	- d) `position relative` no body 209
	- e) um `top`/`bottom` e container com scroll 210
	- **Resposta correta:** um `top`/`bottom` e container com scroll 211
        
- 20. V/F: `position: absolute` não remove o elemento do fluxo normal do documento. (1 Ponto)212
	- a) Verdadeiro 213
	- b) Falso 214
	- **Resposta correta:** Falso 215
        
- 21. Em termos de arquitetura, uma aplicação desktop tradicional difere de uma aplicação web porque: (1 Ponto) 216
	- a) Usa obrigatoriamente HTML e CSS. 217
	- b) Requer um servidor HTTP embutido. 218
	- c) É executada diretamente no sistema operacional do usuário. 219
	- d) Sempre usa JavaScript para interface. 220
	- e) Depende de frameworks como React. 221
	- **Resposta correta:** É executada diretamente no sistema operacional do usuário. 222