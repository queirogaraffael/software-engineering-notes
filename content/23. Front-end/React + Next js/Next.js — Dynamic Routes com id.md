## O que são Dynamic Routes?
No **Next.js App Router**, uma estrutura como:
```
app/
└── movies/
    └── [id]/
        └── page.tsx
```
define uma **rota dinâmica**.
O `[id]` representa um valor que pode variar na URL.
Por exemplo:
```
/movies/10
/movies/20
/movies/30
```
O mesmo `page.tsx` pode ser utilizado para todas essas URLs, recebendo o `id` correspondente.
---
# 1. O que significa `[id]`?
Os colchetes indicam que aquele segmento da rota é **dinâmico**.
```
[id]       → um valor
[slug]     → um valor
[username] → um valor
```
Por exemplo:
```
app/movies/[id]/page.tsx
```
pode atender:
```
/movies/1
/movies/2
/movies/3
/movies/10
/movies/100
```
O valor presente na URL será disponibilizado para a página.
---
# 2. Exemplo com filmes
Imagine que sua API possua:
```
id = 10 → Batman
id = 20 → Avatar
id = 30 → Interstellar
```
Você poderia acessar:
```
/movies/10
/movies/20
/movies/30
```
Todas essas URLs utilizariam:
```
app/movies/[id]/page.tsx
```
A diferença é o valor recebido pelo `[id]`.
```
/movies/10
      ↓
id = "10"
 /movies/20
      ↓
id = "20"
 /movies/30
      ↓
id = "30"
```
---
# 3. Utilizando `params`
O valor dinâmico pode ser obtido através de `params`.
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
Se acessarmos:
```
/movies/10
```
teremos:
```
id = "10"
```
Se acessarmos:
```
/movies/20
```
teremos:
```
id = "20"
```
---
# 4. Usando o `id` para buscar dados
O objetivo normalmente não é apenas mostrar o `id`.
Podemos utilizá-lo para buscar os dados correspondentes na API.
```tsx
export default async function MoviePage({
    params
}: {
    params: Promise<{ id: string }>
}) {
    const { id } = await params;
    const response = await fetch(
        `https://api.exemplo.com/movies/${id}`
    );
    const movie = await response.json();
    return (
        <div>
            <h1>{movie.title}</h1>
            <p>{movie.description}</p>
        </div>
    );
}
```
---
# 5. Fluxo completo
Se o usuário acessar:
```
/movies/10
```
o fluxo pode ser:
```
/movies/10
     ↓
[id] = "10"
     ↓
page.tsx
     ↓
Busca /movies/10 na API
     ↓
Dados do filme 10
     ↓
Renderização da página
```
Por exemplo:
```
/movies/10
     ↓
id = "10"
     ↓
GET /movies/10
     ↓
Batman
     ↓
Página do Batman
```
Se o usuário acessar:
```
/movies/20
```
o mesmo `page.tsx` recebe:
```
id = "20"
```
e pode buscar:
```
GET /movies/20
```
obtendo os dados do filme 20.
---
# 6. Dynamic Route vs Route normal
Uma rota normal:
```
app/movies/page.tsx
```
representa:
```
/movies
```
Já uma rota dinâmica:
```
app/movies/[id]/page.tsx
```
representa:
```
/movies/1
/movies/2
/movies/3
...
```
Comparando:
```
app/
└── movies/
    ├── page.tsx
    │      ↓
    │      /movies
    │
    └── [id]/
        └── page.tsx
               ↓
               /movies/:id
```
---
# 7. Outros exemplos
O conceito não é exclusivo de filmes.
### Produtos
```
app/products/[id]/page.tsx
```
Pode gerar:
```
/products/1
/products/2
/products/3
```
### Usuários
```
app/users/[id]/page.tsx
```
Pode gerar:
```
/users/10
/users/20
/users/30
```
### Posts
```
app/posts/[id]/page.tsx
```
Pode gerar:
```
/posts/100
/posts/200
/posts/300
```
### Slug
Também podemos utilizar outro nome:
```
app/blog/[slug]/page.tsx
```
Gerando:
```
/blog/nextjs-routing
/blog/react-hooks
/blog/server-components
```
Nesse caso:
```
[slug]
   ↓
"nextjs-routing"
```
---
# 8. Modelo mental
Pense no `[id]` como um **espaço reservado na URL**:
```
/movies/[id]
        ↑
        qualquer valor
```
Por exemplo:
```
/movies/10
        ↑
        id = 10
```
ou:
```
/movies/50
        ↑
        id = 50
```
O Next.js utiliza o mesmo `page.tsx` e fornece o valor correspondente através de `params`.
---
# 9. Para memorizar

> `**[id]**` **cria um segmento dinâmico da URL. O mesmo** `**page.tsx**` **pode atender diferentes valores e utilizar o** `**id**` **recebido para buscar ou renderizar os dados correspondentes.**
```
app/movies/[id]/page.tsx
          ↓
     Rota dinâmica
          ↓
    /movies/10
    /movies/20
    /movies/30
          ↓
       params
          ↓
       id
          ↓
      Buscar dados
          ↓
    Renderizar filme
```
Esse conceito é fundamental para criar páginas de **detalhes de filmes, produtos, usuários, posts e outros recursos identificados por um parâmetro na URL**.