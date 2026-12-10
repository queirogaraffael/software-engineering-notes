## Rede
- A **rede** é o conjunto de **endereços IP** que identificam um grupo de dispositivos conectados.
- É definida pelo **endereço de rede** (network address) + **máscara de rede** (subnet mask).
- O endereço de rede **não pode ser atribuído a um dispositivo**, pois serve para identificar o bloco da rede.
### Exemplo:
- Rede: `192.168.1.0/24`
- Intervalo de endereços: `192.168.1.0` até `192.168.1.255`
- Endereço de rede: `192.168.1.0`
- Endereço de broadcast: `192.168.1.255`
Todos os dispositivos dentro desse intervalo pertencem à mesma rede.
---
## Host
- O **host** é cada **dispositivo** dentro de uma rede (computador, celular, servidor, impressora, etc.).
- Cada host recebe um **endereço IP único** dentro do intervalo disponível.
- O endereço de host identifica especificamente o dispositivo dentro da rede.
### Exemplo dentro da rede `192.168.1.0/24`:
- Host 1: `192.168.1.10`
- Host 2: `192.168.1.20`
- Host 3: `192.168.1.50`
Importante: dentro de cada rede existem **dois endereços reservados** que não podem ser atribuídos a hosts:
- Endereço de rede (`192.168.1.0`)
- Endereço de broadcast (`192.168.1.255`)
---
## Diferença principal
- **Rede** = conjunto de endereços (identifica o "bloco").
- **Host** = cada membro (dispositivo/endereço individual) dentro desse bloco.
---
## Máscara de Rede (CIDR)
- O `/24` indica a **máscara de rede** no formato CIDR.
- Significa que **24 bits são usados para identificar a parte da rede** e **8 bits para os hosts**.
- Máscara equivalente: `255.255.255.0`
### Exemplo com `/24`:
- Total de endereços: 256 (de `192.168.1.0` até `192.168.1.255`)
- Endereços de host utilizáveis: 254 (excluindo rede e broadcast)
---
## Resumindo
- **Rede**: identifica o grupo de endereços.
- **Host**: identifica cada dispositivo dentro da rede.
- **Máscara (/xx)**: define quantos bits são reservados para a rede e quantos para os hosts.