Vamos configurar esse backend remoto na AWS **sem custo (dentro do Free Tier)**. Te guio passo a passo para criar:
1. Um bucket S3
2. Uma tabela no DynamoDB
3. Permissões adequadas
4. O `terraform init` para testar a configuração
---
## Pré-requisitos
- Conta na AWS
- AWS CLI configurado com `aws configure`
- Terraform instalado
---
## 1. Criar o Bucket no S3
Abra seu terminal e rode:
```bash
aws s3api create-bucket \
  --bucket meu-bucket-terraform \
  --region us-east-1
```

> Obs: Se usar outra região, precisa adicionar o parâmetro --create-bucket-configuration.
---
## 2. Ativar Criptografia no Bucket (opcional, mas recomendado)
```bash
aws s3api put-bucket-encryption \
  --bucket meu-bucket-terraform \
  --server-side-encryption-configuration '{
    "Rules": [{
      "ApplyServerSideEncryptionByDefault": {
        "SSEAlgorithm": "AES256"
      }
    }]
  }'
```
---
## 3. Criar a Tabela no DynamoDB (para locking)
```bash
aws dynamodb create-table \
  --table-name meu-lock-table \
  --attribute-definitions AttributeName=LockID,AttributeType=S \
  --key-schema AttributeName=LockID,KeyType=HASH \
  --provisioned-throughput ReadCapacityUnits=1,WriteCapacityUnits=1 \
  --region us-east-1
```

> Obs: Esse uso entra no Free Tier da AWS, então você não paga nada com esses valores.
---
## 4. Adicionar a Configuração no Terraform
No seu código Terraform (`main.tf`, por exemplo):
```hcl
terraform {
  backend "s3" {
    bucket         = "meu-bucket-terraform"
    key            = "estado/infra.tfstate"
    region         = "us-east-1"
    dynamodb_table = "meu-lock-table"
    encrypt        = true
  }
}
```
---
## 5. Inicializar o Terraform
Agora rode:
```bash
terraform init
```

> Ele vai detectar o backend S3 e perguntar se você quer migrar o estado (se tiver um .tfstate local).
---
## 6. Permissões IAM (caso esteja usando um usuário específico)
O usuário ou role da AWS que está rodando isso precisa de permissões como:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject",
        "s3:DeleteObject",
        "s3:ListBucket"
      ],
      "Resource": [
        "arn:aws:s3:::meu-bucket-terraform",
        "arn:aws:s3:::meu-bucket-terraform/*"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "dynamodb:GetItem",
        "dynamodb:PutItem",
        "dynamodb:DeleteItem",
        "dynamodb:DescribeTable"
      ],
      "Resource": "arn:aws:dynamodb:us-east-1:*:table/meu-lock-table"
    }
  ]
}
```