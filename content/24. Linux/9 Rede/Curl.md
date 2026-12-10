## Introdução
`curl` é uma ferramenta de linha de comando e biblioteca de software utilizada para **transferir dados entre computadores e servidores** através de diversos protocolos de rede, como HTTP, HTTPS, FTP, SFTP, SCP, SMTP, entre outros. É amplamente usado por desenvolvedores, administradores de sistemas e profissionais de TI para **testar APIs, baixar arquivos e automatizar requisições web**.
---
## Principais Características
1. **Compatibilidade com múltiplos protocolos**
    
	`curl` suporta protocolos como:
    
	- HTTP e HTTPS
	- FTP e FTPS
	- SFTP e SCP
	- SMTP, POP3, IMAP
	- E outros protocolos de rede
2. **Suporte a diferentes tipos de requisição HTTP**
    
	É possível fazer requisições:
    
	- `GET` – obter dados de um servidor
	- `POST` – enviar dados para um servidor
	- `PUT` – atualizar dados
	- `DELETE` – remover dados
	- `PATCH` – modificar parcialmente dados existentes
3. **Envio de headers e autenticação**
    
	Permite enviar informações adicionais como tokens de autenticação e tipos de conteúdo:
    
	```bash
	curl -H "Authorization: Bearer SEU_TOKEN" https://api.exemplo.com/dados
	```
    
4. **Download e upload de arquivos**
	- Download:
        
		```bash
		curl -O https://exemplo.com/arquivo.zip
		```
        
	- Upload:
        
		```bash
		curl -T arquivo.txt ftp://usuario:senha@ftp.exemplo.com/
		```
        
5. **Automação e scripts**
    
	Por ser uma ferramenta de linha de comando, `curl` é muito usada em scripts para automatizar transferências de dados e testes de APIs.
    
---
## Exemplos de Uso
1. **Requisição GET simples**
    
	```bash
	curl https://api.exemplo.com/usuarios
	```
    
2. **Requisição POST com dados JSON**
    
	```bash
	curl -X POST https://api.exemplo.com/usuarios \
	     -H "Content-Type: application/json" \
	     -d '{"nome":"Raffael","idade":25}'
	```
    
3. **Download de arquivo**
    
	```bash
	curl -O https://exemplo.com/arquivo.zip
	```
    
4. **Requisição com autenticação**
    
	```bash
	curl -u usuario:senha https://api.exemplo.com/dados
	```
    
---
## Vantagens do `curl`
- **Leve e portátil**: funciona em diversos sistemas operacionais, incluindo Linux, macOS e Windows.
- **Versátil**: suporta muitos protocolos e tipos de requisição.
- **Ideal para testes de APIs**: permite enviar dados e receber respostas diretamente pelo terminal.
- **Automatizável**: facilmente integrado a scripts e pipelines de DevOps.
---
## Conclusão
`curl` é uma ferramenta essencial para desenvolvedores e administradores que precisam **interagir com servidores e APIs**, testar endpoints, transferir arquivos e automatizar tarefas de rede. Por sua simplicidade e flexibilidade, tornou-se um padrão para comunicação de sistemas via linha de comando.