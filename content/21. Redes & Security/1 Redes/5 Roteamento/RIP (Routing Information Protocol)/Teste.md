**TESTE: RIP (ROUTING INFORMATION PROTOCOL)**
1. O RIP é um protocolo de roteamento _______________, baseado em _______________.
    
	a) externo / estado do link
    
	b) externo / distância
    
	c) interno / estado do link
    
	d) interno / distância
    
	e) interno / desempenho
    
2. O RIPv1 não é mais utilizado porque:
    
	a) Não suportava máscara de rede
    
	b) Não trazia um mecanismo de autenticação
    
	c) Utilizava mensagens de broadcast
    
	d) Todas as respostas acima estão corretas
    
3. Mensagens RIP são encapsuladas em:
    
	a) Datagramas IP
    
	b) Datagramas UDP
    
	c) Segmentos TCP
    
	d) Quadros Ethernet
    
	e) Uma estrutura própria
    
4. Mensagens RIPv2 são enviadas:
    
	a) Em multicast, para os roteadores
    
	b) Em broadcast, para todas as máquinas da rede
    
	c) Em unicast, apenas para o roteador de destino
    
	d) Em anycast, para o roteador de borda mais próximo
    
	e) Em multicast, para todas as máquinas da rede
    
5. Por padrão, o envio de atualizações das tabelas de roteamento é feito através de mensagens de _______________ a cada _______________ segundos.
    
	a) pedido RIP / 30
    
	b) pedido RIP / 60
    
	c) atualização RIP / 30
    
	d) resposta RIP / 30
    
	e) resposta RIP / 60
    
6. Por padrão, utilizando o RIP, quanto tempo um roteador precisa esperar sem receber uma resposta RIP de outro roteador para considerar este como inválido?
    
	a) 30 segundos
    
	b) 60 segundos
    
	c) 90 segundos
    
	d) 120 segundos
    
	e) 180 segundos
    
7. Por padrão, utilizando o RIP, quanto tempo um roteador precisa esperar para remover de sua tabela de roteamento um roteador que ele acabou de marcar como inválido?
    
	a) 30 segundos
    
	b) 60 segundos
    
	c) 90 segundos
    
	d) 120 segundos
    
	e) 180 segundos
    
8. O que é o período de hold-down?
    
	a) É quando o roteador não aceita nenhuma atualização de qualquer roteador da rede.
    
	b) É quando o roteador não aceita nenhuma atualização de um roteador marcado como inacessível.
    
	c) É quando o roteador está reiniciando e, com isto, inoperante.
    
	d) É quando o roteador está atualizando a sua tabela de roteamento.
    
	e) É quando o roteador está enviando a sua tabela de roteamento a outros roteadores.
    
9. O RIP apresenta um problema chamado de convergência lenta, onde os roteadores da rede demoram a aprender que um roteador está inoperante. Uma solução para este problema chama-se:
    
	a) Pílula do segundo seguinte
    
	b) Pílula de envenenamento
    
	c) Envenenamento de rota
    
	d) Temporizador de hold-down
    
	e) Bit de urgência (URG)
    
10. O RIP apresenta um problema de loop quando uma rota via roteador A está inoperante e o roteador B envia uma atualização sobre esta rota ao roteador A antes de este roteador ter tido a oportunidade de atualizar o roteador B sobre a inacessibilidade da rota. Uma solução para este problema é chamada:
    
	a) Horizonte partido
    
	b) Pílula do segundo seguinte
    
	c) Pílula de envenenamento
    
	d) Contador de lock-down
    
	e) Bit de urgência (URG)