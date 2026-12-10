Restringe a execução do job apenas a pipelines disparadas por merge requests. O job não executa em pushes comuns de branch.
```yaml
job6:
  script:
    - echo "Executa quando solicita mesclagem"
  only:
    - merge_requests
```