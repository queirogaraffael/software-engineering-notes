## 1. O que é `router.refresh()`?
No **Next.js App Router**, `router.refresh()` serve para **atualizar os dados da página atual sem fazer um reload completo do navegador**.
Ele é utilizado através do `useRouter`:
```tsx
"use client";
import { useRouter } from "next/navigation";
export default function MovieButton() {
    const router = useRouter();
    async function handleDelete() {
        await deleteMovie();
        router.refresh();
    }
    return (
        <button onClick={handleDelete}>
            Excluir filme
        </button>
    );
}
```
A ideia principal é:
```
router.refresh()
       ↓
Next.js solicita novamente
os Server Components da rota atual
       ↓
dados atualizados
       ↓
interface atualizada
```
---
# 2. O que acontece quando chamamos `router.refresh()`?
Imagine que temos uma página de filmes:
```tsx
export default async function MoviesPage() {
    const movies = await getMovies();
    return (
        <MovieList movies={movies} />
    );
}
```
Essa página é um **Server Component**.
Agora imagine que um Client Component altera os dados:
```tsx
"use client";
import { useRouter } from "next/navigation";
export default function MovieButton() {
    const router = useRouter();
    async function handleDelete() {
        await deleteMovie();
        router.refresh();
    }
    return (
        <button onClick={handleDelete}>
            Excluir filme
        </button>
    );
}
```
O fluxo conceitual é:
```
Client Component
      │
      │ altera dados no servidor
      ▼
Banco de dados
      │
      │ router.refresh()
      ▼
Next.js executa novamente
os Server Components
      │
      ▼
Dados atualizados
      │
      ▼
Interface atualizada
```
Assim, se um filme foi excluído no banco, o `MoviesPage` pode buscar novamente os filmes e a lista atualizada pode aparecer na interface.
---
# 3. `router.refresh()` não é um reload completo
Uma diferença importante é entre:
```tsx
router.refresh();
```
e:
```jsx
window.location.reload();
```
## `router.refresh()`
O `router.refresh()`:
- não recarrega a página inteira;
- não faz um reload completo do navegador;
- solicita novamente o conteúdo dos Server Components;
- permite que dados atualizados no servidor sejam refletidos na UI;
- preserva o estado dos Client Components.
---
## `window.location.reload()`
Já:
```jsx
window.location.reload();
```
faz um **reload completo do navegador**.
Conceitualmente:
```
window.location.reload()
          ↓
recarrega a página inteira
          ↓
reinicializa a aplicação
```
Portanto:
```
router.refresh()
      ↓
atualização do conteúdo da rota
      ↓
sem reload completo

window.location.reload()
      ↓
reload completo do navegador
```
---
# 4. Relação com Server Components
O conceito fica mais fácil de entender lembrando que, no App Router, os **Server Components são executados no servidor**.
Imagine:
```tsx
export default async function MoviesPage() {
    const movies = await getMovies();
    return (
        <MovieList movies={movies} />
    );
}
```
Quando ocorre:
```tsx
router.refresh();
```
o Next.js solicita novamente a árvore de Server Components da rota atual.
Isso permite que:
```tsx
const movies = await getMovies();
```
seja executado novamente e os dados atualizados possam ser refletidos na interface.
---
# 5. `router.refresh()` + alteração de dados
Um cenário comum é:
```
Usuário
   │
   ▼
Client Component
   │
   │ executa ação
   ▼
Servidor
   │
   ▼
Banco de dados
   │
   │ dados alterados
   ▼
router.refresh()
   │
   ▼
Server Components
   │
   ▼
buscam os dados novamente
   │
   ▼
UI atualizada
```
Por exemplo:
```tsx
async function handleDelete() {
    await deleteMovie();
    router.refresh();
}
```
Primeiro:
```tsx
await deleteMovie();
```
altera os dados.
Depois:
```tsx
router.refresh();
```
solicita novamente o conteúdo dos Server Components da rota atual.
---
# 6. Relação com `revalidatePath()`
`router.refresh()` e `revalidatePath()` podem aparecer juntos, mas possuem papéis diferentes.
## `revalidatePath()`
É utilizado para **invalidar/revalidar o cache associado a uma rota**.
Exemplo:
```tsx
"use server";
import { revalidatePath } from "next/cache";
export async function createMovie(formData: FormData) {
    await db.movie.create({
        data: {
            title: String(formData.get("title"))
        }
    });
    revalidatePath("/movies");
}
```
Aqui:
```
createMovie()
     ↓
altera o banco
     ↓
revalidatePath("/movies")
     ↓
cache da rota é invalidado/revalidado
```
---
# 7. `router.refresh()` e `revalidatePath()` juntos
Eles podem ser utilizados em conjunto.
Por exemplo:
### Server Action
```tsx
"use server";
import { revalidatePath } from "next/cache";
export async function createMovie(formData: FormData) {
    await db.movie.create({
        data: {
            title: String(formData.get("title"))
        }
    });
    revalidatePath("/movies");
}
```
### Client Component
```tsx
"use client";
import { useRouter } from "next/navigation";
const router = useRouter();
async function handleCreate(formData: FormData) {
    await createMovie(formData);
    router.refresh();
}
```
Conceitualmente:
```
             createMovie()
                  │
                  ▼
             Banco de dados
                  │
                  ▼
          revalidatePath()
                  │
                  ▼
       Cache da rota atualizado
                  │
                  ▼
          router.refresh()
                  │
                  ▼
    Server Components solicitados
    novamente na rota atual
                  │
                  ▼
          Interface atualizada
```
---
# 8. Diferença fundamental
Uma forma simples de memorizar:
```
revalidatePath()
       ↓
atua sobre o cache/revalidação
de uma rota
```
Enquanto:
```
router.refresh()
       ↓
solicita novamente os
Server Components da rota atual
```
E:
```
window.location.reload()
       ↓
faz um reload completo
do navegador
```
---
# 9. Comparação
|Recurso|Função principal|
|---|---|
|`router.refresh()`|Solicita novamente os Server Components da rota atual|
|`revalidatePath()`|Invalida/revalida o cache associado a uma rota|
|`window.location.reload()`|Faz um reload completo do navegador|
### Visualmente
```
router.refresh()
      │
      └── Atualiza a árvore de Server Components
                 │
                 └── sem reload completo

revalidatePath("/movies")
      │
      └── Invalida/revalida o cache da rota

window.location.reload()
      │
      └── Recarrega completamente o navegador
```
---
# 10. Exemplo mental com um sistema de filmes
Imagine a seguinte situação:
```
Página /movies
┌─────────────────────────┐
│ Filmes                  │
│                         │
│ Interstellar            │
│ Batman                  │
│ Matrix                  │
│                         │
│ [Excluir filme]         │
└─────────────────────────┘
```
O usuário exclui `Batman`.
A ação altera o banco:
```
Banco de dados
Interstellar
Matrix
```
Depois:
```tsx
router.refresh();
```
O Next.js solicita novamente os Server Components.
A página passa a receber:
```
Interstellar
Matrix
```
sem precisar fazer:
```jsx
window.location.reload();
```
---
# Para memorizar
### `router.refresh()`

> **"Next.js, busque novamente os Server Components da rota atual."**
### `revalidatePath()`

> **"Next.js, invalide/revalide o cache dessa rota."**
### `window.location.reload()`

> **"Navegador, recarregue a página inteira."**
A diferença mais importante é:
```
                  ATUALIZAÇÃO
        ┌────────────┼────────────┐
        │            │            │
        ▼            ▼            ▼
router.refresh()  revalidatePath()  reload()
        │            │            │
        ▼            ▼            ▼
 Server Components   Cache       Navegador
    novamente       da rota       inteiro
```
**Frase-chave:**

> `router.refresh()` atualiza a árvore de Server Components da rota atual sem realizar um reload completo do navegador.