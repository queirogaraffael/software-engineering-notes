O **Docker executor** no GitLab Runner é um tipo de executor que usa **containers Docker** para rodar os jobs do seu pipeline. Ele é um dos modos mais usados por ser **portável, isolado e fácil de configurar**.
### O que é um executor no GitLab Runner?
Um executor é o ambiente onde o GitLab Runner executa os jobs definidos no `.gitlab-ci.yml`. O GitLab Runner suporta vários tipos de executor:
- `shell`
- `docker`
- `docker+machine`
- `kubernetes`
- `ssh`
- `virtualbox`, entre outros.
---
### E o Docker executor?
O **Docker executor** executa cada job em **um container Docker separado**, baseado em uma imagem que você define no `.gitlab-ci.yml`. Exemplo:
```yaml
job_de_teste:
  image: maven:3.9.3-eclipse-temurin-17
  script:
    - mvn test
```
Nesse exemplo, o GitLab Runner usa a imagem `maven:3.9.3-eclipse-temurin-17` para criar um container temporário e executar o script `mvn test`.
---
### Vantagens do Docker executor
- **Isolamento:** Cada job roda em um container separado.
- **Consistência:** O ambiente sempre começa limpo e previsível.
- **Portabilidade:** Você pode executar localmente o mesmo ambiente que roda no CI.
- **Rapidez em pipelines bem configurados** (com cache).
---
### Pré-requisitos
Para usar o Docker executor, você precisa:
- Ter o Docker instalado e rodando no host onde o GitLab Runner está instalado.
- Registrar o runner com o executor `docker`.
---
### Registro do Runner com Docker executor (exemplo):
```bash
gitlab-runner register \
  --url https://gitlab.com/ \
  --registration-token SEU_TOKEN \
  --executor docker \
  --description "docker-runner" \
  --docker-image alpine:latest
```