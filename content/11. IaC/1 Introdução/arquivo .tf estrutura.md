Um arquivo `.tf` do **Terraform** é escrito na linguagem **HCL (HashiCorp Configuration Language)** e é composto por **blocos de configuração** que definem **infraestrutura como código**. Abaixo estão as principais **estruturas** que você pode encontrar em um arquivo `.tf`:
---
### 1. **provider**
Define o provedor de nuvem ou serviço que será utilizado.
```hcl
provider "aws" {
  region = "us-east-1"
}
```
---
### 2. **resource**
Cria e gerencia recursos (como máquinas virtuais, buckets S3, etc).
```hcl
resource "aws_instance" "meu_servidor" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"
}
```
---
### 3. **variable**
Define variáveis reutilizáveis no código.
```hcl
variable "region" {
  type    = string
  default = "us-east-1"
}
```
---
### 4. **output**
Exibe valores após a execução do plano/aplicação do Terraform.
```hcl
output "ip_publico" {
  value = aws_instance.meu_servidor.public_ip
}
```
---
### 5. **module**
Importa e reutiliza configurações definidas em outros arquivos ou repositórios.
```hcl
module "vpc" {
  source = "./modules/vpc"
  cidr_block = "10.0.0.0/16"
}
```
---
### 6. **locals**
Define variáveis locais para simplificar expressões complexas.
```hcl
locals {
  nome_completo = "${var.nome}-${var.sobrenome}"
}
```
---
### 7. **terraform**
Configura o backend e a versão mínima do Terraform, entre outras opções.
```hcl
terraform {
  required_version = ">= 1.0.0"
  backend "s3" {
    bucket = "meu-estado-terraform"
    key    = "infra/terraform.tfstate"
    region = "us-east-1"
  }
}
```
---
### 8. **data**
Consulta recursos existentes (read-only).
```hcl
data "aws_ami" "ubuntu" {
  most_recent = true
  filter {
    name   = "name"
    values = ["ubuntu/images/hvm-ssd/ubuntu-focal-20.04-amd64-server-*"]
  }
  owners = ["099720109477"] # Canonical
}
```