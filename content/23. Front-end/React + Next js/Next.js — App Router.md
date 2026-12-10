## O que é App Router?
No **Next.js**, o **App Router** é o sistema moderno de roteamento no qual as URLs da aplicação são definidas utilizando **pastas e arquivos dentro do diretório** `**app/**`.
Exemplo:
```
app/
├── page.tsx
├── about/
│   └── page.tsx
├── products/
│   ├── page.tsx
│   └── [id]/
│       └── page.tsx
└── layout.tsx
```
Essa estrutura cria automaticamente:
```
/                 → app/page.tsx
/about            → app/about/page.tsx
/products         → app/products/page.tsx
/products/123     → app/products/[id]/page.tsx
```
### Regra principal
```
Pasta → segmento da URL
page.tsx → página daquela rota
```
---
# 1. Por que é chamado de "Router"?
Porque o Next.js analisa a **estrutura de pastas e arquivos** e determina qual componente deve ser renderizado para cada URL.
Por exemplo:
```tsx
// app/about/page.tsx
export default function About() {
    return <h1>About Us</h1>;
}
```
Ao acessar:
```
/about
```
o Next.js renderiza esse componente.
Podemos pensar:
```
URL
 ↓
Next.js Router
 ↓
Estrutura de pastas
 ↓
page.tsx correspondente
 ↓
Componente renderizado
```
---
# 2. App Router vs Pages Router
O Next.js possui duas abordagens de roteamento:
|App Router|Pages Router|
|---|---|
|Diretório `app/`|Diretório `pages/`|
|Abordagem mais nova|Abordagem mais antiga|
|React Server Components por padrão|Páginas React tradicionais|
|Nested layouts|`_app.tsx`|
|`page.tsx` define páginas|O nome do arquivo define a rota|
|`loading.tsx` para loading UI|Loading normalmente tratado manualmente|
|`error.tsx` para error UI|Error handling normalmente tratado manualmente|
Para projetos modernos do Next.js, o **App Router é geralmente a abordagem recomendada**.
---
# 3. Arquivos importantes do App Router
Você encontrará frequentemente uma estrutura como:
```
app/
├── layout.tsx
├── page.tsx
├── loading.tsx
├── error.tsx
├── not-found.tsx
└── api/
    └── users/
        └── route.ts
```
Cada arquivo possui uma responsabilidade:
|Arquivo|Função|
|---|---|
|`layout.tsx`|Layout compartilhado|
|`page.tsx`|Página/rota|
|`loading.tsx`|Interface de carregamento|
|`error.tsx`|Interface de erro|
|`not-found.tsx`|Interface para recurso não encontrado|
|`route.ts`|Endpoint HTTP através de Route Handler|
---
# 4. `page.tsx`
O `page.tsx` representa uma página.
Por exemplo:
```
app/
└── about/
    └── page.tsx
```
corresponde a:
```
/about
```
Enquanto:
```
app/
└── products/
    └── page.tsx
```
corresponde a:
```
/products
```
---
# 5. Rotas dinâmicas
O App Router também permite criar rotas dinâmicas.
Por exemplo:
```
app/
└── products/
    └── [id]/
        └── page.tsx
```
Essa estrutura pode atender:
```
/products/123
/products/456
/products/789
```
O `[id]` representa um parâmetro dinâmico da URL.
```
/products/123
         ↑
         id
```
---
# 6. Layouts
O App Router possui suporte para layouts compartilhados.
Por exemplo:
```
app/
├── layout.tsx
├── page.tsx
└── products/
    ├── layout.tsx
    └── page.tsx
```
O `app/layout.tsx` pode funcionar como o layout global, enquanto `products/layout.tsx` pode ser específico da área de produtos.
Isso permite criar **Nested Layouts**.
```
Root Layout
     ↓
Products Layout
     ↓
Products Page
```
---
# 7. Server Components
Um conceito importante do App Router é que os componentes são **Server Components por padrão**.
Por exemplo:
```tsx
export default async function Users() {
    const users = await getUsers();
    return <div>{/* render users */}</div>;
}
```
Esse componente pode executar lógica no servidor e buscar dados antes de renderizar a interface.
---
# 8. Client Components
Quando você precisa de funcionalidades que dependem do navegador, como:
- `useState`
- `useEffect`
- Eventos
- Interações do usuário
é necessário utilizar um **Client Component**.
Para isso:
```tsx
"use client";
import { useState } from "react";
export default function Counter() {
    const [count, setCount] = useState(0);
    return (
        <button onClick={() => setCount(count + 1)}>
            {count}
        </button>
    );
}
```
A diretiva:
```
"use client";
```
define a fronteira entre o código que pode utilizar recursos do cliente e os Server Components.
---
# 9. Modelo mental
A ideia mais simples para memorizar o App Router é:
```
App Router
    ↓
Diretório app/
    ↓
Estrutura de pastas
    ↓
Estrutura de URLs
    ↓
page.tsx
    ↓
Componente renderizado
```
Exemplo:
```
app/
│
├── page.tsx
│      ↓
│      /
│
├── about/
│   └── page.tsx
│          ↓
│          /about
│
└── products/
    ├── page.tsx
    │      ↓
    │      /products
    │
    └── [id]/
        └── page.tsx
               ↓
               /products/:id
```
---
# 10. A grande ideia do App Router
O App Router não é apenas um sistema para definir URLs.
Ele organiza vários conceitos do Next.js moderno:
```
App Router
    │
    ├── File-based Routing
    ├── Layouts
    ├── Nested Layouts
    ├── Server Components
    ├── Client Components
    ├── Loading UI
    ├── Error UI
    ├── Not Found
    ├── Dynamic Routes
    └── Route Handlers
```
### Para memorizar

> **App Router = sistema moderno de roteamento do Next.js baseado na estrutura de pastas e arquivos do diretório** `**app/**`**, integrado a layouts e React Server Components.**