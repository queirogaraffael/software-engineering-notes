![[1. Engenharia de Software/attachments/6bf0a226-90af-49eb-9a6e-dd81cf5fc64c/Attachments/Screenshot_2025-05-20_122321.png]]
![[1. Engenharia de Software/attachments/d43ade5a-7971-4b53-aca8-48e309b9edef/Attachments/Screenshot_2025-05-20_122617.png]]
![[1. Engenharia de Software/attachments/0a0cae23-f230-402b-b95d-88aad12e8e7b/Attachments/Screenshot_2025-05-20_122730.png]]
![[1. Engenharia de Software/attachments/6706bfb2-d628-42b1-ad9e-7f82ed903cd8/Attachments/Screenshot_2025-05-20_123148.png]]
![[1. Engenharia de Software/attachments/c8461722-cfad-4127-aaf2-23124814b3f9/Attachments/Screenshot_2025-05-20_125916.png]]
![[1. Engenharia de Software/attachments/a45549d5-bdc6-4601-9031-0a8c0666483e/Attachments/Screenshot_2025-05-20_130333.png]]
O **cache** é um mecanismo essencial para melhorar o desempenho de sistemas, reduzir a carga em servidores e acelerar o acesso a dados. Ele armazena cópias temporárias de recursos frequentemente solicitados, evitando processamentos repetitivos. Abaixo, uma visão detalhada:
---
## **O que é Cache?**
- **Definição**: Armazenamento temporário de dados (arquivos, páginas, resultados de consultas) para acesso rápido.
- **Objetivo**: Reduzir latência, economizar largura de banda e diminuir a carga em servidores.
---
## **Tipos de Cache**
### **1. Cache do Navegador (Arquivos Temporários da Internet)**
- **Funcionamento**:
	- O navegador armazena recursos estáticos (HTML, CSS, imagens) localmente.
	- Em requisições futuras, usa a cópia local em vez de baixar do servidor.
- **Exemplo**:
    
	```
	Cliente (laptop) ↔ Servidor Web
	(Cache armazenado no dispositivo do cliente)
	```
    
### **2. Cache de Proxy**
- **Servidor Proxy**:
	- **Função**: Intermediário que armazena recursos estáticos (ex.: imagens, scripts) para múltiplos clientes.
	- **Limitação**: Não armazena recursos criptografados (HTTPS).
	- **Uso atual**: Menos comum devido à popularização de CDNs e criptografia generalizada.
- **Exemplo**:
    
	```
	Clientes → Servidor Proxy (cache) ↔ Servidor Web
	```
    
### **3. CDN (Content Delivery Network)**
- **Funcionamento**:
	- Redes de servidores distribuídos globalmente que armazenam cópias de conteúdo estático.
	- Exemplos: Cloudflare, Amazon CloudFront.
- **Vantagens**:
	- Reduz a latência ao entregar dados de um servidor geograficamente próximo ao usuário.
	- Alivia a carga do servidor principal.
- **Exemplo**:
    
	```
	Cliente (São Paulo) → CDN (São Paulo)
	Cliente (Fortaleza) → CDN (Fortaleza)
	CDNs ↔ Servidor Web (EUA)
	```
    
### **4. Cache em RAM**
- **Funcionamento**: Armazena cópias de recursos na memória RAM do servidor.
- **Vantagem**: Acesso ultra-rápido comparado a discos (HDD/SSD).
- **Exemplo**:
    
	```
	Servidor Web → Cópia do arquivo em RAM ↔ Unidade de Armazenamento
	```
    
---
## **Cache em Páginas Web**
### **Páginas Estáticas vs. Dinâmicas**
|   |   |   |
|---|---|---|
|**Característica**|**Páginas Estáticas**|**Páginas Dinâmicas**|
|**Conteúdo**|Arquivos HTML pré-gerados|Geradas sob demanda (ex.: PHP, Python)|
|**Atualização**|Manual (editar e subir arquivos)|Automática (via CMS ou banco de dados)|
|**Desempenho**|Alto (sem processamento no servidor)|Baixo (requer processamento)|
|**Custo de Hardware**|Baixo|Alto|
### **Cache de Conteúdo Dinâmico**
- **Funcionamento**:
	- Armazena o resultado processado (ex.: HTML gerado por PHP) como um arquivo estático.
	- **TTL (Time To Live)**: Define por quanto tempo o cache é válido (ex.: 1 hora).
- **Vantagens**:
	- Reduz o uso do servidor e acelera a entrega.
- **Desvantagens**:
	- Conteúdo pode ficar desatualizado durante o TTL.
---
## **Cache de Queries**
- **Funcionamento**:
	- Armazena resultados de consultas ao banco de dados.
	- Exemplo: Uma query SQL complexa é salva em cache para evitar repetição.
- **Impacto**:
    
	```
	Front-end (Menos tráfego) ↔ Servidor Web
	Back-end (Menos uso) ↔ Servidor de Banco de Dados
	```
    
---
## **Validação e Atualização de Cache**
1. **Verificação de Modificação**:
	- O servidor verifica se o recurso foi alterado desde a última solicitação.
	- Se não houve mudanças, retorna um código `304 Not Modified`.
2. **TTL (Time To Live)**:
	- Define o tempo máximo que um recurso pode ficar em cache.
	- Exemplo: Cache de uma imagem expira após 24 horas.
---
## **Vantagens do Cache**
- **Desempenho**: Entrega rápida de conteúdo.
- **Redução de Custos**: Menos tráfego e menor necessidade de hardware.
- **Escalabilidade**: Suporta alto volume de acessos.
---
## **Desvantagens e Desafios**
- **Conteúdo Desatualizado**: Risco de exibir informações antigas se o TTL não for ajustado.
- **Gerenciamento Complexo**: Configurar TTLs e políticas de invalidação exige cuidado.
- **Criptografia**: Recursos HTTPS dificultam o cache em proxies tradicionais.
---
## **Casos de Uso Práticos**
1. **E-commerce**:
	- CDNs para imagens de produtos.
	- Cache de páginas de catálogo (TTL de 1 hora).
2. **Redes Sociais**:
	- Cache em RAM para posts populares.
3. **APIs**:
	- Cache de respostas JSON para reduzir carga no backend.
---
## **Conclusão**
O cache é uma ferramenta poderosa para equilibrar desempenho, custo e atualização de conteúdo. Seja em navegadores, CDNs ou servidores, sua implementação estratégica é crucial para sistemas escaláveis e eficientes. Entender as diferenças entre cache estático e dinâmico, além de dominar conceitos como TTL e validação, permite otimizar recursos técnicos e oferecer uma experiência rápida aos usuários.