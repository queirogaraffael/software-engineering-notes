Em redes de computadores, o modo de transmissão refere-se à direção do fluxo de dados entre dois dispositivos. Existem três modos principais: Simplex, Half-duplex e Full-duplex.
### 1. Simplex (SX)
![[1. Engenharia de Software/attachments/527bfb23-c3c3-46ae-a35c-f96d505a89f4/Attachments/Screenshot_2025-06-02_075457.png]]
O modo Simplex é o mais simples dos modos de transmissão. Nele, a comunicação ocorre em **apenas uma direção**. Um dispositivo é estritamente um transmissor (Tx) e o outro é estritamente um receptor (Rx).
- **Características:**
	- Fluxo de dados unidirecional.
	- Não há como o receptor enviar uma resposta ao transmissor.
- **Exemplos práticos:**
	- Transmissões de rádio e televisão (você recebe o sinal, mas não pode enviar de volta pela mesma via).
	- Teclado para computador (o teclado envia dados para o computador, mas o computador não envia dados de volta para o teclado diretamente para "responder").
	- Monitores antigos (apenas recebiam o sinal de vídeo do computador).
### 2. Half-duplex (HDX)
![[1. Engenharia de Software/attachments/eaddb2a2-8ff7-411c-bfb3-b3057e156c06/Attachments/Screenshot_2025-06-02_075505.png]]
![[1. Engenharia de Software/attachments/eb9f8d57-96a8-4568-9ed4-42785a255c73/Attachments/Screenshot_2025-06-02_075550.png]]
No modo Half-duplex, a comunicação pode ocorrer em **ambas as direções**, mas **não simultaneamente**. Os dispositivos se revezam para transmitir e receber dados. Quando um dispositivo está transmitindo, o outro deve estar recebendo, e vice-versa.
- **Características:**
	- Fluxo de dados bidirecional, mas alternado.
	- A transmissão e a recepção não podem acontecer ao mesmo tempo.
	- É necessário um mecanismo para determinar qual dispositivo transmite em determinado momento (por exemplo, "over and out" em rádios).
- **Exemplos práticos:**
	- **Walkie-talkie:** O exemplo clássico de Half-duplex. Você fala, solta o botão e só então a outra pessoa pode falar.
	- **Cabo coaxial:** Historicamente, algumas redes que usavam cabo coaxial operavam em Half-duplex, especialmente em configurações de barramento.
	- **Par trançado até 100 Mbit/s (Fast Ethernet):** Embora o Fast Ethernet possa operar em Full-duplex, em sua implementação inicial ou em certas configurações, ele pode operar em Half-duplex, onde as colisões de dados são um problema a ser gerenciado.
	- **Fibra óptica com apenas uma fibra (antigamente):** Algumas implementações antigas de fibra óptica usavam apenas uma fibra e operavam em Half-duplex, exigindo que a transmissão e a recepção se alternassem.
	- **Redes Wi-Fi (Wi-Fi 802.11):** As redes Wi-Fi operam em Half-duplex. Isso ocorre porque o mesmo canal sem fio é usado para transmissão e recepção, e um dispositivo não pode transmitir e receber ao mesmo tempo no mesmo canal sem interferir em si mesmo.
### 3. Full-duplex (FDX)
O modo Full-duplex permite que a comunicação ocorra em **ambas as direções simultaneamente**. Ambos os dispositivos podem transmitir e receber dados ao mesmo tempo, sem a necessidade de alternar.
- **Características:**
	- Fluxo de dados bidirecional e simultâneo.
	- Aumenta a eficiência e o desempenho da comunicação, pois não há tempo de espera entre as transmissões.
	- Geralmente requer dois caminhos de comunicação separados (um para transmissão e outro para recepção) ou uma tecnologia que permita a transmissão e recepção simultâneas no mesmo meio (como multiplexação).
- **Exemplos práticos:**
	- **Telefonia celular e fixa:** Você pode falar e ouvir a pessoa do outro lado da linha ao mesmo tempo.
	- **Cabo de rede Ethernet (moderno, 100 Mbps e Gigabits):** A maioria das redes Ethernet modernas (Fast Ethernet, Gigabit Ethernet e superior) opera em Full-duplex, utilizando pares de fios separados para transmissão e recepção.
	- **Fibras ópticas com duas fibras:** A implementação mais comum de fibra óptica usa duas fibras, uma para transmitir e outra para receber, permitindo comunicação Full-duplex.
	- **Conversas face a face:** Uma conversa normal entre duas pessoas é um bom exemplo de comunicação Full-duplex, onde ambos podem falar e ouvir ao mesmo tempo.
### Tabela Comparativa
|   |   |   |   |
|---|---|---|---|
|**Característica**|**Simplex**|**Half-duplex**|**Full-duplex**|
|Direção|Unidirecional|Bidirecional (alternado)|Bidirecional (simultâneo)|
|Fluxo|Um lado Tx, um lado Rx|Tx/Rx alternado|Tx/Rx simultâneo|
|Eficiência|Baixa|Média|Alta|
|Complexidade|Baixa|Média|Alta|
|Exemplos|Rádio, TV, teclado|Walkie-talkie, Wi-Fi|Telefone, Ethernet|