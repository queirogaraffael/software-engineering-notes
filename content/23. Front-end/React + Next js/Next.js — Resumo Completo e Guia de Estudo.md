## 1. O que é Next.js?
O **Next.js** é um framework baseado em **React** para construir aplicações web completas, especialmente aplicações que precisam de **renderização no servidor, roteamento, APIs, otimização e bom desempenho**.
A ideia principal:
```
React
  ↓
UI + Components
  ↓
Next.js
  ├── Routing
  ├── Server Components
  ├── Client Components
  ├── SSR
  ├── SSG
  ├── ISR
  ├── API / Route Handlers
  ├── Middleware / Proxy
  ├── Data Fetching
  ├── Authentication
  ├── Images
  └── Deployment
```
---
# 2. React vs Next.js
A relação básica é:
```
React
↓
Biblioteca para construir interfaces
Next.js
↓
Framework construído sobre React
```
O React fornece principalmente:
- Components
- JSX
- Props
- State
- Hooks
- Eventos
O Next.js adiciona uma estrutura mais completa para aplicações:
- Sistema de rotas
- Renderização no servidor
- Server Components
- Client Components
- Data Fetching
- Backend através de Route Handlers
- Otimização de imagens
- SEO
- Cache
- Streaming
- Middleware/Proxy
- Deploy
### Para memorizar

> **React cuida principalmente da interface; Next.js fornece uma arquitetura completa para aplicações React.**
---
# 3. Estrutura de um projeto Next.js
Um projeto moderno geralmente utiliza o **App Router**.
```
my-app/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── loading.tsx
│   ├── error.tsx
│   ├── not-found.tsx
│   │
│   ├── movies/
│   │   ├── page.tsx
│   │   └── [id]/
│   │       └── page.tsx
│   │
│   └── api/
│       └── movies/
│           └── route.ts
│
├── components/
├── public/
├── lib/
├── package.json
├── next.config.ts
└── tsconfig.json
```
A pasta mais importante é:
```
app/
```
Ela define a estrutura da aplicação.
---
# 4. App Router
O **App Router** é o sistema moderno de roteamento do Next.js.
A URL é determinada pela estrutura das pastas.
```
app/
├── page.tsx
├── about/
│   └── page.tsx
└── movies/
    └── page.tsx
```
Produz:
```
/
 /about
 /movies
```
### Regra básica
```
pasta → segmento da URL
page.tsx → página daquela URL
```
---
# 5. `page.tsx`
O arquivo:
```
page.tsx
```
representa uma página.
Exemplo:
```tsx
export default function Home() {
    return <h1>Olá, mundo!</h1>;
}
```
Essa página corresponde a:
```
/
```
Se estiver:
```
app/movies/page.tsx
```
corresponde a:
```
/movies
```
---
# 6. `layout.tsx`
O `layout.tsx` define uma estrutura compartilhada entre páginas.
Exemplo:
```tsx
export default function RootLayout({
    children
}: {
    children: React.ReactNode
}) {
    return (
        <html lang="pt-BR">
            <body>
                <header>Meu Header</header>
                {children}
                <footer>Meu Footer</footer>
            </body>
        </html>
    );
}
```
O `children` representa a página atual.
```
Layout
 ├── Header
 ├── Página
 └── Footer
```
Layouts são úteis para:
- Navbar
- Sidebar
- Footer
- Providers
- Estrutura geral da aplicação
---
# 7. Nested Layouts
Também é possível ter layouts dentro de outras rotas.
```
app/
├── layout.tsx
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    └── settings/
        └── page.tsx
```
A página `/dashboard/settings` pode utilizar:
```
Root Layout
      ↓
Dashboard Layout
      ↓
Settings Page
```
Isso é bastante útil para aplicações grandes.
---
# 8. Server Components
Uma das principais características do Next.js moderno é o uso de **Server Components**.
No App Router, os componentes são **Server Components por padrão**.
Exemplo:
```tsx
export default async function Movies() {
    const response = await fetch("https://api.example.com/movies");
    const movies = await response.json();
    return (
        <ul>
            {movies.map((movie: any) => (
                <li key={movie.id}>{movie.title}</li>
            ))}
        </ul>
    );
}
```
Esse componente pode buscar os dados no servidor antes de entregar a página ao navegador.
---
# 9. Client Components
Quando você precisa de funcionalidades que dependem do navegador, utiliza:
```tsx
"use client";
```
Exemplo:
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
Client Components são necessários quando você utiliza coisas como:
- `useState`
- `useEffect`
- Eventos
- APIs do navegador
- Interações que precisam acontecer no cliente
---
# 10. Server Components vs Client Components
### Server Component
```
Server Component
      ↓
Executa no servidor
      ↓
Busca dados
      ↓
Gera UI
      ↓
Envia resultado para o navegador
```
### Client Component
```
Client Component
      ↓
Enviado para o navegador
      ↓
JavaScript executado no cliente
      ↓
Interação
      ↓
State / Events / Hooks
```
Uma aplicação pode utilizar os dois:
```
MoviePage
   │
   ├── Server Component
   │
   └── MovieButton
          │
          └── Client Component
```
---
# 11. `"use client"`
O `"use client"` define a fronteira entre Server Components e Client Components.
```tsx
"use client";
import { useState } from "react";
```
Isso **não significa que todo o projeto passa a ser Client Component**.
Apenas aquele arquivo e seus descendentes entram nessa parte do cliente.
Por isso, uma boa prática é manter a maior parte da aplicação como Server Components e utilizar Client Components apenas onde a interatividade exige.
---
# 12. Rotas dinâmicas
Imagine páginas como:
```
/movies/123
/movies/456
/movies/789
```
Você pode criar:
```
app/
└── movies/
    └── [id]/
        └── page.tsx
```
O `[id]` é um **parâmetro dinâmico**.
Exemplo:
```tsx
export default async function MoviePage({
    params
}: {
    params: Promise<{ id: string }>
}) {
    const { id } = await params;
    return <h1>Filme {id}</h1>;
}
```
Assim:
```
/movies/123
```
produz:
```
id = 123
```
---
# 13. Catch-all Routes
Também existe:
```
[...slug]
```
Exemplo:
```
app/docs/[...slug]/page.tsx
```
Pode atender:
```
/docs/react
/docs/react/hooks
/docs/react/hooks/use-state
```
---
# 14. Optional Catch-all
Com:
```
[[...slug]]
```
a rota também pode funcionar sem o parâmetro.
---
# 15. Link e navegação
O Next.js possui o componente:
```tsx
import Link from "next/link";
```
Exemplo:
```tsx
<Link href="/movies">
    Filmes
</Link>
```
Isso permite navegação entre páginas sem necessariamente realizar um carregamento completo da página.
---
# 16. Programmatic Navigation
Também é possível navegar através de código.
Em Client Components:
```tsx
"use client";
import { useRouter } from "next/navigation";
export default function MovieButton() {
    const router = useRouter();
    function handleClick() {
        router.push("/movies");
    }
    return (
        <button onClick={handleClick}>
            Filmes
        </button>
    );
}
```
Principais métodos:
```
router.push()
router.replace()
router.back()
router.forward()
router.refresh()
```
---
# 17. Search Params
URLs podem possuir query parameters:
```
/movies?genre=action&page=2
```
No App Router, uma página pode acessar esses parâmetros através de `searchParams`.
Exemplo conceitual:
```tsx
export default async function Movies({
    searchParams
}: {
    searchParams: Promise<{ genre?: string }>
}) {
    const params = await searchParams;
    return <h1>{params.genre}</h1>;
}
```
---
# 18. Estratégias de Renderização
Um dos principais conceitos do Next.js é que existem diferentes estratégias para renderizar conteúdo.
As principais são:
```
CSR
SSR
SSG
ISR
```
---
# 19. CSR — Client-Side Rendering
É o modelo tradicional de muitas aplicações React.
Fluxo:
```
Browser
   ↓
HTML inicial
   ↓
JavaScript
   ↓
API
   ↓
Dados
   ↓
Renderização
```
Exemplo:
```tsx
"use client";
useEffect(() => {
    fetch("/api/movies")
        .then(...)
}, []);
```
O navegador busca os dados e monta a interface.
---
# 20. SSR — Server-Side Rendering
No SSR, o servidor gera o conteúdo para cada requisição.
Fluxo:
```
Browser
   ↓
Request
   ↓
Next.js Server
   ↓
API / Database
   ↓
HTML
   ↓
Browser
```
Pode ser útil para:
- Conteúdo dinâmico
- SEO
- Dados que precisam estar atualizados
---
# 21. SSG — Static Site Generation
No SSG, páginas podem ser geradas estaticamente.
```
Build
 ↓
HTML
 ↓
Servidor/CDN
 ↓
Usuário
```
É muito eficiente para conteúdo que não muda frequentemente.
Exemplos:
- Documentação
- Blog
- Landing pages
- Páginas institucionais
---
# 22. ISR — Incremental Static Regeneration
ISR combina características de páginas estáticas com atualização periódica.
```
Página estática
      ↓
Cache
      ↓
Após determinado período
      ↓
Regeneração
```
Exemplo conceitual:
```tsx
fetch("https://api.example.com/movies", {
    next: {
        revalidate: 60
    }
});
```
A página pode ser revalidada aproximadamente a cada 60 segundos.
---
# 23. Data Fetching
O Next.js permite buscar dados diretamente em Server Components.
```tsx
export default async function Movies() {
    const response = await fetch(
        "https://api.example.com/movies"
    );
    const movies = await response.json();
    return <MovieList movies={movies} />;
}
```
Isso é diferente de um React SPA tradicional, onde normalmente você faria:
```
Component
   ↓
useEffect
   ↓
Axios/fetch
   ↓
API
   ↓
setState
   ↓
renderização
```
No Next.js, muitas vezes pode ser:
```
Server Component
   ↓
fetch
   ↓
API
   ↓
HTML/UI
   ↓
Browser
```
---
# 24. Next.js e Backend
Uma característica importante é que Next.js pode funcionar também como backend.
Você pode criar:
```
app/api/movies/route.ts
```
Exemplo:
```tsx
import { NextResponse } from "next/server";
export async function GET() {
    return NextResponse.json([
        {
            id: 1,
            title: "Interestelar"
        }
    ]);
}
```
Agora existe:
```
GET /api/movies
```
---
# 25. Route Handlers
Os **Route Handlers** são utilizados para criar endpoints HTTP.
Você pode ter:
```
GET
POST
PUT
PATCH
DELETE
```
Exemplo:
```tsx
export async function POST(request: Request) {
    const body = await request.json();
    return Response.json(body);
}
```
Estrutura:
```
app/
└── api/
    └── movies/
        └── route.ts
```
---
# 26. Next.js como BFF
Uma arquitetura bastante comum é:
```
Frontend
   ↓
Next.js
   ↓
Backend Java/Spring Boot
   ↓
Database
```
Nesse caso, o Next.js pode funcionar como um **Backend for Frontend (BFF)**.
Exemplo:
```
React/Next.js
      ↓
Route Handler
      ↓
Spring Boot API
      ↓
PostgreSQL
```
Isso é particularmente interessante para quem já trabalha com Spring Boot.
---
# 27. Next.js + Spring Boot
Você não precisa substituir seu backend Java.
Pode utilizar:
```
                     ┌── PostgreSQL
                     │
Next.js → Spring Boot
                     │
                     └── Redis
```
O Next.js fica responsável pelo frontend e eventualmente por algumas funções de BFF.
O Spring Boot continua responsável por:
- Regras de negócio
- APIs
- Autenticação
- Persistência
- Integrações
- Domínio
---
# 28. Loading UI
Você pode criar:
```
loading.tsx
```
Exemplo:
```
app/
└── movies/
    ├── loading.tsx
    └── page.tsx
```
Enquanto a página está carregando, o Next.js pode mostrar:
```tsx
export default function Loading() {
    return <p>Carregando...</p>;
}
```
Isso se integra ao sistema de **Streaming** e **Suspense** do React.
---
# 29. Error Handling
Você pode criar:
```
error.tsx
```
para lidar com erros em uma determinada parte da árvore de componentes.
Exemplo:
```tsx
"use client";
export default function Error({
    reset
}: {
    error: Error & { digest?: string };
    reset: () => void;
}) {
    return (
        <div>
            <h2>Algo deu errado.</h2>
            <button onClick={() => reset()}>
                Tentar novamente
            </button>
        </div>
    );
}
```
---
# 30. `not-found.tsx`
Para páginas inexistentes:
```
app/
└── not-found.tsx
```
Você pode definir uma página 404 personalizada.
Também pode utilizar:
```tsx
notFound();
```
para indicar que determinado recurso não foi encontrado.
---
# 31. Metadata e SEO
Next.js possui suporte próprio para metadata.
Exemplo:
```tsx
import type { Metadata } from "next";
export const metadata: Metadata = {
    title: "CineReserve",
    description: "Sistema de reserva de ingressos"
};
```
Isso pode gerar elementos como:
```html
<title>CineReserve</title>
<meta name="description" ...>
```
É importante para:
- SEO
- Compartilhamento
- Open Graph
- Metadata de páginas
---
# 32. Imagens — `next/image`
Next.js possui:
```tsx
import Image from "next/image";
```
Exemplo:
```tsx
<Image
    src="/movie.jpg"
    alt="Filme"
    width={500}
    height={700}
/>
```
O componente `Image` ajuda com otimizações como:
- Dimensionamento
- Lazy loading
- Otimização de imagens
- Formatos apropriados
- Performance
---
# 33. Fontes
Next.js também possui integração com fontes através de:
```
next/font
```
Isso permite carregar fontes de maneira otimizada.
---
# 34. Static Assets
Arquivos estáticos normalmente ficam em:
```
public/
```
Exemplo:
```
public/
├── logo.png
├── favicon.ico
└── images/
    └── movie.jpg
```
Podem ser acessados através de:
```
/logo.png
/images/movie.jpg
```
---
# 35. Cache
Cache é uma parte muito importante da arquitetura moderna do Next.js.
Você pode ter diferentes níveis de cache relacionados a:
```
Request
Data
Rendering
Client Router
```
E mecanismos de:
```
revalidate
revalidatePath
revalidateTag
cache
unstable_cache
```
A arquitetura de cache do Next.js mudou bastante entre versões, então é importante consultar a documentação correspondente à versão utilizada.
---
# 36. Revalidation
Você pode revalidar dados ou páginas.
Por exemplo:
```tsx
revalidatePath("/movies");
```
Ou utilizar tags:
```tsx
revalidateTag("movies");
```
Isso permite invalidar cache quando determinado dado muda.
---
# 37. Server Actions
Outro conceito importante é **Server Actions**.
Elas permitem executar funções no servidor diretamente a partir da aplicação.
Exemplo conceitual:
```tsx
"use server";
export async function createMovie(formData: FormData) {
    const title = formData.get("title");
    await database.movie.create({
        data: {
            title: String(title)
        }
    });
}
```
Isso pode ser utilizado em formulários e operações de mutação.
---
# 38. Forms
Com Server Actions, um formulário pode seguir uma arquitetura como:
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
Isso pode reduzir a necessidade de criar endpoints intermediários para operações simples.
---
# 39. Middleware / Proxy
O Next.js também possui mecanismos para executar lógica antes de determinadas requisições chegarem às páginas.
```
Request
   ↓
Middleware/Proxy
   ↓
Verificação
   ↓
Página
```
Casos comuns:
- Autenticação
- Redirecionamento
- Headers
- Controle de acesso
- Internacionalização
A nomenclatura e as APIs dessa área têm mudado entre versões, então vale verificar a documentação da versão específica.
---
# 40. Autenticação
Next.js não obriga você a utilizar um sistema específico de autenticação.
Você pode utilizar:
```
NextAuth/Auth.js
```
ou outros provedores e implementar autenticação própria.
Arquitetura comum:
```
Browser
   ↓
Next.js
   ↓
Auth
   ↓
Session/JWT
```
Ou:
```
Next.js
   ↓
Spring Security
   ↓
JWT
```
Como você já trabalha com **Spring Security + JWT**, essa segunda arquitetura é bastante natural.
---
# 41. Next.js + TypeScript
Next.js possui excelente integração com TypeScript.
Exemplo:
```tsx
type Movie = {
    id: number;
    title: string;
    duration: number;
};
export default function MovieCard({
    movie
}: {
    movie: Movie
}) {
    return <h2>{movie.title}</h2>;
}
```
Uma estrutura típica:
```
Frontend
├── Next.js
├── React
└── TypeScript
```
---
# 42. Next.js + Axios
Você pode usar Axios:
```bash
npm install axios
```
Porém, no Next.js moderno, `fetch` já é bastante poderoso e integrado ao framework.
Por exemplo:
```tsx
const response = await fetch("/api/movies");
```
Então:
```
React
 └── Axios/fetch
Next.js
 └── fetch nativo + recursos do framework
```
Axios continua sendo útil quando você precisa de recursos específicos, como:
- Interceptors
- Configuração centralizada
- Tratamento padronizado
- Clientes HTTP complexos
---
# 43. Next.js + React Query
Também é possível utilizar:
```
TanStack Query
```
Especialmente quando você possui bastante estado relacionado a dados do servidor no lado cliente.
Arquitetura:
```
Next.js
   ↓
React Query
   ↓
API
```
Ele oferece:
- Cache
- Refetch
- Mutations
- Loading states
- Error states
- Synchronization
---
# 44. Estado
Next.js não substitui as ferramentas de gerenciamento de estado do React.
Você ainda pode utilizar:
```
useState
useReducer
Context
Zustand
Redux
```
Exemplo:
```
Next.js
   │
   ├── useState
   ├── Context
   ├── Zustand
   └── Redux
```
---
# 45. Estrutura recomendada
Para uma aplicação maior:
```
src/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── movies/
│   │   ├── page.tsx
│   │   └── [id]/
│   │       └── page.tsx
│   │
│   └── api/
│       └── movies/
│           └── route.ts
│
├── components/
│   ├── ui/
│   ├── movies/
│   └── layout/
│
├── lib/
│   ├── api.ts
│   └── utils.ts
│
├── hooks/
├── types/
└── services/
```
---
# 46. Fluxo de uma aplicação Next.js
Uma aplicação pode funcionar assim:
```
Usuário
   ↓
Browser
   ↓
Next.js
   ↓
Router
   ↓
Server Component
   ↓
API
   ↓
Spring Boot
   ↓
Database
   ↓
Resposta
   ↓
Next.js
   ↓
HTML/UI
   ↓
Browser
```
Quando existe interação:
```
Browser
   ↓
Client Component
   ↓
Event
   ↓
Server Action / API
   ↓
Backend
   ↓
Atualização
```
---
# 47. Arquitetura completa com Spring Boot
Pensando no stack de Java + Spring Boot:
```
                     FRONTEND
                         │
                         ▼
                      Next.js
                         │
                ┌────────┴────────┐
                │                 │
       Server Components   Client Components
                │                 │
                └────────┬────────┘
                         │
                         ▼
                      API / BFF
                         │
                         ▼
                    Spring Boot
                         │
              ┌──────────┼──────────┐
              │          │          │
         PostgreSQL    Redis     RabbitMQ
```
Essa é uma arquitetura bastante próxima do que você já conhece.
---
# 48. Next.js vs React
|React|Next.js|
|---|---|
|Biblioteca|Framework|
|UI|Aplicação completa|
|Componentes|Componentes|
|Hooks|Hooks|
|Não possui routing oficial completo|Routing integrado|
|CSR comum|CSR, SSR, SSG, ISR|
|Não possui backend próprio|Route Handlers|
|SEO exige configuração adicional|Recursos de SEO integrados|
|Configuração maior|Convenções do framework|
|Mais liberdade|Mais estrutura|
---
# 49. Next.js vs Angular
||React|Next.js|Angular|
|---|---|---|---|
|Tipo|Biblioteca|Framework|Framework|
|Base|JavaScript/TS|React|TypeScript|
|Routing|Biblioteca|Integrado|Integrado|
|SSR|Externo/Frameworks|Integrado|Integrado|
|Backend|Não|Route Handlers|Não|
|State|Ecossistema|Ecossistema React|Signals/RxJS/etc.|
|Estrutura|Mais livre|Convencional|Bastante estruturada|
|JSX|Sim|Sim|Não|
|Templates|JSX|JSX|HTML templates|
|HTTP|fetch/Axios|fetch/Axios|HttpClient|
|Components|Sim|Sim|Sim|
Uma forma simples de pensar:
```
React
↓
biblioteca de UI
Next.js
↓
framework full-stack baseado em React
Angular
↓
framework completo de frontend
```
---
# 50. Quando usar Next.js?
Next.js é especialmente interessante quando você precisa de:
- SEO
- SSR
- SSG
- Aplicações React grandes
- Routing estruturado
- Performance
- Server Components
- Streaming
- Backend/BFF
- Integração com APIs
- Aplicações full-stack JavaScript/TypeScript
Exemplos:
```
E-commerce
Blog
SaaS
Dashboard
Marketplace
Sistema de reservas
Portal
Aplicação empresarial
```
---
# 51. O que estudar depois de React?
Como você está aprendendo React, uma sequência lógica é:
```
JavaScript
   ↓
React
   ├── Components
   ├── JSX
   ├── Props
   ├── State
   ├── Events
   ├── Hooks
   ├── useEffect
   ├── Context
   ├── Forms
   ├── React Router
   └── HTTP/API
          ↓
       Next.js
          ├── App Router
          ├── Layouts
          ├── Server Components
          ├── Client Components
          ├── Dynamic Routes
          ├── Data Fetching
          ├── SSR
          ├── SSG
          ├── ISR
          ├── Route Handlers
          ├── Server Actions
          ├── Caching
          ├── Metadata/SEO
          └── Deployment
```
---
# 52. O mais importante para você
Como você já possui uma base forte em **Java + Spring Boot**, não é necessário tentar aprender todo o Next.js de uma vez.
Primeiro, consolide:
```
JavaScript
   ↓
React
   ↓
Components
   ↓
Props
   ↓
State
   ↓
Hooks
   ↓
useEffect
   ↓
API
   ↓
React Router
   ↓
Next.js
   ↓
App Router
   ↓
Server/Client Components
   ↓
Data Fetching
   ↓
SSR/SSG/ISR
   ↓
Route Handlers
   ↓
Server Actions
   ↓
Caching
```
## A principal mudança de mentalidade
### React tradicional
```
Component
   ↓
useEffect
   ↓
API
   ↓
State
   ↓
Renderização
```
### Next.js
```
Server Component
   ↓
Fetch / Database / API
   ↓
Renderização no servidor
   ↓
Browser
+
Client Component
   ↓
State / Events / Hooks
   ↓
Interatividade
```
### Para memorizar
O ponto central do Next.js moderno é entender a divisão:
```
SERVER
├── Server Components
├── Data Fetching
├── Renderização
├── Route Handlers
└── Server Actions
CLIENT
├── Client Components
├── State
├── Events
├── Hooks
└── Interatividade
```
Se você dominar:
```
App Router
+
Server Components
+
Client Components
+
Data Fetching
+
Routing
```
você terá a base para entender o restante do Next.js moderno.