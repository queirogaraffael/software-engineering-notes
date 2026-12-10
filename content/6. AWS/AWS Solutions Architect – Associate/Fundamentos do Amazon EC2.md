## 1. AWS Budgets
O **AWS Budgets** é um serviço que permite monitorar e controlar os custos e o consumo de recursos na AWS.
Você pode criar orçamentos para:
- Custos mensais
- Uso de recursos
- Utilização de Reserved Instances
- Utilização de Savings Plans
Quando um orçamento atinge um limite definido (por exemplo, 80% do valor mensal), a AWS pode enviar notificações por e-mail utilizando o Amazon SNS.
### Exemplo
Você define:
- Orçamento mensal: **US$ 50**
- Alerta em **80%**
Quando seus gastos atingirem **US$ 40**, a AWS enviará uma notificação automaticamente.
### Importante
O AWS Budgets **não interrompe recursos automaticamente**.
Seu objetivo principal é monitorar gastos e gerar alertas. Caso deseje interromper recursos automaticamente, é necessário configurar ações adicionais, como o **AWS Budgets Actions**.
---
# 2. Amazon EC2 (Elastic Compute Cloud)
O **Amazon EC2** é o serviço da AWS utilizado para criar máquinas virtuais na nuvem.
Em vez de comprar servidores físicos, você cria instâncias EC2 sob demanda e paga apenas pelo tempo de utilização.
Uma instância EC2 funciona como um computador comum, contendo:
- Processador (CPU)
- Memória RAM
- Armazenamento
- Interface de rede
- Sistema Operacional
### Responsabilidades
**Você administra:**
- Sistema Operacional
- Softwares instalados
- Atualizações
- Configurações de segurança
**A AWS administra:**
- Hardware físico
- Data Centers
- Infraestrutura de rede
- Manutenção dos servidores
---
## Principais casos de uso
O Amazon EC2 é amplamente utilizado para:
- Hospedar sites
- Executar APIs
- Aplicações Web
- Microsserviços
- Ambientes de desenvolvimento
- Ambientes de teste
- Processamentos em lote (Batch)
---
# 3. EC2 User Data
O **User Data** é um script executado automaticamente **na primeira inicialização** de uma instância EC2.
Seu objetivo é automatizar toda a configuração inicial do servidor.
Entre as tarefas mais comuns estão:
- Atualizar o sistema operacional
- Instalar pacotes
- Instalar servidores Web (Apache, Nginx)
- Baixar arquivos da aplicação
- Configurar serviços
- Inicializar aplicações
No Linux, normalmente utiliza-se **Shell Script**. No Windows, utiliza-se **PowerShell**.
### Exemplo
Ao invés de acessar manualmente uma nova máquina para instalar o Nginx, basta colocar os comandos dentro do User Data. Assim que a instância iniciar, o servidor será configurado automaticamente.
Essa prática reduz erros manuais e torna os deployments mais rápidos e reproduzíveis.
---
# 4. Tipos de Instâncias EC2
Cada aplicação possui necessidades diferentes de processamento, memória e armazenamento.
Por isso, a AWS oferece diversas famílias de instâncias EC2.
## General Purpose (Uso Geral)
Equilíbrio entre CPU, memória e rede.
Exemplos:
- t3
- t4g
- m5
- m6i
Indicadas para:
- APIs
- Sites
- Aplicações Web
- Pequenos bancos de dados
- Ambientes de desenvolvimento
---
## Compute Optimized
Possuem maior capacidade de processamento.
Exemplos:
- c5
- c6i
Indicadas para:
- Processamento intensivo
- Renderização
- Servidores de jogos
- Codificação de vídeo
- Computação científica
---
## Memory Optimized
Possuem grande quantidade de memória RAM.
Exemplos:
- r5
- x1
Indicadas para:
- Redis
- SAP HANA
- Bancos de dados em memória
- Big Data
---
## Storage Optimized
Possuem armazenamento local de alta performance.
Exemplos:
- i3
- d3
Indicadas para:
- Bancos NoSQL
- Data Warehouses
- Aplicações com alto volume de I/O
---
## Burstable (Família T)
Exemplos:
- t2
- t3
- t4g
Essas instâncias acumulam **créditos de CPU** enquanto estão ociosas.
Quando precisam de maior processamento, utilizam esses créditos para aumentar temporariamente o desempenho.
São ideais para aplicações que normalmente utilizam pouca CPU, mas apresentam picos ocasionais.
Exemplos:
- APIs pequenas
- Sites institucionais
- Ambientes de desenvolvimento
---
# 5. Como interpretar o nome de uma instância
Exemplo:
**m5.large**
Cada parte possui um significado.
|Parte|Significado|
|---|---|
|m|Família da instância|
|5|Geração|
|large|Tamanho da instância|
Outro exemplo:
**c6i.xlarge**
- c → Compute Optimized
- 6 → Sexta geração
- i → Processador Intel
- xlarge → Maior quantidade de recursos
Quanto maior o tamanho da instância, maior será:
- Número de vCPUs
- Memória RAM
- Largura de banda da rede
---
# 6. Security Groups
Os **Security Groups** funcionam como um firewall virtual das instâncias EC2.
Eles controlam quais conexões podem entrar e sair da máquina.
Uma característica importante é que eles são **Stateful**.
Isso significa que, se uma conexão de entrada for permitida, a resposta dessa conexão será permitida automaticamente, sem necessidade de criar uma regra de saída correspondente.
---
## Regras de Entrada (Inbound Rules)
Controlam quem pode acessar a instância.
Exemplo:
- SSH (22)
- HTTP (80)
- HTTPS (443)
---
## Regras de Saída (Outbound Rules)
Controlam para onde a instância pode enviar dados.
Por padrão, normalmente todo o tráfego de saída é permitido.
---
## Características importantes
- Funcionam no nível da instância.
- Permitem apenas regras de **Allow** (não existe regra de Deny).
- Um Security Group pode ser utilizado por várias instâncias.
- Uma instância pode possuir vários Security Groups.
- É possível referenciar outro Security Group nas regras.
---
## Portas mais utilizadas
|Porta|Serviço|
|---|---|
|22|SSH|
|21|FTP|
|22|SFTP|
|80|HTTP|
|443|HTTPS|
|3389|RDP (Windows)|
|3306|MySQL|
|5432|PostgreSQL|
|27017|MongoDB|
---
# 7. SSH (Secure Shell)
O **SSH** é o protocolo utilizado para acessar servidores Linux remotamente de forma segura.
Toda a comunicação é criptografada.
Para conectar-se a uma instância EC2 são necessários:
- Instância Linux
- Endereço IP público (ou rede privada acessível)
- Par de chaves (Key Pair)
- Security Group permitindo acesso à porta 22
A autenticação é realizada utilizando um par de chaves:
- **Chave Pública:** armazenada na instância EC2.
- **Chave Privada (.pem):** armazenada apenas no computador do usuário.
A chave privada nunca deve ser compartilhada.
---
# 8. Problemas comuns com SSH
As falhas mais frequentes são:
## Porta 22 bloqueada
O Security Group não permite conexões SSH.
---
## Chave incorreta
A chave privada utilizada não corresponde à chave pública cadastrada na instância.
---
## Permissões incorretas da chave
No Linux, a chave privada deve possuir permissões restritas.
---
## Usuário incorreto
Cada AMI possui um usuário padrão.
Exemplos:
|Sistema|Usuário|
|---|---|
|Amazon Linux|ec2-user|
|Ubuntu|ubuntu|
|Debian|admin|
---
## Instância desligada
A instância deve estar no estado **Running**.
---
## Sem IP Público
Caso a instância esteja em uma subnet privada e não exista VPN ou Bastion Host, não será possível conectar via SSH pela Internet.
---
# 9. EC2 Instance Connect
O **EC2 Instance Connect** permite acessar instâncias Linux diretamente pelo navegador, através do Console da AWS.
Vantagens:
- Não exige cliente SSH instalado.
- Não exige gerenciamento manual das chaves.
- Acesso rápido diretamente pelo Console.
- Ideal para acessos administrativos ocasionais.
Para funcionar, a instância deve:
- Estar em execução.
- Utilizar uma AMI compatível.
- Possuir o Security Group permitindo acesso SSH.
---
# 10. IAM Roles para EC2
Muitas aplicações executadas em uma instância EC2 precisam acessar outros serviços da AWS.
Ao invés de armazenar **Access Keys** dentro do servidor, utiliza-se uma **IAM Role**.
Quando uma Role é associada à instância, a AWS fornece automaticamente credenciais temporárias para a aplicação.
Essa é a prática recomendada pela AWS.
### Exemplo
Uma API hospedada em uma EC2 precisa:
- Ler arquivos do Amazon S3.
- Publicar mensagens no Amazon SNS.
- Buscar parâmetros no AWS Systems Manager Parameter Store.
Ao invés de salvar chaves de acesso no código, basta associar uma IAM Role contendo essas permissões.
### Benefícios
- Não existem credenciais fixas armazenadas.
- As credenciais são renovadas automaticamente.
- Maior segurança.
- Segue as boas práticas da AWS.
---
# 11. Opções de Compra de Instâncias EC2
A AWS oferece diferentes modelos de cobrança para atender diferentes tipos de carga de trabalho.
## On-Demand
Você paga apenas pelo tempo em que a instância permanece ligada.
Vantagens:
- Sem compromisso.
- Alta flexibilidade.
- Ideal para testes e aplicações imprevisíveis.
Indicado para:
- Desenvolvimento
- Testes
- Projetos novos
---
## Reserved Instances (RI)
Você assume um compromisso de uso por **1 ou 3 anos** em troca de descontos significativos.
Indicadas para:
- Aplicações que permanecem ligadas continuamente.
Vantagens:
- Redução de custos.
- Cobrança previsível.
---
## Savings Plans
Funcionam de forma semelhante às Reserved Instances, porém oferecem maior flexibilidade.
Ao invés de reservar um tipo específico de instância, você assume um compromisso de gasto por hora.
Vantagens:
- Descontos elevados.
- Flexibilidade para trocar famílias de instâncias.
- Dependendo do plano, também pode ser utilizado com outros serviços computacionais da AWS.
---
## Dedicated Hosts
São servidores físicos dedicados exclusivamente à sua conta AWS.
São utilizados quando:
- Existem requisitos de licenciamento.
- Há exigências regulatórias ou de compliance.
---
## Dedicated Instances
Também utilizam hardware dedicado a um único cliente, porém a AWS gerencia automaticamente a alocação das instâncias no servidor físico.
---
## Capacity Reservations
Permitem reservar capacidade em uma determinada **Availability Zone**.
Seu objetivo é garantir que será possível iniciar novas instâncias mesmo em momentos de alta demanda.
---
# 12. Spot Instances
As **Spot Instances** utilizam capacidade ociosa da AWS e podem oferecer descontos de até **90%** em relação às instâncias On-Demand.
Como contrapartida, a AWS pode interromper a instância quando precisar recuperar essa capacidade.
São indicadas para aplicações tolerantes a interrupções.
Exemplos:
- Processamento em lote (Batch)
- Big Data
- Renderização
- Simulações
- CI/CD
- Machine Learning
Não são recomendadas para:
- Bancos de dados
- Aplicações críticas
- Sistemas que exigem alta disponibilidade contínua
---
# 13. EC2 Spot Fleet
O **Spot Fleet** permite criar um grupo de Spot Instances (e, opcionalmente, instâncias On-Demand) gerenciadas automaticamente pela AWS.
Ao criar um Spot Fleet, você informa:
- Quantidade desejada de capacidade
- Tipos de instâncias aceitos
- Preço máximo
- Estratégia de alocação
Com base nessas informações, a AWS distribui automaticamente as instâncias mais adequadas.
## Vantagens
- Maior disponibilidade.
- Menor risco de interrupções.
- Melhor aproveitamento dos descontos das Spot Instances.
- Distribuição entre diferentes tipos de instâncias e Availability Zones.
É uma solução muito utilizada em workloads distribuídos e altamente escaláveis, onde a redução de custos é uma prioridade.