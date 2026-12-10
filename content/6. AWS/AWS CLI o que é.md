O **AWS CLI (Command Line Interface)** é uma ferramenta oficial da Amazon que permite gerenciar serviços da AWS direto do terminal, em vez de usar o console web.
Com ela, você pode criar, configurar e monitorar recursos AWS por meio de **comandos**.
---
## Conceitos Básicos
### **Instalação**
- **Windows:** via MSI installer ou `pip install awscli` (Python).
- **Linux/Mac:** `curl` ou gerenciador de pacotes (ex.: `brew install awscli`).
- Verificar instalação:
    
	```bash
	aws --version
	```
    
### **Configuração Inicial**
Para autenticar sua conta:
```bash
aws configure
```
Você informará:
- **Access Key ID** e **Secret Access Key** (chaves geradas no IAM).
- **Default region name** (ex.: `us-east-1`).
- **Output format** (ex.: `json`, `table`, `text`).
Essas credenciais ficam salvas em `~/.aws/credentials` e `~/.aws/config`.
---
## Estrutura de Comando
Formato:
```bash
aws <serviço> <ação> [opções]
```
Exemplo:
```bash
aws s3 ls
```
- `s3` → serviço
- `ls` → ação (listar buckets)
---
## Exemplos Rápidos
- **Listar buckets do S3**
    
	```bash
	aws s3 ls
	```
    
- **Enviar arquivo para um bucket**
    
	```bash
	aws s3 cp arquivo.txt s3://meu-bucket/
	```
    
- **Criar uma instância EC2** (exemplo simplificado)
    
	```bash
	aws ec2 run-instances --image-id ami-123456 --count 1 --instance-type t2.micro
	```
    
---
## Dicas Úteis
- **Perfis múltiplos:**
    
	```bash
	aws configure --profile desenvolvimento
	aws s3 ls --profile desenvolvimento
	```
    
- **Autocomplete:** Ative o autocompletar para comandos no bash/zsh.
- **Documentação de ajuda:**
    
	```bash
	aws help
	aws s3 help
	aws s3 cp help
	```