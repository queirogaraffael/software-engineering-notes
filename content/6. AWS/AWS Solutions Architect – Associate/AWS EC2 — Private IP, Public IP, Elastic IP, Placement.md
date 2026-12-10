## Visão Geral
Esses conceitos fazem parte dos fundamentos de redes e infraestrutura do Amazon EC2. Eles definem como uma instância se comunica com outras máquinas, como ela pode ser acessada pela Internet, como a AWS distribui as instâncias fisicamente em seus data centers e como é possível preservar o estado de uma máquina ao interrompê-la.
---
# Private IP, Public IP e Elastic IP
Uma instância EC2 pode possuir diferentes tipos de endereços IP, cada um com uma finalidade específica.
---
# Private IP (Endereço IP Privado)
O **Private IP** é o endereço utilizado para comunicação **dentro da VPC**.
Características:
- Toda instância EC2 possui pelo menos um Private IP.
- É utilizado para comunicação entre recursos da AWS.
- Não é acessível diretamente pela Internet.
- Permanece associado à instância durante toda sua vida útil.
Exemplo:
```
Servidor Web
10.0.1.15
↓
Banco de Dados
10.0.2.30
```
Toda a comunicação acontece pela rede privada da AWS.
### Casos de uso
- EC2 acessando um banco RDS.
- Comunicação entre microsserviços.
- Comunicação entre servidores da mesma aplicação.
**Resumo:** o Private IP é utilizado para comunicação interna.
---
# Public IP (Endereço IP Público)
O **Public IP** permite que uma instância seja acessada pela Internet.
Características:
- É atribuído quando a instância é criada (caso a subnet permita).
- Permite comunicação com a Internet.
- Está associado ao Private IP da instância.
- É perdido quando a instância é parada (Stop) e iniciada novamente.
Exemplo:
```
Internet
↓
44.210.15.100 (Public IP)
↓
EC2
↓
10.0.1.15 (Private IP)
```
Embora o usuário utilize o endereço público, internamente a comunicação continua sendo feita através do Private IP.
### Casos de uso
- Servidores Web.
- APIs públicas.
- Bastion Hosts.
### Importante
O Public IP **não é permanente**.
Ao fazer:
```
Stop
↓
Start
```
A AWS normalmente atribui um novo Public IP.
---
# Elastic IP (EIP)
O **Elastic IP** é um endereço IPv4 público e estático pertencente à sua conta AWS.
Ao contrário do Public IP comum, ele não muda quando a instância é reiniciada.
Características:
- É um IP público fixo.
- Pode ser desassociado de uma instância e associado a outra.
- Continua sendo o mesmo enquanto não for liberado.
Exemplo:
```
Elastic IP
3.82.100.50
↓
EC2 A
↓
Desassociar
↓
EC2 B
↓
Mesmo IP
```
---
## Quando utilizar um Elastic IP?
Imagine uma API pública:
```
api.minhaempresa.com
↓
3.82.100.50
```
Se a instância for substituída, basta mover o Elastic IP para a nova EC2.
Os clientes continuarão utilizando exatamente o mesmo endereço.
---
## Boas práticas
A AWS recomenda utilizar Elastic IP apenas quando realmente necessário.
Motivos:
- Endereços IPv4 são limitados.
- Elastic IPs não utilizados podem gerar cobrança.
- Em arquiteturas modernas, normalmente utiliza-se:
	- Application Load Balancer (ALB)
	- Network Load Balancer (NLB)
	- Route 53
Assim, o IP fica associado ao Load Balancer e não diretamente à EC2.
---
# Comparação
|Característica|Private IP|Public IP|Elastic IP|
|---|---|---|---|
|Comunicação interna|Sim|Não|Não|
|Acesso pela Internet|Não|Sim|Sim|
|Permanece após Stop/Start|Sim|Não|Sim|
|Endereço fixo|Sim (na vida da instância)|Não|Sim|
---
# EC2 Placement Groups
Por padrão, a AWS distribui automaticamente as instâncias entre diversos servidores físicos.
Um **Placement Group** permite controlar como essas instâncias serão posicionadas fisicamente dentro dos data centers da AWS.
Existem três tipos.
---
# 1. Cluster Placement Group
As instâncias ficam muito próximas fisicamente, normalmente no mesmo rack.
```
Rack
EC2
EC2
EC2
EC2
```
### Vantagens
- Latência extremamente baixa.
- Alta largura de banda.
- Comunicação muito rápida entre instâncias.
### Desvantagens
Como todas ficam próximas, caso aquele hardware apresente falha, várias instâncias podem ser afetadas ao mesmo tempo.
### Casos de uso
- HPC (High Performance Computing)
- Big Data
- Machine Learning
- Bancos de dados distribuídos
- Simulações científicas
---
# 2. Spread Placement Group
Cada instância é colocada em um hardware físico diferente.
```
Rack A → EC2
Rack B → EC2
Rack C → EC2
```
### Vantagens
- Máximo isolamento contra falhas.
- Se um rack falhar, apenas uma instância será afetada.
### Limitação
Até **7 instâncias por Availability Zone**.
### Casos de uso
- Servidores críticos.
- Controladores de domínio.
- Aplicações que exigem alta disponibilidade.
---
# 3. Partition Placement Group
As instâncias são divididas em grupos chamados **Partitions**.
Cada Partition utiliza racks independentes.
```
Partition 1
EC2
EC2
-------------------
Partition 2
EC2
EC2
-------------------
Partition 3
EC2
EC2
```
Se ocorrer uma falha em uma Partition, apenas ela será afetada.
### Casos de uso
- Hadoop
- Cassandra
- Kafka
- HDFS
- Grandes clusters distribuídos
---
# Resumo dos Placement Groups
|Tipo|Objetivo|Impacto em caso de falha|
|---|---|---|
|Cluster|Máximo desempenho|Alto|
|Spread|Alta disponibilidade|Muito baixo|
|Partition|Grandes clusters distribuídos|Limitado à Partition|
---
# Elastic Network Interface (ENI)
Uma **Elastic Network Interface (ENI)** é uma interface de rede virtual de uma instância EC2.
É equivalente à placa de rede de um computador físico.
Uma ENI armazena informações como:
- Endereço IP privado.
- IPs privados secundários.
- Associação com Elastic IP.
- Endereço MAC.
- Security Groups.
- Informações de DNS.
Exemplo:
```
EC2
↓
ENI
Private IP:
10.0.1.15
Security Group:
WebServerSG
Elastic IP:
3.82.100.50
```
---
# Vantagem da ENI
Uma ENI pode ser desanexada de uma instância e anexada a outra (desde que estejam na mesma Availability Zone).
```
EC2 Antiga
↓
Remover ENI
↓
Nova EC2
↓
Mesmo IP
Mesmo Security Group
Mesma configuração de rede
```
Isso facilita substituições rápidas em caso de falha da instância.
---
# ENI Primária e Secundária
Toda EC2 possui uma **ENI primária**.
Dependendo do tipo da instância, é possível adicionar ENIs secundárias.
Exemplo:
```
EC2
↓
ENI Primária
Rede da aplicação
↓
ENI Secundária
Rede de administração
↓
ENI Terciária
Rede de monitoramento
```
Isso permite separar diferentes tipos de tráfego.
---
# Componentes de uma ENI
Uma ENI pode conter:
- 1 IP privado principal.
- Vários IPs privados secundários.
- Endereço MAC.
- Um ou mais Security Groups.
- Elastic IP (opcional).
- Configurações de DNS.
---
# EC2 Hibernate
Quando uma instância EC2 é interrompida normalmente (**Stop**), todo o conteúdo da memória RAM é perdido.
No modo **Hibernate**, isso não acontece.
Antes da instância ser interrompida, a AWS grava todo o conteúdo da memória RAM no volume EBS raiz.
Quando a instância é iniciada novamente:
- A memória RAM é restaurada.
- Os programas continuam do ponto onde pararam.
- O sistema operacional não precisa reiniciar completamente.
```
Running
↓
Hibernate
↓
RAM salva no EBS
↓
Start
↓
RAM restaurada
```
---
# Stop vs Hibernate vs Terminate
|Ação|Instância continua existindo?|RAM preservada?|Volume EBS|
|---|---|---|---|
|Stop|Sim|Não|Mantido|
|Hibernate|Sim|Sim|Mantido|
|Terminate|Não|Não|Excluído (por padrão)|
---
# Requisitos para utilizar Hibernate
O Hibernate possui algumas limitações:
- A instância deve suportar Hibernate.
- O volume raiz deve ser um Amazon EBS.
- O Hibernate deve ser habilitado na criação da instância.
- Deve existir espaço suficiente no volume EBS para armazenar o conteúdo da memória RAM.
- A AMI e o sistema operacional precisam ser compatíveis.
---
# Quando utilizar Hibernate?
O Hibernate é útil quando aplicações demoram muito para iniciar.
Exemplos:
- Grandes aplicações Java.
- Ambientes de desenvolvimento.
- Notebooks de Machine Learning.
- Ferramentas de análise de dados.
- Aplicações que carregam muitos dados na memória.
Nesses casos, restaurar o estado da memória é muito mais rápido do que realizar uma inicialização completa.
---
# Resumo para a prova (SAA-C03)
- **Private IP** é utilizado para comunicação interna dentro da VPC e permanece com a instância durante sua vida útil.
- **Public IP** permite acesso pela Internet, mas normalmente muda após um ciclo de Stop/Start.
- **Elastic IP** é um endereço IPv4 público e estático que pode ser associado a diferentes instâncias.
- **Cluster Placement Group** oferece o maior desempenho de rede, porém aumenta o impacto caso ocorra uma falha de hardware.
- **Spread Placement Group** distribui as instâncias em servidores físicos diferentes para maximizar a disponibilidade.
- **Partition Placement Group** divide grandes clusters em partições independentes, reduzindo o impacto de falhas.
- **Elastic Network Interface (ENI)** é a interface de rede virtual da EC2, armazenando IPs, Security Groups e outras configurações de rede, podendo ser movida entre instâncias na mesma Availability Zone.
- **Hibernate** salva o conteúdo da memória RAM no volume EBS raiz, permitindo que a instância retome sua execução exatamente do ponto onde foi interrompida.