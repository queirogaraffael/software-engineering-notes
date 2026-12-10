![[1. Engenharia de Software/attachments/3b8ad667-dac8-4523-8328-a0655f6ef4f2/Attachments/image.png|image.png]]
### **1. O que é uma Rede no Docker?**
As redes no Docker permitem que containers se comuniquem entre si, com o host (máquina física/virtual) ou com redes externas. Cada container pode ser conectado a uma ou mais redes, isolando ou compartilhando o tráfego de acordo com a necessidade.
### **Principais Objetivos:**
- **Isolamento:** Separar ambientes (ex.: desenvolvimento, produção).
- **Comunicação Segura:** Permitir que containers específicos troquem dados.
- **Integração com Serviços Externos:** Conectar containers à internet ou a redes locais.
---
### **2. Tipos de Redes no Docker**
O Docker oferece drivers de rede pré-definidos para diferentes cenários:
### **a. Rede Bridge (Padrão)**
- **Propósito:** Comunicação entre containers no **mesmo host**.
- **Funcionamento:**
	- O Docker cria uma rede bridge padrão (`bridge`) automaticamente.
	- Containers conectados a essa rede podem se comunicar via IP interno.
- **Exemplo:**
    
	```bash
	# Criar uma rede bridge personalizada
	docker network create minha_bridge
	```
    
### **b. Rede Host**
- **Propósito:** Remover o isolamento de rede entre container e host.
- **Funcionamento:**
	- O container usa a rede do host diretamente (não há NAT ou mapeamento de portas).
	- Ideal para alto desempenho, mas sem isolamento.
- **Exemplo:**
    
	```bash
	docker run --network host nginx
	```
    
### **c. Rede None**
- **Propósito:** Desativar toda a rede do container.
- **Uso:** Containers que não precisam de acesso à rede (ex.: processamento offline).
    
	```bash
	docker run --network none meu_container
	```
    
### **d. Rede Overlay**
- **Propósito:** Comunicação entre containers em **hosts diferentes** (ex.: Docker Swarm).
- **Funcionamento:**
	- Cria uma rede distribuída entre múltiplos nós de um cluster.
	- Usada em ambientes de orquestração.
### **e. Rede Macvlan**
- **Propósito:** Atribuir um endereço MAC único ao container, fazendo-o aparecer como um dispositivo físico na rede.
- **Uso:** Integração direta com redes locais (ex.: IoT, legacy systems).
---
### **3. Gerenciamento de Redes via CLI**
Comandos básicos para gerenciar redes:
### **Listar Redes**
```bash
docker network ls
```
### **Criar uma Rede**
```bash
# Sintaxe: docker network create [--driver DRIVER] NOME
docker network create --driver bridge minha_rede
```
### **Inspecionar uma Rede**
```bash
docker network inspect minha_rede
```
### **Conectar um Container a uma Rede**
```bash
# Durante a execução:
docker run --network minha_rede nginx
# Em um container já existente:
docker network connect minha_rede meu_container
```
### **Remover uma Rede**
```bash
docker network rm minha_rede
```
---
### **4. Redes no Docker Compose (YAML)**
No Docker Compose, as redes são definidas no arquivo `docker-compose.yml`. Exemplo:
```yaml
version: "3.9"
services:
  web:
    image: nginx
    networks:
      - frontend
  db:
    image: postgres:14
    networks:
      - backend
networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
```
### **Explicação:**
- Dois serviços (`web` e `db`) estão isolados em redes diferentes (`frontend` e `backend`).
- Containers na mesma rede podem se comunicar usando o **nome do serviço** como hostname (ex.: `web` pode acessar `db` via `db:5432`).
---
### **5. Comunicação Entre Containers**
### **Em uma Mesma Rede:**
- Use o **nome do serviço** (Docker Compose) ou **nome do container** (CLI) como hostname.
- Exemplo: Se um serviço chamado `api` está na rede `backend`, outro container na mesma rede pode acessá-lo via `http://api:3000`.
### **Entre Redes Diferentes:**
- Containers em redes diferentes não se comunicam diretamente.
- Soluções:
	- Conectar o container a múltiplas redes.
	- Usar um proxy (ex.: Nginx, Traefik).
---
### **6. Exemplo Prático: Dois Containers em Comunicação**
```yaml
version: "3.9"
services:
  app:
    image: minha_app
    networks:
      - rede_app
    ports:
      - "8080:80"
  database:
    image: mysql:8.0
    networks:
      - rede_app
    environment:
      MYSQL_ROOT_PASSWORD: senha123
networks:
  rede_app:
    driver: bridge
```
### **Funcionamento:**
- `app` e `database` estão na mesma rede (`rede_app`).
- O serviço `app` pode acessar o MySQL via `database:3306`.
---
### **7. Problemas Comuns e Soluções**
1. **Container Não Encontrado na Rede:**
	- Verifique se ambos estão na mesma rede.
	- Use `docker network inspect` para ver os containers conectados.
2. **Portas Bloqueadas:**
	- Confira firewalls (host ou rede) e regras de segurança.
3. **DNS Interno Não Funciona:**
	- Reinicie os containers ou a rede.
---
### **8. Conclusão**
As redes do Docker são fundamentais para criar ambientes isolados e seguros, permitindo comunicação controlada entre containers. Domine os conceitos de drivers de rede, Docker Compose e comandos CLI para projetar infraestruturas escaláveis e eficientes.
**Recursos Adicionais:**
- [Documentação Oficial do Docker sobre Redes](https://docs.docker.com/network/)
- [Tutorial: Redes no Docker Compose](https://docs.docker.com/compose/networking/)