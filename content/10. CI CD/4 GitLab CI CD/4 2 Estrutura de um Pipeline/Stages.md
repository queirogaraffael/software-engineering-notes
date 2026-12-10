Stages definem as fases do pipeline. Os jobs são agrupados por stage e executados em ordem — todos os jobs de um stage precisam concluir com sucesso para o próximo stage iniciar. Se nenhum stage for declarado, o GitLab usa os stages padrão: `build`, `test` e `deploy`.
```yaml
stages:
  - e1
  - e2
  - e3
Etapa1:
  stage: e1
  when: on_success
  script:
    - echo "Etapa 1"
Etapa2:
  stage: e2
  when: on_failure
  script:
    - echo "Falha na etapa 1"
Etapa3:
  stage: e3
  when: always
  script:
    - echo "Sempre será executado"
```