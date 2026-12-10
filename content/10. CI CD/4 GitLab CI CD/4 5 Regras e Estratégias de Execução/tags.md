Quando usado dentro de `only`, restringe a execução do job a pipelines disparadas por tags Git. Diferente do campo `tags` que define qual runner vai executar o job — este `tags` dentro de `only` filtra o gatilho da pipeline.
```yaml
job7:
  only:
    - tags
  script:
    - echo "Executa somente com tag."
  when: manual
```