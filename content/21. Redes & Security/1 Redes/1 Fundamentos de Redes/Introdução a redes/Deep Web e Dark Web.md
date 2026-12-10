A **Deep Web** e a **Dark Web** são camadas da internet que muitas vezes geram confusão. Entenda suas diferenças, funcionamento e impacto:
---
## **Internet vs. Web: Não são a mesma coisa!**
- **Internet**: Infraestrutura física global de redes interconectadas (cabos, servidores, roteadores).
- **Web (World Wide Web)**: Um **serviço** que roda na Internet, composto por páginas e sites acessíveis via navegadores.
	- Exemplos de outros serviços na Internet: Email, FTP, VoIP.
---
## **O que é a Deep Web?**
### **Definição**
- Parte da **Web não indexada** por mecanismos de busca como Google, Bing ou Yahoo.
- **Por que não é indexada?**
	- Sites bloqueados por `robots.txt`: Arquivo que instrui buscadores a não rastrear páginas específicas.
	- Conteúdo protegido por login (ex.: e-mails, bancos online).
	- Páginas dinâmicas (ex.: resultados de buscas internas).
### **Características**
- **Não é necessariamente ilegal**: Inclui dados acadêmicos, bancos de dados governamentais, intranets corporativas.
- **Acesso**: Requer conhecimento do endereço (URL) exato e credenciais, quando aplicável.
### **Exemplos de Conteúdo**
- Extratos bancários online.
- Bases de dados médicas.
- Documentos internos de empresas.
---
## **O que é a Dark Web?**
### **Definição**
- Subconjunto da **Deep Web** que exige **ferramentas especiais** para acesso, garantindo anonimato e criptografia.
- **Principais características**:
	- Sites com domínios não convencionais (ex.: `.onion`, `.i2p`).
	- Uso de redes overlay como **Tor (The Onion Router)** ou **I2P (Invisible Internet Project)**.
### **Como Funciona o Acesso?**
1. **Navegadores Especiais**:
	- Ex.: _Tor Browser_ (roteamento em camadas, como uma "cebola", para mascarar o IP do usuário).
2. **Criptografia**:
	- Dados são criptografados múltiplas vezes para evitar rastreamento.
### **Conteúdo e Riscos**
- **Uso legítimo**: Comunicação de ativistas em regimes opressores, denúncias anônimas (ex.: SecureDrop).
- **Uso ilegal**: Mercados negros (drogas, armas), vazamento de dados, hacking.
- **Perigos**: Exposição a malware, fraudes e atividades criminosas.
---
## **Comparação: Surface Web vs. Deep Web vs. Dark Web**
|   |   |   |   |
|---|---|---|---|
|**Camada**|**Acesso**|**Indexação**|**Exemplos**|
|**Surface Web**|Público, via buscadores|Totalmente indexada|Sites de notícias, blogs, redes sociais|
|**Deep Web**|Restrito (URLs diretos/login)|Não indexada|E-mails, bancos de dados privados|
|**Dark Web**|Anônimo (ferramentas especiais)|Não indexada|Fóruns clandestinos, mercados `.onion`|
---
## **O papel do** `**robots.txt**`
- Arquivo de texto no servidor web que define quais páginas podem ou não ser rastreadas por mecanismos de busca.
- **Exemplo**:
    
	```
	User-agent: *
	Disallow: /private/
	Disallow: /admin/
	```
    
	- Bloqueia o acesso de buscadores às pastas `/private` e `/admin`.
---
## **Impacto e Riscos**
### **Deep Web**
- **Positivo**: Protege dados sensíveis (ex.: saúde, financeiros).
- **Negativo**: Pode abrigar conteúdo perigoso se mal configurada.
### **Dark Web**
- **Positivo**: Preserva privacidade e liberdade de expressão.
- **Negativo**: Facilita atividades ilegais e expõe usuários a riscos.
---
## **Precauções ao Explorar a Dark Web**
1. **Use VPN + Tor**: Camadas extras de anonimato.
2. **Não compartilhe dados pessoais**.
3. **Evite downloads**: Arquivos podem conter malware.
4. **Conheça as leis locais**: Acesso a certos conteúdos pode ser crime.
---
## **Conclusão**
A **Deep Web** é uma parte vasta e majoritariamente benigna da web, focada em privacidade e segurança. Já a **Dark Web**, embora útil em contextos específicos, carrega riscos significativos. Entender essas camadas ajuda a navegar com consciência e evitar armadilhas. Lembre-se: nem tudo que é invisível aos buscadores é ilegal, mas a discrição e a cautela são essenciais.