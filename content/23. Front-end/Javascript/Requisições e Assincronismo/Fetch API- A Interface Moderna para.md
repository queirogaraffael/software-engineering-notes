### O que é a Fetch API?
A **Fetch API** é uma interface moderna e flexível para fazer requisições HTTP (como `GET`, `POST`, `PUT`, `DELETE`) em JavaScript. Ela foi introduzida como uma substituta para o antigo `XMLHttpRequest`, oferecendo uma maneira mais limpa e poderosa de buscar recursos da rede.
A principal diferença é que a Fetch API é **baseada em Promises**, o que simplifica o tratamento de requisições assíncronas e se integra perfeitamente com a sintaxe `async/await`.
|   |   |   |
|---|---|---|
|Característica|`XMLHttpRequest`|Fetch API|
|**Sintaxe**|Verbosa|Concisa|
|**Tratamento de Erros**|Complexo|Simplificado (`.catch` ou `try...catch`)|
|**Encadeamento**|`Callback Hell`|Promises|
---
### Sintaxe e Métodos Principais
A `fetch()` é uma função global que recebe um ou dois argumentos e retorna uma **Promise**.
### 1. Estrutura Básica
A forma mais simples de uso é com um único argumento (a URL) para uma requisição `GET`. O fluxo de execução segue os passos da Promise:
1. `**fetch(url)**`: Inicia a requisição e retorna uma `Promise`.
2. `**.then(response)**`: Recebe o objeto `Response` da requisição. É crucial verificar a propriedade `response.ok` aqui para garantir que a requisição foi bem-sucedida (status 200-299).
3. `**response.json()**`: Converte o corpo da resposta em um objeto JavaScript. **Importante:** Cada método de `response` (como `.json()`, `.text()`, `.blob()`) retorna uma nova Promise.
4. `**.then(data)**`: Processa os dados extraídos.
5. `**.catch(error)**`: Captura qualquer erro que tenha ocorrido durante o processo.
### 2. Parâmetros de Configuração
O segundo parâmetro da `fetch()` é um objeto de configuração que permite personalizar a requisição, definindo o método HTTP, headers, corpo, etc.
**Exemplo (**`**POST**`**):**
```jsx
fetch('https://api.exemplo.com/usuarios', {
  method: 'POST',
  headers: {
    'Content-Type': 'application/json',
    'Authorization': 'Bearer token123'
  },
  body: JSON.stringify({
    nome: 'João Silva',
    email: 'joao@exemplo.com'
  })
});
```
---
### Requisições Detalhadas com `async/await`
A sintaxe `async/await` torna as requisições ainda mais legíveis, eliminando a necessidade de encadeamento com `.then()`.
### Exemplo GET:
```jsx
async function buscarUsuarios() {
  try {
    const url = 'https://api.exemplo.com/usuarios?limite=10';
    const response = await fetch(url, {
      method: 'GET',
      headers: {
        'Accept': 'application/json'
      }
    });
    if (!response.ok) {
      throw new Error(`Erro HTTP: ${response.status}`);
    }
    const dados = await response.json();
    return dados;
  } catch (erro) {
    console.error('Ocorreu um erro:', erro);
    // Exibir erro para o usuário, etc.
  }
}
```
### Exemplo POST:
```jsx
async function criarUsuario(novoUsuario) {
  try {
    const response = await fetch('https://api.exemplo.com/usuarios', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Accept': 'application/json'
      },
      body: JSON.stringify(novoUsuario)
    });
    if (!response.ok) {
      throw new Error(`Erro HTTP: ${response.status}`);
    }
    const usuarioCriado = await response.json();
    return usuarioCriado;
  } catch (erro) {
    console.error('Ocorreu um erro:', erro);
  }
}
```
---
### Requisições PUT e DELETE
Os métodos `PUT` e `DELETE` também são facilmente implementados com a Fetch API, alterando apenas a propriedade `method` no objeto de configuração.
### **PUT**: Usado para atualizar completamente um recurso.
- É **idempotente** (executar a mesma requisição várias vezes tem o mesmo efeito).
- Geralmente retorna um `status 200 OK` ou `204 No Content`.
```jsx
async function atualizarUsuario(id, dados) {
  const response = await fetch(`https://api.exemplo.com/usuarios/${id}`, {
    method: 'PUT',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(dados)
  });
  if (!response.ok) throw new Error(`Erro HTTP: ${response.status}`);
  return await response.json();
}
```
### **DELETE**: Usado para remover um recurso específico.
- É **idempotente**.
- Geralmente retorna um `status 204 No Content` (sem corpo na resposta).
```jsx
async function removerUsuario(id) {
  const response = await fetch(`https://api.exemplo.com/usuarios/${id}`, {
    method: 'DELETE'
  });
  if (!response.ok) throw new Error(`Erro HTTP: ${response.status}`);
  return `Usuário ${id} removido com sucesso.`;
}
```
---
### Recursos Avançados
### Cancelamento de Requisição com `AbortController`
A Fetch API não tem um método nativo de cancelamento, mas você pode usar a interface `**AbortController**` para abortar uma requisição em andamento.
```jsx
const controller = new AbortController();
const signal = controller.signal;
async function fetchData() {
  try {
    const response = await fetch('https://api.exemplo.com/dados', { signal });
    // Processar a resposta...
  } catch (error) {
    if (error.name === 'AbortError') {
      console.log('Requisição cancelada pelo usuário.');
    } else {
      console.error('Erro:', error);
    }
  }
}
fetchData();
// Para cancelar a requisição a qualquer momento:
// controller.abort();
```
### Retry Automático
Você pode implementar uma lógica de repetição para requisições que falham. Uma estratégia comum é usar a espera exponencial, que aumenta o tempo de espera entre as tentativas.
```jsx
async function fetchWithRetry(url, options = {}, retries = 3) {
  let lastError;
  for (let i = 0; i < retries; i++) {
    try {
      return await fetch(url, options);
    } catch (error) {
      lastError = error;
      console.log(`Tentativa ${i + 1} falhou. Tentando novamente em ${2 ** i * 1000}ms...`);
      await new Promise(resolve => setTimeout(resolve, 1000 * (2 ** i)));
    }
  }
  throw lastError; // Se todas as tentativas falharem
}
```