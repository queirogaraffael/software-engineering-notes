O GitLab Runner é o agente responsável por executar os jobs da pipeline. Cada runner é registrado com uma ou mais tags, que funcionam como rótulos. No `.gitlab-ci.yml`, o campo `tags` de um job determina qual runner vai executá-lo — o GitLab seleciona runners que possuam todas as tags listadas.
**Selecionando o executor pelo campo** `**tags**`
```yaml
job_shell:
  tags:
    - shell
  script:
    - echo "Executando no shell!!"
job_docker:
  tags:
    - docker
  script:
    - echo "Executando dentro do Docker!"
```
- `tags: [shell]` — o job é enviado para um runner registrado com o executor Shell
- `tags: [docker]` — o job é enviado para um runner registrado com o executor Docker