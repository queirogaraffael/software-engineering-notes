O job não executa automaticamente — fica pausado na pipeline aguardando o clique manual do usuário na interface do GitLab. Útil para etapas críticas como deploy em produção.
```yaml
job1:
  when: manual
  script:
    - echo "Executa somente manual."
```