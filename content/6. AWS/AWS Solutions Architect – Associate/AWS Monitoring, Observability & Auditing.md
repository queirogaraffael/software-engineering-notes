## 1. Introdução ao Monitoramento na AWS
Monitoramento é fundamental para acompanhar a saúde, desempenho, disponibilidade e segurança dos recursos de uma aplicação na AWS.
A AWS possui vários serviços voltados para observabilidade e auditoria. Os principais desta seção são:
- **Amazon CloudWatch**: monitora métricas, logs, alarmes e eventos.
- **Amazon EventBridge**: reage a eventos e automatiza ações.
- **AWS CloudTrail**: registra atividades e chamadas de API realizadas na conta.
- **AWS Config**: acompanha configurações e alterações dos recursos.
- **CloudWatch Synthetics / Network Synthetic Monitor**: permite monitorar disponibilidade e conectividade de aplicações e redes.
Uma forma simples de separar os serviços é:

> **CloudWatch = O que está acontecendo?**
> 
> **CloudTrail = Quem fez o quê?**
> 
> **AWS Config = Como os recursos estão configurados?**
> 
> **EventBridge = O que devo fazer quando algo acontecer?**
---
# 2. Amazon CloudWatch
O **Amazon CloudWatch** é o principal serviço de monitoramento e observabilidade da AWS.
Ele permite acompanhar:
- CPU;
- memória, quando coletada por agente;
- utilização de rede;
- quantidade de requisições;
- erros;
- latência;
- logs da aplicação;
- métricas customizadas;
- eventos;
- alarmes.
O CloudWatch é usado principalmente para responder perguntas como:
- Minha aplicação está saudável?
- A CPU de uma instância está muito alta?
- Quantos erros estão acontecendo?
- O sistema está apresentando aumento de latência?
- Quando determinada métrica ultrapassar um limite, devo executar alguma ação?
---
# 3. CloudWatch Metrics
**Metrics** são valores numéricos utilizados para representar o comportamento de um recurso ou aplicação ao longo do tempo.
Exemplos:
- CPU de uma EC2;
- número de requisições de um Application Load Balancer;
- quantidade de mensagens em uma fila SQS;
- latência;
- número de erros;
- utilização de recursos.
Uma métrica normalmente possui:
- **Namespace**: grupo ao qual a métrica pertence.
- **Metric Name**: nome da métrica.
- **Dimensions**: informações que identificam ou filtram a métrica.
- **Timestamp**: momento em que o valor foi registrado.
- **Value**: valor observado.
### Exemplo
Imagine uma EC2 com:
```
CPUUtilization = 85%
```
Essa informação pode ser utilizada para criar um alarme:
```
CPU > 80%
        ↓
CloudWatch Alarm
        ↓
Notificação ou ação automática
```
### Métricas padrão
Muitos serviços AWS enviam métricas automaticamente para o CloudWatch.
Por exemplo:
- EC2;
- RDS;
- Lambda;
- ECS;
- ELB;
- SQS;
- DynamoDB.
### Métricas customizadas
Também é possível enviar métricas próprias para o CloudWatch.
Por exemplo:
```
PedidosProcessados = 1532
```
Isso permite monitorar métricas específicas da aplicação que não são fornecidas automaticamente pela AWS.
---
# 4. CloudWatch Logs
Enquanto as **Metrics** são valores numéricos, os **Logs** são registros detalhados de acontecimentos.
Exemplo de log:
```
2026-08-02 14:30:15 ERROR
Database connection failed
```
CloudWatch Logs pode ser utilizado para armazenar e analisar logs provenientes de:
- aplicações;
- EC2;
- Lambda;
- ECS;
- containers;
- serviços AWS;
- aplicações customizadas.
## Log Group
Um **Log Group** é utilizado para agrupar logs relacionados.
Exemplo:
```
/aws/lambda/minha-funcao
```
## Log Stream
Dentro de um Log Group existem **Log Streams**, que representam sequências de eventos de log.
Podemos visualizar a estrutura de maneira simplificada:
```
CloudWatch Logs
    |
    +-- Log Group
          |
          +-- Log Stream
          |
          +-- Log Stream
          |
          +-- Log Stream
```
## Retention
É possível configurar por quanto tempo os logs permanecerão armazenados.
Isso é importante para controlar:
- custos;
- requisitos de auditoria;
- requisitos de compliance;
- necessidade de troubleshooting.
---
# 5. CloudWatch Logs Live Tail
O **Live Tail** permite visualizar logs praticamente em tempo real.
É útil quando você está investigando problemas que estão acontecendo naquele momento.
Por exemplo:
```
Aplicação funcionando
        ↓
Erro começa a acontecer
        ↓
Live Tail
        ↓
Visualização dos logs em tempo real
```
É especialmente útil para troubleshooting e investigação de problemas durante incidentes.
---
# 6. CloudWatch Agent
O **CloudWatch Agent** permite coletar informações adicionais de servidores.
Por padrão, algumas métricas da EC2 são disponibilizadas automaticamente, como:
- CPU;
- rede;
- disco relacionado à instância.
Porém, métricas como **memória utilizada** não são disponibilizadas da mesma forma por padrão.
O CloudWatch Agent pode ser instalado no sistema operacional para coletar:
- memória;
- utilização de disco;
- processos;
- logs;
- outras métricas do sistema operacional.
Exemplo:
```
EC2
 |
 +-- CPU
 +-- Network
 +-- Disk
 +-- Memory
 +-- Logs
       |
       ↓
CloudWatch
```
### CloudWatch Agent vs CloudWatch Logs Agent
O **CloudWatch Logs Agent** é uma solução mais antiga focada principalmente na coleta de logs.
O **CloudWatch Agent** é mais moderno e abrangente, podendo coletar:
- métricas;
- logs;
- informações do sistema operacional.
Para novos projetos, o CloudWatch Agent normalmente é a opção mais relevante.
---
# 7. CloudWatch Alarms
Um **CloudWatch Alarm** monitora uma métrica e executa uma ação quando determinada condição é atingida.
Exemplo:
```
CPU > 80%
durante 5 minutos
        ↓
CloudWatch Alarm
        ↓
SNS
        ↓
Notificação
```
Um alarme possui basicamente:
- métrica monitorada;
- condição;
- período;
- número de períodos necessários para disparar;
- estado do alarme;
- ação.
## Estados do Alarm
Um alarme pode estar em:
### OK
A métrica está dentro dos limites definidos.
### ALARM
A condição configurada foi atingida.
Exemplo:
```
CPU > 80%
```
### INSUFFICIENT_DATA
O CloudWatch não possui dados suficientes para determinar o estado.
---
# 8. Ações dos CloudWatch Alarms
Um alarme pode desencadear diferentes ações.
Por exemplo:
```
CPU muito alta
      ↓
CloudWatch Alarm
      ↓
SNS → enviar notificação
```
Também pode ser utilizado em cenários de automação, como:
- Auto Scaling;
- notificações via SNS;
- outras ações integradas.
### Exemplo com Auto Scaling
```
CPU > 70%
      ↓
CloudWatch Alarm
      ↓
Auto Scaling
      ↓
Adicionar instância
```
Assim, o CloudWatch não apenas observa o ambiente, mas pode participar de mecanismos automáticos de recuperação e escalabilidade.
---
# 9. Network Synthetic Monitoring
O monitoramento sintético permite verificar se uma aplicação ou conexão está funcionando corretamente simulando comportamentos de usuários ou verificando conectividade.
A ideia é:
```
Monitoramento automático
        ↓
Executa teste
        ↓
Verifica conectividade/disponibilidade
        ↓
Identifica problemas
```
Isso pode ser útil para detectar problemas antes que usuários reais percebam.
Em ambientes de rede, o monitoramento sintético pode ajudar a identificar problemas de conectividade, latência e disponibilidade.
---
# 10. Amazon EventBridge
O **Amazon EventBridge** é um serviço utilizado para trabalhar com **eventos**.
Ele permite criar arquiteturas orientadas a eventos (**event-driven architectures**).
Um evento pode ser algo como:
```
EC2 mudou de estado
S3 recebeu um objeto
Lambda foi executada
Recurso foi criado
CloudTrail registrou uma API Call
```
O EventBridge pode detectar esse evento e encaminhá-lo para um destino.
Exemplo:
```
Evento
  ↓
EventBridge
  ↓
Rule
  ↓
Target
```
O target pode ser, por exemplo:
- Lambda;
- SNS;
- SQS;
- Step Functions;
- outros serviços AWS.
---
# 11. EventBridge Rules
Uma **Rule** define quais eventos devem ser capturados e o que fazer quando eles ocorrerem.
Exemplo:
```
Evento:
EC2 foi encerrada
        ↓
EventBridge Rule
        ↓
Lambda
        ↓
Executar lógica automática
```
Isso permite criar automações sem que a aplicação precise ficar verificando continuamente se algo aconteceu.
---
# 12. EventBridge e CloudTrail
O **CloudTrail** registra chamadas de API.
O **EventBridge** pode receber determinados eventos provenientes do CloudTrail e reagir a eles.
Exemplo:
```
Usuário executa uma ação
        ↓
AWS API
        ↓
CloudTrail registra
        ↓
EventBridge detecta evento
        ↓
Lambda / SNS / SQS
```
Isso permite criar automações de segurança e auditoria.
Por exemplo:
```
Security Group alterado
        ↓
CloudTrail
        ↓
EventBridge
        ↓
Lambda
        ↓
Executar ação de segurança
```
---
# 13. CloudWatch Insights e Operational Visibility
O CloudWatch possui ferramentas para análise e investigação de dados operacionais.
O objetivo é transformar logs e métricas em informações úteis para entender o comportamento da aplicação.
Um recurso importante é o **CloudWatch Logs Insights**.
Ele permite pesquisar e analisar grandes volumes de logs utilizando consultas.
Por exemplo, podemos procurar:
- erros;
- exceções;
- requisições lentas;
- determinados IPs;
- padrões específicos;
- códigos HTTP.
Em vez de procurar manualmente em milhares de linhas de logs, podemos realizar consultas e filtrar os resultados.
---
# 14. AWS CloudTrail
O **AWS CloudTrail** é um serviço de **auditoria e rastreamento de atividades na AWS**.
Ele registra chamadas de API e ações realizadas no ambiente AWS.
Exemplo:
```
Usuário
   ↓
Executa API Call
   ↓
AWS
   ↓
CloudTrail registra
```
Podemos descobrir informações como:
- quem realizou a ação;
- qual ação foi realizada;
- quando aconteceu;
- de onde veio a requisição;
- qual recurso foi afetado.
Exemplo:
```
Quem apagou o bucket?
```
CloudTrail pode ajudar a responder:
```
Usuário: João
Ação: DeleteBucket
Data/Hora: ...
IP: ...
Recurso: ...
```
---
# 15. CloudTrail Events
Um evento do CloudTrail pode conter informações como:
- usuário ou identidade;
- serviço utilizado;
- operação executada;
- timestamp;
- IP de origem;
- região;
- recurso afetado.
CloudTrail é especialmente importante para:
- auditoria;
- segurança;
- investigação de incidentes;
- compliance;
- troubleshooting.
---
# 16. CloudTrail Event History
O CloudTrail possui um histórico de eventos que permite consultar atividades recentes da conta.
Podemos pesquisar eventos relacionados a operações como:
```
Create
Delete
Update
Put
Get
```
Por exemplo:
```
Quem modificou determinada configuração?
```
O CloudTrail pode ajudar a identificar qual identidade realizou a operação.
---
# 17. AWS Config
O **AWS Config** é utilizado para acompanhar e avaliar a **configuração dos recursos AWS**.
Ele responde principalmente:

> "Como meus recursos estão configurados?"
Por exemplo:
```
EC2
 ├── Security Groups
 ├── IAM Role
 ├── Subnet
 └── Configuration
```
O Config consegue registrar e acompanhar alterações na configuração dos recursos.
---
# 18. AWS Config Rules
O AWS Config permite criar **Rules** para verificar se os recursos estão de acordo com determinadas políticas.
Exemplo:
```
Regra:
S3 Buckets não podem ser públicos
```
Se um bucket ficar público:
```
AWS Config
      ↓
Detecta configuração inadequada
      ↓
Recurso = NON_COMPLIANT
```
Outro exemplo:
```
Regra:
EBS volumes devem estar criptografados
```
O Config pode verificar quais recursos estão em conformidade.
---
# 19. Compliance com AWS Config
Um dos principais usos do AWS Config é verificar **compliance**.
Um recurso pode ser:
```
COMPLIANT
```
ou
```
NON_COMPLIANT
```
Isso é muito importante em ambientes que possuem requisitos de:
- segurança;
- governança;
- auditoria;
- compliance;
- políticas internas.
---
# 20. CloudTrail vs CloudWatch vs AWS Config
Essa diferença é extremamente importante para provas AWS.
|Serviço|Principal objetivo|Pergunta que responde|
|---|---|---|
|**CloudWatch**|Monitoramento e observabilidade|"O que está acontecendo?"|
|**CloudTrail**|Auditoria de APIs e atividades|"Quem fez o quê?"|
|**AWS Config**|Configuração e compliance|"Como está configurado?"|
|**EventBridge**|Eventos e automação|"O que fazer quando isso acontecer?"|
### Exemplo prático
Imagine que uma Security Group foi alterada.
### CloudTrail
Descobre:
```
Quem alterou?
Qual API foi chamada?
Quando?
De onde?
```
### AWS Config
Descobre:
```
Qual era a configuração?
Qual é a configuração atual?
A configuração está em compliance?
```
### CloudWatch
Pode monitorar:
```
Métricas
Logs
Erros
Performance
Disponibilidade
```
### EventBridge
Pode reagir:
```
Security Group alterado
        ↓
EventBridge
        ↓
Lambda
        ↓
Executar ação automática
```
---
# 21. Resumo para a prova AWS SAA
Os conceitos mais importantes dessa seção são:
### CloudWatch
Principal serviço de **monitoramento e observabilidade**.
Use para:
- métricas;
- logs;
- alarmes;
- monitoramento de performance;
- dashboards;
- troubleshooting.
### CloudWatch Metrics
Valores numéricos ao longo do tempo.
Exemplo:
```
CPUUtilization = 75%
```
### CloudWatch Logs
Armazena e permite analisar logs de aplicações e serviços.
### CloudWatch Agent
Permite coletar métricas adicionais do sistema operacional e logs.
### CloudWatch Alarm
Monitora métricas e executa ações quando determinadas condições são atingidas.
### EventBridge
Serviço orientado a eventos.
```
Evento → EventBridge → Target
```
### CloudWatch Logs Insights
Permite consultar e analisar logs utilizando consultas.
### CloudTrail
Auditoria de chamadas de API e atividades realizadas na AWS.
```
Quem fez?
O quê?
Quando?
De onde?
```
### AWS Config
Avalia e acompanha configurações dos recursos.
```
Está configurado corretamente?
Está em compliance?
```
### Regra mental
Para memorizar:
```
CloudWatch
    ↓
Monitoramento
CloudTrail
    ↓
Auditoria
AWS Config
    ↓
Configuração + Compliance
EventBridge
    ↓
Eventos + Automação
```
## Diferença fundamental
Se a questão perguntar:
**"Quero saber se minha aplicação está com CPU alta."**
→ **CloudWatch**
**"Quero saber quem apagou uma instância EC2."**
→ **CloudTrail**
**"Quero saber se meus Security Groups estão configurados de acordo com uma regra."**
→ **AWS Config**
**"Quero executar uma Lambda quando determinado evento ocorrer."**
→ **EventBridge**
Essa distinção entre **monitoramento, auditoria, configuração/compliance e automação baseada em eventos** é uma das partes mais importantes dessa seção.