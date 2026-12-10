O padrão IEEE 802.11, que serve de base para as redes Wi-Fi, define uma série de especificações sobre como a comunicação sem fio deve ocorrer. Um dos aspectos mais importantes para o usuário final é a taxa de transferência de dados, ou seja, a "velocidade" da conexão.
Essa velocidade não é um valor fixo. Ela varia dependendo de vários fatores técnicos, como a largura do canal utilizado, o esquema de modulação e codificação (MCS) e o intervalo de guarda (Guard Interval).
- **Largura do Canal:** Medida em MHz, canais mais largos (como 80 MHz ou 160 MHz) permitem a transmissão de mais dados simultaneamente, resultando em velocidades maiores.
- **Índice MCS (Modulation and Coding Scheme):** Um índice que vai de 0 a 11 e define a complexidade da modulação do sinal. Um índice MCS mais alto resulta em uma taxa de dados maior, mas exige um sinal de melhor qualidade (maior relação sinal-ruído).
- **Intervalo de Guarda (Guard Interval - GI):** Um pequeno intervalo de tempo entre as transmissões para evitar interferência. Um intervalo de guarda menor (ex: 800 ns) permite taxas de transferência ligeiramente maiores do que um intervalo mais longo (ex: 1600 ns).
A tabela a seguir detalha as taxas de transferência de dados (em Mbit/s) para o padrão
**IEEE 802.11ax (Wi-Fi 6)**, considerando diferentes larguras de canal, índices MCS e intervalos de guarda1.
---
**Tabela de Taxas de Transferência (Mbit/s) para o Padrão IEEE 802.11ax** 2
|   |   |   |   |   |
|---|---|---|---|---|
|**Índice MCS**|**Canal de 20 MHz**|**Canal de 40 MHz**|**Canal de 80 MHz**|**Canal de 160 MHz**|
||**GI 1600ns** / **GI 800ns**|**GI 1600ns** / **GI 800ns**|**GI 1600ns** / **GI 800ns**|**GI 1600ns** / **GI 800ns**|
|**0**|8 / 8,6|16 / 17,2|34 / 36,0|68 / 72|
|**1**|16 / 17,2|33 / 34,4|68 / 72,1|136 / 144|
|**2**|24 / 25,8|49 / 51,6|102 / 108,1|204 / 216|
|**3**|33 / 34,4|65 / 68,8|136 / 144,1|272 / 282|
|**4**|49 / 51,6|98 / 103,2|204 / 216,2|408 / 432|
|**5**|65 / 68,8|130 / 137,6|272 / 288,2|544 / 576|
|**6**|73 / 77,4|146 / 154,9|306 / 324,4|613 / 649|
|**7**|81 / 86,0|163 / 172,1|340 / 360,3|681 / 721|
|**8**|98 / 103,2|195 / 206,5|408 / 432,4|817 / 865|
|**9**|108 / 114,7|217 / 229,4|453 / 480,4|907 / 961|
|**10**|122 / 129,0|244 / 258,1|510 / 540,4|1021 / 1081|
|**11**|135 / 143,4|271 / 286,8|567 / 600,5|1134 / 1201|