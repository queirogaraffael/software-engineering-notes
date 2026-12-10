Em bancos de dados relacionais, **chaves estrangeiras (foreign keys)** estabelecem relações entre tabelas. Quando um registro de uma tabela “pai” é excluído, precisamos definir o que acontece com os registros “filhos”. Isso é feito usando a cláusula `**ON DELETE**`.
---
## **1. ON DELETE CASCADE**
- **Descrição:**
    
	Quando um registro da tabela pai é apagado, todos os registros filhos relacionados são **automaticamente excluídos**.
    
- **Quando usar:**
    
	Quando os registros filhos **não fazem sentido sem o pai**.
    
- **Exemplo:**
```sql
CREATE TABLE Departamento (
    id_departamento SERIAL PRIMARY KEY,
    nome VARCHAR(50)
);
CREATE TABLE Funcionario (
    id_funcionario SERIAL PRIMARY KEY,
    id_departamento INT,
    nome VARCHAR(50),
    FOREIGN KEY (id_departamento) REFERENCES Departamento(id_departamento) ON DELETE CASCADE
);
```
- **Explicação:**
    
	Se você apagar um departamento, todos os funcionários vinculados a ele também serão apagados automaticamente.
    
---
## **2. ON DELETE SET NULL**
- **Descrição:**
    
	Quando um registro pai é apagado, o campo de chave estrangeira nos registros filhos é **setado como NULL**.
    
- **Quando usar:**
    
	Quando os registros filhos ainda fazem sentido sem o pai, mas **perdem a referência**.
    
- **Exemplo:**
```sql
CREATE TABLE Funcionario (
    id_funcionario SERIAL PRIMARY KEY,
    id_departamento INT NULL,
    nome VARCHAR(50),
    FOREIGN KEY (id_departamento) REFERENCES Departamento(id_departamento) ON DELETE SET NULL
);
```
- **Explicação:**
    
	Se o departamento for apagado, o `id_departamento` dos funcionários ficará `NULL`. Eles continuam existindo, mas sem departamento vinculado.
    
---
## **3. ON DELETE RESTRICT**
- **Descrição:**
    
	Impede a exclusão de um registro na tabela pai se existirem registros filhos relacionados.
    
- **Quando usar:**
    
	Para proteger a integridade do banco e garantir que registros filhos **não fiquem órfãos**.
    
- **Exemplo:**
```sql
CREATE TABLE Livro (
    id_livro SERIAL PRIMARY KEY,
    id_editora INT,
    titulo VARCHAR(50),
    FOREIGN KEY (id_editora) REFERENCES Editora(id_editora) ON DELETE RESTRICT
);
```
- **Explicação:**
    
	Você **não poderá apagar uma editora** enquanto houver livros vinculados a ela.
    
---
## **4. ON DELETE NO ACTION**
- **Descrição:**
    
	Funciona parecido com `RESTRICT` na prática: impede a exclusão de um pai se houver filhos.
    
- **Observação:**
    
	A diferença é sutil e depende do momento em que o banco verifica a integridade (antes ou depois da operação).
    
---
## **Resumo Comparativo**
|Tipo de ON DELETE|O que acontece com o filho|Quando usar|
|---|---|---|
|CASCADE|Filho é apagado|Quando filho não faz sentido sem o pai|
|SET NULL|Campo de FK fica NULL|Quando filho pode existir sem o pai|
|RESTRICT|Bloqueia exclusão|Quando pai não deve ser apagado se houver filhos|
|NO ACTION|Bloqueia exclusão|Semelhante a RESTRICT|
---
## **Exemplo Visual**
```
Departamento (pai) 1 --- N Funcionario (filho)
-----------------------------------------------
CASCADE: apagar departamento → todos os funcionários vão embora
SET NULL: apagar departamento → funcionários permanecem, mas sem departamento
RESTRICT: apagar departamento → não permite, pois existem funcionários
```