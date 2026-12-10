Este documento do Notion é baseado na segunda parte dos Encontros 2 e 3, focada em características avançadas de JavaScript, fluxos de execução assíncrona (Promises) e a transição para o ambiente _server-side_ com Node.js.
---
### 1. Introdução ao JavaScript (EcmaScript)
JavaScript, formalmente padronizado como **ECMAScript (ECMA-262)**, é uma linguagem _mainstream_ fundamental para o desenvolvimento web. A última edição referenciada é a ES2020.
### Características Básicas
- **Tipagem Dinâmica:** Variáveis podem mudar de tipo durante a execução. Uma mesma variável (`let x`) pode receber um booleano, uma _string_, um número, um objeto ou uma função.
- **Declaração de Variáveis:**
	- `const`: Usada para valores que **não devem ser reatribuídos**. A reatribuição gera erro.
	- `let`: Usada para valores que **podem ser reatribuídos** (variáveis).
	- `var`: Deve ser **evitada** no código moderno devido ao seu escopo confuso (_hoisting_).
### Objetos
Objetos em JavaScript são coleções de pares **chave: valor**.
- **Criação:**JavaScript
    
	`// Notação literal (mais comum) const teacher1 = { name: "Bruno Vasconcelos", age: 32, course: "Sistemas de informação" } // Via construtor let teacher2 = new Object() teacher2.name = "Roberto"`
    
- **Acesso e Modificação:** Os valores são acessados via notação de ponto (`teacher1.name`) ou notação de colchetes (`teacher1["age"] = 33`).
### Funções
Funções são blocos de código que podem ser armazenados em variáveis. O formato _Arrow Function_ (`() => {}`) é amplamente utilizado no Node.js/ES6+.
---
### 2. Estruturas de Dados e Fluxo
### Arrays (Listas)
Arrays são estruturas de dados indexadas.
- **Métodos Comuns:**
	- `push()`: Adiciona um ou mais elementos ao **final** do array.
	- `shift()`: Remove o primeiro elemento do array (**FIFO** - First In, First Out, como em uma fila).
	- `pop()`: Remove o último elemento do array (**LIFO** - Last In, First Out, como em uma pilha).
	- `splice(start, deleteCount)`: Remove elementos, criando um sub-array (ou seja, modifica o array original).
- **Sets:** A estrutura `Set` armazena apenas valores **únicos**. Pode ser usada para remover duplicatas de um array.
### Estruturas de Repetição
- `for (let i = 0; i < 10; i++)`: O laço de repetição tradicional.
- `for (let t in teachers)`: Itera sobre os **índices** (chaves) de um array ou objeto.
- `while (condição)`: Executa um bloco de código repetidamente enquanto uma condição for verdadeira.
- `do { ... } while (condição)`: Executa o bloco de código **pelo menos uma vez** antes de checar a condição.
---
### 3. As Síncronas e Assíncronas (Promises)
Em JavaScript, o fluxo de execução é gerenciado por uma **Pilha** (Call Stack). Operações demoradas (como chamadas de rede ou temporizadores) são tratadas de forma **assíncrona** para não bloquear o programa.
### Promises (Promessas)
`Promises` são objetos que representam o resultado de uma operação assíncrona. Elas podem estar em um de três estados:
1. **Pending (**_**Pendente**_**):** Estado inicial. A operação ainda não foi concluída.
2. **Fulfilled (**_**Realizada**_**):** A operação foi concluída com sucesso. Transiciona para o estado _settled_.
3. **Rejected (**_**Rejeitada**_**):** A operação falhou. Transiciona para o estado _settled_.
4. **Settled (**_**Resolvida/Estabelecida**_**):** O estado final, sendo _fulfilled_ ou _rejected_.
### Uso de Promises
- **Criação:** Uma nova Promise recebe uma função com `resolve` (para sucesso) e `reject` (para falha).
- **Consumo:**
	- `.then(onFulfillment)`: Encadeado para lidar com o sucesso (_fulfilled_) e pode retornar outro valor ou Promise.
	- `.catch(onRejection)`: Usado para lidar com a falha (_rejected_) e o tratamento de erros.
---
### 4. Próximos Passos (Node.js e MongoDB)
O material de continuação aponta para a prática com **Node.js** e **MongoDB**.
- **Node.js:** É o ambiente de execução que permite o uso de JavaScript no _Backend_ (servidor).
- **MongoDB:** Um banco de dados NoSQL, frequentemente usado em conjunto com Node.js (na pilha MERN/MEAN).
---
### Exercícios Práticos
Estes exercícios visam consolidar o conhecimento em estruturas de dados e programação assíncrona em JavaScript:
1. Construa uma pilha e uma fila com o JavaScript.
2. Implemente uma função de pesquisa para encontrar um determinado objeto pelo ID dentro de uma lista de objetos.
3. Implemente uma função que remove um objeto de uma lista pelo nome.
4. **Desafio:** Implemente chamadas assíncronas para as operações de pilha e fila usando Promises.