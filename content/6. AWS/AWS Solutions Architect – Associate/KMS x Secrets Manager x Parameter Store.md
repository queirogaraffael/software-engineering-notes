Uma forma simples de entender é pensar que eles resolvem **problemas diferentes**, embora exista alguma sobreposição.
|Serviço|O que ele protege?|Exemplo|
|---|---|---|
|AWS KMS|Chaves criptográficas|Criptografar um arquivo no S3|
|AWS Secrets Manager|Segredos (senhas, tokens, chaves de API)|Senha do banco de dados|
|AWS Systems Manager Parameter Store|Configurações da aplicação|URL da API, nome do bucket, ambiente|
---
# 1. AWS KMS (Key Management Service)
O KMS **não serve para guardar senhas**. Ele serve para **criar e gerenciar chaves de criptografia** que outros serviços utilizam.
Pense nele como um "cofre de chaves".
## Exemplo 1 - Criptografar um bucket S3
Imagine que sua empresa salva notas fiscais no S3.
Você quer que ninguém consiga ler os arquivos caso alguém consiga acesso ao disco físico da AWS.
Então configura:
```
S3
    ↓
Usa chave do KMS
    ↓
Arquivo fica criptografado
```
O arquivo continua sendo acessado normalmente pela aplicação.
Você nunca precisa lidar com o algoritmo AES.
Quem faz isso é o KMS.
---
## Exemplo 2 - Criptografar um volume EBS
Sua instância EC2 possui um banco PostgreSQL.
Você habilita:
```
EBS Encryption
        ↓
AWS KMS
```
Todo o disco fica criptografado.
---
## Exemplo 3 - Criptografar um banco RDS
```
RDS PostgreSQL
        ↓
Encryption Enabled
        ↓
AWS KMS
```
Todos os dados do banco ficam criptografados automaticamente.
---
## Quando usar KMS?
Sempre que a pergunta for:

> "Quero criptografar algum dado."
Exemplos:
- arquivos
- discos
- snapshots
- bancos de dados
- backups
- objetos S3
---
# 2. AWS Secrets Manager
Agora imagine outra situação.
Sua aplicação precisa conectar no banco.
```
jdbc:mysql://...
usuario=admin
senha=123456
```
Guardar isso no código é uma péssima ideia.
Então você coloca:
```
Secrets Manager
Nome:
database/password
Valor:
MinhaSenhaMuitoForte123
```
Na aplicação:
```
Spring Boot
↓
Busca segredo
↓
Conecta no banco
```
---
## Exemplo 1 - Senha do banco
```
Secrets Manager
db/password
↓
MinhaSenha123
```
Toda vez que a aplicação inicia:
```
Application
      ↓
Secrets Manager
      ↓
Senha
```
---
## Exemplo 2 - Chave da Stripe
Você usa Stripe.
Ela fornece:
```
sk_live_xxxxxxxxxxxxx
```
Não coloque isso no Git.
Coloque:
```
Secrets Manager
stripe/api-key
```
---
## Exemplo 3 - Token JWT privado
```
JWT_SECRET
↓
Secrets Manager
```
---
## Exemplo 4 - Chave da OpenAI
```
OPENAI_API_KEY
↓
Secrets Manager
```
---
## Grande vantagem
Ele pode fazer **rotação automática**.
Exemplo:
```
Hoje
Senha:
abc123
↓
30 dias depois
Senha:
K8#@92!mP
```
A aplicação continua funcionando.
O Secrets Manager troca a senha automaticamente.
Isso é muito usado com:
- RDS
- Aurora
- Redshift
---
## Quando usar Secrets Manager?
Quando a pergunta for:

> "Tenho uma informação secreta."
Exemplos:
- senha
- token
- API Key
- certificado
- chave privada
- credenciais
---
# 3. Systems Manager Parameter Store
Agora imagine que você precisa guardar configurações da aplicação.
Exemplo:
```
Ambiente
produção
```
ou
```
URL da API
https://api.minhaempresa.com
```
Isso não é segredo.
É apenas uma configuração.
Então você usa Parameter Store.
---
## Exemplo 1 - URL da API
```
Parameter Store
/api/url
↓
https://api.minhaempresa.com
```
---
## Exemplo 2 - Nome do bucket
```
Parameter Store
/s3/bucket
↓
meu-bucket-prod
```
---
## Exemplo 3 - Quantidade máxima de usuários
```
Parameter Store
/max/users
↓
1000
```
---
## Exemplo 4 - Ambiente
```
Parameter Store
/environment
↓
production
```
---
## Também pode guardar segredos?
Sim.
Você pode criar um parâmetro do tipo:
```
SecureString
```
Ele será criptografado usando o KMS.
Exemplo:
```
Parameter Store
db/password
↓
SecureString
↓
KMS
```
Mas ele **não possui os recursos avançados do Secrets Manager**, como rotação automática e gerenciamento específico para credenciais.
---
# Como decidir?
## Cenário 1
Você precisa guardar:
```
Senha PostgreSQL
```
Use:
```
Secrets Manager
```
---
## Cenário 2
Você precisa guardar:
```
https://api.pagamentos.com
```
Use:
```
Parameter Store
```
---
## Cenário 3
Você quer criptografar:
```
Bucket S3
```
Use:
```
KMS
```
---
## Cenário 4
Você quer criptografar:
```
Volume EBS
```
Use:
```
KMS
```
---
## Cenário 5
Você precisa guardar:
```
OPENAI_API_KEY
```
Use:
```
Secrets Manager
```
---
## Cenário 6
Você precisa guardar:
```
APP_NAME=CineReserve
```
Use:
```
Parameter Store
```
---
## Cenário 7
Você quer guardar:
```
JWT_SECRET
```
Use:
```
Secrets Manager
```
---
## Cenário 8
Você quer guardar:
```
MAX_CONNECTIONS=500
```
Use:
```
Parameter Store
```
---
# Resumo mental
Imagine uma aplicação Spring Boot:
```
                    Spring Boot
                         │
        ┌────────────────┼─────────────────┐
        │                │                 │
        │                │                 │
Parameter Store   Secrets Manager        KMS
        │                │                 │
        │                │                 │
Configurações      Informações        Chaves para
não sensíveis      secretas           criptografia
        │                │                 │
        │                │                 │
APP_NAME        Senha PostgreSQL      Criptografa S3
REGION          API_KEY Stripe        Criptografa RDS
BUCKET          JWT_SECRET            Criptografa EBS
URL_API         Certificados          Criptografa Backups
```
Uma regra prática que funciona na maioria dos casos é:
- **KMS**: "Quero criptografar dados."
- **Secrets Manager**: "Quero armazenar credenciais ou outros segredos com segurança, especialmente quando preciso de recursos como rotação automática."
- **Parameter Store**: "Quero centralizar configurações da aplicação (e, em alguns casos simples, segredos criptografados) para que diferentes ambientes possam consumi-las de forma consistente."