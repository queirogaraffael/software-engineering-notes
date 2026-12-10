[[Algoritmos no ALB]]
## O que é High Availability (Alta Disponibilidade)?
Alta Disponibilidade (High Availability - HA) é a capacidade de um sistema continuar funcionando mesmo quando ocorre uma falha em parte da infraestrutura.
Na AWS, isso é obtido distribuindo recursos entre múltiplas **Availability Zones (AZs)** dentro de uma mesma região.
### Exemplo
Imagine duas instâncias EC2:
- EC2 na AZ A
- EC2 na AZ B
Se a AZ A falhar, a aplicação continua funcionando através da instância na AZ B.
**Objetivo:**
- Minimizar indisponibilidade.
- Eliminar pontos únicos de falha (Single Point of Failure).
---
## O que é Scalability (Escalabilidade)?
Escalabilidade é a capacidade do sistema suportar aumento (ou redução) de carga.
Existem dois tipos principais:
### Vertical Scaling (Scale Up / Down)
Consiste em aumentar os recursos da mesma máquina.
Exemplo:
- t2.micro → t3.small → t3.medium → t3.large
A máquina recebe mais:
- CPU
- Memória RAM
- Poder de processamento
**Vantagens**
- Simples de implementar.
- Não exige mudanças na arquitetura.
**Desvantagens**
- Existe um limite máximo de hardware.
- Pode exigir reinicialização da instância.
---
### Horizontal Scaling (Scale Out / In)
Consiste em adicionar ou remover servidores.
Exemplo:
Antes:
```
1 EC2
```
Depois:
```
EC2
EC2
EC2
EC2
```
O tráfego é distribuído entre todas as máquinas através de um Load Balancer.
**Vantagens**
- Muito mais escalável.
- Alta disponibilidade.
- Sem limite prático de crescimento.
Esse é o modelo utilizado pela maioria das aplicações modernas na AWS.
---
# Elastic Load Balancer (ELB)
O Elastic Load Balancer distribui automaticamente o tráfego entre múltiplas instâncias.
Sem Load Balancer:
```
Usuário
    |
   EC2
```
Se essa EC2 falhar, toda a aplicação fica indisponível.
Com Load Balancer:
```
              ELB
          /     |     \
      EC2      EC2    EC2
```
O ELB decide automaticamente para qual servidor enviar cada requisição.
---
## Benefícios do ELB
- Balanceamento automático.
- Alta disponibilidade.
- Health Checks.
- SSL/TLS.
- Escalabilidade.
- Integração com Auto Scaling.
- Distribuição entre múltiplas AZs.
---
## Health Checks
O ELB monitora constantemente as instâncias.
Exemplo:
```
EC2 A -> Saudável
EC2 B -> Saudável
EC2 C -> Falhou
```
A EC2 C deixa de receber requisições.
Quando voltar a responder normalmente, o ELB volta a utilizá-la automaticamente.
---
# Tipos de Elastic Load Balancer
A AWS possui três tipos principais de Load Balancer.
---
# 1. Application Load Balancer (ALB)
Opera na **Camada 7 (HTTP/HTTPS)** do modelo OSI.
É o mais utilizado para aplicações web.
Suporta:
- HTTP
- HTTPS
- HTTP/2
- WebSocket
- gRPC
---
## Routing Inteligente
O ALB consegue decidir o destino da requisição com base em regras.
### Path-Based Routing
Exemplo:
```
/users
```
Vai para:
```
EC2 A
```
Enquanto:
```
/payments
```
Vai para:
```
EC2 B
```
---
### Host-Based Routing
Exemplo:
```
api.site.com
```
→ Serviço de API.
```
admin.site.com
```
→ Painel administrativo.
Tudo utilizando o mesmo Load Balancer.
---
### Target Groups
O ALB não envia requisições diretamente para EC2.
Ele envia para **Target Groups**.
Cada Target Group pode conter:
- EC2
- ECS
- EKS
- IPs
- AWS Lambda
Exemplo:
```
ALB
├── Target Group API
│      ├ EC2
│      ├ EC2
│
└── Target Group Admin
       ├ EC2
       ├ EC2
```
---
## Quando usar ALB?
Ideal para:
- APIs REST.
- Microservices.
- Aplicações Web.
- Sistemas HTTP/HTTPS.
---
# 2. Network Load Balancer (NLB)
Opera na **Camada 4 (TCP/UDP/TLS)**.
Não entende HTTP.
Ele apenas encaminha conexões de rede.
---
## Características
Muito mais rápido que o ALB.
Possui:
- Latência extremamente baixa.
- Milhões de requisições por segundo.
- Endereço IP estático.
- Elastic IP opcional.
---
## Casos de uso
- Jogos online.
- Bancos de dados.
- MQTT.
- Sistemas financeiros.
- Aplicações TCP.
---
# 3. Gateway Load Balancer (GWLB)
Criado para appliances virtuais de rede.
Exemplos:
- Firewalls.
- IDS.
- IPS.
- Inspeção de tráfego.
- Appliances de segurança.
O GWLB distribui o tráfego entre esses dispositivos de segurança, permitindo escalabilidade e alta disponibilidade.
---
# Comparação dos Load Balancers
|Característica|ALB|NLB|GWLB|
|---|---|---|---|
|Camada OSI|7|4|3|
|HTTP|Sim|Não|Não|
|HTTPS|Sim|Não|Não|
|TCP|Não|Sim|Não|
|UDP|Não|Sim|Não|
|WebSocket|Sim|Não|Não|
|gRPC|Sim|Não|Não|
|Firewall|Não|Não|Sim|
|Menor Latência|Boa|Excelente|Boa|
---
# Sticky Sessions (Session Affinity)
Por padrão, cada requisição pode ser enviada para uma instância diferente.
Exemplo:
```
Usuário
↓
EC2 A
↓
EC2 B
↓
EC2 C
```
Algumas aplicações armazenam a sessão do usuário localmente.
Nesse caso, mudar de servidor pode fazer o usuário perder o login.
As **Sticky Sessions** resolvem esse problema utilizando cookies.
Após a primeira requisição:
```
Usuário
↓
EC2 A
```
Todas as próximas requisições do mesmo usuário continuam sendo enviadas para a EC2 A enquanto o cookie for válido.
### Vantagens
- Mantém sessões.
- Evita perda de login.
- Simples de configurar.
### Desvantagens
- Pode gerar distribuição desigual de carga.
- Não é recomendada para aplicações verdadeiramente stateless.
---
# Cross-Zone Load Balancing
Sem Cross-Zone:
Imagine:
AZ A
- EC2
- EC2
AZ B
- EC2
Cada AZ recebe metade do tráfego.
Resultado:
```
AZ A
2 EC2
50% tráfego
AZ B
1 EC2
50% tráfego
```
A única instância da AZ B ficará sobrecarregada.
---
Com Cross-Zone ativado:
O Load Balancer ignora essa divisão e distribui igualmente entre todas as instâncias disponíveis.
Exemplo:
```
EC2 A
EC2 B
EC2 C
```
Cada uma recebe aproximadamente **33% do tráfego**, independentemente da Availability Zone.
### Benefícios
- Melhor distribuição da carga.
- Uso mais eficiente das instâncias.
- Redução de gargalos.
---
# SSL/TLS Certificates
HTTPS utiliza certificados digitais para criptografar a comunicação.
Na AWS, normalmente o certificado fica no próprio Load Balancer.
Fluxo:
```
Cliente
HTTPS
↓
ELB
↓
HTTP ou HTTPS
↓
EC2
```
O processo de descriptografia ocorre no Load Balancer, reduzindo o processamento necessário nas instâncias EC2.
---
## AWS Certificate Manager (ACM)
O AWS Certificate Manager (ACM) permite:
- Emitir certificados SSL/TLS gratuitamente.
- Renovação automática.
- Integração com ALB e NLB.
Isso elimina a necessidade de gerenciar certificados manualmente.
---
# Connection Draining (Deregistration Delay)
Quando uma instância é removida do Load Balancer (por exemplo, durante um Auto Scaling ou atualização), o ELB não interrompe imediatamente as conexões ativas.
Ele:
1. Para de enviar novas requisições para a instância.
2. Aguarda as conexões existentes terminarem.
3. Só então remove a instância do balanceamento.
Esse comportamento evita falhas em requisições que já estavam em andamento.
---
# Auto Scaling Groups (ASG)
O Auto Scaling Group gerencia automaticamente a quantidade de instâncias EC2.
Ele pode:
- Criar novas instâncias.
- Remover instâncias.
- Substituir instâncias com falha.
- Distribuir instâncias entre múltiplas AZs.
---
## Como funciona
O ASG mantém uma quantidade configurada de instâncias.
Exemplo:
```
Desired Capacity = 3
```
Se uma instância falhar:
```
Antes
EC2
EC2
EC2
↓
Falha
EC2
EC2
↓
ASG cria automaticamente
EC2
EC2
EC2
```
---
## Configurações principais
### Minimum Capacity
Número mínimo de instâncias.
Exemplo:
```
Min = 2
```
Nunca haverá menos de duas instâncias.
---
### Desired Capacity
Quantidade ideal de instâncias que o ASG tenta manter.
Exemplo:
```
Desired = 4
```
O grupo sempre buscará manter quatro instâncias em execução.
---
### Maximum Capacity
Limite máximo permitido.
Exemplo:
```
Max = 10
```
Mesmo com aumento intenso de tráfego, o ASG não criará mais de dez instâncias.
---
# Launch Template
Antes de criar novas instâncias, o ASG precisa saber como elas devem ser configuradas.
O **Launch Template** define informações como:
- AMI.
- Tipo da instância.
- Security Groups.
- Chaves SSH.
- IAM Role.
- EBS.
- User Data.
- Configurações de rede.
Sempre que o ASG precisar criar uma nova EC2, ele utilizará esse modelo.
---
# Scaling Policies
As **Scaling Policies** determinam quando adicionar ou remover instâncias automaticamente.
## Dynamic Scaling
Baseia-se em métricas do Amazon CloudWatch, como utilização de CPU, memória (quando disponível), tráfego de rede ou métricas personalizadas.
### Target Tracking
O ASG ajusta automaticamente a quantidade de instâncias para manter uma métrica próxima de um valor definido.
Exemplo:
- Meta: CPU média de **50%**.
- Se a CPU subir para **70%**, novas instâncias são adicionadas.
- Se a CPU cair para **20%**, instâncias podem ser removidas.
É a política mais simples e recomendada para a maioria dos cenários.
### Simple Scaling
Executa uma única ação quando um alarme do CloudWatch é acionado.
Exemplo:
- CPU > 70% → adicionar 1 instância.
Após a ação, existe um período de espera (_cooldown_) antes de novas execuções.
### Step Scaling
Permite diferentes ações conforme a intensidade da carga.
Exemplo:
|CPU|Ação|
|---|---|
|60%|+1 instância|
|75%|+2 instâncias|
|90%|+4 instâncias|
É mais flexível que o Simple Scaling.
---
## Scheduled Scaling
Permite programar alterações de capacidade em horários específicos.
Exemplo:
- Segunda a sexta, às 8h → aumentar para 8 instâncias.
- Às 20h → reduzir para 2 instâncias.
Ideal para cargas previsíveis.
---
## Predictive Scaling
Utiliza aprendizado de máquina para analisar padrões históricos de uso e antecipar aumentos de demanda.
Exemplo:
Se uma aplicação costuma receber um grande volume de acessos diariamente às 9h, o ASG pode iniciar novas instâncias antes desse horário, reduzindo o tempo de resposta durante o pico.
---
# Fluxo Completo de Alta Disponibilidade na AWS
```
                Usuários
                    │
                    ▼
        Application Load Balancer
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
Availability Zone A     Availability Zone B
      EC2                     EC2
      EC2                     EC2
        └───────────┬───────────┘
                    ▼
          Auto Scaling Group
                    │
              Launch Template
```
Nesse modelo:
- O **Application Load Balancer** distribui o tráfego entre as instâncias.
- As instâncias estão distribuídas em múltiplas **Availability Zones**, aumentando a disponibilidade.
- O **Auto Scaling Group** cria, remove ou substitui instâncias automaticamente conforme a demanda ou falhas.
- O **Launch Template** garante que todas as novas instâncias sejam criadas com a mesma configuração, mantendo consistência no ambiente.