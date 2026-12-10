[[O que é Proxy]]
![[1. Engenharia de Software/attachments/25eed569-e130-474d-a31b-7f43fc481423/Attachments/Screenshot_2025-05-20_132637.png]]
Um **proxy direto** (ou _forward proxy_) é um intermediário que atua em nome do **cliente**, facilitando ou gerenciando a comunicação entre dispositivos locais e servidores remotos na Internet. Entenda seus usos, vantagens, desvantagens e contexto atual:
---
## **O que é um Proxy Direto?**
- **Definição**: Servidor ou software que representa o cliente em requisições para servidores externos.
- **Funcionamento**:
	- O cliente envia solicitações ao proxy, que as repassa ao servidor de destino.
	- O servidor de destino vê o proxy como a origem da requisição, não o cliente real.
---
## **Principais Usos do Proxy Direto**
### **1. Cache de Recursos Estáticos**
- **Objetivo**: Armazenar cópias de recursos web (ex.: imagens, CSS) para compartilhamento entre clientes da mesma rede.
- **Vantagem**: Redução do consumo de banda e aceleração do acesso.
- **Declínio**:
	- **HTTPS**: A criptografia generalizada (ex.: SSL/TLS) impede o cache de conteúdo protegido.
	- Substituição por **CDNs** (Content Delivery Networks) e caches modernos.
### **2. Mascaramento do Cliente**
- **Objetivo**: Ocultar o endereço IP real do cliente perante o servidor de destino.
- **Exemplo**: Um usuário no Brasil usa um proxy nos EUA para acessar um site, que registra o IP do proxy.
- **Desvantagens**:
	- **Limitação**: Tradicionalmente restrito ao tráfego web (HTTP/HTTPS).
	- **Riscos**: Proxies públicos podem ser maliciosos (roubo de dados, logs não criptografados).
- **Substituição**:
	- **VPNs (Virtual Private Networks)**: Criam túneis criptografados para todo o tráfego (não apenas web).
	- Exemplo: OpenVPN, WireGuard.
### **3. Controle de Acesso (Firewall)**
- **Objetivo**: Filtrar requisições da rede local para a Internet.
- **Funcionamento**:
	- Bloqueia acesso a sites maliciosos ou não autorizados.
	- Aplica políticas de uso (ex.: restrição a redes sociais em horários de trabalho).
- **Exemplo**: Empresas usam proxies para monitorar e limitar o tráfego de funcionários.
---
## **Proxy Direto vs. Proxy Reverso**
|   |   |   |
|---|---|---|
|**Característica**|**Proxy Direto**|**Proxy Reverso**|
|**Representa**|Cliente|Servidor|
|**Localização**|Na rede do cliente|Na frente do servidor de destino|
|**Uso Principal**|Ocultar cliente, cache, controle de acesso|Balanceamento de carga, proteção do servidor|
|**Exemplo**|Acesso anônimo a sites|Cloudflare protegendo um site|
---
## **Desvantagens do Proxy Direto**
1. **Falta de Criptografia**:
	- Proxies tradacionais não garantem segurança end-to-end (dados podem ser interceptados).
2. **Confiabilidade**:
	- Proxies públicos podem registrar atividades ou injetar malware.
3. **Limitação de Protocolos**:
	- Muitos proxies só suportam HTTP/HTTPS, ignorando outros serviços (ex.: FTP, SSH).
---
## **Caso Prático: Mascaramento de IP**
- **Fluxo**:
    
	```
	Cliente (Brasil) → Proxy (EUA) → Servidor Web (Destino)
	```
    
- **Resultado**: O servidor web vê o IP do proxy (EUA), não o do cliente (Brasil).
---
## **Por que o Proxy Direto está em Declínio?**
1. **HTTPS Dominante**:
	- A criptografia impede que proxies acessem conteúdo para cache ou filtragem.
2. **VPNs mais Seguras**:
	- Oferecem anonimato completo (não apenas web) com criptografia robusta.
3. **Firewalls Modernos**:
	- Soluções como Next-Gen Firewalls (NGFW) integram proxies reversos e inspeção profunda.
---
## **Quando Usar um Proxy Direto Hoje?**
1. **Redes Corporativas Legadas**:
	- Para controle de acesso simples em ambientes sem HTTPS.
2. **Testes de Desenvolvimento**:
	- Simular requisições de diferentes regiões (ex.: via proxy geolocalizado).
3. **Bypass de Restrições Leves**:
	- Acessar conteúdo bloqueado regionalmente (ex.: usar um proxy em outro país).
---
## **Conclusão**
O proxy direto foi uma ferramenta essencial nas primeiras décadas da Internet, mas seu uso está sendo gradualmente substituído por tecnologias mais seguras e versáteis, como VPNs e CDNs. Ainda assim, ele mantém relevância em cenários específicos, especialmente onde a simplicidade e o custo são prioritários. Para ambientes que exigem segurança e privacidade, soluções modernas como VPNs e proxies reversos criptografados são mais recomendadas.