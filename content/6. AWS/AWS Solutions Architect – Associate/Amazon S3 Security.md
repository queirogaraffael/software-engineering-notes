## 1. S3 Encryption
A criptografia no Amazon S3 protege os dados armazenados contra acesso indevido caso alguém consiga acessar o armazenamento.
Existem dois conceitos principais:
- **Encryption at rest:** protege o objeto enquanto ele está armazenado no S3.
- **Encryption in transit:** protege os dados durante a comunicação, normalmente usando HTTPS/TLS.
No S3, a criptografia do lado do servidor é chamada de **Server-Side Encryption (SSE)**.
### Principais tipos de SSE
|Tipo|Chave gerenciada por|Característica|
|---|---|---|
|**SSE-S3**|AWS|Criptografia gerenciada automaticamente pelo S3|
|**SSE-KMS**|AWS KMS|Permite maior controle sobre as chaves e auditoria|
|**DSSE-KMS**|AWS KMS|Criptografia dupla usando duas camadas de criptografia|
|**SSE-C**|Cliente|O cliente fornece a chave de criptografia|
### SSE-S3
É a opção mais simples.
O S3 gerencia as chaves de criptografia e realiza automaticamente a criptografia dos objetos.
Fluxo simplificado:
```
Aplicação
   ↓
Upload
   ↓
S3
   ↓
Criptografa automaticamente
   ↓
Objeto armazenado
```
É uma boa opção quando você quer **criptografia sem precisar administrar as chaves diretamente**.
---
# 2. SSE-KMS
Com **SSE-KMS**, o S3 utiliza o **AWS Key Management Service (KMS)** para gerenciar as chaves.
A grande vantagem é o maior controle.
Você consegue:
- controlar quem pode usar a chave;
- controlar permissões via IAM;
- auditar o uso das chaves;
- utilizar políticas de chave;
- acompanhar operações através do CloudTrail.
Uma forma simples de pensar:
```
S3
 ↓
"Preciso criptografar este objeto"
 ↓
AWS KMS
 ↓
Chave KMS
 ↓
Objeto criptografado
```
### SSE-S3 vs SSE-KMS
**SSE-S3:**

> "AWS, cuide da criptografia para mim."
**SSE-KMS:**

> "AWS, use o KMS e me dê maior controle sobre as chaves."
Para a prova SAA, essa diferença é importante.
---
# 3. DSSE-KMS
**DSSE-KMS (Dual-layer Server-Side Encryption with AWS KMS Keys)** adiciona **duas camadas de criptografia** aos objetos.
Em vez de uma única camada:
```
Objeto
  ↓
Criptografia
  ↓
S3
```
temos:
```
Objeto
  ↓
Camada 1 de criptografia
  ↓
Camada 2 de criptografia
  ↓
Objeto armazenado
```
A ideia é fornecer um nível adicional de proteção para dados que possuem requisitos de segurança mais rigorosos.
Uma forma fácil de memorizar:

> **SSE-KMS = uma camada de criptografia com KMS**

> **DSSE-KMS = duas camadas de criptografia com KMS**
---
# 4. S3 Default Encryption
Atualmente, o Amazon S3 **criptografa automaticamente novos objetos por padrão**.
Isso significa que, ao enviar um objeto para um bucket, o S3 pode aplicar criptografia automaticamente sem que você precise configurar manualmente cada upload.
O objetivo é evitar que objetos sejam armazenados sem criptografia por acidente.
Você pode configurar o bucket para utilizar, por exemplo:
```
SSE-S3
ou
SSE-KMS
```
A ideia principal para a prova é:

> **S3 possui criptografia automática por padrão para novos objetos.**
---
# 5. S3 CORS
**CORS (Cross-Origin Resource Sharing)** controla quando uma aplicação web executada em um domínio pode fazer requisições para recursos de outro domínio.
Imagine:
```
Frontend
https://app.exemplo.com
       |
       | requisição
       ↓
S3
https://bucket.s3.amazonaws.com
```
Como os domínios são diferentes, o navegador pode bloquear a requisição.
O CORS permite configurar quais origens podem acessar os recursos.
Por exemplo:
```
AllowedOrigins:
https://app.exemplo.com
AllowedMethods:
GET
PUT
POST
```
### Importante
CORS **não é um mecanismo de autenticação ou autorização**.
Ele não substitui:
- IAM;
- Bucket Policies;
- Access Points;
- Block Public Access.
Ele está relacionado principalmente ao **comportamento dos navegadores em requisições cross-origin**.
Uma boa forma de lembrar:

> **CORS responde: "De quais origens um navegador pode fazer requisições?"**
---
# 6. S3 MFA Delete
**MFA Delete** adiciona uma camada de proteção para determinadas operações relacionadas ao versionamento de objetos.
A ideia é exigir **MFA (Multi-Factor Authentication)** para ações críticas.
É especialmente útil para proteger contra:
```
Usuário comprometido
       ↓
Tentativa de apagar versões
       ↓
MFA necessário
       ↓
Ataque dificultado
```
É uma proteção particularmente interessante contra exclusões acidentais ou maliciosas.
### Relação com Versioning
MFA Delete está relacionado ao **S3 Versioning**.
Com versionamento, apagar um objeto normalmente não significa necessariamente destruir imediatamente todas as versões existentes.
Por isso, MFA Delete pode adicionar uma camada de segurança para operações de exclusão.
---
# 7. S3 Access Logs
O S3 pode registrar informações sobre requisições feitas aos buckets.
Esses logs podem ajudar a responder perguntas como:
- Quem acessou?
- Quando ocorreu o acesso?
- Qual operação foi realizada?
- Qual objeto foi acessado?
- De onde veio a requisição?
Exemplo conceitual:
```
Cliente
   ↓
S3 Bucket
   ↓
Request
   ↓
Access Log
```
Isso é útil para:
- auditoria;
- investigação;
- troubleshooting;
- análise de acesso;
- segurança.
### Atenção
Não confunda:
**S3 Access Logs**
com
**AWS CloudTrail**
O Access Logging do S3 registra requisições de acesso ao bucket.
O CloudTrail registra chamadas de API da AWS e é normalmente mais apropriado para auditoria de operações administrativas e de API.
---
# 8. S3 Pre-Signed URLs
Uma **Pre-Signed URL** permite conceder acesso temporário a um objeto privado do S3.
Imagine que você tenha:
```
Bucket privado
    ↓
arquivo.pdf
```
Normalmente, um usuário não consegue acessar o arquivo diretamente.
Você pode gerar uma URL temporária:
```
Aplicação
    ↓
gera Pre-Signed URL
    ↓
Usuário
    ↓
S3
    ↓
arquivo.pdf
```
A URL pode possuir uma validade limitada.
Por exemplo:
```
URL válida por 10 minutos
```
Depois disso:
```
URL expirada
    ↓
Acesso negado
```
### Exemplo prático
Uma aplicação possui uma foto privada.
Em vez de tornar o bucket público:
```
Bucket público
```
a aplicação gera uma URL temporária:
```
Pre-Signed URL
        ↓
usuário acessa
        ↓
imagem
```
Isso é muito mais seguro.
### Importante para a prova
Pre-Signed URL:
- não torna o bucket público;
- fornece acesso temporário;
- pode ser usada para download;
- também pode ser utilizada para upload;
- é assinada usando credenciais/permissões da entidade que a gera.
Pense nela como:

> **"Uma autorização temporária para acessar um objeto privado."**
---
# 9. Glacier Vault Lock e S3 Object Lock
Esses recursos estão relacionados à proteção de dados contra alterações ou exclusões.
A ideia central é:

> **WORM — Write Once, Read Many**
Ou seja:
```
Escreve
   ↓
Protege
   ↓
Pode ler
   ↓
Não pode alterar/excluir durante o período definido
```
Isso é muito útil para:
- compliance;
- auditoria;
- documentos regulatórios;
- backups;
- retenção de dados;
- proteção contra ransomware.
---
# 10. S3 Object Lock
O **S3 Object Lock** permite impedir que objetos sejam sobrescritos ou excluídos por um período determinado ou indefinidamente. Ele funciona com **S3 Versioning**. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock-configure.html?utm_source=chatgpt.com))
Existem dois mecanismos principais:
### Retention Period
Define um período durante o qual o objeto permanece protegido.
Exemplo:
```
Objeto:
backup-2026-01-01.zip
Retention:
5 anos
```
Durante esse período, o objeto fica protegido contra exclusão/alteração conforme as regras do modo utilizado.
### Legal Hold
O **Legal Hold** protege o objeto sem definir uma data automática para acabar.
Ele permanece ativo até que uma pessoa autorizada o remova. ([AWS Documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html?utm_source=chatgpt.com))
---
# 11. Object Lock — Governance vs Compliance
Essa é uma diferença importante.
### Governance Mode
Oferece proteção, mas usuários com permissões especiais podem contornar a retenção.
```
Object Lock
    ↓
Governance
    ↓
Protegido
    ↓
Usuário autorizado pode fazer bypass
```
### Compliance Mode
É muito mais rígido.
Mesmo usuários altamente privilegiados não podem simplesmente remover ou reduzir a retenção antes do prazo. A documentação da AWS destaca que, no modo Compliance, nem o root da conta pode excluir ou alterar a retenção protegida antes do prazo. ([AWS Documentation](https://docs.aws.amazon.com/pt_br/AmazonS3/latest/userguide/object-lock.html?utm_source=chatgpt.com))
Para memorizar:
```
Governance
→ Pode existir bypass autorizado
Compliance
→ Proteção muito mais rígida
```
---
# 12. S3 Access Points
**S3 Access Points** permitem criar diferentes pontos de acesso para um mesmo bucket.
Imagine um bucket:
```
company-data
```
Dentro dele existem dados de vários departamentos:
```
company-data/
├── finance/
├── marketing/
├── engineering/
└── hr/
```
Você poderia criar Access Points diferentes:
```
Finance Access Point
Marketing Access Point
Engineering Access Point
HR Access Point
```
Cada Access Point pode possuir sua própria política de acesso.
Isso facilita administrar permissões quando um bucket é utilizado por diferentes aplicações, equipes ou grupos.
### Ideia principal
Sem Access Points:
```
Várias aplicações
       ↓
     Bucket
       ↓
Política complexa
```
Com Access Points:
```
App Finance
    ↓
Finance Access Point
    ↓
Bucket
App Marketing
    ↓
Marketing Access Point
    ↓
Bucket
```
Todos continuam acessando o **mesmo bucket**, mas através de pontos de acesso com regras específicas.
---
# 13. S3 Object Lambda
O **S3 Object Lambda** permite modificar ou processar um objeto enquanto ele está sendo recuperado do S3.
Sem Object Lambda:
```
Aplicação
    ↓
S3
    ↓
Objeto original
```
Com Object Lambda:
```
Aplicação
    ↓
S3 Object Lambda
    ↓
Processamento
    ↓
Objeto transformado
```
Isso permite, por exemplo, que uma aplicação receba uma versão modificada do objeto sem precisar armazenar previamente essa nova versão.
### Exemplo conceitual
Você tem:
```
clientes.json
```
O objeto original contém:
```
{
  "nome": "João",
  "cpf": "12345678900"
}
```
Uma aplicação poderia receber uma versão processada:
```
{
  "nome": "João",
  "cpf": "***"
}
```
Ou seja, o Object Lambda pode ser usado para **transformar ou filtrar dados durante o acesso**.
---
# 14. Como todos esses conceitos se relacionam
Uma forma interessante de organizar o conteúdo é separar por objetivo:
|Recurso|Principal objetivo|
|---|---|
|**S3 Encryption**|Proteger dados armazenados|
|**SSE-S3**|Criptografia gerenciada pelo S3|
|**SSE-KMS**|Criptografia + controle através do KMS|
|**DSSE-KMS**|Duas camadas de criptografia|
|**Default Encryption**|Criptografar automaticamente novos objetos|
|**CORS**|Controlar requisições cross-origin de navegadores|
|**MFA Delete**|Aumentar proteção contra exclusões|
|**Access Logs**|Registrar acessos ao bucket|
|**Pre-Signed URL**|Dar acesso temporário a objetos privados|
|**Object Lock**|Impedir alteração/exclusão durante retenção|
|**Governance Mode**|Object Lock com possibilidade de bypass autorizado|
|**Compliance Mode**|Object Lock extremamente rígido|
|**Legal Hold**|Bloqueio sem prazo automático|
|**Access Points**|Gerenciar diferentes formas de acesso ao mesmo bucket|
|**Object Lambda**|Transformar dados durante a leitura|
---
# 15. O que eu considero mais importante para a prova SAA
Se você estiver estudando para a **AWS Solutions Architect Associate**, eu daria prioridade a estas associações:
### Criptografia
```
SSE-S3
→ AWS gerencia tudo
SSE-KMS
→ KMS + maior controle
DSSE-KMS
→ duas camadas de criptografia
```
### Acesso temporário
```
Pre-Signed URL
→ acesso temporário a objeto privado
```
### Proteção contra exclusão
```
Versioning
+
Object Lock
→ proteção contra alteração/exclusão
```
### Object Lock
```
Governance
→ pode haver bypass autorizado
Compliance
→ proteção muito mais rígida
```
### CORS
```
CORS
→ requisições de navegador entre origens diferentes
```
Não é autenticação.
### Access Points
```
Um bucket
+
múltiplos Access Points
→ políticas de acesso diferentes
```
### Object Lambda
```
Objeto no S3
→ processamento
→ aplicação recebe versão transformada
```
---
## Resumo mental final
Você pode enxergar o **S3 Security** em cinco grandes grupos:
```
                    S3 SECURITY
                         |
       +-----------------+-----------------+
       |                 |                 |
  PROTEGER DADOS     CONTROLAR ACESSO   AUDITAR
       |                 |                 |
   SSE-S3             IAM/Policies      Access Logs
   SSE-KMS            Pre-Signed URL    CloudTrail
   DSSE-KMS           Access Points
       |
  PROTEGER CONTRA
  ALTERAÇÃO/EXCLUSÃO
       |
   Versioning
   Object Lock
   MFA Delete
       |
   COMPORTAMENTO WEB
       |
      CORS
       |
   TRANSFORMAR DADOS
       |
  S3 Object Lambda
```
A ideia central é que **segurança no S3 não é apenas criptografia**. Você precisa pensar em **confidencialidade (Encryption), autorização (IAM/Policies/Access Points), acesso temporário (Pre-Signed URLs), auditoria (Access Logs/CloudTrail) e proteção contra alteração ou exclusão (Versioning/Object Lock/MFA Delete)**.