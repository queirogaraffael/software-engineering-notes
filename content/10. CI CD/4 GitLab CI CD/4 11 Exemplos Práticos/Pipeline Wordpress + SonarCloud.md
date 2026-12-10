Pipeline completo para um projeto WordPress com análise de qualidade via SonarCloud. Demonstra na prática o uso de anchors YAML, execução condicional por variável, `dependencies`, `when` e notificações de sucesso e falha.
## Contexto
O pipeline é controlado pela variável `EXECUTAR`, passada manualmente ou via trigger:
- `EXECUTAR == "qualidade"` — executa análise SonarCloud + validação do Docker Compose
- `EXECUTAR == "deploy"` — executa build, deploy, verificação e notificações
Isso permite acionar fluxos diferentes sem alterar o código do pipeline.
## Estrutura de stages
|Stage|Jobs|
|---|---|
|qualidade|sonarcloud-check, Verificar Compose|
|build|build|
|deploy|Deploy Wordpress, Verificar deploy|
|notificacao|Notificar Sucesso, Notificar Falha|
## Pipeline
```yaml
stages:
  - qualidade
  - build
  - deploy
  - notificacao
variables:
  SONAR_USER_HOME: "${CI_PROJECT_DIR}/.sonar"
  GIT_DEPTH: "0"
sonarcloud-check:
  stage: qualidade
  tags:
    - docker
  image:
    name: sonarsource/sonar-scanner-cli:latest
    entrypoint: [""]
  cache:
    key: "${CI_JOB_NAME}"
    paths:
      - .sonar/cache
  script:
    - sonar-scanner
  only: &varqualidade
    variables:
      - $EXECUTAR == "qualidade"
Verificar Compose:
  stage: qualidade
  only: *varqualidade
  tags:
    - shell
  script:
    - docker-compose config -q
    - echo $?
build:
  stage: build
  tags:
    - shell
  only:
    variables:
      - $EXECUTAR == "deploy"
  script:
    - |
        if [ -e "/storage/wordpress/html" ]
        then
          echo "o diretorio existe"
          sudo rsync -avh --progress wordpress/* /storage/wordpress/html/
        else
          echo "o diretorio nao existe, vamos cria-lo e fazer deploy"
          sudo mkdir -p /storage/wordpress/html/
          sudo rsync -avh --progress wordpress/* /storage/wordpress/html/
        fi
Deploy Wordpress: &deploy
  stage: deploy
  tags:
    - shell
  only:
    variables:
      - $EXECUTAR == "deploy"
  script:
    - sudo chown -R 33:33 /storage/wordpress/html/
    - docker-compose down
    - sleep 10
    - docker-compose up -d
Verificar deploy:
  <<: *deploy
  dependencies:
    - "Deploy Wordpress"
  script:
    - sleep 5
    - curl -v http://192.168.1.12:8000
    - echo $?
Notificar Sucesso:
  <<: *deploy
  stage: notificacao
  when: on_success
  script:
    - source notificacaoSucesso.sh
Notificar Falha:
  <<: *deploy
  stage: notificacao
  when: on_failure
  script:
    - source notificacaoFalha.sh
```
## Pontos técnicos relevantes
**Anchor** `**&varqualidade**` **em bloco** `**only**`
O anchor é declarado inline no job `sonarcloud-check` e reutilizado em `Verificar Compose` via `*varqualidade`. Evita repetir a condição de variável nos dois jobs de qualidade.
**Anchor** `**&deploy**` **em job completo**
O job `Deploy Wordpress` serve de template via `<<: *deploy`. Os jobs `Verificar deploy`, `Notificar Sucesso` e `Notificar Falha` herdam `stage`, `tags` e `only` dele. Cada um sobrescreve apenas o que precisa mudar (`script`, `stage`, `when`).
`**dependencies**` **em** `**Verificar deploy**`
Garante que o job só execute após `Deploy Wordpress` ter concluído, mesmo que estejam no mesmo stage. Também restringe quais artefatos ficam disponíveis para o job.
`**when: on_success**` **e** `**when: on_failure**` **nos jobs de notificação**
Sobrescrevem o comportamento padrão herdado do anchor. `Notificar Sucesso` só roda se toda a pipeline passou; `Notificar Falha` só roda se algum job anterior falhou.
`**GIT_DEPTH: "0"**`
Força o git a fazer um clone completo (sem shallow clone). Necessário para o SonarCloud analisar o histórico completo de commits e calcular métricas como blame e evolução de cobertura corretamente.