Quando falamos dos algoritmos de um **Application Load Balancer (ALB)** da AWS, é importante fazer uma distinção:
- O **Classic Load Balancer (CLB)** e o **Network Load Balancer (NLB)** possuem algoritmos de balanceamento mais explícitos.
- O **ALB não permite que você escolha um algoritmo de balanceamento** como Round Robin ou Least Connections. A AWS gerencia isso automaticamente.
No entanto, internamente o ALB utiliza estratégias que se comportam de forma semelhante a alguns algoritmos conhecidos. Além disso, existe um algoritmo que você pode configurar através do **Target Group**.
## 1. Round Robin (comportamento padrão)
O comportamento padrão do ALB é muito próximo do **Round Robin**.
A ideia é extremamente simples:
```
Requisição 1 → Servidor A
Requisição 2 → Servidor B
Requisição 3 → Servidor C
Requisição 4 → Servidor A
Requisição 5 → Servidor B
Requisição 6 → Servidor C
```
Visualmente:
```
Cliente
   │
   ▼
 ALB
 │  │  │
 ▼  ▼  ▼
A  B  C
1 -> A
2 -> B
3 -> C
4 -> A
5 -> B
6 -> C
```
Isso distribui a carga de forma bastante uniforme.
### Quando funciona muito bem?
Quando todas as instâncias possuem praticamente a mesma capacidade.
Por exemplo:
- 3 EC2 iguais
- mesma quantidade de CPU
- mesma memória
- mesma aplicação
Nesse cenário, cada servidor consegue processar aproximadamente a mesma quantidade de requisições.
---
# 2. Least Outstanding Requests (LOR)
Esse é o único algoritmo que hoje pode ser configurado explicitamente no Target Group do ALB.
A ideia é diferente do Round Robin.
Em vez de perguntar:

> "Quem recebeu menos requisições?"
ele pergunta:

> "Quem ainda está processando menos requisições?"
Exemplo:
```
Servidor A
15 requisições em processamento
Servidor B
2 requisições
Servidor C
7 requisições
```
Chega uma nova requisição.
O ALB envia para:
```
Servidor B
```
porque ele possui menos trabalho pendente.
### Exemplo prático
Imagine um sistema de upload de vídeos.
```
Upload pequeno
200 ms
Upload grande
30 segundos
```
No Round Robin:
```
A recebe upload de 30 s
Depois...
A recebe outro upload
Depois...
A recebe outro upload
```
Enquanto isso:
```
B já terminou tudo.
```
Resultado:
```
A congestionado
B ocioso
```
Com Least Outstanding Requests:
```
A
30 uploads em andamento
B
2 uploads
C
5 uploads
```
A próxima requisição vai para:
```
B
```
Isso tende a equilibrar melhor a carga quando o tempo de processamento varia bastante entre as requisições.
---
# 3. Weighted Random
Mais recentemente, o ALB passou a oferecer também o algoritmo **Weighted Random** para Target Groups, normalmente usado em conjunto com recursos como **Automatic Target Weights (ATW)**.
A ideia é que cada destino possua um peso.
Exemplo:
```
Servidor A
Peso = 70
Servidor B
Peso = 20
Servidor C
Peso = 10
```
Então, aproximadamente:
```
70% das requisições → A
20% → B
10% → C
```
Esse algoritmo é útil quando:
- há servidores com capacidades diferentes;
- você deseja fazer migrações graduais;
- quer reduzir o tráfego para instâncias que estejam apresentando degradação.
---
# 4. Sticky Sessions (não é um algoritmo)
Muita gente confunde isso com um algoritmo de balanceamento.
Na verdade, é uma política de afinidade.
Sem Sticky Sessions:
```
Login
↓
Servidor A
↓
Próxima requisição
↓
Servidor C
```
Com Sticky Sessions:
```
Login
↓
Servidor A
↓
Próxima
↓
Servidor A
↓
Próxima
↓
Servidor A
```
O ALB grava um cookie e tenta manter aquele usuário sempre no mesmo Target durante o período configurado.
Isso é útil para aplicações que armazenam estado local na instância, embora arquiteturas modernas prefiram manter o estado em serviços compartilhados (como Redis ou banco de dados), reduzindo a necessidade de afinidade.
---
# 5. Health Checks
Independentemente da estratégia de distribuição, o ALB envia tráfego apenas para destinos considerados saudáveis.
Exemplo:
```
EC2 A ✔
EC2 B ✔
EC2 C ✖
```
Resultado:
```
Todas as requisições
↓
A
ou
B
Nunca para C
```
O ALB realiza verificações periódicas (HTTP/HTTPS) e remove automaticamente um Target que esteja falhando.
---
# Qual algoritmo devo usar?
|Cenário|Melhor escolha|
|---|---|
|Todas as instâncias são iguais|Round Robin (comportamento padrão)|
|Requisições possuem tempos de processamento muito diferentes|Least Outstanding Requests|
|Instâncias têm capacidades diferentes ou você deseja controlar a proporção de tráfego|Weighted Random|
|O usuário precisa permanecer na mesma instância|Sticky Sessions (afinidade, não algoritmo)|
## Resumo
Para entrevistas de AWS Solutions Architect ou estudos de System Design, vale lembrar os seguintes pontos:
- O **ALB não expõe uma configuração de "Round Robin"**, mas seu comportamento padrão é equivalente a uma distribuição uniforme de requisições.
- O **Least Outstanding Requests** é ideal quando algumas requisições levam muito mais tempo para serem concluídas do que outras.
- O **Weighted Random** permite distribuir tráfego de acordo com pesos e é especialmente útil com **Automatic Target Weights** para adaptar a distribuição conforme a saúde ou capacidade dos Targets.
- **Sticky Sessions** não é um algoritmo de balanceamento, mas um mecanismo para manter afinidade entre cliente e servidor.
- Em todos os casos, o ALB envia tráfego apenas para **Targets considerados saudáveis** pelos health checks.