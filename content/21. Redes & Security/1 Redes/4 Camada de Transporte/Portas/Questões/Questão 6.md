**Questão 6)** Considere uma rede local atrás de um roteador NAT. O roteador foi configurado com duas interfaces de rede cujos endereços IP são 148.164.29.7 (lado WAN) e 10.0.0.1 (lado LAN). A rede local possui quatro hosts com os seguintes endereços IP 10.0.0.2, 10.0.0.3 10.0.0.4 e 10.0.0.5. Suponha que um usuário usando o host 10.0.0.3 requisite uma página Web (porta 80) de um servidor cujo endereço IP é 128.119.40.6. Após escolher randomicamente o número de porta 5010, o host 10.0.0.3 envia o datagrama com seu endereço IP para a LAN. O roteador NAT, após receber esse datagrama, altera o endereço IP fonte para o seu endereço WAN e muda o número da porta para 3427, envia o datagrama alterado para a WAN e insere a seguinte linha na tabela de tradução NAT:
a) lado WAN: 128.119.40.6, 80 e lado LAN: 10.0.0.1, 3427;
b) lado WAN: 148.164.29.7, 80 e lado LAN: 10.0.0.1, 3427;
c) lado WAN: 128.119.40.6, 3027 e lado LAN: 10.0.0.3, 5010;
d) lado WAN: 128.119.40.6, 80 e lado LAN: 10.0.0.1, 5010;
e) lado WAN: 148.164.29.7, 3427 e lado LAN: 10.0.0.3, 5010.
  
R: e
  
A tabela NAT **não descreve o pacote**, ela descreve o **mapeamento**. → _Quando um pacote voltar da Internet, para qual host interno eu entrego?_