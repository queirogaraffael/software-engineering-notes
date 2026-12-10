A Camada de Aplicação é a sétima e mais alta camada do modelo OSI. Ela é a camada que interage mais diretamente com o usuário final. Sua função é prover os serviços e protocolos que os softwares aplicativos, como navegadores e clientes de e-mail, precisam para iniciar e manter a comunicação em rede.
Existem muitos protocolos de aplicação na pilha TCP/IP. A seguir, são apresentados alguns dos principais.
## Protocolos de Aplicação
### HTTP (HyperText Transfer Protocol)
O HTTP é o protocolo para transferência de páginas web. Ele funciona como um protocolo de requisição e resposta entre um cliente (como um navegador) e um servidor web. Quando você digita uma URL, o navegador envia uma requisição HTTP ao servidor, que responde com os arquivos da página solicitada (HTML, imagens, etc.).
- **HTTPS (HyperText Transfer Protocol Secure)**: É a versão segura do HTTP, que utiliza criptografia para proteger os dados transmitidos.
- **Portas Padrão**:
	- **HTTP**: Porta 80
	- **HTTPS**: Porta 443
### FTP (File Transfer Protocol)
O FTP é um protocolo para transferência de arquivos. Ele foi projetado especificamente para permitir o upload e download de arquivos entre um cliente e um servidor. É muito utilizado para a atualização de sites e para a distribuição de arquivos grandes.
- **Estrutura de Portas**: O FTP utiliza duas conexões separadas:
	- **Porta 21**: Para o canal de comando (iniciar a conexão, enviar instruções).
	- **Porta 20**: Para o canal de dados (transferir os arquivos de fato).
### Protocolos de E-mail (SMTP, POP3, IMAP)
São os protocolos de transferência de correio eletrônico (email). Cada um tem uma função específica no ecossistema do e-mail:
- **SMTP (Simple Mail Transfer Protocol)**: É o protocolo padrão para o **envio** de e-mails. Quando você clica em "enviar", seu cliente de e-mail usa SMTP para mandar a mensagem ao servidor de e-mail do destinatário.
	- **Porta Padrão**: 25, 465 (com SSL/TLS) ou 587 (com autenticação).
- **POP3 (Post Office Protocol 3)**: É um protocolo usado para o **recebimento** de e-mails. Ele baixa as mensagens do servidor para o seu dispositivo local e, geralmente, as apaga do servidor. É ideal para acesso a e-mails em um único dispositivo e para economizar espaço no servidor.
	- **Porta Padrão**: 110 ou 995 (com SSL/TLS).
- **IMAP (Internet Message Access Protocol)**: É outro protocolo para o **recebimento** de e-mails. Diferente do POP3, o IMAP sincroniza os e-mails com o servidor. As mensagens permanecem no servidor, permitindo que você acesse e gerencie sua caixa de entrada de múltiplos dispositivos, mantendo tudo sincronizado.
	- **Porta Padrão**: 143 ou 993 (com SSL/TLS).
### DNS (Domain Name System)
O DNS é o protocolo para conversão de nomes de domínio em endereços IP. Ele funciona como a "lista telefônica da internet". Como é mais fácil para humanos lembrarem de nomes (ex: `www.google.com`) do que de números (ex: `142.251.128.100`), o DNS faz essa "tradução" para que o navegador saiba a qual servidor se conectar.
- **Porta Padrão**: 53.
### DHCP (Dynamic Host Configuration Protocol)
O DHCP é um protocolo para configuração automática dos parâmetros da rede. Ao se conectar a uma rede (Wi-Fi ou cabeada), seu dispositivo utiliza o DHCP para solicitar e receber automaticamente as informações necessárias para a comunicação, como:
- Endereço IP
- Máscara de sub-rede
- Gateway padrão
- Endereços de servidores DNS
Isso elimina a necessidade de configurar manualmente cada dispositivo em uma rede.
- **Portas Padrão**: 67 (servidor) e 68 (cliente).