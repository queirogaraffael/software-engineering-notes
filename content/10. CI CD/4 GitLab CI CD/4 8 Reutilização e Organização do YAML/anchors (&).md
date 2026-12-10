Anchors (`&`) marcam um bloco YAML para reutilização posterior. O alias (`*`) referencia o bloco marcado, evitando repetição. O merge key (`<<`) incorpora as chaves de um bloco em outro job, permitindo herança parcial de configuração.
**Anchor em job inteiro**
```yaml
job9: &cache
  when: manual
  script:
    - echo "Ola mundo"
job10:
  <<: *cache
```
`job10` herda `when: manual` e `script` de `job9`.
**Anchor em uma seção do job**
```yaml
job1:
  only: &variavel
    variables:
      - $GATILHO == "valor"
  script: echo "Ancora em uma sessão do Job"
job2:
  only: *variavel
  script: echo "Resultado da ancora"
```
`job2` reutiliza exatamente o bloco `only` de `job1`.
**Anchor em listas de script**
```yaml
.before-script: &before
  - echo "Execute este script primeiro"
.script: &script
  - echo "Execute este script por segundo"
.after-script: &after
  - echo "Execute este script por ultimo"
job1:
  before_script:
    - *before
  script:
    - *script
    - echo "Execute somente para este job"
  after_script:
    - *after
```
Listas de comandos reutilizáveis via anchor. O prefixo `.` no nome do job oculto (`.before-script`) faz o GitLab ignorá-lo como job real.