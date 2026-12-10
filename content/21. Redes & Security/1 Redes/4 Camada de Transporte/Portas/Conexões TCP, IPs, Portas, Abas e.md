Este documento explica, de forma prática e técnica, como funcionam as **conexões TCP**, os **tipos de IP**, o papel das **portas**, a relação com **abas de navegador** e as diferenças entre os **protocolos HTTP** modernos.
## 1. O que é uma conexão TCP
Uma **conexão TCP** é um canal confiável de comunicação entre dois pontos na rede.
Ela é **unicamente identificada** pelo chamado **4-tuple**:
```
(IP cliente, porta cliente, IP servidor, porta servidor)
```
Exemplo:
```
192.168.0.102:42266 → 208.103.161.1:443
```
Se **qualquer um desses valores mudar**, trata-se de **outra conexão TCP**.
---
## 2. Tipos de IP
### 2.1 IP Público
- Visível na internet
- Atribuído pelo provedor (ISP)
- Exemplo:
```
200.189.45.10
```
### 2.2 IP Privado
- Usado dentro de redes locais
- Não roteável na internet
- Faixas comuns:
```
10.0.0.0/8
172.16.0.0 – 172.31.255.255
192.168.0.0/16
```
Exemplo:
```
192.168.0.102
```
### 2.3 NAT (Network Address Translation)
O **NAT** permite que vários dispositivos com IP privado compartilhem **um único IP público**, diferenciando conexões por **portas**.
---
## 3. Portas: servidor vs cliente
### 3.1 Portas do servidor (bem conhecidas)
Algumas portas têm significado padrão:
|Porta|Serviço|
|---|---|
|80|HTTP|
|443|HTTPS|
|22|SSH|
|3306|MySQL|
Essas portas fazem parte do conceito de **origin**.
---
### 3.2 Portas do cliente (efêmeras)
- Escolhidas automaticamente pelo **sistema operacional**
- Temporárias
- Usadas para diferenciar conexões simultâneas
Exemplo:
```
192.168.0.102:53124 → exemplo.com:443
192.168.0.102:53187 → exemplo.com:443
```
Mesmo servidor, mesma porta remota → **conexões diferentes**.

> Importante: portas do cliente não fazem parte do conceito de origin.
---
## 4. Abas do navegador e conexões
### 4.1 Aba ≠ conexão
- Uma aba **não possui uma porta própria**
- Uma aba pode usar:
	- uma conexão existente
	- várias conexões
	- conexões compartilhadas com outras abas
Tudo depende do protocolo HTTP e do estado do pool de conexões.
---
### 4.2 Abas e isolamento
|Recurso|Compartilhado entre abas da mesma origin|
|---|---|
|Cookies|✅|
|localStorage|✅|
|sessionStorage|❌|
|TCP connection|✅ (possivelmente)|
---
## 5. HTTP e sua relação com conexões
### 5.1 HTTP/1.1
Características:
- Uma requisição por vez por conexão
- Usa **várias conexões TCP** para paralelismo
- Keep-alive opcional
Resultado:

> Muitas portas efêmeras e muitas conexões
---
### 5.2 HTTP/2
Características:
- **Multiplexação**: várias requisições simultâneas
- Uma única conexão TCP por origin (idealmente)
- Streams independentes
Resultado:

> Menos conexões, melhor performance
---
### 5.3 HTTP/3 (QUIC)
Características:
- Usa **UDP**, não TCP
- Evita head-of-line blocking
- Conexões mais rápidas em redes instáveis
Mesmo sem TCP:
```
(IP cliente, porta cliente, IP servidor, porta servidor, protocolo)
```
Portas efêmeras continuam existindo.
---
## 6. Conexão ≠ requisição
É fundamental separar os conceitos:
- **Conexão** → canal de transporte (TCP/UDP)
- **Requisição** → mensagem HTTP
Em HTTP/2:
- 1 conexão
- dezenas ou centenas de requisições simultâneas
---
## 7. O que o servidor realmente enxerga
O servidor **não sabe**:
- quantas abas existem
- se veio da aba A ou B
O servidor **sabe**:
- IP de origem
- porta de origem
- headers HTTP
- cookies
- método e path
A diferenciação lógica acontece **no nível HTTP**, não no TCP.
---
## 8. Resumo final
- Cada linha no `ss` = **uma conexão TCP**
- Portas efêmeras identificam conexões no cliente
- Abas não possuem portas próprias
- Origin ignora portas do cliente
- HTTP/2 e HTTP/3 reduzem o número de conexões
- TCP é transporte; HTTP é aplicação