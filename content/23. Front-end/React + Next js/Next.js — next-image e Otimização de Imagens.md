## 1. O que é `next/image`?
O `next/image` é o componente de imagens do Next.js.
Ele substitui, na maioria dos casos, o `<img>` tradicional do HTML e adiciona otimizações automáticas relacionadas a:
- Carregamento
- Tamanho
- Formato
- Redimensionamento
- Lazy loading
- Estabilidade visual
Uso básico:
```tsx
import Image from "next/image";
export default function Page() {
    return (
        <Image
            src="/movie.jpg"
            width={500}
            height={750}
            alt="Poster do filme"
        />
    );
}
```
A ideia principal é:
```
Imagem original
      ↓
  next/image
      ↓
┌──────────────────────┐
│ otimização           │
│ redimensionamento    │
│ formatos modernos    │
│ lazy loading         │
│ estabilidade visual  │
└──────────────────────┘
      ↓
Imagem adequada
      ↓
Navegador
```
---
# 2. Por que usar `next/image` em vez de `<img>`?
Você poderia utilizar o HTML tradicional:
```tsx
<img
    src="/movie.jpg"
    width="500"
    height="750"
    alt="Poster do filme"
/>
```
Porém, o `next/image` consegue realizar várias otimizações automaticamente.
Imagine uma imagem de **5 MB** com uma resolução muito grande.
Em vez de simplesmente enviar a imagem original, o Next.js pode entregar uma versão mais adequada ao dispositivo do usuário.
Também pode gerar diferentes tamanhos e utilizar formatos modernos quando apropriado.
A ideia é:
```
Imagem muito grande
        ↓
    next/image
        ↓
Imagem otimizada
        ↓
Dispositivo do usuário
```
---
# 3. `width` e `height`
O uso mais básico é:
```tsx
<Image
    src="/movie.jpg"
    width={500}
    height={750}
    alt="Poster do filme"
/>
```
Nesse exemplo:
```
width  = 500px
height = 750px
```
Essas informações também ajudam o Next.js a preservar o espaço que a imagem ocupará antes de terminar de carregar.
Isso reduz mudanças inesperadas no layout.
### Sem dimensões conhecidas
Antes da imagem carregar:
```
Título
Botão
Texto
```
Depois:
```
Imagem
Imagem
Imagem
Título
Botão
Texto
```
O conteúdo pode "pular" porque o navegador inicialmente não sabia quanto espaço reservar para a imagem.
Com `width` e `height`, o navegador consegue conhecer a proporção antecipadamente.
---
# 4. Imagens dentro de `public`
Uma situação muito comum no Next.js é armazenar imagens locais dentro de `public`.
Estrutura:
```
my-app/
├── app/
│   └── page.tsx
├── public/
│   ├── movie.jpg
│   └── logo.png
└── package.json
```
Você pode utilizar:
```tsx
import Image from "next/image";
export default function Page() {
    return (
        <Image
            src="/movie.jpg"
            width={500}
            height={750}
            alt="Poster do filme"
        />
    );
}
```
O:
```tsx
src="/movie.jpg"
```
corresponde a:
```
public/movie.jpg
```
Não é necessário escrever:
```tsx
src="/public/movie.jpg"
```
O correto é:
```tsx
src="/movie.jpg"
```
---
# 5. Importar a imagem diretamente
Outra possibilidade é importar uma imagem local:
```tsx
import Image from "next/image";
import movie from "@/public/movie.jpg";
export default function Page() {
    return (
        <Image
            src={movie}
            alt="Poster do filme"
        />
    );
}
```
Nesse caso, o Next.js consegue obter informações da imagem estaticamente.
Por isso, algumas propriedades que normalmente seriam necessárias podem ser determinadas automaticamente.
---
# 6. Imagens externas
Esse é um ponto especialmente importante quando a aplicação consome imagens de uma API externa.
Imagine que uma API de filmes retorne:
```json
{
    "title": "Interstellar",
    "poster": "https://image.tmdb.org/t/p/w500/abc123.jpg"
}
```
Você poderia querer fazer:
```tsx
<Image
    src={movie.poster}
    width={500}
    height={750}
    alt={movie.title}
/>
```
Porém, o Next.js não permite qualquer domínio externo automaticamente.
É necessário configurar o domínio utilizando `remotePatterns`.
Exemplo:
```tsx
const nextConfig = {
    images: {
        remotePatterns: [
            {
                protocol: "https",
                hostname: "image.tmdb.org",
            },
        ],
    },
};
export default nextConfig;
```
Isso é especialmente relevante para uma aplicação como o **CineReserve**, caso as imagens dos filmes sejam obtidas de uma API externa.
---
# 7. `fill`
O `fill` é um dos recursos importantes do `next/image`.
Imagine um card:
```
┌────────────────────┐
│                    │
│      POSTER        │
│                    │
│                    │
└────────────────────┘
```
Você pode fazer:
```tsx
<div className="relative h-[400px] w-[250px]">
    <Image
        src="/movie.jpg"
        alt="Poster"
        fill
        className="object-cover"
    />
</div>
```
O:
```tsx
fill
```
faz a imagem preencher o elemento pai.
O elemento pai precisa ter uma dimensão definida e, normalmente, uma posição relativa:
```tsx
<div className="relative h-[400px] w-[250px]">
```
A imagem então ocupa essa área.
### Visualmente
```
┌────────────────────┐
│                    │
│      IMAGEM        │
│                    │
│                    │
└────────────────────┘
```
---
# 8. `object-fit`
Ao utilizar `fill`, é comum utilizar:
```tsx
className="object-cover"
```
Por exemplo:
```tsx
<div className="relative h-[400px] w-[250px]">
    <Image
        src="/movie.jpg"
        alt="Poster"
        fill
        className="object-cover"
    />
</div>
```
## `object-cover`
Significa aproximadamente:

> Preencha todo o espaço, mesmo que seja necessário cortar uma parte da imagem.
Visualmente:
```
┌──────────────┐
│██████████████│
│██████████████│
│██████████████│
└──────────────┘
```
Pode cortar partes da imagem.
---
## `object-contain`
Já:
```tsx
object-contain
```
tenta manter a imagem inteira dentro do espaço.
Visualmente:
```
┌──────────────┐
│    ██████    │
│    ██████    │
│    ██████    │
└──────────────┘
```
A imagem inteira é preservada.
### Para pôsteres
Para pôsteres de filmes, `object-cover` pode ser interessante dependendo do design.
---
# 9. `sizes`
A propriedade `sizes` é importante quando trabalhamos com imagens responsivas.
Exemplo:
```tsx
<Image
    src="/movie.jpg"
    alt="Poster"
    fill
    sizes="(max-width: 768px) 100vw, 33vw"
/>
```
Isso informa ao navegador algo parecido com:
```
Se tela <= 768px:
    imagem ocupa aproximadamente 100% da largura
Caso contrário:
    imagem ocupa aproximadamente 33% da largura
```
Isso permite que o navegador escolha um tamanho adequado da imagem.
O `next/image` pode gerar diferentes variantes para diferentes tamanhos de tela/DPR, enquanto `sizes` ajuda o navegador a escolher corretamente quando a imagem é responsiva.
---
# 10. Lazy Loading
Outra vantagem importante é o **carregamento tardio**.
Imagine uma página com muitos filmes:
```
Filme 1
Filme 2
Filme 3
Filme 4
Filme 5
Filme 6
...
Filme 100
```
Não é necessário baixar todas as 100 imagens imediatamente.
Conceitualmente:
```
Página aberta
┌─────────────┐
│ Filme 1     │ ← carrega
│ Filme 2     │ ← carrega
│ Filme 3     │ ← carrega
└─────────────┘
Filme 50
Filme 51
Filme 52
     ↓
ainda não precisam ser carregados
```
Quando o usuário se aproxima das imagens, elas podem ser carregadas.
Isso é chamado de **lazy loading**.
---
# 11. `priority` e carregamento prioritário
Para imagens importantes, como uma imagem principal da página, pode ser interessante utilizar carregamento prioritário.
Exemplo:
```tsx
<Image
    src="/hero.jpg"
    alt="Filme em destaque"
    width={1200}
    height={600}
    fetchPriority="high"
/>
```
A ideia é:
```
Imagem principal
      ↓
carregar cedo

Imagens secundárias
      ↓
podem esperar
```
Não é uma boa ideia transformar todas as imagens da página em imagens prioritárias.

> O uso de `priority` ou `fetchPriority` deve seguir a versão do Next.js utilizada no projeto.
---
# 12. `placeholder="blur"`
Esse recurso melhora a experiência visual durante o carregamento.
Exemplo:
```tsx
<Image
    src={movie}
    alt="Poster"
    placeholder="blur"
/>
```
Enquanto a imagem verdadeira está carregando, o usuário pode visualizar uma versão borrada.
Conceitualmente:
```
Carregando:
┌──────────────┐
│ ░░▒▒▓▓▒▒░░  │
│ ▒▒▓▓▓▓▒▒░░  │
│ ░░▒▒▓▓▒▒░░  │
└──────────────┘
        ↓
Carregou:
┌──────────────┐
│              │
│    POSTER    │
│              │
└──────────────┘
```
Isso melhora a percepção de carregamento.
---
# 13. `alt`
O `alt` é obrigatório no uso do `Image`.
Exemplo:
```tsx
<Image
    src="/movie.jpg"
    width={500}
    height={750}
    alt="Poster do filme Interstellar"
/>
```
Ele é importante principalmente para:
- Acessibilidade
- Fornecer contexto sobre a imagem
- Mecanismos de busca
Se a imagem for puramente decorativa:
```tsx
alt=""
```
pode ser apropriado.
---
# 14. Exemplo completo para uma aplicação de filmes
Imagine que sua API retorna:
```tsx
const movie = {
    title: "Interstellar",
    poster: "https://image.tmdb.org/t/p/w500/abc.jpg"
};
```
Você poderia ter:
```tsx
<div className="relative h-[450px] w-[300px]">
    <Image
        src={movie.poster}
        alt={`Poster do filme ${movie.title}`}
        fill
        sizes="(max-width: 768px) 100vw, 300px"
        className="object-cover"
    />
</div>
```
Aqui temos várias coisas acontecendo:
```
Image
 │
 ├── src
 │     └── URL da API
 │
 ├── alt
 │     └── acessibilidade
 │
 ├── fill
 │     └── ocupa o container
 │
 ├── sizes
 │     └── informa o tamanho esperado
 │
 └── object-cover
       └── cobre o container
```
Esse é um padrão bastante comum para **cards de filmes**.
---
# 15. `<img>` vs `next/image`
Uma forma simples de comparar:
|`<img>`|`next/image`|
|---|---|
|HTML padrão|Componente do Next.js|
|Imagem original normalmente|Otimização automática|
|Você gerencia tamanhos|Next.js pode gerar tamanhos adequados|
|Lazy loading manual/opcional|Suporte integrado|
|Não exige configuração de domínio|URLs externas precisam de configuração|
|Mais simples|Mais recursos|
|Bom para casos simples|Recomendado para imagens da aplicação|
O objetivo do `next/image` não é simplesmente **mostrar uma imagem**.
É:

> **Mostrar a imagem de maneira otimizada para a aplicação.**
---
# 16. Modelo mental
Pense no:
```tsx
<img />
```
como:

> "Navegador, mostre essa imagem."
Enquanto:
```tsx
<Image />
```
é mais próximo de:

> "Next.js, gerencie essa imagem da forma mais adequada para a aplicação."
---
# 17. Conceitos principais para dominar
```
next/image
   │
   ├── src
   ├── width / height
   ├── alt
   ├── fill
   ├── sizes
   ├── object-cover / object-contain
   ├── remotePatterns
   ├── lazy loading
   └── placeholder="blur"
```
Esses conceitos cobrem grande parte do uso cotidiano do `next/image`.
---
# Para memorizar
### `src`
Define **qual imagem** será exibida.
### `width` / `height`
Definem as dimensões e ajudam na **estabilidade do layout**.
### `fill`
Faz a imagem **preencher o elemento pai**.
### `object-cover`
Preenche o espaço, podendo **cortar partes da imagem**.
### `object-contain`
Mantém a **imagem inteira** dentro do espaço.
### `sizes`
Ajuda o navegador a escolher o **tamanho adequado da imagem em layouts responsivos**.
### `remotePatterns`
Permite configurar **imagens vindas de domínios externos**.
### Lazy loading
Permite que imagens que ainda não são necessárias sejam **carregadas posteriormente**.
### `fetchPriority="high"`
Pode ser utilizado para dar prioridade ao carregamento de imagens importantes.
### `placeholder="blur"`
Exibe um **placeholder borrado** enquanto a imagem é carregada.
### `alt`
Fornece uma descrição da imagem, sendo importante para **acessibilidade**.
---
## Resumo final
```
              next/image
                   │
       ┌───────────┼───────────┐
       │           │           │
     src       width/height   alt
       │           │           │
       │           │           └── acessibilidade
       │           └────────────── estabilidade
       │
       ├── imagem local
       │
       └── imagem externa
              │
              └── remotePatterns
       fill + sizes + object-fit
                   │
                   ↓
           imagens responsivas
       lazy loading + prioridade
                   │
                   ↓
           melhor carregamento
       placeholder="blur"
                   │
                   ↓
        melhor percepção visual
```