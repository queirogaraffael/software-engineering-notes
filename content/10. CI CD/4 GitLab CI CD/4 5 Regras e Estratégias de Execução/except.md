Exclui a execução do job em determinadas condições. É o oposto de `only`. O job executa em tudo, exceto onde as condições de `except` forem satisfeitas.
```yaml
job14:
  script: echo "Executa exceto mensagem de commit push-tests"
  except:
    variables:
      - $CI_COMMIT_MESSAGE =~ /push-tests/
```