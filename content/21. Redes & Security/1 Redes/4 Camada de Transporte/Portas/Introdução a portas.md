## 1. O que são Portas?
As portas são o sistema de endereçamento utilizado pelas camadas de **Transporte** e **Aplicação** da pilha TCP/IP. Elas permitem que o computador identifique para qual programa ou serviço os dados recebidos devem ser entregues.
- **Exemplo Clássico:** A **Porta 80** é o padrão para o protocolo **HTTP**, utilizada por servidores web como Apache ou Nginx.
- **Regra de Ouro:** Cada porta (ou socket) só pode estar "amarrada" a um único programa por vez em um determinado endereço IP.
---
## 2. Conceito de Socket
Um **Socket** é a combinação única de um **Endereço IP + Porta**.
- **Representação:** `endereço:porta`
- **Exemplo:** `192.0.2.1:1234`
### Convivência de Serviços
Para rodar dois serviços web na mesma máquina, temos duas soluções:
1. **Portas Diferentes:** Mesmo IP, mas portas distintas (ex: Porta 80 e Porta 8080).
2. **IPs Diferentes:** Mesma porta (80), mas endereços IP distintos configurados na mesma máquina.
---
## 3. Exemplo Prático: Abrindo um Site
Ao abrir um site no seu navegador (browser), vários protocolos e campos entram em ação:
### A. Descoberta do IP (DNS)
O computador utiliza o protocolo **DNS** para descobrir o endereço IP do servidor de destino. Esta comunicação ocorre via protocolo **UDP** na **porta 53**.
### B. O Datagrama IP
Os campos principais aqui são:
- **IP de Origem:** O endereço IP do seu computador local.
- **IP de Destino:** O endereço IP do servidor web que você quer acessar.
### C. O Segmento TCP
Diferente do IP, o TCP foca nas portas para garantir que a resposta volte para a aba correta do seu navegador:
- **Porta de Origem:** Um valor único (geralmente uma porta alta e aleatória) selecionado pelo browser para identificar especificamente aquela aba aberta.
- **Porta de Destino: 80** (para conexões HTTP padrão).
---
## 4. Resumo de Portas Comuns
|   |   |   |
|---|---|---|
|**Serviço**|**Protocolo**|**Porta**|
|**HTTP**|TCP|80|
|**HTTPS**|TCP|443|
|**DNS**|UDP/TCP|53|
|**SSH**|TCP|22|
|**MySQL**|TCP|3306|