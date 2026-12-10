**TESTE: TCP (TRANSMISSION CONTROL PROTOCOL)**
1. Para estabelecer uma conexão TCP, o cliente realiza um handshake de três vias com o servidor, com a troca de três mensagens, na seguinte ordem:
    
	a) ACK-SYN, FIN, SYN
    
	b) SYN-ACK, ACK, SYN
    
	c) FIN, SYN, ACK
    
	d) SYN, SYN-ACK, ACK
    
2. Sobre o protocolo TCP podemos afirmar:
    
	a) É um protocolo não orientado à conexão da camada de transporte
    
	b) É um protocolo orientado à conexão da camada de aplicação
    
	c) É um protocolo não orientado à conexão da camada de aplicação
    
	d) É um protocolo orientado à conexão da camada de transporte
    
3. Sobre o mecanismo de controle de sequência utilizado pelo protocolo TCP, é correto afirmar:
    
	a) O número de sequência inicia sempre em 0 e é sequencial
    
	b) O número de sequência inicia sempre em 0 e não é sequencial
    
	c) O número de sequência não inicia sempre em 0 e é sequencial
    
	d) O número de sequência não inicia sempre em 0 e não é sequencial
    
4. A unidade de dados transmitida pelo protocolo TCP é chamada:
    
	a) Datagrama
    
	b) Pacote
    
	c) Quadro
    
	d) Segmento
    
5. Imagine a situação onde a máquina A envia um segmento com quatro bytes para a máquina B com número de sequência 40. A resposta da máquina B será:
    
	a) ACK 41
    
	b) ACK 42
    
	c) ACK 43
    
	d) ACK 44
    
6. O protocolo TCP implementa uma técnica chamada _________, que permite ao transmissor enviar vários pacotes sem a necessidade de confirmação imediata, ou seja, vários pacotes são confirmados por um único acknowledge.
    
	a) Datagrama
    
	b) Janela
    
	c) Circuito
    
	d) SACK (Selective Acknowledge)
    
7. Sobre o mecanismo de janela usado pelo protocolo TCP, é correto afirmar:
    
	a) O tamanho da janela é fixo e definido pelo transmissor
    
	b) O tamanho da janela é fixo e definido pelo receptor
    
	c) O tamanho da janela é dinâmico e definido pelo transmissor
    
	d) O tamanho da janela é dinâmico e definido pelo receptor
    
8. O mecanismo utilizado pelo TCP para controle de fluxo é:
    
	a) Janela deslizante
    
	b) Confirmação positiva
    
	c) Confirmação negativa
    
	d) Número de sequência
    
9. A síndrome da janela pequena ocorre quando:
    
	a) O transmissor diminui o tamanho da área de dados como mecanismo de controle de fluxo
    
	b) O receptor diminui o tamanho da sua área de dados como mecanismo de controle de fluxo
    
	c) O transmissor diminui o valor da janela como mecanismo de controle de fluxo
    
	d) O receptor diminui o valor da janela como mecanismo de controle de fluxo
    
10. Ao definir o campo "Janela" com o valor 0, a máquina receptora quer dizer ao transmissor:
    
	a) Para encerrar a conexão
    
	b) Para não enviar dados momentaneamente por estar congestionada
    
	c) Para enviar o próximo segmento
    
	d) Para descartar o último pacote de acknowledge