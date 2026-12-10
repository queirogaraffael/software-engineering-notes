```yaml
workflow:
	rules:
		- if: $CI_COMMIT_BRANCH != "main"
			when: never
		- when: always
```
  
```yaml
criar_imagens:
	only:
		- main
	stage: build
	script:
		- echo "Criando as imagens...."
push_imagens:
	only:
		- main
	needs:
		- criar_imagens
	stage: build
	script:
		- echo "Realizando upload das imagens..." 
```