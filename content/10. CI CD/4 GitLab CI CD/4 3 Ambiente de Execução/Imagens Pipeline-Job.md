```yaml
image: node:19.1
stages:
    teste
    build
    deploy
executar_teste:
	stage: teste
	before_script:
		- echo "Preparando testes...."
		- chmod +x ./script.sh
	script:
		- ./script.sh
	after_script:
		- echo "Apagando arquivos temporários..."
```
```yaml
executar_teste2:
	image: node:19.1
	stage: teste
	script:
		- echo "Executando teste 2..."
		- npm version
```
  
```yaml
executar_teste:
stage: teste
before_script:
- echo "Preparando testes..."
- chmod +x ./script.sh
script:
- ./script.sh
after_script:
- echo "Apagando arquivos temporários..."
```
```bash
#!/bin/bash
echo "Executando testes...."
pwd
ls
cat /etc/os-release
mkdir pipeline
ls
```