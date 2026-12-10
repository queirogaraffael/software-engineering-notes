O **DHCP (Dynamic Host Control Protocol)** é um protocolo essencial que opera na **camada de Aplicação** do modelo OSI. Sua função principal é automatizar a configuração de rede de dispositivos, eliminando a necessidade de atribuição manual de endereços.
---
## Parâmetros de Configuração
Para que um dispositivo se comunique em uma rede IP, o DHCP fornece automaticamente os seguintes parâmetros vitais:
- **Endereço IP:** A identidade única da máquina na rede.
- **Servidor DNS:** Para resolução de nomes de domínio.
- **Máscara de Rede:** Define o tamanho da sub-rede.
- **Gateway Padrão:** O caminho para sair da rede local para a Internet.
---
## O Processo de Atribuição (DORA)
O cliente e o servidor trocam quatro mensagens principais para estabelecer a configuração. Como o cliente inicialmente não conhece a rede, ele utiliza o endereço de **broadcast 255.255.255.255**.
1. **DHCPDISCOVERY (Broadcast):** O cliente procura por servidores DHCP disponíveis na rede.
2. **DHCPOFFER:** O servidor oferece um endereço IP disponível ao cliente.
3. **DHCPREQUEST (Broadcast):** O cliente solicita formalmente o endereço oferecido.
4. **DHCPACK:** O servidor confirma a atribuição e envia os parâmetros finais.
---
## Modos de Configuração
O DHCPv4 oferece três métodos principais para gerenciar os endereços:
- **Manual:** O administrador reserva um IP específico para um endereço físico (MAC) específico.
- **Dinâmico:** O IP é "alugado" por um tempo determinado. Após o prazo, o IP volta para o pool.
- **Automático:** O servidor atribui um IP permanente ao cliente na primeira conexão.
---
## Estrutura da Mensagem DHCPv4
A mensagem DHCP possui campos específicos para transportar os dados de negociação entre cliente e servidor.
|   |   |   |
|---|---|---|
|**Campo**|**Tamanho**|**Descrição**|
|**Código**|1 Byte|1 para Cliente > Servidor; 2 para Servidor > Cliente.|
|**Arquitetura**|1 Byte|Tipo de hardware.|
|**Tamanho End. Físico**|1 Byte|Tamanho do endereço MAC.|
|**Número de Saltos**|1 Byte|Usado por agentes de retransmissão (Relay).|
|**ID da Transação**|4 Bytes|Número aleatório para identificar a conversa.|
|**Segundos / Flags**|2 Bytes cada|Tempo decorrido e indicadores de broadcast.|
|**Endereço IP Cliente**|4 Bytes|IP atual do cliente (se houver).|
|**Seu Endereço IP**|4 Bytes|O IP que o servidor está oferecendo.|
|**Endereço IP Servidor**|4 Bytes|Endereço do servidor DHCP.|
|**Endereço IP Gateway**|4 Bytes|Endereço do agente de relay (se houver).|
|**Endereço Físico**|16 Bytes|Endereço MAC da placa de rede do cliente.|
### O Campo "Opções"
Este campo é variável e permite estender as funcionalidades do protocolo.
- **Biscoito Mágico (Magic Cookie):** O valor `63825363h` introduz a seção de opções, indicando que o restante do campo deve ser interpretado como opções DHCP.
- **Formato TLV:** As opções seguem o padrão **Código (Type)**, **Tamanho (Length)** e **Conteúdo (Value)**.
---
## Faixas Reservadas (Revisão)
Para configuração de servidores DHCP em redes locais, utilize sempre as faixas de **endereçamento privado** (RFC 1918):
- `10.0.0.0/8`
- `172.16.0.0/12`
- `192.168.0.0/16`