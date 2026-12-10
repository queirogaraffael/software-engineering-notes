Docker volumes são uma forma de persistir dados gerados e utilizados por containers Docker. Eles permitem que você armazene dados fora do container, para que os dados não sejam perdidos quando o container é removido ou recriado.
Aqui estão alguns pontos principais sobre volumes Docker:
1. **Persistência de Dados**: Dados armazenados em volumes são mantidos no sistema de arquivos do host e não são removidos quando o container é removido. Isso é útil para armazenar dados de banco de dados, logs, e outros arquivos que precisam ser preservados entre reinicializações de containers.
2. **Compartilhamento de Dados**: Volumes podem ser compartilhados entre múltiplos containers. Isso permite que diferentes containers acessem e modifiquem os mesmos dados.
3. **Facilidade de Backup e Restauração**: Como os volumes são armazenados no sistema de arquivos do host, é mais fácil fazer backup e restaurar dados armazenados em volumes.
4. **Separação de Dados e Código**: Usar volumes ajuda a manter uma separação clara entre o código do container e os dados que o container usa. Isso facilita atualizações e manutenção do código sem afetar os dados persistentes.
5. **Tipo de Armazenamento**: Volumes são armazenados em um diretório específico no sistema de arquivos do host (geralmente `/var/lib/docker/volumes/`), mas você também pode definir volumes em diretórios específicos ou usar volumes em rede.
Para criar e usar volumes, você pode usar os comandos Docker `docker volume create`, `docker run -v`, e `docker-compose.yml` para definir volumes em seus arquivos de configuração de serviço.
### Exemplo de Uso
**Criar um volume:**
```bash
docker volume create meu-volume
```
**Usar um volume em um container:**
```bash
docker run -d -v meu-volume:/app/data my-image
```
Neste exemplo, o volume `meu-volume` é montado no diretório `/app/data` dentro do container.
**Definir um volume em** `**docker-compose.yml**`**:**
```yaml
version: '3'
services:
  app:
    image: my-image
    volumes:
      - meu-volume:/app/data
volumes:
  meu-volume:
```
Isso configura o serviço `app` para usar o volume `meu-volume` no diretório `/app/data`.
Se precisar de mais detalhes ou ajuda com um cenário específico, é só avisar!
  
  
- É interessante caso você utilizar o linux, criar um volume antes de criar um container para a imagem do linux.
  
![[1. Engenharia de Software/attachments/6ca07464-a0e4-4ecf-983f-28ddc6b6c108/Attachments/Untitled.png|Untitled.png]]