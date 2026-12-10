Arquivos ou diretórios gerados por um job e preservados pelo GitLab após a execução. Podem ser baixados pela interface ou passados para jobs subsequentes via `dependencies`. Configura-se nome, condição de upload, tempo de expiração e caminhos.
```yaml
job18:
  script:
    - echo "Exemplo de artefatos."
  artifacts:
    name: "artefatos-exemplo"
    when: on_success
    expire_in: 1 min 5 sec
    paths:
      - teste.txt
```
Valores aceitos em `when`: `on_success`, `on_failure`, `always`.
Exemplos de `expire_in`: `42 seconds`, `3 mins 4 sec`, `2 hrs 20 min`, `6 mos 1 day`, `never`.