## **1. Introdução**
O comando `CMD` em um Dockerfile define o comando padrão executado quando um container é iniciado a partir da imagem. Ele pode ser sobrescrito durante a execução do container usando `docker run [imagem] [comando]`.
- **Propósito**: Especificar o processo principal do container.
- **Localização**: Geralmente é colocado no final do Dockerfile.
- **Formas de uso**:
	- Forma **exec** (recomendada): `CMD ["executável", "param1", "param2"]`.
	- Forma **shell**: `CMD comando param1 param2`.
	- Parâmetros para `ENTRYPOINT`: `CMD ["param1", "param2"]`.
---
## **2. Sintaxe e Exemplos**
### **Forma Exec (Recomendada)**
```
CMD ["executável", "argumento1", "argumento2"]
```
- **Exemplo 1**: Executar um script Python.
    
	```
	CMD ["python3", "app.py"]
	```
    
- **Exemplo 2**: Iniciar um servidor Nginx.
    
	```
	CMD ["nginx", "-g", "daemon off;"]
	```
    
### **Forma Shell**
```
CMD comando argumento1 argumento2
```
- **Exemplo**:
    
	```
	CMD echo "Hello, Docker!"
	```
    
### **CMD como Parâmetros para ENTRYPOINT**
Se o Dockerfile tem um `ENTRYPOINT`, o `CMD` fornece argumentos padrão para ele:
```
ENTRYPOINT ["/caminho/para/script.sh"]
CMD ["arg1", "arg2"]
```
---
## **3. Regras Importantes**
- Apenas **um** `**CMD**` é válido no Dockerfile (o último prevalece).
- Para comandos complexos, prefira a forma **exec** para evitar problemas com sinais (ex: `SIGTERM`).
- Use a forma **shell** se precisar de variáveis de ambiente ou substituição de comandos:
    
	```
	CMD echo $VAR
	```
    
---
## **4. Exemplo Completo de Dockerfile**
```
FROM alpine:latest
# Instala dependências
RUN apk add --no-cache python3
# Copia o aplicativo
COPY app.py /app/
# Define o diretório de trabalho
WORKDIR /app
# Comando padrão ao iniciar o container
CMD ["python3", "app.py"]
```
---
## **5. Sobrescrevendo o CMD**
Ao executar o container, você pode substituir o `CMD`:
```bash
docker run minha-imagem python3 app.py --debug
```
---
## **6. CMD vs ENTRYPOINT**
- `ENTRYPOINT`: Define o comando base que **não pode ser sobrescrito** (a menos que usado `-entrypoint`).
- `CMD`: Define argumentos padrão para o `ENTRYPOINT` ou comando executável.
**Exemplo Combinado**:
```
ENTRYPOINT ["/app/start.sh"]
CMD ["--mode=production"]
```
---
## **7. Erros Comuns**
- **Múltiplos** `**CMD**`: Apenas o último será considerado.
- **Esquecer o executável no** `**CMD**`:
    
	```
	CMD ["app.py"]  # Erro: "app.py" não é um executável.
	```
    
- **Usar shell para comandos longos**: Prefira scripts externos.
---
## **8. Melhores Práticas**
1. Use a forma **exec** para melhor controle de sinais.
2. Para comandos complexos, crie um script e use `CMD` para executá-lo.
3. Documente o propósito do `CMD` no Dockerfile.
---
  
[[Explicação do CMD no Dockerfile para Java]]