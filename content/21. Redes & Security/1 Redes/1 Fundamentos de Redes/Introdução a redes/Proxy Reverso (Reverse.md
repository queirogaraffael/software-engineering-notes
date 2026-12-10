![[1. Engenharia de Software/attachments/a5dce1d9-1edf-44ef-a727-2f0e49ce664e/Attachments/Screenshot_2025-05-20_123148.png|Screenshot_2025-05-20_123148.png]]
![[1. Engenharia de Software/attachments/93481d82-cb3c-4cdb-8415-3df117ba8ae9/Attachments/Screenshot_2025-05-20_135230.png]]
Um **proxy reverso** é um intermediário que atua em nome do **servidor**, gerenciando e otimizando o tráfego entre a Internet e os servidores de backend. Ele é fundamental para segurança, desempenho e escalabilidade em infraestruturas modernas.
---
## **O que é um Proxy Reverso?**
- **Definição**: Servidor ou software que recebe requisições de clientes e as encaminha a servidores internos, ocultando detalhes da infraestrutura backend.
- **Funcionamento**:
	- O cliente acessa o proxy reverso, que decide para qual servidor interno encaminhar a requisição.
	- O servidor interno responde ao proxy, que então retorna a resposta ao cliente.
---
## **Principais Usos do Proxy Reverso**
### **1. Controle de Acesso (Firewall)**
- **Objetivo**: Proteger servidores internos de ameaças externas.
- **Funcionamento**:
	- Bloqueia tráfego malicioso (ex.: ataques DDoS, SQL injection).
	- Filtra requisições indesejadas antes que cheguem aos servidores.
- **Exemplo**: Um proxy reverso com **WAF (Web Application Firewall)** analisa e bloqueia requisições suspeitas.
### **2. Balanceamento de Carga**
- **Objetivo**: Distribuir tráfego entre múltiplos servidores para evitar sobrecarga.
- **Algoritmos Comuns**:
	- **Round-Robin**: Distribui requisições sequencialmente (ex.: Servidor 1 → Servidor 2 → Servidor 3).
	- **Least Connections**: Direciona para o servidor com menos conexões ativas.
	- **IP Hash**: Usa o IP do cliente para determinar o servidor de destino (útil para sessões persistentes).
- **Benefícios**:
	- **Alta disponibilidade**: Redundância em caso de falha de um servidor.
	- **Escalabilidade horizontal**: Adição fácil de novos servidores.
### **3. CDN (Content Delivery Network)**
- **Objetivo**: Entregar conteúdo estático (imagens, vídeos, CSS) de servidores geograficamente próximos aos usuários.
- **Funcionamento**:
	- O proxy reverso (CDN) armazena cópias do conteúdo e as serve diretamente, sem acessar o servidor original.
	- Exemplos: Cloudflare, Amazon CloudFront.
- **Vantagens**:
	- **Desempenho**: Redução de latência.
	- **Segurança**: Mascara o IP do servidor original, mitigando ataques diretos.
	- **Otimização**: Compressão de dados e minificação de arquivos.
---
## **Como o Proxy Reverso Funciona na Prática?**
### **Fluxo de Tráfego**
```
Cliente → Proxy Reverso (Internet) → Servidores Internos
```
- **Cliente**: Acessa `www.exemplo.com` (que na realidade é o proxy reverso).
- **Proxy Reverso**:
	- Decide qual servidor interno processará a requisição.
	- Aplica políticas de segurança e cache.
- **Servidor Interno**: Processa a requisição e retorna a resposta ao proxy, que a repassa ao cliente.
---
## **Vantagens do Proxy Reverso**
1. **Segurança Aprimorada**:
	- Oculta servidores internos (security through obscurity).
	- Bloqueia ataques como DDoS e força bruta.
2. **Desempenho Otimizado**:
	- Cache de conteúdo estático.
	- SSL/TLS Offloading: Descriptografa tráfego HTTPS no proxy, aliviando servidores backend.
3. **Escalabilidade**:
	- Adição transparente de servidores sem impacto no cliente.
---
## **Casos de Uso Avançados**
### **SSL/TLS Termination**
- O proxy reverso gerencia certificados SSL e descriptografa o tráfego, liberando os servidores internos para processamento puro.
### **A/B Testing e Canary Deployments**
- Roteia parte do tráfego para versões novas de um aplicativo para testes controlados.
### **Microservices Gateway**
- Direciona requisições para diferentes microsserviços com base em paths ou headers.
---
## **Proxy Reverso vs. Proxy Direto**
|   |   |   |
|---|---|---|
|**Característica**|**Proxy Reverso**|**Proxy Direto**|
|**Representa**|Servidor|Cliente|
|**Localização**|Frente do servidor de destino|Rede do cliente|
|**Foco Principal**|Proteger e otimizar servidores|Ocultar ou controlar acesso do cliente|
|**Exemplo**|Nginx, Cloudflare|Squid, Blue Coat|
---
## **Ferramentas Populares**
- **Nginx**: Proxy reverso + servidor web + balanceador de carga.
- **HAProxy**: Especializado em balanceamento de carga.
- **Traefik**: Ideal para ambientes de containers (Docker, Kubernetes).
---
## **Desafios**
- **Complexidade**: Configurar regras de roteamento e segurança exige expertise.
- **Single Point of Failure**: Se o proxy reverso cair, toda a infraestrutura pode ficar offline (mitigado com redundância).
---
## **Conclusão**
O proxy reverso é um pilar da infraestrutura moderna, combinando segurança, desempenho e escalabilidade. Seja para proteger servidores, distribuir carga ou acelerar conteúdo via CDN, sua flexibilidade o torna indispensável em ambientes corporativos e aplicações de alta demanda. Com ferramentas como Nginx e Cloudflare, implementar um proxy reverso é mais acessível do que nunca, mas requer planejamento para maximizar seus benefícios.