# MongoDB: Shard Keys — Hashed vs. Ranged
O **Sharding** é o mecanismo utilizado pelo MongoDB para distribuir documentos entre múltiplos **shards** (servidores). Essa distribuição é feita com base no valor da **Shard Key**.
Existem duas estratégias principais de distribuição:
- **Ranged Sharding**
- **Hashed Sharding**
A escolha da estratégia influencia diretamente a distribuição dos dados, a escalabilidade e o desempenho das consultas.
---
# 1. Ranged Sharding
No **Ranged Sharding**, o MongoDB divide os possíveis valores da **Shard Key** em **intervalos contínuos (chunks)**.
Cada intervalo é armazenado em um shard específico.
## Exemplo
Suponha uma shard key baseada em `customerId`.
Os chunks poderiam ser distribuídos assim:
|Shard|Intervalo|
|---|---|
|Shard A|A000 → C999|
|Shard B|D000 → G999|
|Shard C|H000 → Z999|
Todos os documentos cujo `customerId` pertença ao mesmo intervalo ficam no mesmo shard.
---
## Principais características
### Dados próximos permanecem juntos
Valores consecutivos ficam armazenados no mesmo shard.
Exemplo:
```
customerId:
100
101
102
103
104
```
Provavelmente todos estarão no mesmo shard.
Isso melhora bastante consultas que trabalham com intervalos.
---
### Excelente desempenho para consultas por intervalo
Como os valores são organizados em intervalos, o MongoDB consegue identificar exatamente qual shard contém os documentos procurados.
### Exemplo
```json
{
    "customerId": {
        "$gte": "C200",
        "$lte": "C400"
    }
}
```
Nesse caso, apenas o shard responsável por esse intervalo será consultado.
Esse tipo de consulta é chamado de **Targeted Query**.
Benefícios:
- menos tráfego na rede;
- menor uso de CPU;
- menor latência;
- melhor escalabilidade.
---
## Principal problema: Write Hotspot
O maior risco do Ranged Sharding aparece quando a shard key é **monotonicamente crescente**.
Isso acontece com campos como:
- timestamps;
- datas;
- IDs auto incrementáveis;
- `ObjectId` (que possui componente temporal crescente).
Como novos valores sempre são maiores que os anteriores, todas as novas gravações caem no último chunk.
Exemplo:
```
100
101
102
103
104
105
106
107
```
Todas essas inserções acabam indo para o mesmo shard.
Enquanto isso:
```
Shard A → praticamente sem escrita
Shard B → praticamente sem escrita
Shard C → recebe todas as inserções
```
Resultado:
- um shard sobrecarregado;
- demais shards praticamente ociosos;
- desperdício de recursos.
Esse problema é conhecido como:
**Write Hotspot**
---
## Configuração padrão
Caso nenhuma estratégia seja especificada, o MongoDB utiliza:
**Ranged Sharding (padrão).**
---
# 2. Hashed Sharding
No **Hashed Sharding**, o MongoDB não utiliza diretamente o valor da shard key.
Antes disso, ele calcula um **hash MD5** desse valor.
A distribuição ocorre utilizando o hash gerado, e não o valor original.
Exemplo simplificado:
```
customerId = 100
↓
MD5(100)
↓
0x7A3F...
```
O shard é escolhido com base nesse hash.
Todo esse processo é realizado automaticamente pelo MongoDB.
---
## Principais características
### Distribuição uniforme
Como os hashes parecem aleatórios, valores consecutivos acabam sendo distribuídos entre diversos shards.
Exemplo:
```
100 → Shard A
101 → Shard C
102 → Shard B
103 → Shard A
104 → Shard C
```
Os documentos deixam de ficar agrupados.
---
### Evita Write Hotspots
Como novos documentos são espalhados entre todos os shards, nenhum servidor recebe todas as escritas.
Isso torna o Hashed Sharding ideal para campos monotonicamente crescentes.
Exemplos:
- `_id`
- timestamps
- números sequenciais
---
### O hash é transparente
Você não precisa calcular nada.
O MongoDB realiza todo o cálculo internamente.
---
## Principal problema: Scatter-Gather Queries
Como os documentos são distribuídos aleatoriamente, consultas por intervalo deixam de ser eficientes.
### Exemplo
```json
{
    "data": {
        "$gte": "2024-01-01",
        "$lte": "2024-12-31"
    }
}
```
O MongoDB não consegue saber em qual shard estão os documentos desse intervalo.
Resultado:
A consulta é enviada para **todos os shards** do cluster.
Cada shard executa a busca localmente.
Depois, o MongoDB reúne todos os resultados.
Esse processo é chamado de:
**Scatter-Gather Query**
Consequências:
- maior uso de CPU;
- mais tráfego na rede;
- maior tempo de resposta;
- pior desempenho conforme o número de shards aumenta.
---
# Compound Hashed Shard Key
O MongoDB também permite criar uma **Compound Hashed Shard Key**.
Nesse caso:
- um dos campos é armazenado utilizando hash;
- os demais permanecem com seus valores originais.
Exemplo:
```
{
    customerId: "hashed",
    createdAt: 1
}
```
Nesse exemplo:
- `customerId` garante boa distribuição das escritas;
- `createdAt` preserva ordenação para consultas relacionadas ao segundo campo.
Essa estratégia é bastante utilizada juntamente com:
- Zone Sharding;
- políticas de localização de dados;
- grandes clusters distribuídos geograficamente.
---
# Como escolher a estratégia correta?
Uma forma simples de decidir é responder duas perguntas.
---
## Pergunta 1
**A shard key é monotonicamente crescente?**
Exemplos:
- timestamps;
- datas;
- `ObjectId`;
- IDs sequenciais.
**Se a resposta for SIM:**
Escolha:
**Hashed Sharding**
Motivo:
Evita Write Hotspots.
---
## Pergunta 2
**As consultas principais utilizam filtros por intervalo na shard key?**
Exemplos:
- intervalo de datas;
- IDs entre dois valores;
- preços entre dois limites.
**Se a resposta for SIM:**
Escolha:
**Ranged Sharding**
Motivo:
Permite consultas direcionadas (**Targeted Queries**).
---
# Cenário híbrido
Em alguns sistemas, é necessário obter simultaneamente:
- boa distribuição das escritas;
- consultas eficientes por intervalo.
Nesses casos, normalmente utiliza-se uma **Compound Shard Key**.
Uma estratégia comum é:
- um primeiro campo com alta cardinalidade para distribuir os dados;
- um segundo campo utilizado nas consultas por intervalo.
Assim, busca-se equilibrar distribuição de carga e desempenho das consultas.
---
# Comparação das estratégias
|Característica|Ranged Sharding|Hashed Sharding|
|---|---|---|
|Método de distribuição|Intervalos contínuos de valores|Hash (MD5) da Shard Key|
|Ideal para|Consultas por intervalo|Distribuição uniforme das escritas|
|Distribuição dos dados|Valores próximos permanecem juntos|Valores consecutivos são espalhados pelos shards|
|Consultas por intervalo|Muito eficientes (Targeted Query)|Ineficientes (Scatter-Gather)|
|Principal vantagem|Excelente desempenho para filtros por intervalo|Evita Write Hotspots|
|Principal desvantagem|Write Hotspot em chaves monotonicamente crescentes|Scatter-Gather Queries|
|Campos mais indicados|Datas consultadas por intervalo, IDs utilizados em filtros por faixa|`_id`, timestamps, IDs sequenciais|
|Configuração padrão|Sim|Não (deve ser configurado explicitamente)|