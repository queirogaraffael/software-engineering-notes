Bloco de comandos executado após o `script` de cada job, independentemente de sucesso ou falha. Quando declarado no nível global, aplica-se a todos os jobs. Útil para limpeza de ambiente ou notificações.
```yaml
after_script:
  - echo after
job4:
  script:
    - echo "executando o script"
```