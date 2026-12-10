# Amazon S3 — Simple Storage Service
## 1. O que é o Amazon S3?
O **Amazon S3 (Simple Storage Service)** é um serviço de armazenamento de objetos da AWS.
Ele é utilizado para armazenar grandes quantidades de dados, como:
- Imagens
- Vídeos
- Documentos
- Arquivos de backup
- Logs
- Arquivos estáticos de aplicações
- Dados para análise
- Arquivos de configuração
O S3 é um serviço altamente **durável, escalável e disponível**.
Uma característica importante é que o S3 não funciona como um disco tradicional, como um EBS. Ele utiliza o conceito de **Object Storage**.
---
# 2. Conceito de Object Storage
No S3, os arquivos são armazenados como **objetos**.
Cada objeto possui principalmente:
- **Key** — nome/caminho do objeto
- **Value** — conteúdo do arquivo
- **Metadata** — informações adicionais sobre o objeto
- **Version ID** — identificador da versão, quando o versionamento está habilitado
Exemplo:
```
Bucket: minha-aplicacao
Key: imagens/perfil/foto.jpg
Value: conteúdo da imagem
```
Podemos imaginar:
```
S3
└── Bucket
    ├── imagens/
    │   ├── foto1.jpg
    │   └── foto2.jpg
    ├── documentos/
    │   └── contrato.pdf
    └── backups/
        └── backup.zip
```
Apesar de parecer que existem pastas, o S3 utiliza **keys**. As `/` fazem parte do nome do objeto e servem para criar uma organização semelhante a diretórios.
---
# 3. Bucket
Um **Bucket** é o recipiente onde os objetos são armazenados.
Podemos pensar assim:
```
AWS Account
    ↓
S3
    ↓
Bucket
    ↓
Objects
```
Exemplo:
```
Bucket: minha-empresa-arquivos
    fotos/logo.png
    documentos/contrato.pdf
    backups/backup.zip
```
Características importantes:
- O nome do bucket precisa ser **globalmente único** dentro do namespace do S3.
- Um bucket pertence a uma **AWS Region**.
- Dentro do bucket ficam os objetos.
- O bucket pode possuir configurações de segurança, versionamento, lifecycle, replicação, entre outras.
---
# 4. Segurança do S3
O S3 possui mecanismos para controlar quem pode acessar os objetos.
Um dos principais mecanismos é a **Bucket Policy**.
## Bucket Policy
É uma política baseada em recursos (**resource-based policy**) que fica associada diretamente ao bucket.
Ela utiliza JSON para definir:
- Quem pode acessar
- Qual ação pode executar
- Em qual recurso
- Em quais condições
Exemplo conceitual:
```
Usuário/Serviço
      ↓
Bucket Policy
      ↓
Bucket S3
```
Uma política poderia permitir:
```
Principal: determinado usuário
Action: s3:GetObject
Resource: objetos do bucket
```
Ou seja:

> Esse usuário pode ler objetos desse bucket.
---
# 5. Bucket Policy x IAM Policy
É importante diferenciar os dois conceitos.
### IAM Policy
É normalmente associada a:
- IAM User
- IAM Group
- IAM Role
Exemplo:
```
IAM Role
    ↓
IAM Policy
    ↓
Permissão para acessar S3
```
### Bucket Policy
É associada diretamente ao:
```
S3 Bucket
    ↓
Bucket Policy
    ↓
Define quem pode acessar
```
Portanto:
**IAM Policy → política baseada em identidade**
**Bucket Policy → política baseada em recurso**
---
# 6. Block Public Access
O S3 possui configurações chamadas **Block Public Access**.
Elas ajudam a impedir que buckets ou objetos sejam expostos publicamente acidentalmente.
Isso é extremamente importante porque um bucket contendo dados privados não deve ficar acessível pela Internet sem uma necessidade explícita.
Em geral:
```
Bucket privado
    ↓
Block Public Access
    ↓
Acesso somente através de permissões autorizadas
```
Se você realmente precisar disponibilizar conteúdo publicamente, deve configurar isso de maneira consciente e controlada.
---
# 7. S3 Static Website Hosting
O S3 pode hospedar **sites estáticos**.
Um site estático normalmente contém:
```
HTML
CSS
JavaScript
Imagens
Arquivos estáticos
```
Por exemplo:
```
index.html
style.css
script.js
logo.png
```
O S3 pode disponibilizar esses arquivos diretamente para os usuários.
Arquitetura simples:
```
Usuário
   ↓
Internet
   ↓
S3
   ↓
index.html
```
Isso é útil para sites que não precisam de um servidor executando código no backend.
Por exemplo:
```
React
Angular
Vue
HTML/CSS/JS
```
podem ser hospedados como conteúdo estático.
Para aplicações modernas, é comum utilizar o S3 junto com o **CloudFront**, proporcionando distribuição global e HTTPS.
---
# 8. S3 Versioning
O **Versioning** permite manter múltiplas versões de um mesmo objeto.
Imagine:
```
arquivo.txt
```
Você possui inicialmente:
```
Version 1
```
Depois altera o arquivo:
```
Version 2
```
Depois altera novamente:
```
Version 3
```
O S3 pode manter todas essas versões.
```
arquivo.txt
├── Version 1
├── Version 2
└── Version 3
```
Isso é muito útil para proteção contra:
- Exclusão acidental
- Alterações acidentais
- Sobrescrita de arquivos
- Alguns tipos de ataques que modificam ou removem objetos
---
# 9. Delete Marker
Quando o versionamento está habilitado, excluir um objeto não necessariamente significa apagar permanentemente todas as versões.
O S3 pode criar um **Delete Marker**.
Exemplo:
```
arquivo.txt
Version 1
Version 2
Delete Marker
```
Para o usuário, o objeto aparenta ter sido excluído.
Entretanto, as versões anteriores ainda podem existir.
Isso permite recuperar versões anteriores do arquivo.
---
# 10. S3 Replication
O S3 permite replicar objetos automaticamente entre buckets.
Existem principalmente dois tipos:
### Cross-Region Replication (CRR)
Replica objetos entre **diferentes regiões AWS**.
Exemplo:
```
Bucket São Paulo
       ↓
   Replicação
       ↓
Bucket Virginia
```
Pode ser utilizado para:
- Disaster Recovery
- Redução de latência
- Compliance
- Distribuição geográfica
- Maior resiliência
### Same-Region Replication (SRR)
Replica objetos entre buckets na **mesma região AWS**.
Exemplo:
```
Bucket A
   ↓
Bucket B
Ambos na mesma Region
```
Pode ser útil para:
- Separação de dados
- Backup lógico
- Compliance
- Compartilhamento entre ambientes
---
# 11. Requisitos importantes da S3 Replication
Um ponto importante para a prova SAA:
O **Versioning precisa estar habilitado** tanto no bucket de origem quanto no bucket de destino.
Conceitualmente:
```
Source Bucket
Versioning ON
      ↓
Replication
      ↓
Destination Bucket
Versioning ON
```
A replicação é configurada através de regras.
É possível definir, por exemplo, quais objetos devem ser replicados.
---
# 12. S3 Storage Classes
O S3 possui diferentes **Storage Classes**.
Elas permitem escolher o armazenamento de acordo com:
- Frequência de acesso
- Necessidade de recuperação
- Custo
- Disponibilidade
- Latência
- Retenção dos dados
A ideia principal é:

> Quanto menos frequentemente você acessa os dados, mais interessante pode ser utilizar uma classe de armazenamento otimizada para esse cenário.
---
# 13. S3 Standard
É a classe padrão para dados acessados frequentemente.
Indicada para:
- Sites
- Aplicações
- Imagens
- Vídeos
- Dados frequentemente acessados
- Conteúdo dinâmico
Características:
- Alta disponibilidade
- Alta durabilidade
- Baixa latência
- Acesso frequente
Exemplo:
```
Aplicação Web
      ↓
S3 Standard
      ↓
Imagens utilizadas frequentemente
```
---
# 14. S3 Intelligent-Tiering
O **S3 Intelligent-Tiering** é projetado para dados cujo padrão de acesso é imprevisível ou muda ao longo do tempo.
O S3 monitora o padrão de acesso e pode mover objetos automaticamente entre níveis de acesso mais adequados.
Exemplo conceitual:
```
Objeto
  ↓
S3 Intelligent-Tiering
  ↓
Acesso frequente → camada adequada
  ↓
Pouco acesso → camada mais barata
```
É interessante quando você não sabe exatamente com que frequência os dados serão acessados.
---
# 15. S3 Standard-IA
**IA = Infrequent Access**
É destinada a dados que:
- São acessados com pouca frequência
- Ainda precisam estar disponíveis rapidamente quando solicitados
Exemplos:
- Backups acessados ocasionalmente
- Dados antigos
- Arquivos de recuperação
A ideia é:
```
Pouco acesso
+
Necessidade de recuperação rápida
=
Standard-IA
```
---
# 16. S3 One Zone-IA
É semelhante ao Standard-IA, mas os dados são armazenados em **uma única Availability Zone**.
Isso reduz custos, porém oferece menor resiliência em comparação com classes que armazenam dados de forma redundante em múltiplas AZs.
Pode ser interessante para dados:
- Recriáveis
- Secundários
- Que não precisam do mesmo nível de resiliência de outras classes
---
# 17. S3 Glacier Instant Retrieval
É destinado a dados de arquivamento que são acessados raramente, mas que precisam ser recuperados rapidamente quando necessário.
Exemplo:
```
Dados históricos
      ↓
Acessados raramente
      ↓
Glacier Instant Retrieval
```
É útil quando você precisa de armazenamento de arquivo com recuperação rápida.
---
# 18. S3 Glacier Flexible Retrieval
É voltado para arquivamento de longo prazo.
O acesso aos dados é menos frequente e a recuperação pode levar mais tempo.
É adequado para:
- Backups
- Arquivos históricos
- Dados de longo prazo
- Disaster Recovery
A principal ideia é:
```
Muito pouco acesso
+
Armazenamento de longo prazo
+
Aceita maior tempo de recuperação
=
Glacier Flexible Retrieval
```
---
# 19. S3 Glacier Deep Archive
É uma das opções mais baratas do S3 para armazenamento de longo prazo.
É destinada a dados que praticamente nunca são acessados.
Exemplos:
- Arquivos regulatórios
- Dados históricos
- Backups de longo prazo
- Informações que precisam ser preservadas por anos
A ideia é:
```
Acesso extremamente raro
+
Retenção muito longa
=
S3 Glacier Deep Archive
```
---
# 20. Comparação das principais Storage Classes
|Storage Class|Acesso|Principal utilização|
|---|---|---|
|S3 Standard|Frequente|Aplicações e dados ativos|
|S3 Intelligent-Tiering|Variável|Acesso imprevisível|
|S3 Standard-IA|Pouco frequente|Dados acessados ocasionalmente|
|S3 One Zone-IA|Pouco frequente|Dados recriáveis e menos críticos|
|Glacier Instant Retrieval|Raro|Arquivos com recuperação rápida|
|Glacier Flexible Retrieval|Muito raro|Arquivamento e backups|
|Glacier Deep Archive|Extremamente raro|Arquivamento de longo prazo|
A regra mental é:
```
Muito acesso
    ↓
S3 Standard
Acesso imprevisível
    ↓
Intelligent-Tiering
Pouco acesso
    ↓
Standard-IA / One Zone-IA
Arquivamento
    ↓
Glacier
Arquivamento de longo prazo
    ↓
Glacier Deep Archive
```
---
# 21. S3 Express One Zone
O **S3 Express One Zone** é uma classe de armazenamento desenvolvida para aplicações que precisam de **acesso muito rápido e baixa latência** aos objetos.
Diferentemente das classes tradicionais do S3 que armazenam dados de forma redundante em múltiplas Availability Zones, o Express One Zone mantém os dados em **uma única Availability Zone**.
A ideia é priorizar:
- Baixa latência
- Alto desempenho
- Acesso muito frequente
- Processamento intensivo de objetos
Pode ser interessante para workloads de alto desempenho, como processamento de dados e aplicações que precisam acessar objetos rapidamente.
Por estar em uma única AZ, deve-se avaliar cuidadosamente a necessidade de resiliência e utilizar mecanismos apropriados para os dados que não podem ser perdidos.
---
# 22. S3 Lifecycle
O **S3 Lifecycle** permite automatizar a transição dos objetos entre Storage Classes ou sua exclusão.
Por exemplo:
```
Dia 0
↓
S3 Standard
Após 30 dias
↓
S3 Standard-IA
Após 90 dias
↓
S3 Glacier
Após 365 dias
↓
Excluir
```
Isso permite reduzir custos automaticamente.
Exemplo:
Uma empresa recebe diariamente logs.
No início:
```
Logs recentes
↓
S3 Standard
```
Depois de algum tempo:
```
Logs antigos
↓
S3 Glacier
```
Depois do período de retenção:
```
Logs muito antigos
↓
Exclusão automática
```
---
# 23. S3 e alta durabilidade
O S3 foi projetado para oferecer **durabilidade extremamente alta** dos objetos.
É importante diferenciar:
**Durabilidade**
→ Probabilidade de os dados não serem perdidos.
**Disponibilidade**
→ Probabilidade de o serviço estar disponível para acesso.
Essa diferença aparece bastante em questões de arquitetura AWS.
---
# 24. S3 não é um filesystem tradicional
É importante não confundir S3 com EBS ou EFS.
### S3
```
Object Storage
```
### EBS
```
Block Storage
```
### EFS
```
File Storage
```
Uma forma simples de lembrar:
```
S3  → objetos/arquivos
EBS → disco para uma instância
EFS → filesystem compartilhado
```
---
# 25. Exemplo de arquitetura
Imagine uma aplicação web que permite upload de imagens.
Uma arquitetura simples poderia ser:
```
Usuário
   ↓
Aplicação
   ↓
S3 Bucket
   ↓
imagem.jpg
```
O S3 pode armazenar as imagens enquanto a aplicação guarda no banco apenas informações como:
```
id
nome
url/key do objeto
data de criação
```
Para distribuição global:
```
Usuário
   ↓
CloudFront
   ↓
S3
   ↓
Imagens
```
---
# 26. O que mais importa para a prova SAA
Os principais conceitos que você deve dominar são:
### S3 básico
- S3 é Object Storage.
- Bucket é o recipiente dos objetos.
- Objeto possui uma Key.
- Bucket pertence a uma Region.
- Nome de bucket deve ser globalmente único.
### Segurança
- IAM Policy → baseada em identidade.
- Bucket Policy → baseada em recurso.
- Block Public Access → ajuda a evitar exposição pública acidental.
### Versioning
- Mantém múltiplas versões do mesmo objeto.
- Ajuda contra exclusões e sobrescritas acidentais.
- Delete Marker pode representar uma exclusão lógica.
### Replication
- CRR → Cross-Region Replication.
- SRR → Same-Region Replication.
- Versioning precisa estar habilitado nos buckets envolvidos.
### Storage Classes
- Standard → acesso frequente.
- Intelligent-Tiering → acesso imprevisível.
- Standard-IA → acesso infrequente.
- One Zone-IA → acesso infrequente e dados menos críticos.
- Glacier → arquivamento.
- Deep Archive → arquivamento de longo prazo.
- Express One Zone → baixa latência e alto desempenho em uma única AZ.
### Lifecycle
Permite mover objetos automaticamente entre Storage Classes e/ou excluí-los após determinado período.
---
# Resumo mental
Podemos resumir o S3 desta forma:
```
                    AMAZON S3
                        │
        ┌───────────────┼────────────────┐
        │               │                │
     Storage         Security        Management
        │               │                │
    Objects       Bucket Policy       Versioning
    Buckets       IAM Policy          Replication
        │          Block Public       Lifecycle
        │             Access
        │
 Storage Classes
        │
 ┌──────┼───────────┬─────────────┐
 │      │           │             │
Standard  IA      Glacier    Deep Archive
        │
 Intelligent
 Tiering
        │
 Express One Zone
```
A principal ideia para guardar é:

> **Amazon S3 é um serviço de Object Storage altamente durável e escalável. Os dados são armazenados em Buckets como Objects, e o S3 oferece mecanismos de segurança, versionamento, replicação, lifecycle e diferentes Storage Classes para equilibrar custo, desempenho e frequência de acesso.**