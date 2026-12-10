Declaradas dentro de um job específico, no bloco `variables` do próprio job. Ficam disponíveis apenas naquele job e sobrescrevem variáveis globais de mesmo nome.
```yaml
variables:
  VAR1: "teste1"
  VAR2: "teste2"
job12_a:
  variables:
    VAR3: "teste3"
  script:
    - echo "$VAR1"
    - echo "$VAR2"
    - echo "$VAR3"
```