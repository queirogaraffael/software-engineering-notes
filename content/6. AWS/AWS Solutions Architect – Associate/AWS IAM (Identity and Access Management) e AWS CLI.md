## O que é o AWS IAM?
O **AWS Identity and Access Management (IAM)** é o serviço responsável por controlar **quem pode acessar os recursos da AWS** e **quais ações cada identidade pode executar**.
Com o IAM é possível:
- Criar usuários para pessoas ou aplicações.
- Organizar usuários em grupos.
- Definir permissões através de políticas (Policies).
- Criar funções (Roles) para serviços da AWS.
- Aplicar autenticação multifator (MFA).
- Seguir o princípio do menor privilégio (Least Privilege).
O IAM é um serviço **global**, ou seja, sua configuração é compartilhada entre todas as regiões da AWS.
---
# IAM Users
Um **IAM User** representa uma identidade individual dentro da conta AWS.
Normalmente cada pessoa da equipe possui seu próprio usuário.
Exemplo:
```
Empresa
├── João
├── Maria
├── Pedro
```
Cada usuário possui:
- Nome
- Senha para acessar o Console AWS (opcional)
- Access Keys para acesso programático (opcional)
- Permissões
É recomendado que cada pessoa possua seu próprio usuário para garantir rastreabilidade das ações.
---
# IAM Groups
Grupos servem para organizar usuários que possuem as mesmas permissões.
Ao invés de conceder permissões individualmente, basta adicioná-los ao grupo.
Exemplo:
```
Developers
    ├── João
    ├── Pedro
Administrators
    ├── Maria
```
Um usuário pode pertencer a vários grupos.
Exemplo:
```
João
• Developers
• DatabaseAdmins
```
Grupos não podem conter outros grupos.
---
# IAM Policies
As permissões do IAM são definidas através de **Policies**.
Uma Policy é um documento JSON que informa:
- Quais ações são permitidas.
- Sobre quais recursos.
- Em quais condições.
Exemplo simplificado:
```json
{
    "Version": "2012-10-17",
    "Statement": [{
        "Effect": "Allow",
        "Action": "s3:GetObject",
        "Resource": "arn:aws:s3:::meu-bucket/*"
    }]
}
```
Nesse exemplo:
- Effect → Allow
- Action → s3:GetObject
- Resource → objetos do bucket informado
---
## Estrutura de uma Policy
Uma política normalmente possui:
### Version
Versão da linguagem da política.
```
"Version": "2012-10-17"
```
---
### Statement
Lista das regras da política.
Cada Statement contém:
- Effect
- Action
- Resource
- Condition (opcional)
---
### Effect
Define se a ação será:
```
Allow
```
ou
```
Deny
```
O **Deny explícito** sempre tem prioridade sobre qualquer Allow.
---
### Action
Representa a operação permitida.
Exemplos:
```
ec2:StartInstances
ec2:StopInstances
s3:GetObject
lambda:InvokeFunction
```
---
### Resource
Define em quais recursos a regra será aplicada.
Exemplo:
```
arn:aws:s3:::meu-bucket/*
```
Também pode utilizar:
```
*
```
para todos os recursos.
---
### Condition
Permite aplicar regras condicionais.
Exemplos:
- Permitir acesso apenas de determinado IP.
- Apenas durante determinado horário.
- Apenas utilizando MFA.
---
# Tipos de Policies
## AWS Managed Policies
São criadas e mantidas pela própria AWS.
Exemplos:
- AdministratorAccess
- ReadOnlyAccess
- AmazonS3ReadOnlyAccess
Vantagens:
- Fácil utilização.
- Atualizadas automaticamente pela AWS.
---
## Customer Managed Policies
São criadas pela própria empresa.
Permitem maior controle das permissões.
São reutilizáveis entre usuários, grupos e roles.
---
## Inline Policies
São políticas anexadas diretamente a um único usuário, grupo ou role.
Não podem ser reutilizadas.
São utilizadas apenas em casos específicos.
---
# AWS Console Simultaneous Sign-in
A AWS permite que um mesmo navegador mantenha **múltiplas sessões simultâneas** em contas diferentes.
Isso é útil para profissionais que administram vários ambientes, como:
- Produção
- Homologação
- Desenvolvimento
Cada sessão permanece isolada, evitando a necessidade de fazer login e logout constantemente.
---
# MFA (Multi-Factor Authentication)
O MFA adiciona uma camada extra de segurança.
Além da senha, o usuário deve informar um segundo fator de autenticação.
Exemplo:
```
Senha
+
Código temporário de 6 dígitos
```
Mesmo que alguém descubra sua senha, ainda será necessário possuir o dispositivo que gera o código.
---
## Tipos de MFA
A AWS suporta:
- Aplicativos autenticadores (Google Authenticator, Authy, Microsoft Authenticator etc.)
- Chaves físicas compatíveis com FIDO/U2F (como YubiKey)
- Passkeys em dispositivos compatíveis
O uso de MFA é altamente recomendado, especialmente para usuários com permissões administrativas e para a conta root.
---
# Access Keys
As **Access Keys** permitem que aplicações acessem a AWS programaticamente.
São compostas por:
```
Access Key ID
Secret Access Key
```
São utilizadas por:
- AWS CLI
- SDKs
- Scripts
- Aplicações
Nunca devem ser compartilhadas ou armazenadas em repositórios públicos.
---
# AWS CLI
A **AWS Command Line Interface (CLI)** permite interagir com a AWS diretamente pelo terminal.
Exemplo:
```bash
aws s3 ls
```
Lista todos os buckets S3.
Outro exemplo:
```bash
aws ec2 describe-instances
```
Lista instâncias EC2.
---
## Configuração da AWS CLI
Após instalar a CLI, utiliza-se:
```bash
aws configure
```
Serão solicitados:
```
AWS Access Key ID
AWS Secret Access Key
Default Region
Default Output Format
```
Exemplo:
```
AWS Access Key ID:
AKIA...
AWS Secret Access Key:
********
Default Region:
us-east-1
Default Output Format:
json
```
Essas informações ficam armazenadas localmente no computador do usuário.
---
# AWS SDK
Os **AWS SDKs (Software Development Kits)** permitem que aplicações utilizem serviços da AWS por meio de linguagens de programação.
Existem SDKs para diversas linguagens, como:
- Java
- Python
- JavaScript
- C#
- Go
- PHP
- Ruby
Exemplo em Java:
```java
S3Client s3 = S3Client.create();
```
O SDK utiliza as credenciais configuradas (como Access Keys, perfis da AWS CLI ou IAM Roles) para autenticar as chamadas.
---
# AWS CloudShell
O **AWS CloudShell** é um terminal baseado em navegador disponibilizado pela AWS.
Características:
- Não requer instalação.
- Já possui a AWS CLI configurada.
- Utiliza automaticamente as permissões do usuário autenticado.
- Permite executar comandos da AWS diretamente pelo Console.
É útil para tarefas rápidas de administração sem necessidade de configurar um ambiente local.
---
# IAM Roles
Uma **IAM Role** é uma identidade da AWS que **não pertence a um usuário específico**.
Ela é assumida temporariamente por usuários, aplicações ou serviços para obter permissões.
Diferentemente de um IAM User, uma Role **não possui credenciais permanentes**.
---
## Quando utilizar Roles?
### Serviços da AWS
Uma instância EC2 pode precisar acessar um bucket S3.
Ao invés de armazenar Access Keys na máquina:
```
EC2
↓
Assume uma IAM Role
↓
Recebe credenciais temporárias
↓
Acessa o S3
```
Esse é o método recomendado.
---
### Cross-Account Access
Uma Role também pode ser utilizada para permitir que uma conta AWS acesse recursos de outra conta, sem compartilhar credenciais.
---
### Aplicações
Serviços como:
- Lambda
- ECS
- Fargate
- EKS
Utilizam IAM Roles para acessar outros serviços da AWS de forma segura.
---
# IAM Security Tools
## IAM Credential Report
Gera um relatório contendo informações de segurança dos usuários IAM, como:
- Uso de MFA
- Data da última troca de senha
- Senha habilitada ou não
- Existência de Access Keys
- Último uso das chaves
É útil para auditorias e conformidade.
---
## IAM Access Advisor
Mostra quais serviços da AWS um usuário, grupo ou role utilizou e quando ocorreu o último acesso.
Esse recurso ajuda a identificar permissões não utilizadas, facilitando a aplicação do princípio do menor privilégio.
---
# Boas Práticas de IAM
- Nunca utilize a conta root para atividades do dia a dia.
- Habilite MFA para a conta root e para usuários privilegiados.
- Crie um usuário IAM para cada pessoa.
- Organize usuários em grupos.
- Conceda apenas as permissões necessárias (Princípio do Menor Privilégio).
- Utilize IAM Roles em vez de Access Keys sempre que possível.
- Faça rotação periódica das Access Keys.
- Remova credenciais e permissões que não estejam mais em uso.
- Utilize o IAM Credential Report e o IAM Access Advisor para auditorias de segurança.
---
# Resumo
O IAM é o serviço central de identidade e controle de acesso da AWS. Ele permite criar usuários, grupos, políticas e roles para gerenciar permissões de forma segura. As **Policies** definem o que cada identidade pode fazer, enquanto **Groups** simplificam a administração de permissões compartilhadas. Para maior segurança, recomenda-se habilitar **MFA**, evitar o uso da conta **root** no dia a dia e seguir o princípio do **menor privilégio**.
Para acesso programático, utilizam-se **Access Keys**, a **AWS CLI** e os **SDKs**, mas sempre que possível deve-se preferir **IAM Roles**, que fornecem credenciais temporárias e reduzem riscos de exposição de credenciais. Ferramentas como o **Credential Report** e o **Access Advisor** auxiliam na auditoria e manutenção de um ambiente AWS seguro.