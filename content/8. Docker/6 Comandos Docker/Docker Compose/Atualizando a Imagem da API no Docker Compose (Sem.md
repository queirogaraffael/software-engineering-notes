Se você **modificou sua API localmente** e precisa **reconstruir a imagem no Docker Compose sem parar tudo**, pode seguir este processo:
---
## **🔥 Atualizando a Imagem da API no Docker Compose (Sem Parar Tudo)**
Quando você faz mudanças no código da API e precisa gerar **uma nova imagem**, deve **forçar a reconstrução** apenas desse serviço.
### **1️⃣ Reconstruir Apenas a Imagem da API e Substituir o Container**
```
docker-compose up -d --no-deps --build nome-da-api
// nome-da-api -> opcional
```

> 📌 Explicação do comando:
> 
> - `d` → Mantém os containers rodando em segundo plano.
> - `-no-deps` → Não reinicia os containers dependentes.
> - `-build` → **Reconstrói a imagem do serviço** antes de reiniciá-lo.
Isso faz com que **somente o container da API** seja **reconstruído e reiniciado** com a nova imagem.
---
### **2️⃣ Verificar se a Atualização Foi Aplicada**
Depois do comando, você pode verificar se o container foi recriado com a nova imagem:
```
docker ps
```
Ou checar as imagens disponíveis:
```
docker images
```
Se quiser ver os logs para garantir que a API está rodando corretamente:
```
docker-compose logs -f nome-da-api
```
---
## **🔥 E se quiser remover a imagem antiga?**
Se quiser garantir que a imagem antiga da API não fique ocupando espaço, pode remover manualmente:
```
docker image prune -f
```
Isso **deleta todas as imagens não utilizadas** pelo Docker.
---
## **💡 Resumo**
|   |   |
|---|---|
|Ação|Comando|
|**Reconstruir apenas a imagem da API e reiniciar o container**|`docker-compose up -d --no-deps --build nome-da-api`|
|**Verificar containers rodando**|`docker ps`|
|**Ver logs do serviço atualizado**|`docker-compose logs -f nome-da-api`|
|**Remover imagens antigas**|`docker image prune -f`|
🚀 Esse processo **reconstrói só a API**, sem afetar os outros containers! Se precisar de mais detalhes, só falar. 😊