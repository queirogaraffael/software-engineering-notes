## 1. Introdução a Serverless
**Serverless** é um modelo de computação em que o desenvolvedor não precisa administrar diretamente os servidores que executam a aplicação.
Isso não significa que não existam servidores. Eles continuam existindo, mas são **gerenciados pela AWS**.
Em uma arquitetura tradicional, você normalmente precisa se preocupar com:
- Servidores EC2
- Sistema operacional
- Patches e atualizações
- Capacidade dos servidores
- Escalabilidade
- Alta disponibilidade
- Provisionamento
Em uma arquitetura Serverless, grande parte disso é responsabilidade da AWS.
### Principais características
- Não é necessário gerenciar servidores.
- Escalabilidade automática.
- Pagamento geralmente baseado no uso.
- Alta disponibilidade gerenciada pela AWS.
- Redução da necessidade de administração de infraestrutura.
- Muito adequado para aplicações orientadas a eventos.
### Exemplos de serviços Serverless da AWS
- AWS Lambda
- Amazon DynamoDB
- Amazon API Gateway
- Amazon Cognito
- AWS Step Functions
- Amazon S3
Uma arquitetura comum é:
**Cliente → API Gateway → Lambda → DynamoDB**
---
# 2. AWS Lambda
O **AWS Lambda** permite executar código sem precisar provisionar ou administrar servidores.
Você fornece uma função e a AWS executa essa função quando ocorre um evento.
Exemplo:
```
Usuário
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
```
A Lambda pode ser utilizada para:
- APIs
- Processamento de arquivos
- Automação
- Processamento de eventos
- Backend de aplicações
- Processamento de mensagens
- Jobs automatizados
- Integração entre serviços AWS
---
## 3. Como funciona o Lambda
Uma função Lambda normalmente possui:
- Código
- Runtime
- Memória
- Timeout
- Variáveis de ambiente
- IAM Execution Role
- Event source
A Lambda é executada quando recebe um **evento**.
Exemplos:
```
S3 → Lambda
```
Um arquivo é enviado para um bucket e a Lambda é executada.
```
API Gateway → Lambda
```
Um cliente chama uma API e a Lambda processa a requisição.
```
EventBridge → Lambda
```
Um evento programado ou baseado em regras executa a função.
```
SQS → Lambda
```
Mensagens de uma fila são processadas pela Lambda.
---
# 4. Modelo de cobrança do Lambda
O Lambda utiliza um modelo baseado no consumo.
O custo está relacionado principalmente a:
- Número de requisições.
- Tempo de execução.
- Memória configurada.
Quanto mais memória você atribui à função, maior tende a ser o poder computacional disponível.
Um ponto importante:
**Lambda não é cobrado como uma EC2 tradicional que fica ligada continuamente.**
Você paga pelo uso da função.
---
# 5. Lambda Limits
O Lambda possui limites de execução que precisam ser considerados no projeto.
Um dos mais importantes é o **timeout**.
Uma função Lambda possui um tempo máximo de execução de **15 minutos**.
Isso significa que Lambda não é adequada para processos extremamente longos.
Por exemplo:
```
Processamento de 30 segundos → adequado
Processamento de 5 minutos → pode ser adequado
Processamento de várias horas → Lambda não é adequada
```
Também existem limites relacionados a:
- Memória
- Tamanho do deployment
- Concorrência
- Número de requisições
- Armazenamento temporário
- Payload de eventos
Para a prova SAA, é importante entender principalmente que **Lambda é destinada a funções de curta duração e execução orientada a eventos**.
---
# 6. Lambda Concurrency
**Concurrency** representa aproximadamente o número de execuções Lambda que estão acontecendo simultaneamente.
Imagine que uma função receba uma requisição:
```
Request 1 → Lambda
```
Enquanto ela está executando, chega outra:
```
Request 2 → Lambda
```
E outra:
```
Request 3 → Lambda
```
Podemos ter:
```
3 execuções simultâneas
```
Portanto:
**Concurrency = número de execuções simultâneas de uma função Lambda.**
---
## 7. Reserved Concurrency
A **Reserved Concurrency** permite reservar uma quantidade específica de concorrência para uma função.
Exemplo:
```
Lambda A
Reserved Concurrency = 10
```
Isso significa que a função poderá utilizar até 10 execuções simultâneas.
Também evita que essa função consuma toda a concorrência disponível da conta.
---
# 8. Provisioned Concurrency
A **Provisioned Concurrency** mantém ambientes de execução Lambda previamente inicializados.
Isso reduz o problema de **Cold Start**.
É especialmente útil quando:
- A aplicação precisa de baixa latência.
- Existem requisitos de resposta muito rápidos.
- A Lambda recebe tráfego frequente.
- Cold Start é um problema.
### Diferença importante
**Reserved Concurrency**
Controla/reserva a quantidade de concorrência disponível.
**Provisioned Concurrency**
Mantém ambientes prontos para reduzir Cold Starts.
São conceitos diferentes.
---
# 9. Lambda SnapStart
O **Lambda SnapStart** ajuda a reduzir o tempo de inicialização de funções Lambda, especialmente em runtimes como Java.
A ideia é criar um snapshot de um ambiente inicializado e reutilizá-lo para iniciar novas execuções mais rapidamente.
Isso reduz o impacto do:
**Cold Start**
É especialmente interessante para aplicações Java, nas quais o processo de inicialização pode ser mais demorado.
---
# 10. Lambda@Edge e CloudFront Functions
Esses recursos permitem executar código próximo aos usuários utilizando a infraestrutura global do CloudFront.
São úteis para modificar ou processar requisições e respostas no edge.
## CloudFront Functions
São funções extremamente leves e rápidas.
São adequadas para tarefas simples, como:
- Manipulação de headers.
- Redirecionamentos.
- Reescrita de URLs.
- Manipulação de requisições.
- Lógica simples de cache.
Possuem execução muito rápida e são voltadas para operações simples.
---
## Lambda@Edge
Lambda@Edge é mais poderosa e permite executar lógica mais complexa no edge.
Pode ser utilizada para:
- Modificação de requests/responses.
- Autenticação.
- Personalização de conteúdo.
- Manipulação mais avançada de requisições.
### Regra simplificada
```
CloudFront Functions
        ↓
Mais simples e extremamente rápido
Lambda@Edge
        ↓
Mais poderoso e complexo
```
Para a prova, é importante saber escolher entre os dois conforme a complexidade da lógica.
---
# 11. Lambda em VPC
Por padrão, uma função Lambda não precisa estar dentro da sua VPC.
Entretanto, pode ser necessário conectar a Lambda a recursos privados dentro de uma VPC.
Exemplo:
```
Lambda
   ↓
VPC
   ↓
RDS privado
```
Isso permite que uma Lambda acesse recursos que não são publicamente acessíveis.
Por exemplo:
- RDS
- ElastiCache
- EC2
- Serviços internos privados
### Atenção
Colocar uma Lambda em uma VPC **não significa automaticamente que ela terá acesso à Internet**.
Se ela precisar acessar a Internet, a arquitetura de rede precisa ser configurada adequadamente, normalmente envolvendo:
```
Lambda
 ↓
Private Subnet
 ↓
NAT Gateway
 ↓
Internet Gateway
 ↓
Internet
```
---
# 12. RDS invocando Lambda e Event Notifications
A AWS permite integrar serviços para executar Lambda como resposta a eventos.
Uma arquitetura pode ser:
```
Evento
   ↓
Serviço AWS
   ↓
Lambda
   ↓
Processamento
```
Isso permite construir arquiteturas orientadas a eventos.
A ideia principal é:
**um evento acontece → uma função é acionada automaticamente.**
Isso reduz a necessidade de aplicações ficarem constantemente verificando se alguma coisa aconteceu.
---
# 13. Amazon DynamoDB
O **Amazon DynamoDB** é um banco de dados NoSQL totalmente gerenciado e Serverless.
Ele é baseado em um modelo de **chave-valor e documentos**.
É adequado para aplicações que precisam de:
- Alta escalabilidade.
- Baixa latência.
- Grande volume de requisições.
- Alta disponibilidade.
- Escalabilidade automática.
Diferentemente de bancos relacionais tradicionais, o DynamoDB não utiliza o modelo tradicional de:
```
Tabela
 ↓
Linhas
 ↓
Colunas relacionais
```
Ele trabalha com:
```
Tabela
 ↓
Items
 ↓
Attributes
```
---
# 14. DynamoDB — Item e Attribute
Um **Item** pode ser comparado, de maneira simplificada, a uma linha.
Um **Attribute** pode ser comparado a uma coluna.
Exemplo:
```
User
{
    id: 10,
    name: "Raffael",
    age: 27
}
```
Nesse exemplo:
```
Item = usuário inteiro
Attributes:
id
name
age
```
Os itens de uma tabela DynamoDB não precisam necessariamente possuir exatamente os mesmos atributos.
Isso proporciona flexibilidade ao modelo de dados.
---
# 15. DynamoDB Partition Key
A **Partition Key** é extremamente importante no DynamoDB.
Ela é usada para determinar onde os dados serão armazenados.
Exemplo:
```
UserId = 123
```
O DynamoDB utiliza a chave para distribuir os dados entre as partições.
Uma boa distribuição da Partition Key ajuda a evitar concentração excessiva de tráfego em uma única partição.
Isso é importante para obter:
- Escalabilidade.
- Performance.
- Distribuição adequada dos dados.
---
# 16. Composite Primary Key
Uma tabela DynamoDB pode utilizar:
```
Partition Key
+
Sort Key
```
Exemplo:
```
Partition Key = UserId
Sort Key = OrderId
```
Isso permite organizar múltiplos itens relacionados dentro da mesma partition key.
Exemplo:
```
UserId = 100
OrderId = 1
UserId = 100
OrderId = 2
UserId = 100
OrderId = 3
```
A Partition Key identifica o grupo e a Sort Key ajuda a organizar os itens dentro desse grupo.
---
# 17. DynamoDB Advanced Features
O DynamoDB possui diversas funcionalidades avançadas.
## DynamoDB Streams
O **DynamoDB Streams** registra alterações realizadas nos itens de uma tabela.
Por exemplo:
```
DynamoDB
   ↓
DynamoDB Streams
   ↓
Lambda
```
Quando um item é criado, alterado ou removido, uma Lambda pode ser acionada para processar essa alteração.
Isso é muito útil em arquiteturas orientadas a eventos.
---
## DynamoDB Global Tables
Permite replicar dados do DynamoDB entre múltiplas regiões AWS.
Exemplo:
```
Region A
DynamoDB
   ↕
Region B
DynamoDB
```
Isso pode ser utilizado para:
- Aplicações globais.
- Baixa latência para usuários de diferentes regiões.
- Disaster Recovery.
- Alta disponibilidade entre regiões.
---
## DynamoDB TTL
O **Time To Live (TTL)** permite definir um tempo de expiração para itens.
Exemplo:
```
Session
Expiração: 24 horas
```
Após o período configurado, o DynamoDB pode remover o item automaticamente.
É útil para dados temporários, como:
- Sessões.
- Tokens.
- Dados temporários.
- Cache de informações.
---
## DynamoDB Accelerator — DAX
O **DAX** é um cache totalmente gerenciado para DynamoDB.
Arquitetura:
```
Application
     ↓
    DAX
     ↓
 DynamoDB
```
Ele pode reduzir a latência de leitura de aplicações que utilizam DynamoDB intensivamente.
---
# 18. Amazon API Gateway
O **Amazon API Gateway** permite criar, publicar, monitorar e proteger APIs.
Uma arquitetura Serverless muito comum é:
```
Cliente
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
```
O API Gateway funciona como a porta de entrada para a aplicação.
Pode lidar com:
- HTTP requests.
- Autenticação.
- Autorização.
- Throttling.
- CORS.
- Versionamento.
- Monitoramento.
- Integração com Lambda e outros serviços.
---
# 19. API Gateway + Lambda
Uma das arquiteturas mais importantes para Serverless é:
```
Cliente
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
```
Imagine uma API:
```
GET /users/10
```
O fluxo pode ser:
```
Cliente
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
   ↓
Resposta
```
Isso permite construir APIs sem administrar servidores.
---
# 20. API Gateway e Throttling
O API Gateway pode controlar a quantidade de requisições recebidas.
Isso ajuda a proteger o backend contra excesso de tráfego.
Por exemplo:
```
Cliente
 ↓
API Gateway
 ↓
Limitação de requisições
 ↓
Lambda
```
Se houver requisições demais, o API Gateway pode aplicar throttling.
Isso protege recursos como Lambda e outros serviços backend.
---
# 21. CORS
**CORS — Cross-Origin Resource Sharing** permite controlar requisições feitas entre diferentes origens.
Exemplo:
```
Frontend:
https://app.example.com
API:
https://api.example.com
```
Como são origens diferentes, o navegador pode aplicar regras de CORS.
O API Gateway pode ser configurado para permitir as origens, métodos e headers necessários.
---
# 22. AWS Step Functions
O **AWS Step Functions** permite criar workflows utilizando serviços AWS.
Imagine:
```
Lambda A
   ↓
Lambda B
   ↓
DynamoDB
   ↓
Lambda C
```
Em vez de implementar toda a lógica de orquestração manualmente, o Step Functions pode controlar esse fluxo.
Ele permite:
- Sequenciamento.
- Estados.
- Condições.
- Repetições.
- Tratamento de erros.
- Paralelismo.
- Esperas.
- Execução de workflows.
Exemplo:
```
Início
  ↓
Validar pedido
  ↓
Pagamento aprovado?
  ↓
Sim
  ↓
Processar pedido
  ↓
Enviar confirmação
  ↓
Fim
```
---
# 23. Step Functions — Retry e Error Handling
Uma grande vantagem é o tratamento de falhas.
Por exemplo:
```
Lambda
   ↓
Falha
   ↓
Retry
   ↓
Lambda
```
Também é possível criar caminhos diferentes:
```
Pagamento
   ↓
Sucesso → Processar pedido
   ↓
Falha → Cancelar pedido
```
Isso facilita bastante a criação de processos distribuídos e confiáveis.
---
# 24. Amazon Cognito
O **Amazon Cognito** fornece funcionalidades de autenticação e gerenciamento de usuários para aplicações.
Ele permite implementar:
- Login.
- Cadastro.
- Autenticação.
- Controle de acesso.
- Tokens.
- Federação de identidade.
Existem dois conceitos importantes:
## User Pools
Gerenciam usuários e autenticação.
Exemplo:
```
Usuário
   ↓
Cognito User Pool
   ↓
Login
   ↓
Tokens
```
Pode ser utilizado para:
- Cadastro de usuários.
- Login.
- Recuperação de senha.
- MFA.
- Gerenciamento de identidade.
---
## Identity Pools
Permitem fornecer aos usuários **credenciais temporárias da AWS** para acessar recursos AWS.
Exemplo:
```
Usuário
   ↓
Cognito
   ↓
Credenciais temporárias
   ↓
S3
```
Portanto:
**User Pool → autenticação de usuários**
**Identity Pool → acesso temporário a recursos AWS**
Essa diferença é muito importante para a prova.
---
# 25. Arquitetura Serverless completa
Um exemplo bastante comum seria:
```
                    ┌──────────────┐
                    │    Usuário   │
                    └──────┬───────┘
                           ↓
                    ┌──────────────┐
                    │ API Gateway  │
                    └──────┬───────┘
                           ↓
                    ┌──────────────┐
                    │    Lambda    │
                    └──────┬───────┘
                           ↓
                    ┌──────────────┐
                    │  DynamoDB    │
                    └──────────────┘
```
Para autenticação:
```
Usuário
   ↓
Cognito
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
```
Para processamento assíncrono:
```
API Gateway
     ↓
Lambda
     ↓
SQS
     ↓
Lambda
     ↓
DynamoDB
```
Para workflows:
```
API Gateway
     ↓
Lambda
     ↓
Step Functions
     ↓
Lambda A
     ↓
Lambda B
     ↓
DynamoDB
```
---
# 26. Conceitos mais importantes para a prova SAA
## Lambda
Lembre-se:
- Executa código sem gerenciar servidores.
- É orientada a eventos.
- Escala automaticamente.
- Cobrança baseada no uso.
- Possui limite máximo de execução.
- Concurrency controla execuções simultâneas.
- Provisioned Concurrency reduz Cold Start.
- SnapStart reduz tempo de inicialização, especialmente relevante para Java.
---
## Lambda@Edge vs CloudFront Functions
```
CloudFront Functions
→ lógica simples
→ extremamente rápida
→ manipulação de requests/responses
Lambda@Edge
→ lógica mais complexa
→ maior capacidade
→ execução no edge
```
---
## DynamoDB
Lembre-se:
- NoSQL.
- Serverless.
- Alta escalabilidade.
- Baixa latência.
- Partition Key.
- Sort Key.
- Streams.
- Global Tables.
- TTL.
- DAX.
---
## API Gateway
Lembre-se:
- Cria e expõe APIs.
- Pode integrar com Lambda.
- Permite autenticação e autorização.
- Suporta throttling.
- Pode tratar CORS.
- É muito utilizado em arquiteturas Serverless.
---
## Step Functions
Pense em:
**Orquestração de workflows.**
Em vez de uma Lambda controlar manualmente várias etapas, o Step Functions pode controlar:
```
Etapa 1
 ↓
Etapa 2
 ↓
Condição
 ↓
Etapa 3 ou Etapa 4
 ↓
Fim
```
---
## Cognito
Memorize principalmente:
```
User Pool
→ autenticação e gerenciamento de usuários
Identity Pool
→ credenciais temporárias para acessar recursos AWS
```
---
# 27. Resumo final
Uma arquitetura Serverless geralmente busca retirar do desenvolvedor a responsabilidade de gerenciar servidores e infraestrutura.
Os principais componentes estudados aqui possuem funções diferentes:
|Serviço|Função principal|
|---|---|
|**Lambda**|Executar código sem gerenciar servidores|
|**DynamoDB**|Banco NoSQL Serverless|
|**API Gateway**|Criar e expor APIs|
|**Step Functions**|Orquestrar workflows|
|**Cognito**|Autenticação e identidade|
|**CloudFront Functions**|Lógica simples no edge|
|**Lambda@Edge**|Lógica mais avançada no edge|
|**DynamoDB Streams**|Capturar alterações nos itens|
|**DAX**|Cache para DynamoDB|
|**Global Tables**|Replicação do DynamoDB entre regiões|
|**TTL**|Expiração automática de itens|
A arquitetura Serverless mais clássica para memorizar é:
```
Usuário
   ↓
Cognito
   ↓
API Gateway
   ↓
Lambda
   ↓
DynamoDB
```
E, quando existe um processo complexo:
```
API Gateway
   ↓
Lambda
   ↓
Step Functions
   ↓
Lambda / DynamoDB / outros serviços
```
O ponto central é entender que **Serverless não significa ausência de servidores**. Significa que **a AWS assume grande parte do gerenciamento da infraestrutura**, permitindo que você se concentre principalmente no código e na lógica da aplicação.