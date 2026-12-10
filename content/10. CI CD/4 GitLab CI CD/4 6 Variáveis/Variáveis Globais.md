Declaradas no nível raiz do `.gitlab-ci.yml`, dentro do bloco `variables`. Ficam disponíveis para todos os jobs do pipeline sem necessidade de redeclará-las.
```yaml
variables:
  VAR1: "teste1"
  VAR2: "teste2"
job12_b:
  script:
    - echo "$VAR1"
    - echo "$VAR2"
```