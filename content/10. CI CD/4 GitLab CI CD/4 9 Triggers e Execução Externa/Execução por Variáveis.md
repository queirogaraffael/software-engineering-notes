Dispara a execução de um job condicionalmente com base no valor de uma variável passada no momento do trigger via API.
```yaml
job20:
  only:
    variables:
      - $GATILHO == "valor"
  script:
    - echo "Executando job por uma variável == valor"
```
Para passar a variável via curl:
```bash
curl -X POST \
     --fail \
     -F token=c450ddc1e103178a5f6c1d0cd9d6e9 \
     -F "ref=main" \
     -F "variables[GATILHO]=valor" \
     https://gitlab.com/api/v4/projects/34316608/trigger/pipeline
```