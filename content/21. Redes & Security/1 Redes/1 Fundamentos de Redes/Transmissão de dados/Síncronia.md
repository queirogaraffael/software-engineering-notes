A síncronia na transmissão de dados refere-se à forma como o receptor e o transmissor se alinham para interpretar os bits transmitidos corretamente. Existem dois métodos principais: **Transmissão Síncrona** e **Transmissão Assíncrona**.
### Transmissão Síncrona
- **Sincronia fora de banda:** Utiliza um canal separado para a transmissão de um sinal de sincronia (clock).
- Neste método, o sinal de clock (pulso de clock) acompanha a transmissão dos dados, garantindo que o receptor saiba exatamente quando cada bit de dado começa e termina.
**Diagrama de Transmissão Síncrona:**
![[1. Engenharia de Software/attachments/82c16573-4062-4277-944c-15ceadf9e617/Attachments/image.png|image.png]]
### Transmissão Assíncrona
- **Sincronia em banda:** Uma informação de sincronia é transmitida junto com os dados no mesmo canal.
- Neste caso, não há um sinal de clock separado. Em vez disso, cada bloco de dados (ou "palavra") é precedido por uma "palavra de sincronismo" que alerta o receptor sobre o início dos dados.
**Estrutura da Transmissão Assíncrona:**
![[1. Engenharia de Software/attachments/c92b2cb7-1cbd-4c18-897e-0ae70dceddad/Attachments/image.png|image.png]]
![[1. Engenharia de Software/attachments/cdd3064a-3b34-4eda-82b2-2c8ef5aa9170/Attachments/image.png|image.png]]
- O nome exato da "palavra de sincronismo" varia de acordo com a tecnologia. Exemplos incluem:
	- **Preâmbulo** (Ethernet)
	- **Start bit** (porta serial RS-232)
	- **Sync** (USB)
### Exemplo: Quadro Ethernet (Transmissão Assíncrona)
Um exemplo prático de transmissão assíncrona é o Quadro Ethernet, onde a sincronização é feita "em banda" através de campos específicos no início do quadro:
[Insert image_3c115b.png here - showing "Quadro Ethernet" with its various parts]
- **Sincronismo:**
	- **Preâmbulo:** 7 bytes (10101010...)
	- **SFD (Start Frame Delimiter):** 1 byte (10101011) - Delimitador de início de quadro.
- **Cabeçalho:** Contém informações como Endereço de Destino, Endereço de Origem e Comprimento.
- **Dados:** A informação útil a ser transmitida.
- **Rodapé:** Inclui o FCS (Frame Check Sequence) para verificação de erros.