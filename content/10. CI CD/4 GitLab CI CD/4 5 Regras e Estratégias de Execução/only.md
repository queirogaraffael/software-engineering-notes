Restringe a execução do job a determinadas condições. O job só executa quando as condições de `only` são satisfeitas. Pode filtrar por branches, tags, variáveis e mudanças em arquivos.
```yaml
job5:
  script:
    - echo "Executar quando muda um arquivo."
  only:
    changes:
      - teste.txt
      - docker/scripts/*
      - "*.md"
      - scripts/*.{rb,py,sh}
job6:
  script:
    - echo "Executa quando solicita mesclagem"
  only:
    - merge_requests
job7:
  only:
    - tags
  script:
    - echo "Executa somente com tag."
  when: manual
job8:
  only:
    variables:
      - $RELEASE == "staging"
  script: echo "only variables"
```