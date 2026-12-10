## O que é Nested Layout?
No **Next.js com App Router**, um **Nested Layout** é um layout que fica dentro de outro layout.
Ele permite criar estruturas de interface que são compartilhadas apenas por uma parte específica da aplicação.
A ideia principal é:
```
app/
├── layout.tsx              ← Layout global
├── page.tsx
│
├── dashboard/
│   ├── layout.tsx          ← Layout do dashboard
│   ├── page.tsx
│   ├── users/
│   │   └── page.tsx
│   └── settings/
│       └── page.tsx
│
└── login/
    └── page.tsx
```
---
# 1. Layout Global
O `app/layout.tsx` é o layout principal da aplicação.
```tsx
export default function RootLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <html lang="pt-BR">
            <body>
                <header>Meu site</header>
                {children}
                <footer>Rodapé</footer>
            </body>
        </html>
    );
}
```
Tudo que estiver dentro de `app/` utiliza esse layout.
Podemos visualizar:
```
RootLayout
    │
    ├── Header
    │
    ├── Página
    │
    └── Footer
```
---
# 2. Criando um Nested Layout
Imagine que o dashboard possui seu próprio menu lateral.
Criamos:
```
app/
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── users/
    │   └── page.tsx
    └── settings/
        └── page.tsx
```
O arquivo `dashboard/layout.tsx` pode ser:
```tsx
export default function DashboardLayout({
    children,
}: {
    children: React.ReactNode;
}) {
    return (
        <div>
            <aside>
                <nav>
                    <a href="/dashboard">Dashboard</a>
                    <a href="/dashboard/users">Usuários</a>
                    <a href="/dashboard/settings">Configurações</a>
                </nav>
            </aside>
            <main>
                {children}
            </main>
        </div>
    );
}
```
Agora temos dois layouts:
```
RootLayout
    │
    ├── Header
    │
    ├── DashboardLayout
    │      │
    │      ├── Sidebar
    │      │
    │      └── Página
    │
    └── Footer
```
---
# 3. Como os layouts são combinados?
Por exemplo, acessando:
```
/dashboard/users
```
o Next.js combina os layouts seguindo a estrutura da rota:
```
app/layout.tsx
        ↓
dashboard/layout.tsx
        ↓
dashboard/users/page.tsx
```
Conceitualmente:
```tsx
<RootLayout>
    <DashboardLayout>
        <UsersPage />
    </DashboardLayout>
</RootLayout>
```
Portanto:
```
Root Layout
    ↓
Dashboard Layout
    ↓
Users Page
```
---
# 4. Por que Nested Layouts são úteis?
Imagine uma aplicação com diferentes áreas:
```
Site
├── Página inicial
├── Login
├── Dashboard
│   ├── Usuários
│   ├── Filmes
│   └── Configurações
└── Sobre
```
Você provavelmente não quer que o menu do dashboard apareça na página de login.
Então pode fazer:
```
app/
├── layout.tsx
├── page.tsx
├── login/
│   └── page.tsx
│
└── dashboard/
    ├── layout.tsx
    ├── page.tsx
    ├── users/
    │   └── page.tsx
    └── movies/
        └── page.tsx
```
O resultado é:
```
Todas as páginas
      │
      ▼
Root Layout
      │
      ├── Home
      ├── Login
      │
      └── Dashboard Layout
              │
              ├── Dashboard
              ├── Users
              └── Movies
```
Assim, somente as páginas dentro de `dashboard/` recebem o layout do dashboard.
---
# 5. Nested Layouts podem ter vários níveis
Eles não precisam parar em dois níveis.
Por exemplo:
```
app/
├── layout.tsx
│
└── dashboard/
    ├── layout.tsx
    │
    └── admin/
        ├── layout.tsx
        │
        └── users/
            └── page.tsx
```
A página:
```
/dashboard/admin/users
```
poderia ter:
```
RootLayout
    ↓
DashboardLayout
    ↓
AdminLayout
    ↓
UsersPage
```
Ou seja, os layouts são **aninhados de acordo com a estrutura das pastas**.
---
# 6. Persistência durante a navegação
Uma característica importante dos layouts no App Router é que eles são projetados para **persistir durante a navegação entre páginas que compartilham aquele layout**.
Por exemplo:
```
/dashboard/users
        ↓
/dashboard/movies
```
As duas páginas compartilham:
```
dashboard/layout.tsx
```
Então o layout do dashboard permanece enquanto o conteúdo da página muda.
Isso é particularmente útil para:
- Sidebar
- Navbar
- Menus
- Providers
- Contextos
- Estrutura de dashboard
- Elementos que devem permanecer durante a navegação
---
# 7. `page.tsx` vs `layout.tsx`
Uma distinção importante:
## `page.tsx`
Representa uma **página/rota**.
```
app/dashboard/page.tsx
```
corresponde a:
```
/dashboard
```
## `layout.tsx`
Representa uma **estrutura compartilhada** pelas páginas daquele segmento e seus descendentes.
```
app/dashboard/layout.tsx
```
envolve páginas como:
```
/dashboard
/dashboard/users
/dashboard/movies
/dashboard/settings
```
---
# 8. Visualização da estrutura
Podemos pensar em Nested Layouts desta maneira:
```
layout.tsx
    │
    ├── page.tsx
    │
    └── users/
         │
         ├── page.tsx
         │
         └── settings/
              │
              └── page.tsx
```
Cada `layout.tsx` funciona como uma **camada de estrutura compartilhada** para aquela parte da árvore de rotas.
---
# 9. A ideia central do App Router
Uma das ideias importantes do App Router é:
```
Estrutura de pastas
       ↓
Estrutura de rotas
       ↓
Estrutura de layouts
```
Portanto:

> **Nested Layout = um** `**layout.tsx**` **dentro de um segmento de rota, criando uma estrutura específica que é adicionada ao layout dos níveis superiores.**
### Para memorizar
```
app/layout.tsx
      ↓
Layout global
      ↓
dashboard/layout.tsx
      ↓
Layout específico do dashboard
      ↓
dashboard/users/page.tsx
      ↓
Página de usuários
```
**Em resumo:** o layout de nível superior fornece a estrutura geral, enquanto os Nested Layouts adicionam estruturas específicas para determinadas partes da aplicação.