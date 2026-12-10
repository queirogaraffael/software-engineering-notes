A melhor forma de entender **Scaling Policies** é primeiro entender o problema que elas resolvem.
Imagine que você tenha um **Auto Scaling Group (ASG)** com servidores EC2:
```
                 Auto Scaling Group
                       |
          +------------+------------+
          |            |            |
        EC2-1        EC2-2        EC2-3
```
Durante um período tranquilo, 3 instâncias podem ser suficientes.
Mas imagine que sua aplicação comece a receber muito mais requisições:
```
Usuários
   |
   v
Load Balancer
   |
   +----> EC2-1
   +----> EC2-2
   +----> EC2-3
   +----> EC2-4  <- nova
   +----> EC2-5  <- nova
```
O **Auto Scaling** pode perceber que a carga aumentou e criar novas instâncias. Quando a carga diminui, pode terminar algumas.
As **Scaling Policies** são justamente as regras que dizem ao ASG:

> "Em que situação devo aumentar ou diminuir a quantidade de EC2?"
---
# 1. Primeiro: Scale Out e Scale In
Antes das políticas, memorize estes dois conceitos:
### Scale Out
Adicionar instâncias.
```
3 EC2 → 5 EC2
```
Acontece quando a demanda aumenta.
### Scale In
Remover instâncias.
```
5 EC2 → 3 EC2
```
Acontece quando a demanda diminui.
Então:
```
              DEMANDA
                 |
        +--------+--------+
        |                 |
     aumenta            diminui
        |                 |
    Scale Out          Scale In
        |                 |
    + EC2              - EC2
```
As Scaling Policies determinam **quando e quanto fazer Scale Out ou Scale In**.
---
# 2. Dynamic Scaling
O **Dynamic Scaling** significa que o ASG reage ao que está acontecendo **agora**.
Ele observa métricas do **CloudWatch**.
Por exemplo:
```
CloudWatch
    |
    | CPU = 80%
    v
Auto Scaling Group
    |
    v
"Está tendo muita carga"
    |
    v
Adicionar EC2
```
Depois:
```
CloudWatch
    |
    | CPU = 20%
    v
Auto Scaling Group
    |
    v
"Está sobrando capacidade"
    |
    v
Remover EC2
```
Dentro do Dynamic Scaling, você encontra principalmente:
- Target Tracking
- Simple Scaling
- Step Scaling
---
# 3. Target Tracking
Essa é provavelmente a mais fácil de entender.
Você estabelece uma **meta**.
Por exemplo:

> Quero manter a CPU média das minhas instâncias em aproximadamente 50%.
Você não precisa ficar dizendo exatamente o que fazer em cada situação.
Você simplesmente informa:
```
Target = 50% CPU
```
O AWS tenta manter essa meta automaticamente.
Imagine que você tenha:
```
3 EC2
CPU média = 50%
```
Está tudo certo.
Agora chegam muitos usuários:
```
3 EC2
CPU média = 80%
```
O ASG percebe:
```
CPU está acima da meta
        ↓
Adicionar instâncias
        ↓
3 EC2 → 4 EC2 → 5 EC2
```
Com mais servidores, o trabalho é distribuído entre mais máquinas e a CPU média tende a diminuir.
Por exemplo:
```
Antes:
EC2-1 → 80%
EC2-2 → 85%
EC2-3 → 75%
Média ≈ 80%
```
Depois de adicionar instâncias:
```
EC2-1 → 52%
EC2-2 → 48%
EC2-3 → 50%
EC2-4 → 49%
EC2-5 → 51%
Média ≈ 50%
```
O ASG tenta chegar próximo da sua meta.
## Quando a demanda diminui?
Imagine:
```
5 EC2
CPU média = 15%
```
A meta é 50%.
O AWS percebe que existe capacidade sobrando e pode fazer:
```
5 EC2 → 4 EC2 → 3 EC2
```
Até encontrar uma quantidade adequada de instâncias.
### A ideia principal
```
                TARGET TRACKING
                    Meta
                     ↓
                 CPU = 50%
                     |
          +----------+----------+
          |                     |
      CPU muito alta         CPU muito baixa
          |                     |
       Scale Out             Scale In
          |                     |
      + EC2                  - EC2
```
É importante entender que **50% não significa "se chegar exatamente a 50%, faça alguma coisa"**.
É uma **meta de utilização** que o Auto Scaling tenta manter.
---
# 4. Simple Scaling
Agora imagine que você não quer que o AWS tente manter uma meta.
Você quer definir uma regra explícita:

> Se CPU passar de 70%, adicione 1 instância.
Então:
```
CloudWatch Alarm
CPU > 70%
    |
    v
+ 1 EC2
```
Exemplo:
```
CPU = 72%
    ↓
Alarme dispara
    ↓
+1 EC2
```
Se você tinha:
```
3 EC2
```
passa para:
```
4 EC2
```
## E se a CPU continuar alta?
Aqui entra uma diferença importante.
O **Simple Scaling** está associado a uma ação disparada por um alarme e possui um período de espera após a ação.
Por exemplo:
```
CPU > 70%
    ↓
+1 EC2
    ↓
Cooldown
    ↓
aguarda
```
Durante esse período, a política não fica simplesmente adicionando instâncias uma atrás da outra pela mesma ação.
Por isso, Simple Scaling é mais simples, mas menos flexível.
---
# 5. Step Scaling
Agora temos uma situação mais interessante.
Você pode dizer:
```
CPU 60% → +1 EC2
CPU 75% → +2 EC2
CPU 90% → +4 EC2
```
Aqui você está dizendo:

> "Quanto maior for o problema, maior será minha reação."
Imagine:
### Situação 1
```
CPU = 62%
       ↓
+1 EC2
```
Pouca sobrecarga.
---
### Situação 2
```
CPU = 78%
       ↓
+2 EC2
```
Sobrecarga maior.
---
### Situação 3
```
CPU = 95%
       ↓
+4 EC2
```
Sobrecarga muito grande.
Visualmente:
```
CPU
 ^
 |                         +4 EC2
 |                    ┌────────────
 |              +2 EC2
 |         ┌────────────
 |    +1 EC2
 | ┌────────────
 +----------------------------------> carga
      60%      75%       90%
```
Por isso o nome **Step Scaling**.
Você define diferentes **degraus de reação**.
---
# 6. Target Tracking vs Step Scaling
Essa é uma comparação importante para a prova SAA.
Imagine:
```
Target Tracking:
"Quero CPU ≈ 50%"
```
Você define **o objetivo**.
Já no Step Scaling:
```
"Se acontecer X, faça Y."
60% → +1
75% → +2
90% → +4
```
Você define **as ações para diferentes níveis de carga**.
Pense assim:
```
Target Tracking
      ↓
"Quero chegar aqui"
           50%
            ↑
            |
       objetivo

Step Scaling
      ↓
"Se chegar aqui, faça isso"
60%  → +1
75%  → +2
90%  → +4
```
---
# 7. Scheduled Scaling
Agora temos outro problema.
Imagine uma loja virtual que sabe que:
```
08:00 → começa o movimento
12:00 → muito movimento
18:00 → muito movimento
22:00 → movimento cai
```
Você não precisa esperar a CPU ficar alta.
Você **já sabe quando a carga vai aumentar**.
Então pode programar:
```
08:00
2 EC2 → 8 EC2
20:00
8 EC2 → 2 EC2
```
Isso é **Scheduled Scaling**.
Exemplo:
```
             Scheduled Scaling
08:00
  |
  v
2 EC2 → 8 EC2
  |
  |
  |    período de alta demanda
  |
  v
20:00
  |
  v
8 EC2 → 2 EC2
```
É muito útil quando a carga é **previsível**.
---
# 8. Um exemplo completo
Imagine um site de vendas.
Durante a madrugada:
```
2 EC2
```
Às 08:00, começa o horário comercial.
Você pode usar Scheduled Scaling:
```
08:00 → aumentar capacidade
```
Durante o dia, a demanda pode variar.
Então você pode usar Target Tracking:
```
Target CPU = 50%
```
O ASG vai ajustando a quantidade de instâncias conforme a demanda.
Então podemos ter:
```
              Auto Scaling Group
                      |
       +--------------+--------------+
       |                             |
 Scheduled Scaling            Dynamic Scaling
       |                             |
       |                   +---------+---------+
       |                   |         |         |
   Horário previsto   Target      Simple    Step
                      Tracking    Scaling   Scaling
```
---
# 9. A diferença mais importante
Eu recomendo memorizar desta forma:
|Política|Ideia principal|
|---|---|
|**Target Tracking**|"Mantenha uma métrica próxima de uma meta."|
|**Simple Scaling**|"Se o alarme acontecer, faça uma ação."|
|**Step Scaling**|"Quanto maior o problema, maior a ação."|
|**Scheduled Scaling**|"Mude a capacidade em horários definidos."|
Exemplos:
```
Target Tracking
CPU = 50%
↓
AWS tenta manter próximo de 50%
```
```
Simple Scaling
CPU > 70%
↓
+1 EC2
```
```
Step Scaling
CPU 60% → +1
CPU 75% → +2
CPU 90% → +4
```
```
Scheduled Scaling
08:00 → 8 EC2
20:00 → 2 EC2
```
---
# 10. E onde entra o CloudWatch?
Essa parte é fundamental.
O **CloudWatch fornece as métricas** que podem ser usadas para tomar decisões.
Por exemplo:
```
                    CloudWatch
                        |
              observa métricas
                        |
           +------------+------------+
           |            |            |
          CPU        Network      métricas
                                  customizadas
                        |
                        v
                 Auto Scaling
                        |
                Scaling Policy
                        |
              +---------+---------+
              |                   |
          Scale Out            Scale In
              |                   |
          + EC2                 - EC2
```
Então você pode pensar:
**CloudWatch = observa**
**Scaling Policy = decide**
**Auto Scaling Group = executa a mudança de capacidade**
Essa separação mental ajuda bastante.
---
# 11. Um detalhe importante sobre memória
Você mencionou:

> "memória (quando disponível)"
Isso é importante.
A utilização de memória **não é uma métrica padrão do EC2/CloudWatch da mesma forma que CPU**.
Para monitorar memória, normalmente você precisa instalar/configurar o **CloudWatch Agent** para enviar essa métrica ao CloudWatch.
Então, para prova:
```
CPU
Network
Disk
```
podem aparecer como métricas disponíveis, mas **memória exige configuração adicional** para ser coletada pelo CloudWatch.
---
# 12. Como eu pensaria na prova SAA
Se aparecer uma questão dizendo:

> "A aplicação tem tráfego variável e você quer manter a utilização de CPU próxima de 50%, permitindo que o ASG ajuste automaticamente a quantidade de instâncias."
Pense imediatamente:
```
Target Tracking
```
Se disser:

> "A aplicação recebe tráfego muito maior todos os dias entre 8h e 18h."
Pense:
```
Scheduled Scaling
```
Se disser:

> "Quando CPU ultrapassar 70%, adicione 1 instância; quando ultrapassar 80%, adicione 2; quando ultrapassar 90%, adicione 4."
Pense:
```
Step Scaling
```
Se disser:

> "Quando um alarme for acionado, execute uma ação específica e aguarde o período de cooldown."
Pense:
```
Simple Scaling
```
## Resumo mental
```
TARGET
"Quero manter em X"
        ↓
Target Tracking

ALARME
"Se acontecer X, faça Y"
        ↓
Simple Scaling

DEGRAUS
"Se ficar pior, faça mais"
        ↓
Step Scaling

HORÁRIO
"Eu sei quando a carga vai acontecer"
        ↓
Scheduled Scaling
```
E uma observação para seu estudo de SAA: **Target Tracking é geralmente a primeira opção quando o requisito é simplesmente manter uma métrica em torno de um valor desejado**. As outras políticas entram quando existe uma necessidade mais específica de controle.