Executa o mesmo job N vezes em paralelo, criando N instâncias simultâneas. Útil para distribuir testes ou tarefas repetitivas. Cada instância recebe a variável `CI_NODE_INDEX` (índice da instância) e `CI_NODE_TOTAL` (total de instâncias).
```yaml
job8:
  parallel: 3
  script:
    - echo "3 trabalhos em paralelo"
```