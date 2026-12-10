Variáveis predefinidas pelo próprio GitLab CI, injetadas automaticamente em cada job. Fornecem informações sobre o ambiente de execução, o commit, o branch, o usuário e o projeto. Para listar todas as variáveis disponíveis no ambiente, use `export` no script do job.
```yaml
job11:
  script:
    - echo "Mostrando variáveis do GitLab"
    - export
job12:
  stage: test
  script:
    - echo "$CI_JOB_STAGE"
```
Algumas variáveis predefinidas comuns:
- `CI_JOB_STAGE` — nome do stage atual
- `CI_COMMIT_BRANCH` — nome do branch do commit
- `CI_REGISTRY_USER` — usuário do registry do GitLab
- `GITLAB_USER_LOGIN` — login do usuário que disparou a pipeline