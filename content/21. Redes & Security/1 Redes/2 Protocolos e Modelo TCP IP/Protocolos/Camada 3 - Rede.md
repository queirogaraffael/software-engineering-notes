A Camada de Rede é responsável pelo endereçamento lógico e pelo roteamento dos dados, permitindo que pacotes de dados atravessem diferentes redes para chegar ao seu destino final.
É importante notar que IP e endereço IP não são a mesma coisa. IP é o protocolo, enquanto Endereço IP é o endereço lógico.
## Endereçamento Lógico vs. Físico
|   |   |   |
|---|---|---|
|Característica|Endereço Lógico (Camada 3)|Endereço Físico (Camada 2)|
|**Exemplo**|Endereço IP|Endereço MAC*|
|**Tipo**|Endereço de software|Endereço de hardware|
|**Alcance**|Atravessa redes diferentes|Usado apenas em uma mesma rede|
- Nas arquiteturas Ethernet e Wi-Fi; em outras arquiteturas o nome pode ser outro.
## Datagrama IP
A PDU (Unidade de Dados de Protocolo) da camada 3 é o **Datagrama IP**.
Suas principais características são:
- **Sem conexão**.
- **Não confiável**.
A confirmação de recebimento e a integridade dos dados são tarefas delegadas à camada de transporte (TCP) ou à própria aplicação (se usar UDP).
### Soma de Verificação (Checksum)
Para otimizar o processamento, a verificação de integridade na camada de rede é limitada:
- O IPv4 faz soma de verificação (checksum) apenas do cabeçalho.
- O IPv6 não implementa soma de verificação.
Isto é feito para que os roteadores do meio do caminho não percam muito tempo analisando os datagramas.
## Protocolos da Camada de Rede
Os principais protocolos que operam nesta camada são IPv4, IPv6, IPsec e ICMP.
- **IP (Internet Protocol)**: É o protocolo de comunicação entre redes.
- **ICMP (Internet Control Message Protocol)**: É um protocolo para troca de informações de estado e controle entre máquinas e roteadores.
- **IPsec**: É um protocolo de segurança utilizado por aplicações como VPN.
## Equipamentos
Os equipamentos que operam primariamente na camada 3 são os **Roteadores** e os **switches L3**.