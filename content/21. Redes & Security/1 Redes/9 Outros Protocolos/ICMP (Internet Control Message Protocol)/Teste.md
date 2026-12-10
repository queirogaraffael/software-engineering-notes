**TESTE: ICMP (INTERNET CONTROL MESSAGE PROTOCOL)**
1. O protocolo ICMP (Internet Control Message Protocol) permite a troca de informações de erro e controle entre as máquinas da rede. Ele trabalha na camada:
    
	a) Aplicação
    
	b) Transporte
    
	c) Rede
    
	d) Interface com a rede
    
	e) Sessão
    
2. Sobre o protocolo ICMP, é correto afirmar:
    
	a) Traduz endereços IP em endereços MAC.
    
	b) Roteia pacotes de uma máquina para outra.
    
	c) Realiza transporte de dados não confiáveis e orientados à conexão
    
	d) Troca mensagens de erro e informações de controle acerca das condições da rede.
    
	e) Controle de fluxo e correção de erros
    
3. As mensagens ICMP são encapsuladas em:
    
	a) um datagrama UDP
    
	b) um segmento TCP
    
	c) um datagrama IP
    
	d) um quadro Ethernet
    
	e) uma estrutura própria
    
4. Em mensagens de erro, o ICMP:
    
	a) Inclui pelo menos os oito primeiros bytes da área de dados do datagrama original
    
	b) Inclui sempre a área de dados completa do datagrama original
    
	c) Nunca inclui informações da área de dados do datagrama original
    
	d) Força o reenvio do datagrama original
    
	e) Inclui o datagrama original completo em sua área de dados
    
5. Qual é o motivo pelo qual as mensagens de erro ICMP incluem o início da área de dados do datagrama original?
    
	a) Para a camada de rede da origem poder reenviar o datagrama que apresentou problemas
    
	b) Para a origem saber as portas envolvidas e reportar o erro à aplicação correta
    
	c) Para a camada de transporte da origem poder reenviar o segmento TCP que apresentou problemas
    
	d) Para a camada de transporta da origem poder reenviar o datagrama UDP que apresentou problemas
    
	e) Por motivos históricos de compatibilidade
    
6. No ICMPv4, quando o campo TTL do datagrama IPv4 é zerado, o roteador gera uma mensagem chamada:
    
	a) Problema nos parâmetros
    
	b) Destino inalcançável
    
	c) Resposta de eco
    
	d) Tempo de vida excedido
    
	e) Resposta de eco
    
7. No IPv6, se um datagrama for maior que o MTU da rede, o roteador enviará a seguinte mensagem ICMP de volta à origem:
    
	a) Destino inalcançável
    
	b) Pacote muito grande
    
	c) Tempo excedido
    
	d) Problema nos parâmetros
    
	e) Redirecionamento
    
8. O comando Ping se baseia em mensagens ICMP chamadas:
    
	a) Eco
    
	b) Tempo de vida excedido
    
	c) Destino inalcançável
    
	d) Ping-pong
    
	e) Redirecionamento
    
9. Por que o comando tracert/traceroute usa mensagens ICMP em vez de usar o recurso de gravação de rota do IPv4?
    
	a) Porque este recurso do IPv4 não é compatível com todos os sistemas operacionais.
    
	b) Porque o datagrama IP ficaria muito grande, congestionando a rede.
    
	c) Porque o uso deste recurso é muito complexo, e o ICMP oferece o mesmo recurso de forma mais simples.
    
	d) Na verdade, ambos podem ser usados indistintamente. Vai depender do sistema operacional utilizar um método ou o outro.
    
	e) Porque o campo "Opções" do IPv4 é muito curto.
    
10. O comando tracert/traceroute utiliza as seguintes mensagens ICMP para montar a rota entre a origem e o destino:
    
	a) eco + tempo de vida excedido
    
	b) Gravação de rota + tempo de vida excedido
    
	c) Pedido de gravação de rota + resposta de gravação de rota
    
	d) Solicitação de horário + resposta à solicitação de horário
    
	e) Solicitação de roteador + anúncio de roteador