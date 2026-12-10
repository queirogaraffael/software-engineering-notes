Uma distinção importante ao trabalhar com `fetch()` é:

> **O** `**await**` **do** `**fetch()**` **espera a resposta HTTP, mas não transforma automaticamente o corpo da resposta em JSON.**
Por isso, normalmente encontramos:
```jsx
const response = await fetch("/api/movies");
const data = await response.json();
```
Essas são **duas Promises diferentes** e representam duas etapas diferentes do processo.
---
# 1. O primeiro `await`: `fetch()`
Quando fazemos:
```jsx
const response = await fetch("/api/movies");
```
o `fetch()` retorna uma Promise:
```
fetch()
  ↓
Promise<Response>
  ↓
await
  ↓
Response
```
Depois do `await`, a variável `response` contém um objeto `Response`.
Conceitualmente, podemos pensar em algo como:
```jsx
response = {
    status: 200,
    headers: ...,
    body: ...
}
```
O ponto importante é:

> `**response**` **ainda não é o JSON dos filmes.**
Ele representa a **resposta HTTP**.
---
# 2. O segundo `await`: `response.json()`
Quando fazemos:
```jsx
response.json()
```
estamos dizendo:

> "Pegue o corpo dessa resposta HTTP e faça o parsing dele como JSON."
O método `response.json()` também retorna uma Promise:
```
response.json()
      ↓
Promise
      ↓
await
      ↓
Objeto/Array JavaScript
```
Por isso fazemos:
```jsx
const data = await response.json();
```
Depois disso, `data` pode ser algo como:
```jsx
[
    {
        id: 1,
        title: "Interstellar"
    },
    {
        id: 2,
        title: "Dune"
    }
]
```
Agora temos um **array JavaScript** que podemos utilizar normalmente no código.
---
# 3. O fluxo completo
É útil pensar no processo em duas etapas:
```
fetch()
  ↓
"Espere a resposta HTTP"
  ↓
Response
  ↓
response.json()
  ↓
"Espere o corpo ser convertido para JSON"
  ↓
Objeto/Array JavaScript
```
Portanto:
```jsx
const response = await fetch(...);
```
não significa:

> "Espere e me dê o JSON."
Significa:

> "Espere e me dê o objeto `Response`."
Já:
```jsx
const data = await response.json();
```
significa:

> "Agora pegue o conteúdo da resposta, faça o parsing como JSON e espere esse processo terminar."
---
# 4. Por que são duas Promises?
Porque são duas operações diferentes.
## Primeira Promise
```jsx
fetch("/api/movies")
```
Representa o processo de obter a **resposta HTTP**.
Fluxo:
```
fetch()
   ↓
Promise<Response>
   ↓
await
   ↓
Response
```
## Segunda Promise
```jsx
response.json()
```
Representa o processo de ler o corpo da resposta e convertê-lo em uma estrutura JavaScript.
Fluxo:
```
response.json()
      ↓
Promise
      ↓
await
      ↓
Objeto/Array JavaScript
```
Portanto:
```jsx
const response = await fetch(url);
const data = await response.json();
```
tem duas etapas assíncronas diferentes.
---
# 5. O que é o `Response`?
O objeto retornado pelo `fetch()` contém informações sobre a resposta HTTP.
Por exemplo:
```jsx
const response = await fetch(url);
console.log(response.status);
console.log(response.headers);
```
Nesse momento, você já recebeu a **resposta HTTP**.
Porém, ainda não chamou:
```jsx
response.json();
```
Portanto, ainda não extraiu o corpo como um objeto JavaScript.
---
# 6. Exemplo completo
Imagine que sua API Spring Boot retorna:
```json
[
    {
        "id": 1,
        "title": "Interstellar"
    },
    {
        "id": 2,
        "title": "Dune"
    }
]
```
No JavaScript:
```jsx
const response = await fetch("/api/movies");
console.log(response.status);
const data = await response.json();
console.log(data);
```
O fluxo é:
```
GET /api/movies
       ↓
Servidor responde
       ↓
fetch()
       ↓
Response
       ↓
response.status
       ↓
response.json()
       ↓
Array JavaScript
       ↓
data
```
---
# 7. Analogia do pacote
Uma analogia simples é imaginar que você pediu um pacote.
```
fetch()
   ↓
Entregador chega com a caixa
   ↓
Response
```
O primeiro `await` espera **a caixa chegar**.
Mas dentro da caixa está o conteúdo:
```
Response
   ↓
response.json()
   ↓
abre/interpreta o conteúdo
   ↓
data
```
Então temos duas etapas:
```
1. Receber a caixa
2. Interpretar o conteúdo da caixa
```
Da mesma forma:
```
fetch()
   ↓
Response
   ↓
response.json()
   ↓
data
```
---
# 8. `response` e `data` são coisas diferentes
Essa distinção é importante:
```jsx
const response = await fetch(url);
const data = await response.json();
```
## `response`
É a **resposta HTTP**:
```
response
├── status
├── headers
├── body
└── outros dados da resposta
```
## `data`
É o conteúdo do corpo depois de ser interpretado como JSON:
```
data
└── objeto/array JavaScript
```
Por exemplo:
```jsx
console.log(response.status);
```
pode fornecer:
```
200
```
Enquanto:
```jsx
console.log(data);
```
pode fornecer:
```jsx
[
    {
        id: 1,
        title: "Interstellar"
    },
    {
        id: 2,
        title: "Dune"
    }
]
```
---
# 9. Relação com APIs
Isso aparece constantemente quando um frontend React conversa com uma API.
Por exemplo:
```
React
   ↓
fetch()
   ↓
Spring Boot
   ↓
JSON
   ↓
Response
   ↓
response.json()
   ↓
Objeto JavaScript
   ↓
State
   ↓
Interface
```
Em um componente React, podemos ter:
```jsx
const response = await fetch("/api/movies");
const data = await response.json();
setMovies(data);
```
Aqui temos:
```
fetch()
   ↓
Response
   ↓
response.json()
   ↓
data
   ↓
setMovies(data)
   ↓
movies atualizado
   ↓
React renderiza novamente
```
---
# 10. Resumo
|Código|O que acontece|
|---|---|
|`fetch(url)`|Inicia a requisição HTTP e retorna uma Promise|
|`await fetch(url)`|Espera a resposta HTTP e retorna um `Response`|
|`response`|Objeto que representa a resposta HTTP|
|`response.json()`|Lê o corpo e faz o parsing como JSON|
|`await response.json()`|Espera o parsing terminar e retorna o objeto/array JavaScript|
|`data`|Dados da API já convertidos para JavaScript|
## Para memorizar
```
fetch()
  ↓
Promise<Response>
  ↓
await
  ↓
Response
  ↓
response.json()
  ↓
Promise
  ↓
await
  ↓
Objeto/Array JavaScript
```
Ou, de forma simples:

> `**fetch()**` **espera a resposta HTTP.** `**response.json()**` **interpreta o corpo dessa resposta como JSON.**
Por isso:
```jsx
const response = await fetch(url);
const data = await response.json();
```
não é repetição.
São **duas etapas diferentes**:
```
1. Esperar a resposta HTTP
2. Ler e interpretar o corpo da resposta
```