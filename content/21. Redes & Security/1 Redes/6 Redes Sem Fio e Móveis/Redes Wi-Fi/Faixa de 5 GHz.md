![[1. Engenharia de Software/attachments/d904d7d1-6b48-42ed-8956-b31d9b48cf8e/Attachments/Screenshot_2025-07-09_111741.png]]
A regulamentação para o uso da faixa de 5 GHz no Brasil foi atualizada recentemente (Ato nº 14.448/2017, atualizado pelo Ato nº 423/2022, da Anatel) para se alinhar ao modelo norte-americano. Por isso, informações em publicações mais antigas podem estar desatualizadas. O conteúdo a seguir baseia-se na regulamentação vigente.
---
### **Bandas U-NII e DFS**
A faixa de 5 GHz é dividida em blocos de frequência chamados U-NII (Unlicensed National Information Infrastructure). Em algumas dessas bandas, é obrigatório o uso do sistema **DFS (Dynamic Frequency Selection)**, que detecta se há um radar utilizando o canal, a fim de evitar interferências.
As bandas disponíveis no Brasil são:
- **U-NII-1 (5.150 MHz a 5.250 MHz):**
	- Canais 32 ao 48 (de 20 MHz).
	- Uso permitido apenas em ambientes internos.
	- DFS é opcional.
- **U-NII-2A (5.250 MHz a 5.350 MHz):**
	- Canais 52 ao 68 (de 20 MHz).
	- Uso permitido apenas em ambientes internos.
	- DFS é obrigatório.
- **U-NII-2C (5.470 MHz a 5.725 MHz):**
	- Canais 96 ao 144 (de 20 MHz).
	- Uso permitido em ambientes internos ou externos.
	- DFS é obrigatório.
- **U-NII-3 (5.725 MHz a 5.850 MHz):**
	- Canais 149 ao 165 (de 20 MHz).
	- Uso permitido em ambientes internos ou externos.
	- DFS não é exigido.
---
### **Capacidade e Largura dos Canais**
A faixa de 5 GHz permite o uso de canais mais largos, o que aumenta a velocidade da rede. A configuração de canais contíguos e sem sobreposição permite:
- **28 canais** de 20 MHz.
- **12 canais** de 40 MHz (disponíveis a partir do Wi-Fi 4).
- **6 canais** de 80 MHz (disponíveis a partir do Wi-Fi 5 Wave 1).
- **2 canais** de 160 MHz (disponíveis a partir do Wi-Fi 5 Wave 2).
	- Também é possível formar um canal de 160 MHz com dois canais não contíguos de 80 MHz, configuração chamada 80+80 MHz.
---
### **Considerações Importantes**
- **Ruído vs. Largura do Canal:** É fundamental lembrar que cada vez que a largura do canal é dobrada, o nível de ruído também dobra. Por exemplo, um canal de 80 MHz tem quatro vezes mais ruído que um de 20 MHz. Dependendo da situação, isso pode fazer com que o aumento da largura do canal não resulte em um aumento real na taxa de transferência.
- **Compatibilidade de Equipamentos:** Devido à recente modificação na regulamentação, equipamentos mais antigos ou desatualizados podem não oferecer suporte a todos os canais disponíveis atualmente.
- **Restrições em Veículos:** Para o uso de pontos de acesso em veículos terrestres, há limites de potência (EIRP) mais baixos em algumas configurações. Em trens, o limite é de 200 mW (23 dBm), enquanto em outros veículos como carros e ônibus, o limite é de 40 mW (16 dBm)28.