Dispara uma pipeline remotamente via requisição HTTP POST para a API do GitLab, usando um token de trigger. Permite integração com sistemas externos, scripts de automação e ferramentas de CD.
**Trigger simples por ref (branch ou tag)**
```bash
curl -X POST \
     --fail \
     -F token=c450ddc1e103178a5f6c1d0cd9d6e9 \
     -F "ref=0.0.1" \
     https://gitlab.com/api/v4/projects/34316608/trigger/pipeline
```
**Trigger com variável customizada**
```bash
curl -X POST \
     --fail \
     -F token=c450ddc1e103178a5f6c1d0cd9d6e9 \
     -F "ref=main" \
     -F "variables[GATILHO]=valor" \
     https://gitlab.com/api/v4/projects/34316608/trigger/pipeline
```
O job que consome a variável:
```yaml
job20:
  only:
    variables:
      - $GATILHO == "valor"
  script:
    - echo "Executando job por uma variável == valor"
```