Restringe a execução do job a pipelines disparadas pela criação de uma tag Git. Combinado com `when: manual`, o job só executa quando uma tag é criada e o usuário confirma manualmente.
```yaml
job19:
  only:
    - tags
  when: manual
  script:
    - echo "Este Job executa com gatilho de tag."
```
Para disparar via API passando uma tag como ref:
```bash
curl -X POST \
     --fail \
     -F token=c450ddc1e103178a5f6c1d0cd9d6e9 \
     -F "ref=0.0.1" \
     https://gitlab.com/api/v4/projects/34316608/trigger/pipeline
```