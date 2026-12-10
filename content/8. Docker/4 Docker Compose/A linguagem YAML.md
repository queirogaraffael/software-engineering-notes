### **1. O que é YAML?**
YAML (_YAML Ain't Markup Language_) é uma linguagem de serialização de dados legível por humanos, usada para criar arquivos de configuração. É amplamente utilizada no Docker, especialmente em arquivos **Docker Compose**, para definir serviços, redes, volumes e outras configurações de forma estruturada e simplificada.
### **Características Principais:**
- **Legibilidade:** Sintaxe clara, usando indentação e símbolos intuitivos.
- **Estrutura Hierárquica:** Organiza dados em pares de chave-valor, listas e mapas.
- **Extensão de Arquivo:** `.yml` ou `.yaml`.
---
### **2. Estrutura Básica de um Arquivo YAML**
### **Indentação**
- **Espaços:** Use **2 ou 4 espaços** para indentação (não use tabs).
- **Hierarquia:** A indentação define a relação entre elementos (ex.: serviços em Docker Compose).
### **Comentários**
- Linhas começando com `#` são comentários.
    
	```yaml
	# Este é um comentário
	version: "3.9"
	```
    
---
### **3. YAML no Docker Compose**
O Docker Compose usa um arquivo YAML (geralmente `docker-compose.yml`) para orquestrar múltiplos containers. Abaixo, os elementos essenciais:
### **Estrutura Básica:**
```yaml
version: "3.9"  # Versão do Docker Compose
services:        # Define os serviços (containers)
  web:           # Nome do serviço
    image: nginx:latest  # Imagem do container
    ports:
      - "80:80"  # Mapeamento de portas
volumes:         # Volumes para persistência de dados
  meu_volume:
networks:        # Redes personalizadas
  minha_rede:
```
---
### **4. Principais Diretivas para Serviços**
Cada serviço em `services` representa um container. Diretivas comuns:
### **image**
- Define a imagem Docker a ser usada.
    
	```yaml
	services:
	  web:
	    image: nginx:latest
	```
    
### **ports**
- Mapeia portas do container para o host (`HOST:CONTAINER`).
    
	```yaml
	ports:
	  - "8080:80"   # Porta 80 do container → 8080 do host
	  - "443:443"    # Mapeamento direto
	```
    
### **volumes**
- Monta volumes ou diretórios do host no container.
    
	```yaml
	volumes:
	  - ./dados:/app/dados   # Diretório local para o container
	  - meu_volume:/app      # Volume nomeado
	```
    
### **environment**
- Define variáveis de ambiente.
    
	```yaml
	environment:
	  - MYSQL_ROOT_PASSWORD=senha123
	  - DEBUG=true
	```
    
### **depends_on**
- Define dependências entre serviços (ordem de inicialização).
    
	```yaml
	services:
	  web:
	    depends_on:
	      - db
	  db:
	    image: postgres:14
	```
    
### **networks**
- Conecta o serviço a uma rede personalizada.
    
	```yaml
	services:
	  web:
	    networks:
	      - minha_rede
	networks:
	  minha_rede:
	```
    
---
### **5. Tipos de Dados em YAML**
### **Strings**
- Podem ser escritas sem aspas, a menos que contenham caracteres especiais.
    
	```yaml
	nome: nginx
	descricao: "Servidor Web NGINX"
	```
    
### **Números**
- Reconhecidos automaticamente.
    
	```yaml
	porta: 8080
	```
    
### **Listas**
- Usam hífens () para itens.
    
	```yaml
	ports:
	  - "80:80"
	  - "443:443"
	```
    
### **Mapas (Objetos)**
- Pares de chave-valor aninhados.
    
	```yaml
	redis:
	  image: redis:alpine
	  restart: always
	```
    
---
### **6. Exemplo Completo**
```yaml
version: "3.9"
services:
  web:
    image: nginx:latest
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html
    depends_on:
      - db
  db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: senha123
    volumes:
      - postgres_data:/var/lib/postgresql/data
volumes:
  postgres_data:
```
### **Explicação:**
- **web:** Serviço que roda um container NGINX, mapeando a porta 80 e montando um diretório local.
- **db:** Serviço PostgreSQL com volume para persistência de dados.
- **depends_on:** O serviço `web` inicia após `db`.
---
### **7. Erros Comuns**
1. **Indentação Incorreta:** Usar tabs ou número errado de espaços.
2. **Chaves sem Dois-Pontos:** `image nginx` (errado) vs. `image: nginx` (correto).
3. **Tipos de Dados:** Não usar aspas em strings com `:` ou `#`.
4. **Versão Incompatível:** Usar uma versão do Compose não suportada.
---
### **8. Conclusão**
YAML é essencial para definir infraestruturas Docker de forma reproduzível e organizada. Com uma sintaxe intuitiva, permite configurar serviços, redes e volumes em poucas linhas. Pratique criando arquivos `docker-compose.yml` e explore mais diretivas (ex.: `build`, `restart`, `env_file`) para dominar o uso do Docker Compose.
**Recursos Adicionais:**
- [Documentação do Docker Compose](https://docs.docker.com/compose/)
- [YAML Tutorial (em inglês)](https://yaml.org/spec/1.2.2/)