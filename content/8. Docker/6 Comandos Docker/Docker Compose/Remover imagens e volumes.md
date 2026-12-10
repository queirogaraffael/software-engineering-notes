O comando `docker-compose down` pode remover **containers, redes e volumes anônimos** associados ao `docker-compose.yml`. Mas, se quiser remover tudo, incluindo **imagens e volumes nomeados**, você precisa usar algumas flags extras.
---
## **🔥 Remover Containers, Redes e Volumes Anônimos**
```
docker-compose down
```
✅ Isso remove os **containers** e **redes** criados pelo `docker-compose up`.
❌ **Não remove imagens** e **volumes nomeados**.
---
## **🗑️ Remover Containers, Imagens e Volumes**
Se quiser **remover também as imagens**, use:
```
docker-compose down --rmi all
```
✅ Isso remove:
✔ Containers
✔ Redes
✔ **Imagens** criadas pelo `docker-compose`
❌ **Não remove volumes nomeados**
---
## **🔥 Remover Tudo (Containers, Imagens e Volumes)**
Se quiser **remover TUDO**, incluindo **volumes nomeados**:
```
docker-compose down --rmi all --volumes
```
✅ Isso remove:
✔ Containers
✔ Redes
✔ Imagens
✔ **Volumes nomeados**
⚠ **Cuidado**: Se os volumes armazenam dados importantes (como banco de dados), esse comando **apagará tudo permanentemente**.
---
## **🔥 Remover Todos os Volumes Manualmente**
Se quiser remover **TODOS os volumes do Docker**, independentemente do `docker-compose`:
```
docker volume prune -f
```
Isso remove **todos os volumes que não estão em uso por containers ativos**.
Se quiser remover **absolutamente todos os volumes**, incluindo os que estão em uso:
```
docker volume rm $(docker volume ls -q)
```
⚠ **Cuidado!** Isso pode apagar bancos de dados e arquivos importantes.
---
## **🔥 Remover Todas as Imagens do Docker**
Se quiser remover **todas as imagens do sistema**, execute:
```
docker rmi $(docker images -q) -f
```
⚠ **Isso apagará todas as imagens locais** e pode exigir que você as baixe novamente.
---
## **📌 Conclusão**
|   |   |
|---|---|
|Comando|O que remove?|
|`docker-compose down`|Containers + redes|
|`docker-compose down --rmi all`|Containers + redes + imagens|
|`docker-compose down --rmi all --volumes`|Containers + redes + imagens + volumes nomeados|
|`docker volume prune -f`|Volumes **não utilizados**|
|`docker volume rm $(docker volume ls -q)`|**Todos** os volumes|
|`docker rmi $(docker images -q) -f`|**Todas** as imagens|