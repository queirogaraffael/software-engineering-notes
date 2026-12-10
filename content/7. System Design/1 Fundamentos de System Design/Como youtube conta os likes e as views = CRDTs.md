# 16. Como YouTube conta likes e visualizações? (CRDTs)
Em sistemas gigantes, milhões de pessoas podem atualizar o mesmo contador simultaneamente.
Se todos atualizassem um único banco central, haveria um enorme gargalo.
Uma solução utilizada em alguns cenários distribuídos é o uso de **CRDTs (Conflict-free Replicated Data Types)**, estruturas de dados projetadas para permitir atualizações concorrentes em diferentes nós sem conflitos.
Exemplo simplificado:
```
Servidor A → +10 likes
Servidor B → +15 likes
Servidor C → +8 likes
```
Posteriormente, os estados são sincronizados e convergem para um valor consistente.
Os CRDTs permitem que réplicas façam atualizações independentes e, ao sincronizarem, cheguem automaticamente ao mesmo estado, sem necessidade de coordenação constante.
Esse conceito é especialmente útil em sistemas distribuídos que priorizam disponibilidade e sincronização eventual.

> Observação: o YouTube não divulga sua arquitetura completa. CRDTs são uma técnica conhecida para esse tipo de problema, mas plataformas como YouTube utilizam diversas outras estratégias (contadores distribuídos, filas, processamento em lote, sistemas de agregação, caches etc.), não apenas CRDTs.