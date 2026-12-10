Define o tempo máximo que um job pode levar para ser concluído. Se o job ultrapassar esse limite, o GitLab o cancela automaticamente com status de falha. Aceita formatos como `1m`, `1h30m`, `1 day`.
```yaml
job3:
  timeout: 1m
  script:
    - sleep 20
    - echo "executa com timeout para o stage com máximo de 1 minuto"
```