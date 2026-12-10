## 1. Introdução
- Normalização: Conceitos e Aplicações.
- Introdução
- Teoria da Normalização
- Exercícios práticos
- Atividade em grupo
## 2. Revisão: Importância da Integridade dos Dados
- A integridade dos dados é crucial para garantir que as informações no banco de dados sejam corretas, completas e confiáveis.
- Isso significa que os dados devem estar livres de erros e inconsistências.
- A normalização contribui significativamente para a integridade dos dados ao eliminar redundâncias e ao garantir que as tabelas estejam estruturadas corretamente.
## 3. Revisão: Definição Correta de Chaves Primárias e Estrangeiras
### 3.1 Chave Primária
A definição correta de uma chave primária é fundamental para:
- Unicidade: Assegurar que cada registro seja único.
- Integridade de Entidade: Garantir que não haja registros duplicados.
### 3.2 Chave Estrangeira
Ela refere-se à chave primária de outra tabela, estabelecendo um relacionamento entre as tabelas. A definição correta de uma chave estrangeira é essencial para:
- Integridade Referencial: Garantir que os relacionamentos entre as tabelas sejam mantidos corretamente, evitando registros órfãos (registros em uma tabela que não têm correspondência na tabela relacionada).
- Consistência dos Dados: Assegurar que os dados referenciados em diferentes tabelas sejam consistentes e sincronizados.
## 4. Normalização: Breve Explicação e Benefícios
### 4.1 O que é Normalização
- Normalização é um processo de design de banco de dados que organiza os dados em tabelas para reduzir a redundância e melhorar a integridade dos dados.
- Ela envolve dividir um banco de dados em tabelas menores e definir relacionamentos entre elas, seguindo um conjunto de regras conhecidas como FORMAS NORMAIS.
### 4.2 Benefícios da Normalização
- Redução de Redundância: Elimina duplicação de dados.
- Integridade dos Dados: Mantém precisão e consistência dos dados.
- Manutenção Simplificada: Facilita alterações no banco de dados.
- Melhoria no Desempenho: Aumenta a eficiência das consultas.
- Implementação de Regras de Negócio: Assegura relações corretas entre dados.
- Dessa forma, a normalização contribui para a construção de um sistema de banco de dados robusto e bem estruturado.
## 5. Normalização - Formas Normais
- São um conjunto de regras ou critérios usados no processo de normalização de um banco de dados relacional para organizar seus dados de forma eficiente, eliminando redundâncias e melhorando a integridade dos dados.
- Essas formas normais são etapas sequenciais, cada uma abordando e resolvendo diferentes tipos de problemas e inconsistências nos dados.
### 5.1 Tipos de Formas Normais
- Primeira Forma Normal (1FN)
- Segunda Forma Normal (2FN)
- Terceira Forma Normal (3FN)
- Forma Normal de Boyce-Codd
- Quarta Forma Normal (4FN)
- Quinta Forma Normal (4FN)
Para muitos autores, a aplicação das três primeiras já é suficiente para garantir que o banco de dados não terá redundâncias e inconsistências.
## 6. Primeira Forma Normal (1FN)
### 6.1 Objetivo
- Eliminar grupos repetidos e assegurar que cada campo contenha apenas um valor atômico.
### 6.2 Requisitos
- Eliminação de Grupos Repetidos: Não deve haver múltiplos valores em uma única célula.
- Valores Atômicos: Cada campo deve conter apenas um valor indivisível (atômico). Não são permitidas listas ou conjuntos de valores em um único campo.
### 6.3 Passo a passo para adequar a tabela na 1FN
1. Identificar a existência de atributos multivalorados e atributos compostos.
2. Criar uma tabela para armazenar os dados do atributo multivalorado ou composto.
3. Na tabela nova, adicionar a chave primária da tabela original, na qual se transforma em chave estrangeira.
### 6.4 Exemplo 1FN: Tabela Pessoas
**Tabela Original:**
|   |   |   |   |
|---|---|---|---|
|**cpf**|**nome**|**localização**|**Telefone**|
|111|Alice|Rio de Janeiro, RJ|1111-2222, 3333-4444|
|222|Bob|Recife, PE|0000-9999, 7777-5555|
- "localização" é um atributo composto.
- "Telefone" é um atributo multivalorado.
**Após 1FN:**
**Tabela Pessoas:**
|   |   |   |   |
|---|---|---|---|
|**cpf**|**nome**|**Cidade**|**Estado**|
|111|Alice|Rio de Janeiro|RJ|
|222|Bob|Recife|PE|
A coluna "localização" foi dividida em duas colunas, cada uma com sua informação específica (cidade e estado).
**Tabela Telefone:**
|   |   |
|---|---|
|**cpf**|**Telefone**|
|111|1111-2222|
|111|3333-4444|
|222|7777-5555|
O atributo multivalorado da tabela original "Telefone" transforma-se em uma coluna da tabela nova. A chave primária da tabela original ("cpf") se transformou na chave estrangeira da nova tabela "Telefone".
## 7. Segunda Forma Normal (2FN)
### 7.1 Objetivo
- Eliminar dependências parciais; todos os atributos não chave devem depender da chave primária.
### 7.2 Requisitos
- Estar na 1FN: A tabela deve estar normalizada na Primeira Forma Normal.
- Eliminar Dependências Parciais: Cada atributo não chave deve depender da chave primária inteira, e não apenas de parte dela (isso é relevante para tabelas com chaves primárias compostas).
### 7.3 Passo a passo para adequar a tabela na 2FN
1. Identificar se na tabela contém chave primária composta.
2. Identificar cada atributo não chave que dependa de apenas parte da chave primária composta.
3. Criar uma tabela para cada conjunto de atributos não chave que dependam de parte da chave primária da tabela e adicionar estes atributos não chaves na tabela. As chaves primárias nas novas tabelas devem ter como base as chaves primárias da tabela original.
4. Remover os atributos não chave da tabela original que dependam de parte da chave primária.
### 7.4 Exemplo 2FN: Tabela Funcionários
**Tabela Original:**
|   |   |   |   |   |
|---|---|---|---|---|
|**id_funcionario**|**nome_funcionario**|**id_projeto**|**nome_projeto**|**horas_tabalhadas**|
|1|Alice|80|Plan. Est.|10|
|1|alice|100|Plan. Neg.|15|
|2|bob|109|Map. Processos|38|
- `id_funcionario` e `id_projeto` formam a chave primária composta.
- O nome do funcionário depende apenas do `id_funcionario` (e não do `id_projeto`).
- O nome do projeto depende apenas do `id_projeto` (e não do `id_funcionario`).
- As horas trabalhadas estão associadas a um determinado funcionário alocado em um determinado projeto.
**Após 2FN:**
**Tabela Funcionarios:**
|   |   |
|---|---|
|**id_funcionario**|**nome_funcionario**|
|1|Alice|
|2|bob|
**Tabela Projetos:**
|   |   |
|---|---|
|**id_projeto**|**nome_projeto**|
|80|Plan. Est.|
|100|Plan. Neg.|
|109|Map. Processos|
**Tabela Funcionarios_Projetos (Tabela de Relacionamento):**
|   |   |   |
|---|---|---|
|**id_funcionario**|**id_projeto**|**horas_tabalhadas**|
|1|80|10|
|1|100|15|
|2|109|38|
## 8. Terceira Forma Normal (3FN)
### 8.1 Objetivo
- Eliminar dependências transitivas; os atributos não chave devem depender apenas da chave primária.
### 8.2 Requisitos
- Estar na 2FN: A tabela deve estar normalizada na Segunda Forma Normal.
- Eliminar Dependências Transitivas: Nenhum atributo não chave deve depender de outro atributo não chave. Todos os atributos não chave devem depender unicamente da chave primária.
### 8.3 Passo a passo para adequar a 3FN
1. Identificar cada grupo de atributos não-chave que dependam de outros atributos não-chave.
2. Criar uma tabela para armazenar os atributos (ou conjunto de atributos) não-chave que não estão relacionados à chave primária da tabela original.
### 8.4 Exemplo 3FN: Tabela Funcionários
**Tabela Original (após 2FN):**
|   |   |   |   |   |
|---|---|---|---|---|
|**id_func**|**nome_func**|**id_dep**|**nome_dep**|**gerente_dep**|
|1|Alice|80|TI|Arthur|
|2|Amanda|100|RH|Samuel|
|3|bob|109|Financeiro|Patrícia|
- Aqui, "nome_dep" e "gerente_dep" dependem apenas de "id_dep", não diretamente de "id_func" (dependência transitiva).
**Após 3FN:**
**Tabela Funcionários:**
|   |   |   |
|---|---|---|
|**id_func**|**nome_func**|**id_dep**|
|1|Alice|80|
|2|Amanda|100|
|3|bob|109|
- `id_dep` é agora uma chave estrangeira, referenciando a tabela `Departamentos`.
**Tabela Departamentos:**
|   |   |   |
|---|---|---|
|**id_dep**|**nome_dep**|**gerente_dep**|
|80|TI|Arthur|
|100|RH|Samuel|
|109|Financeiro|Patrícia|
## 9. Resumo dos Benefícios das Formas Normais
- **1FN:** Elimina grupos repetidos e assegura valores atômicos.
- **2FN:** Elimina dependências parciais, assegurando que os atributos não chave dependem da chave primária inteira.
- **3FN:** Elimina dependências transitivas, assegurando que todos os atributos não chave dependam apenas da chave primária, sem intermediários.