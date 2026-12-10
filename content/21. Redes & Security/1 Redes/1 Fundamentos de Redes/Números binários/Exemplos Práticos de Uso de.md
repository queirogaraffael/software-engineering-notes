## Representação de Números com Bits
Quando temos _n_ bits disponíveis, a faixa de números que conseguimos representar em decimal é de 0 a 2n−1.
Exemplo 1:
Com 8 bits disponíveis:
28=256
Faixa: 0 a 255
## Pacotes de Dados e o Tamanho da Área de Dados
![[1. Engenharia de Software/attachments/92a0c350-3111-41c1-b6ec-f246471e7613/Attachments/image.png|image.png]]
Um pacote de dados é geralmente dividido em duas partes principais: o **Cabeçalho** e a **Área de dados**.
O cabeçalho contém campos que fornecem informações sobre o pacote. Um desses campos importantes é o **Tamanho da área de dados**.
### Campo "Tamanho da área de dados"
O número colocado neste campo indica quantos bytes estão sendo transportados na área de dados. Essencialmente, "É o tamanho, em bytes, da área de dados que está sendo transportada."
### Qual é o tamanho máximo da área de dados de um pacote de dados?
O tamanho máximo da área de dados depende do tamanho (em bits) do campo "Tamanho da área de dados".
Exemplo 1:
Se este campo tem 16 bits:
Área de dados: 0 a 216−1=0 a 65.535 bytes
Exemplo 2:
Se este campo tem 13 bits:
Área de dados: 0 a 213−1=0 a 8.191 bytes ≈8 KiB
(até 8 KiB - 1)
---