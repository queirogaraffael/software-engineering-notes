## O que são Server Actions?
No **Next.js**, **Server Actions** permitem chamar uma função que é executada no **servidor** diretamente a partir de componentes da aplicação.
Isso permite realizar determinadas operações no servidor sem necessariamente criar uma API REST tradicional para cada operação.
A ideia principal:
```
Formulário
    ↓
Server Action
    ↓
Servidor
    ↓
Banco de dados
```
Por exemplo:
```jsx
"use server";
export async function createMovie(formData) {
    const title = formData.get("title");
    await database.movie.create({
        data: {
            title: String(title)
        }
    });
}
```
O:
```jsx
"use server";
```
indica ao Next.js que a função deve ser executada no servidor.
---
# 1. Por que Server Actions são interessantes?
Imagine uma aplicação como o **CineReserve**.
Sem Server Actions, uma operação poderia seguir:
```
React
  ↓
POST /api/movies
  ↓
Route Handler
  ↓
Service
  ↓
Banco de dados
```
Por exemplo:
```jsx
await fetch("/api/movies", {
    method: "POST",
    body: JSON.stringify({
        title: "Interestelar"
    })
});
```
E você teria uma rota:
```
app/
└── api/
    └── movies/
        └── route.js
```
Com Server Actions, para determinadas operações internas da própria aplicação, você pode simplificar para:
```
Formulário
    ↓
Server Action
    ↓
Banco de dados
```
Assim, não é necessariamente necessário criar um endpoint `/api/movies` apenas para aquela operação.
---
# 2. Server Actions com formulários
Um exemplo simples:
```jsx
<form action={createMovie}>
    <input name="title" />
    <button type="submit">
        Criar filme
    </button>
</form>
```
A Server Action:
```jsx
"use server";
export async function createMovie(formData) {
    const title = formData.get("title");
    await database.movie.create({
        data: {
            title: String(title)
        }
    });
}
```
O fluxo é:
```
Usuário
   ↓
<form>
   ↓
createMovie()
   ↓
Next.js envia a chamada para o servidor
   ↓
createMovie executa no servidor
   ↓
database.movie.create()
   ↓
Banco de dados
```
O navegador **não executa diretamente** o código do banco.
---
# 3. O que é `FormData`?
O:
```jsx
formData
```
representa os dados enviados pelo formulário.
Por exemplo:
```jsx
<form action={createMovie}>
    <input name="title" />
    <input name="year" />
    <button type="submit">
        Criar
    </button>
</form>
```
Se o usuário preencher:
```
title = Interestelar
year = 2014
```
podemos recuperar os valores:
```jsx
const title = formData.get("title");
const year = formData.get("year");
```
Então:
```jsx
console.log(title);
```
produziria:
```
Interestelar
```
---
# 4. Onde colocar uma Server Action?
Você pode colocar Server Actions em um arquivo separado.
Por exemplo:
```
app/
├── movies/
│   ├── page.jsx
│   └── actions.js
```
`actions.js`:
```jsx
"use server";
export async function createMovie(formData) {
    const title = formData.get("title");
    await database.movie.create({
        data: {
            title: String(title)
        }
    });
}
```
E no componente:
```jsx
import { createMovie } from "./actions";
export default function MovieForm() {
    return (
        <form action={createMovie}>
            <input name="title" />
            <button type="submit">
                Criar filme
            </button>
        </form>
    );
}
```
---
# 5. `"use server"` vs `"use client"`
É importante diferenciar:
```jsx
"use client";
```
de:
```jsx
"use server";
```
De maneira simplificada:
```
"use client"
      ↓
Código destinado ao navegador
      ↓
Browser
```
Enquanto:
```
"use server"
      ↓
Código destinado ao servidor
      ↓
Next.js Server
```
Isso é importante porque informações sensíveis, como credenciais do banco de dados, não devem ficar expostas no navegador.
Por exemplo:
```jsx
"use server";
export async function createMovie(formData) {
    await database.movie.create(...);
}
```
A operação permanece no servidor.
---
# 6. Server Action vs Route Handler
Essa é uma distinção importante.
## Route Handler
Com um Route Handler, você cria um endpoint HTTP:
```
POST /api/movies
```
E pode fazer:
```jsx
fetch("/api/movies", {
    method: "POST"
});
```
Esse endpoint pode ser consumido por:
- Frontend
- Aplicativos mobile
- Outros sistemas
- Clientes externos
Fluxo:
```
Cliente
    ↓
HTTP Request
    ↓
Route Handler
    ↓
Banco / Serviço
```
---
## Server Action
Com uma Server Action, você possui uma função como:
```jsx
createMovie()
```
que é chamada pela própria aplicação através do mecanismo de Server Actions.
Fluxo:
```
Componente
    ↓
Server Action
    ↓
Banco
```
A ideia é mais próxima de uma operação de servidor da própria aplicação do que de uma API HTTP pública.
---
# 7. Server Actions são principalmente utilizadas para mutações
Um uso muito comum é realizar operações que alteram dados:
```
CREATE
UPDATE
DELETE
```
### CREATE
```jsx
"use server";
export async function createMovie(formData) {
    const title = formData.get("title");
    await database.movie.create({
        data: {
            title: String(title)
        }
    });
}
```
### DELETE
```jsx
"use server";
export async function deleteMovie(id) {
    await database.movie.delete({
        where: {
            id
        }
    });
}
```
### UPDATE
```jsx
"use server";
export async function updateMovie(id, formData) {
    const title = formData.get("title");
    await database.movie.update({
        where: {
            id
        },
        data: {
            title: String(title)
        }
    });
}
```
Portanto:
```
Server Actions
      ↓
Operações no servidor
      ↓
Principalmente mutações
      ↓
Create / Update / Delete
```
---
# 8. Server Actions substituem um backend?
**Não.**
Isso é especialmente importante para aplicações que possuem um backend separado, como uma arquitetura com **Java + Spring Boot**.
Você pode continuar utilizando:
```
Next.js
   ↓
Spring Boot
   ↓
PostgreSQL
```
Nesse caso:
```
Next.js
   ↓
HTTP
   ↓
Spring Boot
   ↓
PostgreSQL
```
Server Actions não significam que você precisa abandonar o Spring Boot.
---
# 9. Server Action chamando Spring Boot
Você pode inclusive utilizar uma Server Action como uma camada do Next.js que chama seu backend.
Exemplo:
```jsx
"use server";
export async function createMovie(formData) {
    const title = formData.get("title");
    await fetch("http://localhost:8080/movies", {
        method: "POST",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify({
            title: String(title)
        })
    });
}
```
Nesse caso:
```
Formulário
    ↓
Server Action
    ↓
Spring Boot API
    ↓
PostgreSQL
```
A Server Action não acessa necessariamente o banco diretamente; ela também pode chamar outro serviço.
---
# 10. Quando usar cada abordagem?
Uma forma simples de pensar:
## Server Actions
Úteis quando a operação pertence à própria aplicação Next.js:
```
Formulário
   ↓
Server Action
   ↓
Banco
```
---
## Route Handlers
Úteis quando você precisa expor uma API HTTP:
```
Cliente
   ↓
GET / POST / PUT / DELETE
   ↓
Route Handler
   ↓
Banco / Serviço
```
---
## Backend separado
Útil quando você possui um backend independente, como Spring Boot:
```
Next.js
   ↓
REST / GraphQL
   ↓
Spring Boot
   ↓
Banco
```
Isso é especialmente interessante quando diferentes clientes precisam consumir o mesmo backend:
```
              ┌── Next.js
              │
Spring Boot ──┼── Mobile
              │
              └── Outro sistema
```
---
# 11. Fluxo completo
Podemos visualizar uma Server Action assim:
```
                    NEXT.JS
Browser
   │
   │ inicia a ação
   ↓
Server Action
   │
   │ executa no servidor
   ↓
Banco / API / Serviço
```
O ponto importante é:
```
Browser
   ↓
Inicia a chamada
   ↓
Server Action
   ↓
Executa no servidor
```
O código da Server Action não é simplesmente enviado ao navegador para ser executado lá.
---
# 12. Server Actions + Formulários
Um dos cenários mais comuns é:
```
Form
 ↓
Server Action
 ↓
Database
 ↓
Revalidation
 ↓
UI atualizada
```
Isso permite criar fluxos de formulário com menos código intermediário para determinadas operações.
---
# 13. Modelo mental
Para memorizar:
```
                 SERVER ACTION
              Formulário
                   ↓
             Server Action
                   ↓
              Next.js Server
                   ↓
          ┌────────┼────────┐
          ↓        ↓        ↓
       Database   API     Service
```
### Server Action vs API
```
Server Action
    ↓
Função do servidor
    ↓
Operação da aplicação
```
Enquanto:
```
API / Route Handler
    ↓
Endpoint HTTP
    ↓
Pode ser consumido por diferentes clientes
```
---
# 14. Resumo
|Conceito|Função|
|---|---|
|`use server`|Indica código/função que deve executar no servidor|
|Server Action|Função executada no servidor e chamada pela aplicação|
|`FormData`|Representa os dados enviados pelo formulário|
|Route Handler|Cria endpoints HTTP dentro do Next.js|
|Server Action|Muito utilizada para mutações|
|Spring Boot|Pode continuar sendo o backend principal|
|Revalidation|Pode atualizar/invalidate dados em cache após uma mutação|
### Para memorizar

> **Server Actions permitem que uma aplicação Next.js execute funções no servidor a partir da própria aplicação, sendo especialmente úteis para formulários e operações de mutação, sem exigir necessariamente a criação de um endpoint REST para cada operação.**