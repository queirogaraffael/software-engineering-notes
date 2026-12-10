**TESTE: IPv6 (INTERNET PROTOCOL, VERSÃO 6)**
1. Em relação ao IPv4, o campo de endereçamento lógico do IPv6 foi expandido de:
    
	a) 16 para 32 bits
    
	b) 32 para 64 bits
    
	c) 64 para 128 bits
    
	d) 32 para 256 bits
    
	e) 32 para 128 bits
    
2. Como é calculado o checksum do cabeçalho IPv6?
    
	a) Não existe checksum no cabeçalho IPv6
    
	b) De maneira idêntica ao IPv4
    
	c) Usando CRC
    
	d) Usando hash MD5
    
	e) Usando hash SHA-1
    
3. Qual é o tamanho do cabeçalho do datagrama IPv6?
    
	a) Fixo em 20 bytes
    
	b) Variável, de 20 a 24 bytes
    
	c) Variável, de 20 a 40 bytes
    
	d) Fixo em 40 bytes
    
	e) Variável, com pelo menos 40 bytes
    
4. Qual é o equivalente, no IPv6, do campo "Tamanho do Cabeçalho" do IPv4?
    
	a) Um campo
    
	b) O campo "Comprimento do Cabeçalho".
    
	c) Este campo não existe no IPv6; esta informação é obtida através de um cabeçalho extra.
    
	d) Este campo não existe no IPv6; esta informação é calculada pelos roteadores a partir do conteúdo do datagrama.
    
	e) Este campo não é necessário no IPv6, pois o tamanho do cabeçalho é fixo.
    
5. Como é feita a fragmentação de datagramas IPv6?
    
	a) De maneira similar a como é feita no IPv4.
    
	b) A fragmentação é feita somente pela origem.
    
	c) A fragmentação é feita somente pelos roteadores.
    
	d) A fragmentação pode ser feita pela origem ou pelos roteadores, conforme a necessidade.
    
	e) Através de um cabeçalho extra.
    
6. Qual é o tamanho mínimo do datagrama IPv6?
    
	a) 512 bytes
    
	b) 576 bytes
    
	c) 1024 bytes
    
	d) 1280 bytes
    
	e) Não há tamanho mínimo definido.
    
7. Qual é o tamanho máximo da área de dados de um datagrama IPv6?
    
	a) 512 bytes no modo normal e 65.535 bytes no modo jumbograma
    
	b) 1280 bytes no modo normal e 65.535 bytes no modo jumbograma
    
	c) 65.535 bytes no modo normal e 4 GiB no modo jumbograma
    
	d) 65.535 bytes no modo normal e 1 GiB no modo jumbograma
    
	e) Não há tamanho máximo definido.
    
8. O campo "Próximo Cabeçalho" do IPv6 corresponde a qual(is) campo(s) do IPv4?
    
	a) Protocolo
    
	b) Opções
    
	c) Protocolo e Opções
    
	d) Tipo de Serviço
    
	e) É um campo completamente novo e não há correspondência no IPv4.
    
9. Os cabeçalhos extras do IPv6 são lidos e processados pelos roteadores no meio do caminho?
    
	a) Sim, sempre.
    
	b) Não, exceto quando estamos transportando mensagens ICMPv6, que sempre precisam ser lida pelos roteadores do meio do caminho.
    
	c) Não, exceto quando estamos transportando um cabeçalho "Opções salto a salto".
    
	d) Não, exceto quando estamos transportando um cabeçalho "Não há próximo
    
10. Uma das diferenças entre o IPV4 e o IPv6 é o suporte nativo aos cabeçalhos AH e ESP, presente no IPv6. No IPv4, precisamos usar o protocolo IPsec para adicioná-los caso a gente queira habilitar autenticação, integridade, confidencialidade e proteção contra ataques do tipo "replay". Verdadeiro ou Falso?
    
	a) Verdadeiro
    
	b) Falso