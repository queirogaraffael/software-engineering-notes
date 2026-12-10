## Introdução
Na AWS existem diversas formas de executar aplicações e cargas de trabalho. Entre as principais opções estão:
- Amazon EC2
- AWS Fargate
- AWS Batch
Embora todos executem código, cada serviço foi projetado para um tipo diferente de problema.
A principal diferença pode ser resumida da seguinte forma:
|Serviço|Objetivo|
|---|---|
|**Amazon EC2**|Fornecer máquinas virtuais totalmente configuráveis|
|**AWS Fargate**|Executar containers sem gerenciar servidores|
|**AWS Batch**|Orquestrar e executar trabalhos em lote (batch processing)|
Entender quando utilizar cada um é fundamental para criar arquiteturas eficientes, escaláveis e com baixo custo.
---
# Amazon EC2
## O que é?
O Amazon Elastic Compute Cloud (EC2) é o serviço de máquinas virtuais da AWS.
Ele fornece infraestrutura como serviço (IaaS), permitindo controle praticamente total sobre o ambiente computacional.
Com EC2 você escolhe:
- Sistema Operacional
- Quantidade de CPU
- Quantidade de memória RAM
- Tipo de armazenamento (EBS, Instance Store)
- Configuração de rede
- Firewall (Security Groups)
- Atualizações do sistema operacional
- Softwares instalados
Em outras palavras:

> A máquina é sua responsabilidade.
---
## O que você gerencia?
Quando utiliza EC2, você é responsável por praticamente toda a infraestrutura.
Por exemplo:
- atualizar o Linux
- instalar patches de segurança
- configurar Docker
- configurar Kubernetes (caso utilize)
- monitorar uso de CPU
- criar Auto Scaling
- trocar tipos de instância
- instalar drivers
- configurar armazenamento
Quanto maior o controle, maior também a responsabilidade operacional.
---
## Vantagens
- Controle total da máquina
- Grande flexibilidade
- Permite softwares específicos
- Permite drivers personalizados
- Pode utilizar GPUs
- Pode utilizar grandes discos locais
- Ideal para workloads especializados
---
## Desvantagens
- Maior esforço operacional
- Necessidade de manutenção
- Atualizações de segurança
- Configuração de Auto Scaling
- Gerenciamento do sistema operacional
---
# AWS Fargate
## O que é?
O AWS Fargate é um mecanismo de computação **Serverless para Containers**.
Ele executa containers Docker sem que você precise criar ou administrar servidores.
Você simplesmente informa:
- quantidade de CPU
- quantidade de memória
e envia seu container.
Todo o restante é responsabilidade da AWS.
---
## Como funciona?
Em vez de criar uma máquina virtual, você apenas define:
```
CPU: 2 vCPU
Memória: 4 GB
Imagem Docker: minha-api:latest
```
A AWS automaticamente:
- encontra capacidade disponível
- cria o ambiente
- executa o container
- monitora
- encerra quando necessário
Você nunca vê a máquina virtual.
---
# O Fargate usa EC2?
Sim.
Esse é um conceito importante.
Fisicamente, tudo na AWS roda sobre servidores reais e máquinas virtuais.
O Fargate utiliza infraestrutura baseada em EC2 internamente.
A diferença é que essa camada é completamente abstraída.
Ou seja:
Você não escolhe:
- tipo da instância
- sistema operacional
- disco
- rede da máquina
Você apenas informa os recursos necessários para o container.
---
## Por que o Fargate é chamado de Serverless?
"Serverless" não significa ausência de servidores.
Significa que:

> Os servidores existem, mas deixam de ser responsabilidade do cliente.
A AWS assume tarefas como:
- provisionamento
- manutenção
- atualizações
- patches
- substituição de máquinas
- disponibilidade
O desenvolvedor preocupa-se apenas com sua aplicação.
---
## Vantagens
- Zero gerenciamento de servidores
- Escalonamento simplificado
- Provisionamento rápido
- Ideal para microsserviços
- Pagamento por uso
- Excelente integração com ECS e EKS
---
## Desvantagens
- Menor controle da infraestrutura
- Algumas limitações de hardware
- Não suporta todos os tipos de workloads
- Pode ser mais caro para cargas permanentes de longa duração
---
# EC2 vs Fargate
|Característica|EC2|Fargate|
|---|---|---|
|Gerenciamento de servidores|Sim|Não|
|Sistema Operacional|Cliente|AWS|
|Atualizações|Cliente|AWS|
|Docker|Cliente instala|Já suportado|
|Controle da máquina|Total|Limitado|
|Modelo|IaaS|Serverless|
|Provisionamento|Manual|Automático|
|Cobrança|Instância ligada|Recursos consumidos pelo container|
---
# Quando utilizar EC2?
EC2 é recomendado quando:
- precisa de acesso ao sistema operacional
- utiliza drivers específicos
- necessita GPUs
- precisa de discos locais grandes
- possui aplicações legadas
- deseja controle completo da infraestrutura
Exemplos:
- Banco de dados próprio
- Aplicações legadas
- Renderização gráfica
- Machine Learning com GPU
- Kubernetes autogerenciado
---
# Quando utilizar Fargate?
Fargate é ideal quando:
- usa Docker
- possui microsserviços
- quer simplicidade operacional
- deseja reduzir manutenção
- não precisa controlar servidores
Exemplos:
- APIs REST
- Backend Java Spring Boot
- Workers
- Aplicações Web
- Processamento leve
---
# AWS Batch
## O que é?
AWS Batch é um serviço de orquestração de processamento em lote.
Ele não executa diretamente o processamento.
Seu trabalho é:
- organizar filas
- iniciar containers
- escalar recursos
- controlar dependências
- reexecutar tarefas com falha
---
## Batch Processing
Batch Processing significa executar grandes volumes de trabalho sem interação do usuário.
São tarefas que:
- podem esperar
- processam muitos dados
- normalmente executam em horários programados
Ao contrário de APIs REST, o usuário não espera uma resposta imediata.
---
## Como o AWS Batch funciona?
O Batch recebe trabalhos enviados para uma fila.
Depois disso ele:
1. Analisa prioridades
2. Analisa dependências
3. Escolhe recursos computacionais
4. Provisiona infraestrutura
5. Executa containers
6. Finaliza recursos automaticamente
---
# O AWS Batch possui servidores?
Não.
Assim como o ECS, o AWS Batch utiliza outros serviços computacionais.
Ele pode executar tarefas usando:
- Amazon EC2
- AWS Fargate
Ou seja:
AWS Batch é um orquestrador.
EC2 e Fargate são os motores computacionais.
---
# AWS Batch + EC2
Nesse modelo o Batch cria automaticamente instâncias EC2 para executar os containers.
Você continua tendo todas as vantagens do EC2:
- GPUs
- grandes discos
- maior memória
- processamento longo
Além disso, o Batch cria e remove as instâncias automaticamente.
---
# AWS Batch + Fargate
Também é possível configurar o Batch utilizando Fargate.
Nesse cenário:
- nenhuma máquina é gerenciada
- containers iniciam rapidamente
- cobrança ocorre apenas durante a execução
- infraestrutura continua totalmente abstraída
É uma excelente escolha para workloads rápidos.
---
# Limitação importante do Fargate
O Fargate possui limite máximo de aproximadamente **14 horas por tarefa**.
Se o processamento durar:
- dias
- semanas
- processamento contínuo
o recomendado é utilizar EC2.
---
# Quando escolher Batch com Fargate?
Utilize quando:
- tarefas duram poucas horas
- quer simplicidade
- não deseja administrar servidores
- processamento inicia rapidamente
Exemplos:
- geração de PDFs
- envio de e-mails
- pequenas conversões de arquivos
- processamento de imagens
---
# Quando escolher Batch com EC2?
Utilize quando:
- tarefas podem durar dias
- precisa de GPU
- exige grandes volumes de armazenamento
- deseja utilizar Spot Instances
- busca o menor custo possível
---
# EC2 Spot
Spot Instances são máquinas ociosas da AWS disponibilizadas com grande desconto.
A economia pode chegar a aproximadamente **90%** em relação às instâncias On-Demand.
Entretanto:
A AWS pode interromper uma Spot Instance quando precisar da capacidade.
---
# Por que AWS Batch combina perfeitamente com Spot?
Esse é um dos maiores diferenciais do AWS Batch.
Quando uma Spot Instance é interrompida:
1. o Batch detecta a interrupção
2. cria outra instância automaticamente
3. recoloca a tarefa na fila
4. reinicia o processamento
Assim, o Batch elimina praticamente toda a complexidade do uso de Spot.
---
# Principais vantagens do Batch + Spot
- enorme redução de custos
- recuperação automática de falhas
- gerenciamento automático da infraestrutura
- escalabilidade automática
- utilização eficiente da capacidade disponível
É uma das arquiteturas mais econômicas para processamento em larga escala.
---
# Casos de uso do Batch Processing
## Processamento Financeiro
- geração de boletos
- faturamento mensal
- folha de pagamento
- conciliação bancária
---
## Engenharia de Dados
- ETL
- Data Warehouse
- limpeza de dados
- transformação de dados
---
## Business Intelligence
- geração de dashboards
- consolidação de métricas
- relatórios gerenciais
---
## Mídia
- renderização de vídeos
- conversão de vídeos
- processamento de imagens
- efeitos visuais
---
## Computação Científica
- simulações
- previsão do tempo
- análise genética
- simulações financeiras
---
## E-commerce
- atualização de milhões de produtos
- atualização de preços
- sincronização de estoque
- processamento de catálogos
---
## Operações de TI
- backups
- arquivamento
- compressão de logs
- criptografia de arquivos
---
# Resumo Comparativo
|Serviço|Melhor para|Gerencia servidores?|Controle|Escalabilidade|
|---|---|---|---|---|
|**EC2**|Máquinas virtuais e workloads especializados|Sim|Alto|Manual ou Auto Scaling|
|**Fargate**|Containers e microsserviços|Não|Médio|Automática|
|**AWS Batch**|Processamento em lote|Não (orquestra)|Depende do motor utilizado|Automática|
---
# Guia rápido de decisão
|Cenário|Melhor escolha|
|---|---|
|API Spring Boot|Fargate|
|Microsserviços|Fargate|
|Aplicação legada|EC2|
|GPU|EC2|
|Longo processamento|Batch + EC2|
|ETL|Batch|
|Renderização de vídeos|Batch + EC2 Spot|
|Machine Learning pesado|Batch + EC2|
|Conversão rápida de arquivos|Batch + Fargate|
|Processamento de milhões de registros|Batch + EC2 Spot|
---
# Conclusão
Embora EC2, Fargate e AWS Batch possam executar aplicações, eles atendem a necessidades diferentes:
- **EC2** oferece máximo controle sobre a infraestrutura e é ideal para workloads especializados ou de longa duração.
- **Fargate** abstrai completamente os servidores, simplificando a execução de containers e reduzindo a carga operacional.
- **AWS Batch** é um orquestrador de processamento em lote, capaz de utilizar EC2 ou Fargate como ambiente de execução, adicionando gerenciamento de filas, dependências, escalabilidade automática e recuperação de falhas.
Na prática, esses serviços não competem entre si. Eles se complementam e podem ser combinados na mesma arquitetura para atender diferentes tipos de carga de trabalho com o melhor equilíbrio entre custo, desempenho e simplicidade operacional.