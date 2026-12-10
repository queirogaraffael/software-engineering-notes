## 1. S3 Lifecycle Rules
As **Lifecycle Rules** permitem automatizar o gerenciamento do ciclo de vida dos objetos armazenados no Amazon S3.
A ideia principal é:

> Conforme um objeto fica mais antigo ou atende a determinadas condições, o S3 pode movê-lo para uma classe de armazenamento mais barata ou até excluí-lo automaticamente.
### Exemplo
Imagine que você armazene logs:
```
Dia 0       → S3 Standard
Após 30 dias → S3 Standard-IA
Após 90 dias → S3 Glacier
Após 1 ano   → Exclusão
```
Isso pode reduzir bastante os custos de armazenamento.
### Ações que uma Lifecycle Rule pode executar
Uma regra pode:
- Mover objetos para outra Storage Class.
- Excluir objetos após determinado período.
- Excluir versões antigas de objetos.
- Remover delete markers.
- Fazer transições relacionadas a versões não atuais.
### Exemplo prático
Uma empresa armazena relatórios diariamente.
Durante os primeiros 30 dias, os relatórios são acessados frequentemente:
```
S3 Standard
```
Depois de 30 dias, o acesso diminui:
```
S3 Standard-IA
```
Depois de 90 dias, quase nunca são acessados:
```
S3 Glacier
```
Depois de 7 anos, eles não são mais necessários:
```
Delete
```
O Lifecycle automatiza todo esse processo.
---
# 2. S3 Analytics
O **S3 Storage Class Analysis** ajuda a identificar padrões de acesso aos objetos para determinar se eles poderiam ser movidos para uma classe de armazenamento mais econômica.
Por exemplo, você pode descobrir que:
```
Objetos são armazenados em S3 Standard
        ↓
Quase não são acessados depois de 45 dias
        ↓
Talvez Standard-IA seja mais adequado
```
Isso ajuda a tomar decisões sobre Lifecycle Rules.
### Ponto importante
O Storage Class Analysis não é simplesmente uma regra automática que move todos os objetos.
Ele fornece informações sobre o padrão de acesso para ajudar você a decidir quais Lifecycle Rules fazem sentido.
---
# 3. S3 Requester Pays
Normalmente, o proprietário de um bucket S3 paga pelos custos relacionados ao uso desse bucket.
Com **Requester Pays**, quem faz a requisição passa a ser responsável pelos custos associados àquela requisição e aos dados transferidos.
### Exemplo
Imagine uma empresa que disponibiliza um enorme conjunto de dados publicamente:
```
Bucket S3
   ↓
Dataset público
   ↓
Milhares de usuários fazem downloads
```
Sem Requester Pays:
```
Empresa → paga pelos custos
```
Com Requester Pays:
```
Usuário que acessa → paga pelos custos da requisição
```
Isso é especialmente útil para grandes datasets públicos que podem receber muitos acessos.
### Atenção
Requester Pays não significa simplesmente que o usuário paga tudo relacionado ao S3.
A funcionalidade muda principalmente a responsabilidade pelos custos associados às requisições e transferência de dados aplicáveis.
---
# 4. S3 Event Notifications
O S3 pode gerar **notificações quando determinados eventos acontecem em um bucket**.
Por exemplo:
```
Arquivo enviado para S3
        ↓
S3 detecta o evento
        ↓
Notificação
        ↓
Lambda
```
Isso permite criar arquiteturas orientadas a eventos.
### Eventos comuns
Podemos reagir a eventos como:
- Object Created
- Object Removed
- Object Restored
- Object Replication
Por exemplo:
```
Usuário envia imagem
        ↓
S3
        ↓
Object Created
        ↓
Lambda
        ↓
Processa a imagem
```
---
# 5. Destinos das S3 Event Notifications
As notificações de eventos do S3 podem ser integradas principalmente com:
### Amazon SNS
Usado para publicar uma mensagem para vários consumidores.
```
S3
 ↓
SNS
 ↓
Vários consumidores
```
### Amazon SQS
Usado para colocar os eventos em uma fila.
```
S3
 ↓
SQS
 ↓
Consumer
```
Isso é muito útil quando você deseja processar eventos de forma assíncrona.
### AWS Lambda
Permite executar código automaticamente quando determinado evento ocorre.
```
S3
 ↓
Lambda
 ↓
Processamento
```
### Exemplo
Imagine um sistema de processamento de imagens:
```
Usuário envia imagem
        ↓
S3
        ↓
Object Created
        ↓
Lambda
        ↓
Redimensiona imagem
        ↓
Salva resultado no S3
```
Esse é um exemplo clássico de arquitetura serverless orientada a eventos.
---
# 6. S3 Performance
O Amazon S3 foi projetado para oferecer alta escalabilidade e alta taxa de requisições.
Um ponto importante é que o S3 pode lidar com grandes volumes de operações simultâneas.
### Prefixos
A organização dos objetos dentro de um bucket pode utilizar prefixos.
Exemplo:
```
images/2026/january/image1.jpg
images/2026/january/image2.jpg
logs/2026/january/log1.txt
```
Os prefixos podem ser utilizados para organizar os objetos e também para distribuir as requisições.
### Multipart Upload
Para arquivos grandes, o S3 oferece **Multipart Upload**.
Em vez de enviar um arquivo inteiro:
```
Arquivo de 10 GB
       ↓
Upload único
```
podemos dividi-lo:
```
10 GB
 ↓
Parte 1
Parte 2
Parte 3
...
Parte N
```
E enviar as partes separadamente.
### Vantagens
O Multipart Upload permite:
- Fazer upload de partes em paralelo.
- Melhorar a performance.
- Recuperar mais facilmente de falhas.
- Enviar arquivos grandes de maneira mais eficiente.
É especialmente importante para objetos grandes.
---
# 7. S3 Batch Operations
O **S3 Batch Operations** permite executar uma operação em grande quantidade de objetos de forma automatizada.
Imagine que você tenha:
```
10 milhões de objetos
```
E precise realizar determinada operação em todos eles.
Em vez de processar cada objeto individualmente, você pode utilizar o S3 Batch Operations.
### Exemplos de operações
Pode ser utilizado para:
- Copiar objetos.
- Restaurar objetos do Glacier.
- Aplicar tags.
- Alterar ACLs.
- Executar operações relacionadas a objetos.
- Invocar AWS Lambda para processamento.
### Exemplo
Imagine:
```
10 milhões de imagens
        ↓
Precisam receber uma determinada tag
        ↓
S3 Batch Operations
        ↓
Tag aplicada em todos os objetos
```
O S3 Batch Operations é útil quando precisamos executar uma ação em **grandes quantidades de objetos**.
---
# 8. S3 Storage Lens
O **Amazon S3 Storage Lens** fornece visibilidade e métricas sobre o uso do Amazon S3.
Ele ajuda a entender:
- Como o armazenamento está sendo utilizado.
- Quanto armazenamento está sendo consumido.
- Quais buckets estão crescendo.
- Como os dados estão distribuídos.
- Padrões de acesso.
- Possíveis oportunidades de redução de custos.
- Configurações relacionadas à proteção dos dados.
Pode fornecer uma visão de vários buckets e até de diferentes contas, dependendo da configuração.
### Exemplo
Imagine uma organização com:
```
Conta AWS
 ├── Bucket A
 ├── Bucket B
 ├── Bucket C
 ├── Bucket D
 └── Bucket E
```
O Storage Lens ajuda a obter uma visão consolidada do uso do S3.
---
# 9. Diferença entre Storage Class Analysis e Storage Lens
É importante não confundir os dois.
### S3 Storage Class Analysis
Foco:

> "Como meus objetos estão sendo acessados e quais poderiam ser movidos para uma classe de armazenamento diferente?"
Está relacionado principalmente à **otimização das Storage Classes**.
### S3 Storage Lens
Foco:

> "Como estou utilizando o S3 como um todo?"
Oferece uma visão mais ampla sobre:
- Armazenamento.
- Uso.
- Atividade.
- Custos e otimização.
- Proteção dos dados.
- Tendências.
Uma forma simples de lembrar:
```
Storage Class Analysis
        ↓
Padrão de acesso
        ↓
Qual Storage Class utilizar?
Storage Lens
        ↓
Visão geral do S3
        ↓
Como estou utilizando meu armazenamento?
```
---
# 10. Resumo para a prova
|Conceito|Para que serve|
|---|---|
|**Lifecycle Rules**|Automatizar transições entre Storage Classes e exclusão de objetos|
|**Storage Class Analysis**|Analisar padrões de acesso para ajudar na escolha de Storage Classes|
|**Requester Pays**|Fazer com que o requester assuma determinados custos de acesso|
|**Event Notifications**|Reagir automaticamente a eventos ocorridos no S3|
|**SNS**|Receber/publicar notificações para múltiplos consumidores|
|**SQS**|Receber eventos em uma fila para processamento assíncrono|
|**Lambda**|Executar código em resposta a eventos do S3|
|**Multipart Upload**|Dividir arquivos grandes em partes para melhorar o upload|
|**S3 Batch Operations**|Executar operações em grande quantidade de objetos|
|**S3 Storage Lens**|Obter visibilidade e métricas sobre o uso do S3|
## O que memorizar
### Lifecycle
```
Objeto antigo
     ↓
Storage Class mais barata
     ↓
Eventualmente pode ser excluído
```
### Event Notifications
```
Evento no S3
     ↓
SNS / SQS / Lambda
```
### Multipart Upload
```
Arquivo grande
     ↓
Divide em partes
     ↓
Upload paralelo
```
### Batch Operations
```
Milhões de objetos
     ↓
Uma operação em massa
```
### Storage Lens
```
Vários buckets
     ↓
Métricas e visibilidade
     ↓
Otimização e análise
```
### Requester Pays
```
Usuário acessa o bucket
        ↓
Requester assume custos aplicáveis
```
## Visão geral
Esses recursos tornam o S3 mais do que simplesmente um local para armazenar arquivos.
```
                    Amazon S3
                       │
       ┌───────────────┼────────────────┐
       │               │                │
   Lifecycle        Events          Performance
       │               │                │
   Otimização      Lambda/SQS/SNS   Multipart Upload
       │
       └───────────────┐
                       │
                Gestão em escala
                       │
                Batch Operations
                       │
                  Storage Lens
```
A ideia central desse conteúdo é aprender a **automatizar o ciclo de vida dos dados, reagir a eventos, melhorar performance, operar grandes quantidades de objetos e obter visibilidade sobre o uso do S3**.