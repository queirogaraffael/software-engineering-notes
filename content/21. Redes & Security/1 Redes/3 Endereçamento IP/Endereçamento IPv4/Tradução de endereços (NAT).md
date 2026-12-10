O **NAT (Network Address Translation)** é uma tecnologia que permite que uma rede inteira use apenas um endereço IP público para se conectar à Internet. Ele atua como um intermediário, traduzindo endereços privados em públicos e vice-versa.
---
## O que é o NAT?
O NAT funciona substituindo o endereço IP privado pelo endereço IP público no campo **"Endereço IP de origem"** de um datagrama quando um dispositivo da rede interna envia dados para a Internet.
### Observações Importantes
- **Segurança:** Este sistema protege as máquinas da rede interna, pois elas não ficam "visíveis" na Internet.
- **Iniciativa:** A tradução de endereços é sempre iniciada pelas máquinas da rede interna.
- **Controle:** Tornar uma máquina diretamente visível sem NAT pode diminuir drasticamente a segurança da rede.
---
## Tipos de NAT e Funcionamento
A tradução pode ocorrer de diferentes formas, dependendo de como os IPs são mapeados:
### 1. NAT Estático
Força a conversão de um endereço IP privado **sempre no mesmo** endereço IP público. É ideal para servidores internos que precisam ser acessados de fora.
### 2. NAT Dinâmico
Realiza o mapeamento de endereços IPs privados para endereços IPs públicos de forma automática, escolhendo um endereço público disponível dentro de um sistema dinâmico.
### 3. NAT Overload / PAT (Port Address Translation)
É a forma mais comum de NAT, permitindo que vários dispositivos usem o mesmo IP público ao mesmo tempo.
- **Mecanismo:** Diferencia cada conexão através dos campos **"Porta de origem"** e **"Porta de destino"** encontrados no cabeçalho do Segmento TCP ou Datagrama UDP (Camada de Transporte).
---
## CGNAT (Carrier-Grade NAT)
Devido ao esgotamento do IPv4, os provedores de internet (ISPs) implementam o **CGNAT**, uma camada de NAT extra que ocorre dentro da infraestrutura do próprio provedor.
### Efeitos Práticos do CGNAT
1. **IP Privado no Roteador:** O cliente recebe um endereço IPv4 privado (como na faixa `10.0.0.0/8`) em vez de um IP público real em seu roteador.
2. **IP Compartilhado:** O endereço público usado para sair para a internet será compartilhado com muitos outros clientes e variará com frequência.
3. **Limitação de Aplicações:** Pode afetar o funcionamento de jogos online, servidores domésticos e sistemas de câmeras que exigem abertura de portas.
4. **Quebra do Ponto-a-Ponto:** Fere o princípio de conexão direta da internet, onde origem e destino deveriam usar IPs públicos exclusivos.
---
## Tabela de Endereços Privados (RFC 1918)
Estes são os endereços usados internamente que o NAT converte para o mundo externo:
|   |   |   |   |
|---|---|---|---|
|**Faixa (CIDR)**|**Endereço Inicial**|**Endereço Final**|**RFC**|
|**10.0.0.0/8**|10.0.0.0|10.255.255.255|1918|
|**172.16.0.0/12**|172.16.0.0|172.31.255.255|1918|
|**192.168.0.0/16**|192.168.0.0|192.168.255.255|1918|
---
## A Solução Definitiva
Embora o NAT e o CGNAT prolonguem a vida do IPv4, a solução real para a falta de endereços é o uso do **IPv6**, que não apresenta problemas de escassez e elimina a necessidade dessas traduções complexas.