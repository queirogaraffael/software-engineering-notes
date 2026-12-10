# Unidades de Grandeza em Computação
Na computação, usamos diferentes sistemas de medidas para descrever a quantidade de dados, e é essencial entender a diferença entre eles. Os dois principais sistemas são o **decimal (SI)** e o **binário (IEC)**.
---
## Sistema Decimal (SI)
O sistema decimal usa múltiplos de 10, seguindo o Sistema Internacional de Unidades (SI). Ele é normalmente utilizado por fabricantes de dispositivos de armazenamento (como discos rígidos, SSDs e pendrives).
|   |   |   |
|---|---|---|
|Unidade|Abreviação|Valor em bytes|
|1 kilobyte|1 kB|1.000 bytes (10³)|
|1 megabyte|1 MB|1.000.000 bytes (10⁶)|
|1 gigabyte|1 GB|1.000.000.000 bytes (10⁹)|
|1 terabyte|1 TB|1.000.000.000.000 bytes (10¹²)|
|1 petabyte|1 PB|1.000.000.000.000.000 bytes (10¹⁵)|
---
## Sistema Binário (IEC)
O sistema binário é baseado em potências de 2 e é mais fiel à arquitetura dos computadores. É usado para descrever tamanhos de memória (RAM, por exemplo) e em muitos sistemas operacionais para exibir armazenamento real.
|   |   |   |
|---|---|---|
|Unidade|Abreviação|Valor em bytes|
|1 kibibyte|1 KiB|1.024 bytes (2¹⁰)|
|1 mebibyte|1 MiB|1.048.576 bytes (2²⁰)|
|1 gibibyte|1 GiB|1.073.741.824 bytes (2³⁰)|
|1 tebibyte|1 TiB|1.099.511.627.776 bytes (2⁴⁰)|
---
## Diferença Prática
A principal diferença entre os dois sistemas é a **base numérica**:
- **Decimal (SI)**: base 10 (1 kB = 1.000 bytes)
- **Binário (IEC)**: base 2 (1 KiB = 1.024 bytes)
Por isso, um disco rígido anunciado como “1 TB” (1.000.000.000.000 bytes) aparece como “931 GiB” em um sistema operacional que usa base binária. Isso acontece porque o sistema binário (2¹⁰ = 1.024) “cresce” mais rápido que o decimal (10³ = 1.000).
---
## Exemplo de Conversão
1 GB (decimal) = 1.000.000.000 bytes
1 GiB (binário) = 1.073.741.824 bytes
Para converter entre eles:
- **De GB (decimal) para GiB (binário)**:
    
	1 GB ÷ 1.073741824 ≈ 0,93 GiB
    
- **De GiB (binário) para GB (decimal)**:
    
	1 GiB × 1.073741824 ≈ 1,07 GB
    
---
## Conclusão
- **SI (decimal)**: Base 10, usado em marketing e especificações de dispositivos.
- **IEC (binário)**: Base 2, usado por sistemas operacionais e cálculos internos.
Saber essa diferença evita confusões ao verificar a capacidade real de armazenamento ou memória de um dispositivo.
Se quiser, posso gerar um arquivo em formato `.md`, `.txt` ou `.pdf` com esse conteúdo. É só avisar!