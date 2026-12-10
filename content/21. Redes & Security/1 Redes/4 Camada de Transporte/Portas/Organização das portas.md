## 1. Categorias de Endereçamento (Local Address)
A organização da escuta (listening) define o alcance do serviço:
|   |   |   |
|---|---|---|
|**Endereço Local**|**Alcance de Rede**|**Contexto de Uso**|
|`0.0.0.0`|**Público**|O serviço aceita conexões de qualquer IP (Internet ou Rede Local).|
|`127.0.0.1`|**Privado/Local**|O serviço só fala com a própria máquina (ex: Antivírus ClamAV ou filtros de Spam).|
|`::`|**Público (IPv6)**|Equivalente ao 0.0.0.0, mas para o protocolo IPv6.|
## 2. Divisão das Portas por Faixas
O TCP/IP organiza as 65.535 portas disponíveis em três grandes grupos:
### A. Portas Bem Conhecidas (0 - 1023)
São reservadas para serviços de sistema e protocolos padrão.
- **21:** FTP (Transferência de arquivos)
- **22:** SSH (Acesso remoto)
- **25:** SMTP (Envio de e-mail)
- **80:** HTTP (Web)
- **110/143:** POP3/IMAP (Recebimento de e-mail)
- **443:** HTTPS (Web segura)
### B. Portas Registradas (1024 - 49151)
Usadas por aplicações específicas de empresas ou usuários.
- **3306:** MySQL (Banco de Dados)
- **6379:** Redis (Cache)
- **9000:** PHP-FPM (Processamento PHP)
- **3310:** ClamAV (Antivírus de e-mail)
### C. Portas Dinâmicas ou Efêmeras (49152 - 65535)
Portas temporárias abertas pelo cliente (ex: seu navegador) para receber a resposta de um servidor. Conforme as anotações, a **Porta de Origem** é sempre um valor único e temporário selecionado para identificar aquela sessão/aba específica.
---
## 3. Exemplos Reais de Organização (Baseado em Logs)
### Cenário: Servidor de E-mail
Um servidor de e-mail organiza suas portas de forma modular:
1. **Portas de Entrada (Públicas):** 110, 143, 80, 443 (Acessíveis pelo usuário).
2. **Portas de Apoio (Locais):** 3310 (Antivírus) e 783 (SpamAssassin) ouvindo em `127.0.0.1`. Elas não precisam estar abertas para a internet, apenas para o servidor de e-mail.
### Cenário: Servidor Web/Fórum
1. **Porta 80/443 (Nginx):** Recebe o tráfego da internet.
2. **Porta 9000 (PHP):** O Nginx repassa o código para ser processado aqui.
3. **Porta 3306 (MySQL):** Onde os dados do fórum são buscados.