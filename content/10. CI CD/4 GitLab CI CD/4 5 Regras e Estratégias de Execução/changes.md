Quando usado dentro de `only` ou `rules`, filtra a execução do job com base em mudanças em arquivos específicos do repositório. O job só executa se algum dos arquivos listados foi modificado no commit.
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
```