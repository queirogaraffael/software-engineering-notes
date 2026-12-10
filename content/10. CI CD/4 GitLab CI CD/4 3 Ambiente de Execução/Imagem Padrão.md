O **GitLab Runner** não tem uma única "imagem padrão" fixa, pois ele pode ser configurado  
para usar diferentes tipos de executores (runners) e imagens Docker, dependendo do ambiente e das necessidades do projeto. No entanto, quando você usa o **Docker executor** (um dos tipos mais comuns de executores), o GitLab Runner utiliza uma imagem Docker para criar o ambiente onde os jobs da pipeline serão executados.
### Imagem padrão para o Docker executor
Se você não especificar uma imagem Docker no arquivo `.gitlab-ci.yml`, o GitLab Runner usará uma imagem padrão.
![[1. Engenharia de Software/attachments/02b9d700-874b-4e78-aba1-f19b3b374422/Attachments/image.png|image.png]]
Essa imagem padrão depende da configuração do runner, mas geralmente é:
- `**ruby:2.7**`: Em versões mais antigas do GitLab Runner, a imagem padrão era `ruby:2.7`, que é uma imagem baseada em Linux com Ruby instalado.
- `**alpine:latest**`: Em algumas configurações, o GitLab Runner pode usar `alpine:latest`, que é uma imagem Linux minimalista.
No entanto, **não é recomendado confiar na imagem padrão**, pois ela pode variar dependendo da configuração do runner ou da versão do GitLab. Sempre defina explicitamente a imagem Docker que você deseja usar no seu arquivo `.gitlab-ci.yml`.
### Como definir uma imagem no `.gitlab-ci.yml`
Para evitar surpresas, você deve especificar a imagem Docker que deseja usar no seu arquivo de configuração da pipeline. Por exemplo:
```yaml
image: alpine:latest
stages:
  - build
build_job:
  stage: build
  script:
    - echo "Executando o job em um contêiner Alpine Linux"
```
Neste exemplo, o job será executado em um contêiner baseado na imagem `alpine:latest`.
### Imagens comuns usadas no GitLab Runner
Aqui estão algumas imagens Docker populares que as pessoas costumam usar com o GitLab Runner:
1. `**alpine:latest**`: Uma imagem Linux minimalista, ideal para jobs que precisam de um ambiente leve.
2. `**ubuntu:latest**`: Uma imagem baseada no Ubuntu, útil para jobs que precisam de um ambiente Linux completo.
3. `**node:latest**`: Uma imagem com Node.js instalado, usada para projetos JavaScript/TypeScript.
4. `**python:latest**`: Uma imagem com Python instalado, usada para projetos Python.
5. `**docker:latest**`: Uma imagem que inclui o Docker, usada para jobs que precisam construir ou manipular contêineres Docker.
### Como verificar a imagem padrão do seu runner
Se você estiver curioso para saber qual imagem padrão está sendo usada pelo seu runner, você pode adicionar um job simples ao seu `.gitlab-ci.yml` para imprimir informações sobre o sistema:
```
check_image:
  script:
    - cat /etc/os-release
    - uname -a
```
Isso mostrará o sistema operacional e outras informações sobre o ambiente onde o job está sendo executado.
### Resumo
- O GitLab Runner não tem uma única imagem padrão fixa.
- Se você não especificar uma imagem no `.gitlab-ci.yml`, o runner pode usar algo como `ruby:2.7` ou `alpine:latest`, dependendo da configuração.
- Sempre defina explicitamente a imagem Docker que deseja usar no seu arquivo `.gitlab-ci.yml` para evitar comportamentos inesperados.