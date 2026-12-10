Os comandos `COPY` e `ADD` são fundamentais para incluir arquivos e diretórios em uma imagem Docker. Ambos têm propósitos semelhantes, mas **diferenças críticas** que impactam segurança, desempenho e clareza. Vamos explorá-los em detalhes, usando uma aplicação Java como exemplo.
---
## **1.** `**COPY**`**: Simplicidade e Clareza**
### **O que faz?**
Copia arquivos ou diretórios **do host (sua máquina)** para o **diretório de trabalho da imagem Docker**.
**Recomendação**: Use `COPY` na maioria dos casos. É explícito e evita comportamentos inesperados.
### **Sintaxe:**
```
COPY <origem_no_host> <destino_na_imagem>
```
### **Casos de Uso Comuns:**
### **Exemplo 1: Copiar arquivo único**
```
COPY Main.java /app/src/
```
- Copia `Main.java` do host para `/app/src/` na imagem.
### **Exemplo 2: Copiar diretório inteiro**
```
COPY . /app
```
- Copia **todo o conteúdo do diretório atual** (incluindo subdiretórios) para `/app` na imagem.
### **Exemplo 3: Copiar com wildcards**
```
COPY *.jar /app/libs/
```
- Copia todos os arquivos `.jar` do host para `/app/libs/` na imagem.
---
## **2.** `**ADD**`**: Funcionalidades Extras (Cuidado!)**
### **O que faz?**
Além de copiar arquivos, o `ADD` tem comportamentos adicionais:
1. **Descompacta arquivos** automagicamente (ex: `.tar`, `.zip`).
2. **Faz download de URLs** (ex: `ADD <http://exemplo.com/arquivo.zip> /app`).
### **Sintaxe:**
```
ADD <origem> <destino_na_imagem>
```
### **Casos de Uso Válidos:**
### **Exemplo 1: Descompactar um arquivo**
```
ADD dependencias.tar.gz /app/libs/
```
- Descompacta `dependencias.tar.gz` e copia seu conteúdo para `/app/libs/`.
### **Exemplo 2: Copiar de URL (não recomendado)**
```
ADD <https://exemplo.com/app.jar> /app
```
- Faz download de `app.jar` e copia para `/app`.**Evite**: Prefira usar `RUN curl` ou `RUN wget` para downloads (mais controle sobre cache e validação).
---
## **3.** `**COPY**` **vs.** `**ADD**`**: Quando Usar Cada Um?**
|   |   |   |
|---|---|---|
|Característica|`COPY`|`ADD`|
|**Copiar arquivos locais**|✅ Ideal|⚠️ Funciona, mas menos claro|
|**Descompactar arquivos**|❌ Não suportado|✅ Útil para `.tar`, `.zip`, `.gz`|
|**Download de URLs**|❌ Não suportado|✅ Possível, mas **não recomendado**|
|**Clareza**|✅ Explícito e previsível|⚠️ Pode causar comportamentos inesperados|
---
## **4. Boas Práticas**
### **Regra Geral**
Prefira `COPY` sempre que possível. Use `ADD` **apenas** se precisar descompactar arquivos ou em casos muito específicos de URL.
### **Exemplo Java Seguro:**
```
# 1. Copia o código fonte
COPY src/ /app/src/
# 2. Copia o arquivo JAR compilado
COPY target/app.jar /app
# 3. Descompacta dependências (exemplo válido de ADD)
ADD libs/dependencias.tar.gz /app/libs/
```
### **O que Evitar:**
```
# Má prática: Usar ADD para copiar arquivos simples
ADD Main.java /app/src/
# Risco: Baixar JAR de uma URL não verificada
ADD <https://repositorio-inseguro.com/app.jar> /app
```
---
## **5. Problemas Comuns e Soluções**
### **Problema 1:** Permissões de arquivo alteradas
**Solução:** Defina permissões explicitamente após o `COPY`:
```
COPY scripts/ /app/scripts/
RUN chmod +x /app/scripts/startup.sh
```
### **Problema 2:** `ADD` falha ao descompactar
**Causa:** Formato não suportado (ex: `.rar`).
**Solução:** Descompacte manualmente no host ou use `RUN unzip`.
### **Problema 3:** Cache não atualizado
**Causa:** Alterações em arquivos copiados não invalidam o cache.
**Solução:** Use `.dockerignore` para excluir arquivos desnecessários.
---
## **6. Exemplo Completo (Aplicação Java)**
```
FROM openjdk:17-slim
# Define diretório de trabalho
WORKDIR /app
# Copia apenas o código fonte (ignora arquivos temporários)
COPY src/ ./src/
# Copia o arquivo de build (supondo que foi compilado localmente)
COPY target/app.jar .
# Descompacta bibliotecas essenciais (usando ADD de forma intencional)
ADD libs/dependencias.tar.gz ./libs/
# Instala dependências do sistema (exemplo de uso seguro de RUN)
RUN apt-get update && apt-get install -y some-library
# Define comando de execução
CMD ["java", "-jar", "app.jar"]
```
---
## **7.** `**.dockerignore**`**: Ignorando Arquivos**
Crie um arquivo `.dockerignore` para evitar copiar arquivos desnecessários (ex: `.git`, `node_modules`), melhorando desempenho e segurança:
```
# Exemplo .dockerignore
.git
Dockerfile
*.md
target/*.tmp
```
---
## **Resumo Final**
- `**COPY**`: Simples e seguro para a maioria dos cenários.
- `**ADD**`: Use apenas para descompactar arquivos ou em casos muito específicos.
- **Sempre**: Teste o comportamento após copiar arquivos e use `.dockerignore` para controle.