## 1. O que é `[...slug]`?
No **Next.js App Router**, uma pasta como:
```
app/docs/[...slug]/page.tsx
```
representa uma **rota dinâmica catch-all**.
O `[...slug]` significa:

> **Capture vários níveis de URL depois de** `**/docs/**`**.**
Diferentemente de uma rota dinâmica simples como:
```
app/docs/[slug]/page.tsx
```
que captura apenas **um segmento**, o:
```
app/docs/[...slug]/page.tsx
```
pode capturar **vários segmentos**.
---
# 2. Exemplo de URLs
Com:
```
app/docs/[...slug]/page.tsx
```
podemos atender URLs como:
```
/docs/introducao
/docs/introducao/react
/docs/introducao/react/hooks
```
Todos esses caminhos podem ser atendidos pelo mesmo:
```
page.tsx
```
Visualmente:
```
app/
└── docs/
    └── [...slug]/
        └── page.tsx
```
---
# 3. O que significa `...`?
A parte:
```
[...slug]
```
pode ser dividida em:
```
[ ... slug ]
  │    │
  │    └── nome do parâmetro
  │
  └─────── indica múltiplos segmentos
```
Portanto:
```
[slug]
```
significa:

> Capture um segmento.
Enquanto:
```
[...slug]
```
significa:

> Capture vários segmentos.
---
# 4. O `slug` é um array
Uma característica importante do catch-all route é que o parâmetro `slug` será um **array**.
Por exemplo:
### URL
```
/docs/introducao
```
Resultado:
```
slug = ["introducao"]
```
---
### URL
```
/docs/introducao/react
```
Resultado:
```
slug = ["introducao", "react"]
```
---
### URL
```
/docs/introducao/react/hooks
```
Resultado:
```
slug = ["introducao", "react", "hooks"]
```
Podemos visualizar:
```
/docs/introducao
        ↓
["introducao"]

/docs/introducao/react
        ↓
["introducao", "react"]

/docs/introducao/react/hooks
        ↓
["introducao", "react", "hooks"]
```
---
# 5. Por que isso é útil?
O catch-all route é útil quando a profundidade da URL pode variar.
Por exemplo, uma documentação pode possuir:
```
/docs/introducao
/docs/react
/docs/react/components
/docs/react/components/hooks
/docs/react/components/hooks/useState
```
Seria necessário criar uma página diferente para cada nível?
Não necessariamente.
Podemos utilizar:
```
app/docs/[...slug]/page.tsx
```
E deixar o `slug` representar o caminho solicitado.
---
# 6. Exemplo com documentação
Imagine uma estrutura de documentação:
```
/docs
    ├── introducao
    ├── react
    │   ├── components
    │   └── hooks
    │       └── useState
    └── nextjs
        ├── app-router
        └── server-components
```
As URLs poderiam ser:
```
/docs/introducao
/docs/react
/docs/react/components
/docs/react/hooks
/docs/react/hooks/useState
/docs/nextjs
/docs/nextjs/app-router
/docs/nextjs/server-components
```
Uma única rota:
```
app/docs/[...slug]/page.tsx
```
pode representar esses diferentes níveis de profundidade.
---
# 7. Comparação com `[id]`
É importante diferenciar uma rota dinâmica simples de uma catch-all route.
## Dynamic Route simples
```
app/movies/[id]/page.tsx
```
Exemplo:
```
/movies/10
```
Temos:
```
id = "10"
```
Ela captura **um segmento**.
---
## Catch-all Route
```
app/docs/[...slug]/page.tsx
```
Exemplo:
```
/docs/react/hooks/useState
```
Temos:
```
slug = ["react", "hooks", "useState"]
```
Ela captura **vários segmentos**.
---
# 8. Visualizando a diferença
```
[ id ]
/movies/10
        ↓
      "10"
```
Apenas um segmento.
Enquanto:
```
[...slug]
/docs/react/hooks/useState
        ↓
["react", "hooks", "useState"]
```
Vários segmentos.
---
# 9. Estrutura da rota
A estrutura:
```
app/docs/[...slug]/page.tsx
```
pode ser entendida assim:
```
app/
 │
 └── docs/
      │
      └── [...slug]/
            │
            └── page.tsx
```
Onde:
- `app/` → raiz do App Router
- `docs/` → segmento fixo da URL
- `[...slug]/` → segmento dinâmico catch-all
- `page.tsx` → página renderizada
Assim:
```
/docs/react/hooks
```
é interpretado como:
```
/docs/
     └── react
          └── hooks
```
E o:
```
slug
```
recebe:
```
["react", "hooks"]
```
---
# 10. Exemplos de mapeamento
|URL|`slug`|
|---|---|
|`/docs/introducao`|`["introducao"]`|
|`/docs/react`|`["react"]`|
|`/docs/react/hooks`|`["react", "hooks"]`|
|`/docs/react/hooks/useState`|`["react", "hooks", "useState"]`|
|`/docs/nextjs/app-router`|`["nextjs", "app-router"]`|
---
# 11. Principais casos de uso
O `[...slug]` é especialmente útil para estruturas que possuem **profundidade variável**.
### Documentação
```
/docs/react/hooks/useState
```
### Categorias hierárquicas
```
/categoria/tecnologia/programacao/javascript
```
### Sistemas de arquivos
```
/files/documentos/projetos/nextjs/README
```
### Páginas com profundidade variável
```
/content/a
/content/a/b
/content/a/b/c
```
Em todos esses casos, a quantidade de segmentos pode variar.
---
# Para memorizar
## `[slug]`
```
[slug]
  ↓
1 segmento
```
Exemplo:
```
/movies/10
```
Resultado:
```
id = "10"
```
---
## `[...slug]`
```
[...slug]
    ↓
vários segmentos
```
Exemplo:
```
/docs/react/hooks/useState
```
Resultado:
```
slug = ["react", "hooks", "useState"]
```
---
## Frase-chave

> `**[...slug]**` **= "capture qualquer quantidade de segmentos depois de** `**/docs/**`**".**
Visualmente:
```
/docs/[...slug]/page.tsx
/docs/introducao
        ↓
["introducao"]
/docs/introducao/react
        ↓
["introducao", "react"]
/docs/introducao/react/hooks
        ↓
["introducao", "react", "hooks"]
```
**Resumo mental:**
```
[slug]       → um segmento
[...slug]    → vários segmentos
slug         → string no primeiro caso
slug         → array no catch-all
```