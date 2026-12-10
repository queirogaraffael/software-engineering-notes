Este documento explica como escolher imagens no Docker Hub de forma eficiente, com foco em tags, segurança e boas práticas. Usaremos imagens Java (JDK) como exemplo para ilustrar os conceitos.
---
## **1. O que é o Docker Hub?**
O Docker Hub é um repositório público de imagens Docker pré-construídas, onde você encontra bases prontas para aplicações (como Java, Python, Node.js) e serviços (como MySQL, Redis).
- **Exemplo**: A imagem `[openjdk](https://hub.docker.com/_/openjdk)` é usada para aplicações Java.
---
## **2. Imagens Oficiais vs. Não Oficiais**
### **Imagens Oficiais**
- São mantidas por organizações ou projetos oficiais (ex: OpenJDK, MySQL, Nginx).
- Marcadas com `[OK]` ou `Official Image` no Docker Hub.
- **Vantagens**: Seguras, atualizadas e documentadas.
- **Exemplo**: `openjdk:17-jdk` (imagem oficial do Java 17).
### **Imagens Não Oficiais**
- Criadas pela comunidade ou terceiros.
- **Cuidado**: Podem conter vulnerabilidades ou configurações inseguras.
- **Exemplo**: `randomuser/java-app:latest` (imagem não verificada).
---
## **3. Como Escolher a Imagem Correta?**
### **Passo 1: Identifique Sua Necessidade**
- **Exemplo JDK**:
	- Você precisa de uma JDK (para compilar código) ou JRE (só para executar)?
	- Qual versão do Java? (11, 17, 21).
### **Passo 2: Prefira Imagens Oficiais**
- **Exemplo seguro**: `openjdk:17-jdk` (JDK oficial Java 17).
- **Exemplo inseguro**: `alpine-java:latest` (não oficial e sem garantias).
---
## **4. Entendendo as Tags**
As **tags** são versões ou variantes de uma imagem. Elas definem:
- **Versão do software** (ex: `17`, `11`).
- **Tipo de imagem** (ex: `jdk`, `jre`, `slim`, `alpine`).
- **Sistema operacional** (ex: `alpine`, `buster`).
### **Tags Comuns em Imagens JDK**
|   |   |   |   |
|---|---|---|---|
|Tag|Descrição|Tamanho|Uso Recomendado|
|`openjdk:17-jdk`|JDK completo (Java 17) com Debian|~500MB|Desenvolvimento|
|`openjdk:17-jdk-slim`|JDK com bibliotecas essenciais|~250MB|Produção (balanceado)|
|`openjdk:17-jre`|Apenas JRE (sem compilador)|~200MB|Produção (leve)|
|`openjdk:17-alpine`|JDK em Alpine Linux (ultra-leve)|~150MB|Produção (otimizada)|
|`openjdk:latest`|Última versão estável (pode mudar!)|Variável|Evite em produção|
---
## **5. Por Que Evitar a Tag** `**latest**`**?**
- `**latest**` é uma tag móvel que sempre aponta para a "última versão".
- **Risco**: Seu container pode quebrar após atualizações não testadas.
- **Solução**: Use tags fixas (ex: `openjdk:17-jdk-slim`).
---
## **6. Segurança: Verifique Vulnerabilidades**
1. **Docker Scout**: Ferramenta do Docker para escanear imagens.
2. **Exemplo de comando**:
    
	```bash
	docker scout quickview openjdk:17-jdk-slim
	```
    
3. **Priorize imagens pequenas**: Menos bibliotecas = menos riscos.
---
## **7. Boas Práticas para Escolher Imagens**
1. **Prefira imagens oficiais**.
2. **Use tags específicas** (ex: `17-jdk-slim` em vez de `latest`).
3. **Escolha imagens mínimas** (ex: `alpine` ou `slim`).
4. **Atualize regularmente** (versões antigas podem ter falhas).
---
## **8. Exemplo Prático: Dockerfile para Java**
```
# Imagem oficial, tag específica e variante slim
FROM openjdk:17-jdk-slim
WORKDIR /app
# Copia o .jar (pré-compilado)
COPY target/app.jar .
# Define variáveis de ambiente
ENV JAVA_OPTS="-Xmx512m"
# Executa como usuário não-root
RUN adduser --system --group appuser
USER appuser
# Comando para iniciar a aplicação
CMD ["java", "-jar", "app.jar"]
```
---
## **9. Passo a Passo: Como Procurar Imagens**
1. **No Docker Hub**:
	- Acesse [hub.docker.com](https://hub.docker.com/).
	- Busque por `openjdk`.
	- Na página da imagem, clique em **Tags** para ver todas as opções.
2. **Via linha de comando**:
    
	```bash
	docker search openjdk
	docker pull openjdk:17-jdk-slim
	```
    
---
## **10. Resumo dos Principais Pontos**
|   |   |   |
|---|---|---|
|Conceito|Descrição|Exemplo JDK|
|**Imagem Oficial**|Mantida pelo projeto original|`openjdk`|
|**Tag Específica**|Versão fixa e estável|`17-jdk-slim`|
|**Variante Leve**|Reduz tamanho e vulnerabilidades|`alpine`, `slim`|
|**Segurança**|Escaneie imagens e evite `latest`|`docker scout`|
---
## **Dica Final**
Sempre teste a imagem em um ambiente de staging antes de usar em produção.
Documente a imagem e tag usadas no seu projeto para garantir reprodutibilidade!
---
  
[[A diferença entre as tags slim e alpine]]