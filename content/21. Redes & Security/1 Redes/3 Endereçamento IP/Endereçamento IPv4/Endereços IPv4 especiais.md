Embora o endereçamento IPv4 siga regras gerais de distribuição, existem faixas específicas reservadas para funções vitais na arquitetura de redes. Estes endereços não são roteáveis na internet pública ou possuem propósitos técnicos específicos.
---
## Principais Faixas de Uso Especial
A tabela abaixo resume as faixas reservadas e suas respectivas finalidades conforme os padrões RFC:
|   |   |   |   |   |
|---|---|---|---|---|
|**Faixa (CIDR)**|**Endereço Inicial**|**Endereço Final**|**Uso Principal**|**RFC**|
|**0.0.0.0/8**|0.0.0.0|0.255.255.255|Indica a rede local ou "qualquer rede"|5735|
|**10.0.0.0/8**|10.0.0.0|10.255.255.255|Endereçamento Privado (LAN)|1918|
|**127.0.0.0/8**|127.0.0.0|127.255.255.255|Realimentação (Loopback) - A própria máquina|1700|
|**169.254.0.0/16**|169.254.0.0|169.254.255.255|Zeroconf / APIPA (Configuração Automática)|3927|
|**172.16.0.0/12**|172.16.0.0|172.31.255.255|Endereçamento Privado (LAN)|1918|
|**192.168.0.0/16**|192.168.0.0|192.168.255.255|Endereçamento Privado (LAN)|1918|
|**192.88.99.0/24**|192.88.99.0|192.88.99.255|Conversão de redes IPv6 em IPv4|3068|
|**198.18.0.0/15**|198.18.0.0|198.19.255.255|Equipamentos para teste de rede|2544|
|**224.0.0.0/4**|224.0.0.0|239.255.255.255|Multicast (Antiga Classe D)|3171|
|**240.0.0.0/4**|240.0.0.0|255.255.255.255|Reservado (Antiga Classe E)|1112|
---
## Detalhes Técnicos Importantes
### 1. Endereçamento Privado (RFC 1918)
Estas faixas são destinadas exclusivamente a redes locais. Elas não podem ser roteadas diretamente para a internet, sendo necessário o uso de **NAT (Network Address Translation)** para que os dispositivos acessem a rede externa.
- **Classe A Privada:** 10.0.0.0/8
- **Classe B Privada:** 172.16.0.0/12
- **Classe C Privada:** 192.168.0.0/16
### 2. Loopback (127.0.0.1)
O endereço de loopback é usado para que o computador se comunique consigo mesmo. É essencial para testar se a pilha de protocolos TCP/IP está instalada e funcionando corretamente sem depender de hardware de rede físico.
### 3. APIPA (169.254.x.x)
Quando um dispositivo está configurado para obter um IP automaticamente (via DHCP), mas não encontra um servidor disponível, o sistema operacional atribui um endereço desta faixa para permitir a comunicação básica entre máquinas no mesmo segmento físico.
### 4. Documentação e Exemplos
Existem faixas específicas reservadas apenas para fins de documentação (como em livros ou tutoriais) para evitar conflitos com redes reais:
- `192.0.2.0/24`
- `198.51.100.0/24`
- `203.0.113.0/24`
---
## Dica de Estudo
Sempre que encontrar um IP começando com **192.168**, você saberá imediatamente que está lidando com uma rede doméstica ou de pequena empresa. Se o IP for **127.0.0.1**, você está acessando o seu próprio servidor local.