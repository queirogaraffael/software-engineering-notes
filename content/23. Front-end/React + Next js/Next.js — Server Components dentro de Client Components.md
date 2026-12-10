## 1. Conceito principal
Um **Server Component não é importado diretamente pelo Client Component**.
Em vez disso, ele pode ser **passado para o Client Component como conteúdo**, normalmente através de `children`.
A ideia pode ser visualizada assim:
```
Server Component
      │
      ├── Server Component
      │
      └── Client Component
              │
              └── children = Server Component
```
---
# 2. Exemplo prático
Imagine uma página de filmes.
A estrutura será:
```
MoviesPage
   │
   ├── MovieList
   │
   └── MovieFilter
           │
           └── children = MovieList
```
Onde:
- `MoviesPage` → Server Component
- `MovieList` → Server Component
- `MovieFilter` → Client Component
---
# 3. Server Component pai
Arquivo:
```
app/movies/page.tsx
```
```tsx
import MovieList from "./MovieList";
import MovieFilter from "./MovieFilter";
export default async function MoviesPage() {
    const movies = await getMovies();
    return (
        <MovieFilter>
            <MovieList movies={movies} />
        </MovieFilter>
    );
}
```
Como não existe:
```tsx
"use client";
```
`MoviesPage` é um **Server Component** por padrão.
Ele pode buscar os dados no servidor:
```tsx
const movies = await getMovies();
```
Depois, ele compõe os componentes:
```tsx
<MovieFilter>
    <MovieList movies={movies} />
</MovieFilter>
```
Aqui está o ponto importante:
`**MovieList**` **está sendo passado para** `**MovieFilter**` **através de** `**children**`**.**
---
# 4. Client Component
Arquivo:
```
app/movies/MovieFilter.tsx
```
```tsx
"use client";
export default function MovieFilter({ children }) {
    return (
        <div>
            <h1>Filmes</h1>
            <button>Filtrar</button>
            {children}
        </div>
    );
}
```
Como possui:
```tsx
"use client";
```
`MovieFilter` é um **Client Component**.
Portanto, ele pode utilizar recursos como:
```tsx
useState();
useEffect();
onClick;
```
Porém, ele **não importa** `**MovieList**`.
Não fazemos:
```tsx
"use client";
import MovieList from "./MovieList";
```
A ideia é que o Client Component receba o conteúdo através de `children`.
---
# 5. Server Component filho
Arquivo:
```
app/movies/MovieList.tsx
```
```tsx
export default function MovieList({ movies }) {
    return (
        <ul>
            {movies.map(movie => (
                <li key={movie.id}>
                    {movie.title}
                </li>
            ))}
        </ul>
    );
}
```
Como não possui:
```tsx
"use client";
```
ele é um **Server Component**.
---
# 6. Como o fluxo funciona
Quando o Next.js encontra:
```tsx
export default async function MoviesPage() {
    const movies = await getMovies();
    return (
        <MovieFilter>
            <MovieList movies={movies} />
        </MovieFilter>
    );
}
```
podemos visualizar:
```
                  SERVIDOR
                     │
                     ▼
              MoviesPage
                     │
          ┌──────────┴──────────┐
          │                     │
          ▼                     ▼
     MovieList              MovieFilter
      SERVER                  CLIENT
          │                     │
          │                     │
          └────── children ─────┘
                     │
                     ▼
                   CLIENT
```
O ponto fundamental é:
```tsx
<MovieFilter>
    <MovieList movies={movies} />
</MovieFilter>
```
O `MovieList` está sendo **passado como** `**children**` para `MovieFilter`.
Ele não está sendo importado dentro do código do Client Component.
---
# 7. Analogia da caixa
Podemos imaginar que `MovieFilter` é uma **caixa interativa**.
```
┌──────────────────────────────────┐
│          MovieFilter              │
│          CLIENT                   │
│                                  │
│  [ Filtrar ]                     │
│                                  │
│  ┌────────────────────────────┐  │
│  │       MovieList             │  │
│  │       SERVER                │  │
│  │                             │  │
│  │  Filme A                    │  │
│  │  Filme B                    │  │
│  │  Filme C                    │  │
│  └────────────────────────────┘  │
│                                  │
└──────────────────────────────────┘
```
O `MovieFilter` é responsável pela **interatividade**.
O `MovieList` continua sendo processado **no servidor**.
É como se o servidor dissesse:

> "Aqui está o conteúdo que você deve renderizar dentro de você."
O Client Component não precisa saber como o Server Component funciona.
---
# 8. Abordagem C — importação direta
Considere:
```tsx
"use client";
import MovieList from "./MovieList";
export default function MovieFilter() {
    return (
        <div>
            <MovieList />
        </div>
    );
}
```
Aqui temos:
```
MovieFilter
   │
   └── importa MovieList
```
Como `MovieFilter` é um Client Component, essa importação faz o `MovieList` entrar na árvore de componentes do cliente.
Portanto, essa abordagem **não preserva** `**MovieList**` **como Server Component**.
---
# 9. Abordagem D — composição através de `children`
Agora temos:
```tsx
// Server Component
import MovieFilter from "./MovieFilter";
import MovieList from "./MovieList";
export default function MoviesPage() {
    return (
        <MovieFilter>
            <MovieList />
        </MovieFilter>
    );
}
```
Nesse caso:
```
MoviesPage (SERVER)
      │
      ├── MovieList (SERVER)
      │
      └── MovieFilter (CLIENT)
                │
                └── children
```
A composição foi feita pelo **Server Component pai**.
O `MovieFilter` recebe o `MovieList` através de `children`.
---
# 10. Regra principal
Uma forma importante de memorizar é:

> **Um Client Component pode receber um Server Component através de** `**children**` **ou outra prop JSX, desde que essa composição seja feita por um Server Component.**
Exemplo:
```tsx
<ClientComponent>
    <ServerComponent />
</ClientComponent>
```
Isso é possível.
O importante é **onde essa composição está sendo feita**.
---
# 11. Comparação
|Situação|Resultado|
|---|---|
|Client Component importa diretamente Server Component|Server Component entra na árvore do cliente|
|Server Component pai importa ambos|Pode manter ambos em seus respectivos lados|
|Server Component passa Server Component via `children`|Permite essa composição|
|Client Component recebe `children`|Pode renderizar o conteúdo recebido|
---
# 12. Regra visual para memorizar
### Importar diretamente
```
Client
  │
  └── import Server
           ↓
      Árvore do cliente
```
### Passar como JSX
```
Server
  │
  └── <Client>
          <Server />
      </Client>
              ↓
        Composição possível
```
---
# 13. O que realmente importa
Não pense simplesmente:

> "Client Component não pode ter Server Component dentro dele."
A ideia é mais específica:
**Um Client Component não deve importar diretamente um Server Component para utilizá-lo como parte de sua própria implementação.**
Por outro lado, um Server Component pode fazer a composição:
```tsx
<ClientComponent>
    <ServerComponent />
</ClientComponent>
```
E o Client Component pode receber esse conteúdo através de:
```tsx
function ClientComponent({ children }) {
    return (
        <div>
            {children}
        </div>
    );
}
```
---
# Para memorizar
```
SERVER
   │
   ├── Server Component
   │
   └── Client Component
          │
          └── children
                │
                └── Server Component
```
A diferença fundamental é:
```
IMPORTAR
Client
  │
  └── import Server
          ❌
PASSAR COMO JSX
Server
  │
  └── <Client>
          <Server />
      </Client>
          ✅
```
**Frase-chave:**

> **O Server Component não precisa ser importado pelo Client Component; ele pode ser composto pelo Server Component pai e passado como** `**children**`**.**