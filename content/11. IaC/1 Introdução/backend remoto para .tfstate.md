Exemplo com **S3 + DynamoDB**:
```hcl
terraform {
  backend "s3" {
    bucket         = "infra-terraform-bucket1000"
    key            = "estado/infra.tfstate"
    region         = "us-east-1"
    dynamodb_table = "meu-lock-table"
    encrypt        = true
  }
  
  
  
  
}
```
  
[[configuração necessaria]]
  
com isso ele nao vai gerar mais localmente o arquivo .tfstate
ative o versionameno do bucket