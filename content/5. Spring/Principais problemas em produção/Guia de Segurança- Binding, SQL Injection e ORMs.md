Este documento é um guia rápido para entender e se proteger de uma das vulnerabilidades mais comuns em aplicações web: a injeção de SQL. Aborda os conceitos de **Binding**, **SQL Injection** e como as ferramentas de **ORM** ajudam a mitigar esses riscos.
---
## **1. SQL Injection: O que é e por que é perigoso?**
SQL Injection (Injeção de SQL) é uma técnica de ataque onde um cibercriminoso insere código malicioso em uma entrada de dados (como um campo de formulário) de uma aplicação web. Esse código é então executado pelo banco de dados da aplicação, permitindo que o atacante manipule ou acesse dados de forma não autorizada.
### **Como funciona na prática?**
Imagine que sua aplicação tem uma tela de login que usa a seguinte consulta SQL:
SQL
```sql
SELECT * FROM usuarios WHERE nome = 'usuario' AND senha = 'senha';
```
Um atacante, em vez de digitar seu nome de usuário, pode inserir algo como:
```sql
' OR '1' = '1
```
A consulta se tornaria:
SQL
```sql
SELECT * FROM usuarios WHERE nome = '' OR '1' = '1' AND senha = 'senha';
```
Como `'1' = '1'` é sempre verdadeiro, a consulta retorna todos os usuários, permitindo que o atacante faça login sem uma senha. Este é apenas um exemplo simples; injeções de SQL podem ser usadas para:
- Expor dados sensíveis (senhas, informações de cartão de crédito).
- Deletar ou alterar dados.
- Executar comandos administrativos no banco de dados.
- Até mesmo tomar controle total do servidor.
---
## **2. Binding: A solução para o SQL Injection**
**Binding** (ou **Parameterized Queries**) é a principal técnica para prevenir a injeção de SQL. Em vez de concatenar a entrada do usuário diretamente na consulta, você a separa em dois componentes:
1. A consulta SQL com "espaços reservados" (placeholders).
2. Os dados do usuário, que são enviados separadamente e de forma segura.
O banco de dados recebe a estrutura da consulta e os dados como pacotes separados. Ele sabe que os dados do usuário são apenas valores a serem usados, e nunca os interpreta como comandos SQL.
### **Exemplo com Binding**
A consulta de login com binding seria assim (sintaxe varia por linguagem e biblioteca):
```sql
- Estrutura da consulta com placeholders
SELECT * FROM usuarios WHERE nome = ? AND senha = ?;
```
A entrada do usuário é então "vinculada" (binded) a esses placeholders, garantindo que não possa ser executada como código.
---
## **3. ORM: O Mapeamento Objeto-Relacional**
**ORM** (Object-Relational Mapping ou Mapeamento Objeto-Relacional) é uma técnica que simplifica a interação com bancos de dados, permitindo que os desenvolvedores trabalhem com objetos da linguagem de programação em vez de escrever consultas SQL diretamente.
Bibliotecas populares como **Prisma**, **Entity Framework**, **Sequelize** e **Django ORM** são exemplos de ORMs.
### **Como o ORM se relaciona com a segurança?**
A grande vantagem de usar um ORM é que ele **já implementa o Binding por padrão**. Quando você usa métodos como `find()`, `where()` ou `save()`, o ORM constrói e executa as consultas SQL usando parâmetros de forma segura, protegendo sua aplicação de injeções.
**Exemplo com ORM (usando sintaxe fictícia):**
```sql
// A entrada 'nomeDeUsuario' não pode ser usada para injetar SQL
const usuario = await prisma.user.findFirst({
  where: {
    nome: nomeDeUsuario
  }
});
// A consulta SQL gerada por trás dos panos usará binding:
// SELECT * FROM usuarios WHERE nome = ?;
```
### **O Perigo do "ORM Mismatch"**
Embora os ORMs sejam seguros por padrão, a segurança pode ser comprometida se você misturar o uso do ORM com consultas SQL "cruas" que concatenam entrada do usuário sem usar binding. Isso é conhecido como **ORM Mismatch**.
**Exemplo de ORM Mismatch (vulnerável):**
```sql
// NÃO FAÇA ISSO! É inseguro.
const query = `SELECT * FROM usuarios WHERE nome = '${nomeDeUsuario}';`;
const resultado = await bancoDeDados.executarQuery(query);
```
Nesse caso, o desenvolvedor ignorou o método seguro do ORM para escrever uma consulta SQL diretamente, reintroduzindo a vulnerabilidade de injeção de SQL.
---
## **Resumo e Melhores Práticas**
|   |   |   |
|---|---|---|
|Conceito|Descrição|Importância|
|**SQL Injection**|Injeção de código SQL malicioso por meio de entrada de dados.|**Alto Risco.** Pode levar à exposição de dados, alteração e comprometimento do sistema.|
|**Binding**|Separação da consulta SQL dos dados do usuário para garantir segurança.|**Essencial.** É o método fundamental para prevenir injeção de SQL.|
|**ORM**|Mapeamento de objetos de código para tabelas de banco de dados.|**Produtividade e Segurança.** Oferece uma camada de abstração que, por padrão, usa binding para proteger contra injeção de SQL.|
### **Regras de Ouro:**
1. **Sempre use Binding:** Nunca, em hipótese alguma, concatene a entrada do usuário diretamente em uma string de consulta SQL.
2. **Prefira ORMs:** Use frameworks ORM para a maioria das interações com o banco de dados. Eles tornam o desenvolvimento mais rápido e, mais importante, mais seguro.
3. **Cuidado com as consultas "cruas":** Se precisar usar SQL nativo, utilize as funções de binding ou parameterized queries da sua biblioteca de banco de dados. **Nunca confie em entrada de usuário não sanitizada.**
Manter esses princípios em mente é crucial para construir aplicações robustas e seguras.