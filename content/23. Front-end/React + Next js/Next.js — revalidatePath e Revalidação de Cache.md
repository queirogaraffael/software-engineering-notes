## O que é `revalidatePath`?
No Next.js, `revalidatePath` é uma função usada para **invalidar o cache de uma página ou rota**, fazendo com que o Next.js busque novamente os dados quando aquela página precisar ser atualizada.
Ela é especialmente útil quando você **altera dados no servidor** e precisa que uma página que estava cacheada passe a refletir os dados atualizados.
A ideia principal:
```
Dados são alterados
       ↓
revalidatePath()
       ↓
Cache da rota é invalidado
       ↓
Página pode ser atualizada
       ↓
Dados atualizados
```
---
# 1. Exemplo simples
Imagine que você tenha:
```
app/
└── movies/
    ├── page.tsx
    └── [id]/
        └── page.tsx
```
E sua página:
```
/movies
```
mostra uma lista de filmes.
Você cria um filme:
```tsx
"use server";
import { revalidatePath } from "next/cache";
export async function createMovie(formData: FormData) {
    await database.movie.create({
        data: {
            title: String(formData.get("title"))
        }
    });
    revalidatePath("/movies");
}
```
---
# 2. O que acontece?
O fluxo é:
```
Usuário cria filme
       ↓
Banco de dados é atualizado
       ↓
revalidatePath("/movies")
       ↓
Cache de /movies é invalidado
       ↓
Próximo acesso a /movies
       ↓
Next.js busca os dados novamente
       ↓
Lista atualizada
```
---
# 3. Por que isso é necessário?
Imagine que `/movies` tenha sido renderizada com:
```
Filmes:
- Batman
- Superman
- Matrix
```
Depois você adiciona:
```
Interestelar
```
Agora o banco possui:
```
Batman
Superman
Matrix
Interestelar
```
Porém, a página pode ainda estar utilizando uma versão cacheada:
```
Batman
Superman
Matrix
```
Então:
```tsx
revalidatePath("/movies");
```
informa ao Next.js que a versão cacheada daquela rota não deve mais ser considerada válida.
Quando a página precisar ser renderizada novamente, ela poderá obter os dados atualizados.
---
# 4. `revalidatePath` não é um redirect
Essa distinção é importante.
```tsx
revalidatePath("/movies");
```
**não envia o usuário para** `**/movies**`**.**
Já:
```tsx
redirect("/movies");
```
faz um redirecionamento.
É possível utilizar os dois juntos:
```tsx
"use server";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";
export async function createMovie(formData: FormData) {
    await database.movie.create({
        data: {
            title: String(formData.get("title"))
        }
    });
    revalidatePath("/movies");
    redirect("/movies");
}
```
Nesse caso:
```
createMovie()
     │
     ├── salva filme
     │
     ├── invalida cache de /movies
     │
     └── redireciona para /movies
```
Quando `/movies` for carregada novamente, ela poderá obter os dados atualizados.
### Diferença
```
revalidatePath()
    ↓
Invalida cache
redirect()
    ↓
Muda a URL / navega para outra rota
```
---
# 5. `revalidatePath` com páginas dinâmicas
Também é possível utilizar `revalidatePath` com rotas dinâmicas.
Por exemplo:
```
app/movies/[id]/page.tsx
```
Você pode fazer:
```tsx
revalidatePath("/movies/123");
```
Isso invalida a página correspondente ao filme `123`.
Por exemplo:
```
/movies/1
/movies/2
/movies/3
```
Se você alterar o filme 2:
```tsx
revalidatePath("/movies/2");
```
você está indicando que a página daquele filme precisa ser revalidada.
---
# 6. `revalidatePath` vs `revalidateTag`
Existe também:
```tsx
revalidateTag("movies");
```
Uma forma simples de pensar na diferença:
```
revalidatePath
       ↓
"Essa rota precisa ser atualizada"
revalidateTag
       ↓
"Esses dados associados a essa tag precisam ser atualizados"
```
Por exemplo, dados podem ser associados a uma tag:
```tsx
fetch("https://api.example.com/movies", {
    next: {
        tags: ["movies"]
    }
});
```
Depois:
```tsx
revalidateTag("movies");
```
pode invalidar os dados associados àquela tag.
---
# 7. Exemplo com um sistema de filmes
Imagine:
```
/movies
    ↓
Lista de filmes
/movies/10
    ↓
Detalhes do filme 10
/movies/20
    ↓
Detalhes do filme 20
```
Depois de editar o filme `10`:
```tsx
revalidatePath("/movies/10");
revalidatePath("/movies");
```
Assim, você invalida:
```
"/movies/10"
    ↓
Página de detalhes do filme
"/movies"
    ↓
Lista de filmes
```
Isso pode ser útil caso a alteração do filme também afete informações exibidas na lista.
---
# 8. Modelo mental
Pense no `revalidatePath` como uma mensagem para o sistema de cache:
```
"Essa rota possui dados que podem ter mudado.
Não considere a versão cacheada como válida."
```
Fluxo:
```
Alteração no servidor
       ↓
revalidatePath("/movies")
       ↓
Cache invalidado
       ↓
Próxima renderização
       ↓
Dados atualizados
```
---
# 9. Para memorizar

> `**revalidatePath**` **é uma ferramenta do sistema de cache do Next.js usada para indicar que uma determinada rota precisa deixar de utilizar sua versão cacheada e ser atualizada quando for renderizada novamente.**
### Principais diferenças
```
revalidatePath("/movies")
        ↓
Invalida uma rota
revalidateTag("movies")
        ↓
Invalida dados associados a uma tag
redirect("/movies")
        ↓
Redireciona para uma rota
```