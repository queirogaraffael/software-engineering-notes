A **Máscara Coringa** (_Wildcard Mask_) é uma ferramenta de rede utilizada para criar **filtros de endereços IP** específicos. Diferente da Máscara de Sub-rede padrão, que define a parte do endereço que é a rede e a parte que é o _host_, a Máscara Coringa indica quais bits do endereço IP devem ser exatamente iguais (_match_) e quais podem variar.
---
### 1. O que é a Máscara Coringa?
A Máscara Coringa é uma sequência de 32 bits, assim como o endereço IP e a Máscara de Rede, mas com um significado oposto à Máscara de Sub-rede:
|   |   |   |
|---|---|---|
|**Bit na Máscara Coringa**|**Significado**|**Ação no Filtro**|
|**0** (Zero)|**Tem que bater**|O bit correspondente no endereço IP **não pode mudar** (deve ser o mesmo que o padrão).|
|**1** (Um)|**Pode variar**|O bit correspondente no endereço IP **pode ser 0 ou 1** (não importa o valor).|
---
- **Uso Comum:** A Máscara Coringa é frequentemente usada na configuração de **Listas de Controle de Acesso (ACLs)** em roteadores, para permitir ou negar tráfego para faixas de endereços específicas.
- **A Estrutura do Filtro:** O filtro é sempre composto por dois valores: o **Endereço IPv4 contendo o padrão** e a **Máscara Coringa**. Um endereço IP testado precisa passar por este filtro (dar "Match") ou não (dar "No match").
---
### 2. Exemplos de Aplicação da Máscara Coringa
A Máscara Coringa permite a criação de filtros que vão além das divisões tradicionais de rede e _host_ (como /24, /16, etc.).
### Exemplo A: Filtrar uma Rede Inteira /24
O objetivo é selecionar todos os endereços na rede 192.168.10.x.
|   |   |   |
|---|---|---|
|**Elemento**|**Decimal**|**Binário (4º Octeto)**|
|**Padrão**|192.168.10.0|11000000.10101000.00001010.00000000|
|**Máscara Coringa**|0.0.0.255|00000000.00000000.00000000.11111111|
- **Resultado:** Os 24 primeiros bits do endereço IP **têm que bater** (devem ser 192.168.10). Os 8 bits finais (o último octeto) **podem variar** (de 0 a 255).
- **Teste de Endereços:**
	- 192.168.10.3: **Match** (Bate com 192.168.10.x).
	- 192.168.20.4: **No Match** (O terceiro octeto é 20, não 10).
### Exemplo B: Filtrar Endereços Ímpares
O objetivo é selecionar apenas endereços na rede 192.168.0.x que terminam em um número ímpar (último octeto é ímpar).
- **Regra Binária:** Todo número binário que termina em **"1" é ímpar**.
- **Estratégia:** Forçar o último bit do endereço a ser "1".
|   |   |   |
|---|---|---|
|**Elemento**|**Decimal**|**Binário (4º Octeto)**|
|**Padrão**|192.168.0.1|11000000.10101000.00000000.000000**01**|
|**Máscara Coringa**|0.0.0.254|00000000.00000000.00000000.111111**10**|
- **Resultado:** Os primeiros 31 bits **podem variar** (Máscara Coringa "1"), exceto o último bit (Máscara Coringa "0"). O último bit é forçado a ser **"1"** (Endereço Padrão "1").
### Exemplo C: Filtrar Endereços Pares
O objetivo é selecionar apenas endereços na rede 192.168.0.x que terminam em um número par (último octeto é par).
- **Regra Binária:** Todo número binário que termina em **"0" é par**.
- **Estratégia:** Forçar o último bit do endereço a ser "0".
|   |   |   |
|---|---|---|
|**Elemento**|**Decimal**|**Binário (4º Octeto)**|
|**Padrão**|192.168.0.0|11000000.10101000.00000000.000000**00**|
|**Máscara Coringa**|0.0.0.254|00000000.00000000.00000000.111111**10**|
- **Resultado:** O último bit é forçado a ser **"0"** (Endereço Padrão "0").
### Exemplo D: Filtrar uma Faixa Específica (128 a 255)
O objetivo é selecionar endereços 192.168.x.x onde o terceiro octeto esteja entre 128 e 255.
- **Estratégia:** Forçar o 1º bit do terceiro octeto a ser "1" (128 em decimal) e deixar os 7 bits restantes variarem.
|   |   |   |
|---|---|---|
|**Elemento**|**Decimal**|**Binário (3º Octeto)**|
|**Padrão**|192.168.128.0|11000000.10101000.**1**0000000.00000000|
|**Máscara Coringa**|0.0.127.255|00000000.00000000.**0**1111111.11111111|
- **Resultado:** O primeiro bit do terceiro octeto **tem que bater** com o valor "1" do Padrão. Os 7 bits seguintes **podem variar**. Isso garante que o valor decimal do octeto fique entre 128 (10000000) e 255 (11111111).