![[1. Engenharia de Software/attachments/369a32b5-1d60-41b2-9ff4-c6e996140820/Attachments/Screenshot_2025-05-20_212736.png]]
![[1. Engenharia de Software/attachments/3732b62d-9389-4fa7-8c49-d6d0e4728da4/Attachments/Screenshot_2025-05-21_101250.png]]
![[1. Engenharia de Software/attachments/e5625c77-c662-43aa-8c11-00c3096c87f2/Attachments/Screenshot_2025-05-21_101517.png]]
![[1. Engenharia de Software/attachments/6682f3d8-97fa-4b88-bb4b-3d151309f0cf/Attachments/Screenshot_2025-05-20_212829.png]]
![[1. Engenharia de Software/attachments/fa3042d1-6db8-4cb7-9e5d-71510962cc06/Attachments/Screenshot_2025-05-21_101000.png]]
![[1. Engenharia de Software/attachments/d86fa6c3-3c8b-4120-8467-6f8a55ef7a53/Attachments/Screenshot_2025-05-21_101525.png]]
![[1. Engenharia de Software/attachments/fd1488a9-5781-4f07-a929-551c60f70b0d/Attachments/Screenshot_2025-05-20_213347.png]]
![[1. Engenharia de Software/attachments/2aaf343f-7661-43cb-b2c0-72d737b44fa3/Attachments/Screenshot_2025-05-21_101143.png]]
  
![[1. Engenharia de Software/attachments/a977d40e-efa3-4eaf-8451-243c16ba84fd/Attachments/Screenshot_2025-05-20_213733.png]]
![[1. Engenharia de Software/attachments/03b366b6-a61f-4b0d-9375-546aefad8120/Attachments/Screenshot_2025-05-21_101432.png]]
Uma **VPN** é uma rede privada virtual que cria uma conexão segura e criptografada sobre uma rede pública (como a Internet). Ela permite interligar redes, dispositivos ou usuários de forma segura, simulando uma rede física privada. Abaixo, os principais tópicos:
---
## **1. VPN Site-to-Site**
### **Definição**
- Conecta **redes inteiras** (ex.: matriz e filial de uma empresa) por meio de um túnel seguro sobre a Internet.
- Opera na **camada 3 do modelo OSI** (Rede), usando protocolos como **IPsec**.
### **Funcionamento**
```
Rede 1 (São Paulo) ↔ Túnel VPN ↔ Rede 2 (Manaus)
```
- **Uso típico**:
	- Substitui conexões físicas (cabos dedicados) ou redes privadas alugadas.
	- Exemplo: Duas filiais de uma empresa trocam dados como se estivessem na mesma rede local.
### **Vantagens**
- **Custo reduzido**: Elimina a necessidade de infraestrutura física dedicada.
- **Segurança**: Criptografia de ponta a ponta com IPsec.
- **Escalabilidade**: Adição fácil de novas redes.
---
## **2. VPN Host-to-Host (Extranet)**
### **Definição**
- Conecta um **dispositivo individual** (ex.: funcionário remoto) a uma rede privada (ex.: rede corporativa).
- Funciona como uma **extensão segura da rede interna**.
### **Funcionamento**
```
Máquina do Funcionário → Túnel VPN → Rede Corporativa
```
- **Uso típico**:
	- Acesso remoto a recursos internos (arquivos, sistemas ERP).
	- Exemplo: Um colaborador acessa a intranet da empresa de casa.
### **Vantagens**
- **Acesso seguro**: Criptografia protege dados mesmo em redes públicas (Wi-Fi de aeroportos).
- **Mascaramento de IP**: O servidor de destino vê o IP da VPN, não o do cliente.
### **Desvantagens**
- **Dependência de logs**: Se o provedor VPN registrar atividades, o anonimato é comprometido.
---
## **3. Criptografia em VPNs**
### **Características**
- **Obrigatória**: Diferentemente de proxies, VPNs exigem criptografia robusta.
- **Protocolos comuns**:
	- **IPsec**: Usado em VPNs site-to-site, opera na camada de rede.
	- **TLS/SSL**: Usado em VPNs de navegador (ex.: acesso a portais web), opera na camada de apresentação.
### **Escopo da Criptografia**
- **Dentro do túnel VPN**: Tráfego é **100% criptografado** (ex.: dados entre cliente e servidor VPN).
- **Fora do túnel**: Criptografia depende do serviço final (ex.: HTTPS em um site).
### **Exemplo Prático**
```
Cliente (Brasil) → Túnel VPN (Criptografado) → Servidor VPN (EUA) → Site (HTTPS)
```
- O tráfego entre o cliente e o servidor VPN é seguro, mas a conexão do servidor VPN ao site depende do HTTPS.
---
## **4. Software e Tipos de VPN**
### **VPN SSL/TLS**
- **Funcionamento**:
	- Acesso via navegador (plugin) a recursos específicos (ex.: portal corporativo).
	- **Camada 6 do OSI** (Apresentação).
- **Uso**: Ideal para acesso restrito a aplicações web.
- **Exemplo**: Acesso a um sistema de RH interno via navegador.
### **VPN IPsec**
- **Funcionamento**:
	- Software dedicado (ex.: OpenVPN, Cisco AnyConnect).
	- Criptografa **todo o tráfego** (navegação, emails, etc.).
	- **Camada 3 do OSI** (Rede).
- **Uso**:
	- VPNs site-to-site.
	- Acesso remoto completo à rede corporativa.
### **Comparação**
|   |   |   |
|---|---|---|
|**Tipo**|**VPN SSL**|**VPN IPsec**|
|**Camada OSI**|6 (Apresentação)|3 (Rede)|
|**Escopo**|Acesso a aplicações web específicas|Todo o tráfego da rede|
|**Complexidade**|Baixa (navegador)|Alta (software dedicado)|
---
## **Casos de Uso e Aplicações**
### **Burlar Restrições Geográficas**
- Exemplo: Acessar um serviço de streaming disponível apenas nos EUA usando um servidor VPN localizado lá.
### **Privacidade e Anonimato**
- Ocultação do IP real em redes públicas (ex.: evitar rastreamento por ISPs).
### **Segurança em Wi-Fi Público**
- Proteção contra interceptação de dados em hotspots não confiáveis.
---
## **Desafios e Considerações**
- **Velocidade**: Criptografia pode aumentar a latência.
- **Conformidade legal**: Uso de VPNs pode violar termos de serviço em alguns países.
- **Custos**: Serviços premium oferecem melhor desempenho e privacidade.
---
## **Conclusão**
VPNs são ferramentas versáteis para segurança, privacidade e conectividade. Seja para integrar redes corporativas (site-to-site), permitir trabalho remoto (host-to-host) ou garantir criptografia robusta, elas são fundamentais na era digital. A escolha entre SSL, IPsec ou outras soluções depende das necessidades de acesso, desempenho e segurança.