```yaml
criar_imagens:
stage: build
script:
- echo "Criando as imagens..."
push_imagens:
needs:
- criar_imagens
stage: build
script:
- echo "Realizando upload das imagens..." 1 
```
Permite que um job inicie sem aguardar a conclusão do stage anterior, desde que os jobs listados em `needs` já tenham terminado. Quebra a ordem sequencial padrão dos stages, possibilitando pipelines com execução paralela mais granular.
```yaml
build_a:
  image: alpine
  script:
    - echo "Executando um build"
    - sleep 10
  tags:
    - docker
test_a:
  needs: [build_a]
  script:
    - docker run -dit --name teste ubuntu
  tags:
    - shell
```
Neste exemplo, `test_a` começa assim que `build_a` terminar, independentemente de outros jobs no mesmo stage ou em stages anteriores.