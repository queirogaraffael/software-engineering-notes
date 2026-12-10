Controla quando um job deve ser executado. Os valores possíveis são:
- `manual` — o job só executa quando acionado manualmente na interface do GitLab
- `delayed` — o job inicia após um tempo de espera definido em `start_in`
- `on_success` — executa somente se todos os jobs anteriores tiveram sucesso (comportamento padrão)
- `on_failure` — executa somente se algum job anterior falhou
- `always` — executa independentemente do resultado dos jobs anteriores
- `never` — nunca executa (usado dentro de `rules`)
```yaml
job1:
  when: manual
  script:
    - echo "Executa somente manual."
job2:
  stage: deploy
  when: delayed
  start_in: 1 minute
  script: echo 'Execução em 1 minuto...'
```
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