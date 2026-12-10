Bloco de comandos executado antes do `script` de cada job. Quando declarado no nível global, aplica-se a todos os jobs do pipeline. Pode ser sobrescrito dentro de um job específico.
```yaml
before_script:
  - echo before
job4:
  script:
    - echo "executando o script"
```