Existem duas abordagens principais para a transmissão de dados: **Transmissão em Série** e **Transmissão em Paralelo**.
### Transmissão em Série
- **Utiliza um único canal:** Os dados são transmitidos um a um neste canal.
- **Corresponde a um único fio (na prática são usados dois) ou a um único canal de radiofrequência.**
- **É o método de transmissão padrão utilizado em redes (tanto com fio quanto sem fio).**
**Diagrama de Transmissão em Série:**
![[1. Engenharia de Software/attachments/11a74486-9129-4702-bf4b-b4e610e75317/Attachments/image.png|image.png]]
### Transmissão em Paralelo
- **Utiliza mais de um canal para transmitir dados ao mesmo tempo.**
- **O cabo tem mais fios, logo é mais rígido, mais caro e possui maior problema de interferência eletromagnética.**
**Diagrama de Transmissão em Paralelo:**
![[1. Engenharia de Software/attachments/b5cc3434-a3fb-4510-9a16-9ab03a0c2743/Attachments/image.png|image.png]]
### Mitos e Verdades sobre a Velocidade
- **Mito:** Transmissão paralela é sempre mais rápida do que transmissão em série.
- **Verdade:** Transmissão paralela pode ou não ser mais rápida do que transmissão em série; tudo dependerá da taxa de transferência.
### Técnicas que Permitem o Paralelismo em Redes
Mesmo que a transmissão em série seja o método padrão, diversas técnicas são empregadas em redes para alcançar o paralelismo e aumentar a eficiência:
- **Técnicas de multiplexação:** Permitem o paralelismo em transmissões de rede, combinando múltiplos sinais em um único canal para transmissão.
- **Redes Wi-Fi podem utilizar mais de uma antena para transmitir dados em paralelo (técnica denominada MIMO - Multiple-Input Multiple-Output).**
- **Redes Wi-Fi e de celular podem dividir a faixa de frequência em subcanais para transmitir dados em paralelo.**
- **Redes Gigabit Ethernet utilizam quatro pares de fios para transmitir dados em paralelo.**