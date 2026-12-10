## O que é o Terraform
- **Infraestrutura como Código (IaC)**: ferramenta open-source da HashiCorp para **provisionar e gerenciar** infraestrutura em nuvem (AWS, Azure, GCP, etc.) ou local.
- Permite **descrever** a infraestrutura em **arquivos de configuração declarativos**, garantindo **reprodutibilidade** e **versionamento** (ex: Git).
---
## Conceitos Fundamentais
### 1. **Providers**
- Plugins que permitem interagir com plataformas (AWS, Azure, Kubernetes, Docker, etc.).
- Exemplo:
    
	```hcl
	provider "aws" {
	  region = "us-east-1"
	}
	```
    
### 2. **Resources**
- Objetos a serem criados/gerenciados (ex: EC2, S3, VPC).
- Exemplo:
    
	```hcl
	resource "aws_instance" "web" {
	  ami           = "ami-123456"
	  instance_type = "t2.micro"
	}
	```
    
### 3. **Variables**
- Parametrizam o código.
- Exemplo:
    
	```hcl
	variable "region" {
	  default = "us-east-1"
	}
	```
    
### 4. **Outputs**
- Exibem informações após a aplicação.
    
	```hcl
	output "instance_ip" {
	  value = aws_instance.web.public_ip
	}
	```
    
### 5. **State**
- Arquivo `terraform.tfstate` armazena o **estado atual da infraestrutura**.
- Permite ao Terraform saber o que já existe para criar/alterar apenas o necessário.
---
## Fluxo de Trabalho Básico
1. `**terraform init**`
	- Inicializa o diretório (baixa providers, cria metadados).
2. `**terraform plan**`
	- Mostra o que será criado, alterado ou destruído.
3. `**terraform apply**`
	- Executa as mudanças (cria/atualiza recursos).
4. `**terraform destroy**`
	- Remove todos os recursos definidos.
---
## Boas Práticas
- **Versionar** os arquivos (`.tf`) em Git.
- Usar **módulos** para reaproveitar código.
- Armazenar o **state remotamente** (ex: AWS S3 + DynamoDB) em equipes.
- Nomear recursos e variáveis de forma clara.
---
## Estrutura típica de projeto
```
main.tf        # Recursos principais
variables.tf   # Variáveis
outputs.tf     # Saídas
terraform.tfvars # Valores das variáveis
```