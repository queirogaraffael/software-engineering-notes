Substituto mais flexível de `only`/`except`. Permite combinar múltiplas condições com `if`, `changes`, `exists` e definir o comportamento (`when`) para cada caso. As regras são avaliadas em ordem — a primeira que corresponder é aplicada.
```yaml
job13:
  script:
    - echo "Pipeline executada somente na branch main e usuário executor gitdz"
  rules:
    - if: '$CI_COMMIT_BRANCH == "main" && $GITLAB_USER_LOGIN == "gitdz"'
      when: manual
    - if: '$CI_COMMIT_BRANCH == "develop"'
      when: never
```