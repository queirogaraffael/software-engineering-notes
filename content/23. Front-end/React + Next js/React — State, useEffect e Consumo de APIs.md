A sequência:
```
State → useEffect → API
```
é um fluxo muito comum em React quando precisamos **buscar dados de um backend e colocar esses dados na tela**.
A ideia geral é:
```
State
  ↓
useEffect
  ↓
API
  ↓
Resposta
  ↓
State atualizado
  ↓
React renderiza novamente
```
Esse fluxo é especialmente importante para aplicações React que consomem APIs de backends como **Spring Boot**.
---
# 1. State
O **State** é onde o componente guarda informações que podem mudar.
Por exemplo, queremos guardar uma lista de filmes:
```jsx
const [movies, setMovies] = useState([]);
```
Temos três elementos principais:
```
movies
→ valor atual
setMovies
→ função para alterar o valor
[]
→ valor inicial
```
Inicialmente:
```
movies = []
```
---
# 2. O que são `movies` e `setMovies`?
Essa linha:
```jsx
const [movies, setMovies] = useState([]);
```
pode parecer complicada no começo, mas ela envolve uma **desestruturação de array**.
Podemos pensar nela como:
```
movies
→ guarda o valor atual
setMovies
→ altera esse valor
```
## `movies`
`movies` é o **valor atual do state**.
Como começamos com:
```jsx
useState([])
```
o valor inicial de `movies` é um array vazio:
```
movies = []
```
Depois, se buscarmos filmes da API:
```jsx
setMovies([
    { id: 1, title: "Interstellar" },
    { id: 2, title: "Batman" }
]);
```
agora:
```
movies
  ↓
[
  { id: 1, title: "Interstellar" },
  { id: 2, title: "Batman" }
]
```
## `setMovies`
`setMovies` é a **função que o React fornece para atualizar** `**movies**`.
Você não deve fazer:
```jsx
movies = novosFilmes;
```
Em vez disso, utiliza:
```jsx
setMovies(novosFilmes);
```
Por exemplo:
```jsx
const [movies, setMovies] = useState([]);
setMovies([
    { id: 1, title: "Interstellar" },
    { id: 2, title: "Batman" }
]);
```
Quando chamamos `setMovies`, o React atualiza o state e **renderiza o componente novamente**.
---
# 3. De onde vêm `movies` e `setMovies`?
O próprio `useState` retorna dois valores.
Conceitualmente:
```jsx
useState([])
```
retorna:
```
[
    valorAtual,
    funcaoParaAtualizar
]
```
Então:
```jsx
const [movies, setMovies] = useState([]);
```
pode ser visualizado como:
```
useState([])
       ↓
   ┌───────────────┐
   │      []       │ → valor atual
   │  setState     │ → função para atualizar
   └───────────────┘
       ↓       ↓
    movies  setMovies
```
Os nomes `movies` e `setMovies` são escolhidos por nós.
Por exemplo:
```jsx
const [users, setUsers] = useState([]);
```
ou:
```jsx
const [products, setProducts] = useState([]);
```
ou:
```jsx
const [name, setName] = useState("");
```
A convenção é:
```
[estado, funçãoParaAtualizarEstado]
```
Por isso:
```jsx
const [movies, setMovies]
```
significa:

> `movies` é o estado que contém os filmes, e `setMovies` é a função usada para alterar esse estado.
---
# 4. useState é um Hook?
Sim.
`useState` é um **Hook do React**.
Hooks são funções fornecidas pelo React que permitem que componentes funcionais tenham acesso a determinados recursos do React.
Por exemplo:
```jsx
const [movies, setMovies] = useState([]);
```
Aqui estamos utilizando o Hook `useState`.
O objetivo principal do `useState` é:

> **Armazenar e atualizar estado.**
---
# 5. useEffect
O `useEffect` também é um **Hook do React**.
Ele serve para executar **efeitos colaterais relacionados ao componente**.
Um dos usos mais comuns é **fazer uma requisição para uma API**.
A estrutura básica é:
```jsx
useEffect(() => {
    // fazer alguma coisa
}, []);
```
O `[]` significa, simplificando:

> Execute esse efeito quando o componente for montado.
Então podemos fazer:
```jsx
useEffect(() => {
    fetch("http://localhost:8080/movies");
}, []);
```
Quando o componente aparece na tela, o React executa o `useEffect`, que faz a requisição.
---
# 6. useState vs useEffect
Agora podemos diferenciar claramente os dois Hooks:
|Hook|Para que serve|
|---|---|
|`useState`|Armazenar e atualizar estado|
|`useEffect`|Executar efeitos colaterais, como chamadas de API|
Exemplo:
```jsx
const [movies, setMovies] = useState([]);
```
Aqui estamos dizendo:

> "Quero um estado chamado `movies`."
Já:
```jsx
useEffect(() => {
    fetch("/api/movies");
}, []);
```
significa:

> "Quando o componente for montado, execute essa lógica."
---
# 7. API
A **API** é o backend que fornece os dados.
Por exemplo, seu Spring Boot poderia ter:
```
GET /movies
```
E retornar:
```json
[
    {
        "id": 1,
        "title": "Interstellar"
    },
    {
        "id": 2,
        "title": "The Batman"
    }
]
```
No React, você pega essa resposta e coloca no state:
```jsx
useEffect(() => {
    fetch("http://localhost:8080/movies")
        .then(response => response.json())
        .then(data => setMovies(data));
}, []);
```
Agora temos o fluxo completo.
---
# 8. O fluxo State → useEffect → API
Quando o componente começa:
```
Componente inicia
       ↓
movies = []
       ↓
useEffect executa
       ↓
GET /movies
       ↓
Spring Boot responde
       ↓
setMovies(data)
       ↓
movies recebe os filmes
       ↓
React renderiza novamente
```
Esse é um dos fluxos fundamentais para entender como React conversa com um backend.
---
# 9. Exemplo completo
Um componente React pode ficar assim:
```jsx
import { useEffect, useState } from "react";
function Movies() {
    const [movies, setMovies] = useState([]);
    useEffect(() => {
        fetch("http://localhost:8080/movies")
            .then(response => response.json())
            .then(data => setMovies(data));
    }, []);
    return (
        <div>
            <h1>Filmes</h1>
            {movies.map(movie => (
                <p key={movie.id}>{movie.title}</p>
            ))}
        </div>
    );
}
export default Movies;
```
---
# 10. Entendendo o exemplo passo a passo
## Primeiro: o componente é criado
```jsx
function Movies() {
```
O componente começa a ser executado.
## Segundo: o state é criado
```jsx
const [movies, setMovies] = useState([]);
```
Inicialmente:
```
movies = []
```
Ainda não temos nenhum filme.
## Terceiro: o componente é renderizado
Como `movies` está vazio:
```jsx
{movies.map(movie => (
    <p key={movie.id}>{movie.title}</p>
))}
```
não haverá filmes para mostrar.
## Quarto: `useEffect` é executado
```jsx
useEffect(() => {
    fetch("http://localhost:8080/movies")
        .then(response => response.json())
        .then(data => setMovies(data));
}, []);
```
O React faz:
```
GET /movies
```
## Quinto: Spring Boot responde
O backend retorna:
```json
[
    {
        "id": 1,
        "title": "Interstellar"
    },
    {
        "id": 2,
        "title": "The Batman"
    }
]
```
## Sexto: `setMovies` atualiza o state
```jsx
setMovies(data);
```
Agora:
```
movies
  ↓
[
    { id: 1, title: "Interstellar" },
    { id: 2, title: "The Batman" }
]
```
## Sétimo: React renderiza novamente
Agora o `map` possui dados para percorrer:
```jsx
{movies.map(movie => (
    <p key={movie.id}>{movie.title}</p>
))}
```
E a tela passa a mostrar:
```
Filmes
Interstellar
The Batman
```
---
# 11. Fluxo completo
Podemos visualizar tudo assim:
```
             COMPONENTE
                  │
                  ▼
          useState([])
                  │
                  ▼
          movies = []
                  │
                  ▼
             useEffect
                  │
                  ▼
          GET /movies
                  │
                  ▼
          Spring Boot API
                  │
                  ▼
                 JSON
                  │
                  ▼
          setMovies(data)
                  │
                  ▼
          movies atualizado
                  │
                  ▼
        React renderiza novamente
                  │
                  ▼
          Lista de filmes
```
---
# 12. O papel de cada parte
Podemos resumir assim:
|Conceito|Função|
|---|---|
|`useState`|Guarda os dados|
|`useEffect`|Executa efeitos colaterais, como chamadas de API|
|`fetch` / Axios|Faz a requisição|
|API|Fornece os dados|
|`setMovies()`|Atualiza o state|
|React|Renderiza a interface novamente|
---
# 13. O padrão que você vai encontrar frequentemente
É comum encontrar algo parecido com:
```jsx
const [data, setData] = useState([]);
useEffect(() => {
    axios.get("/api/data")
        .then(response => setData(response.data));
}, []);
```
O raciocínio é:

> **Tenho um state para guardar os dados → quando o componente carregar, chamo a API → recebo os dados → atualizo o state → React atualiza a tela.**
---
# 14. Os Hooks envolvidos
Nesse fluxo, temos principalmente dois Hooks:
```
Hooks
├── useState
└── useEffect
```
## `useState`
Responsável por manter o estado:
```jsx
const [movies, setMovies] = useState([]);
```
```
useState
   ↓
dados do componente
```
## `useEffect`
Responsável por executar uma lógica relacionada a um efeito:
```jsx
useEffect(() => {
    fetch("/api/movies");
}, []);
```
```
useEffect
   ↓
efeito externo
   ↓
API
```
---
# 15. Outros Hooks
Existem vários outros Hooks no React:
```
Hooks
├── useState
├── useEffect
├── useContext
├── useRef
├── useMemo
├── useCallback
└── Hooks personalizados
```
Para o momento inicial de estudo de React, uma sequência possível é:
```
useState
   ↓
useEffect
   ↓
useContext
   ↓
useRef
```
O mais importante agora é entender muito bem a relação:
```
useState
   ↓
dados do componente
   ↓
useEffect
   ↓
API
   ↓
setState
   ↓
novo render
```
---
# 16. State → useEffect → API → novo render
Podemos condensar todo o conceito em um único fluxo:
```
                  COMPONENTE
                      │
                      ▼
                  useState
                      │
                      ▼
                movies = []
                      │
                      ▼
                  useEffect
                      │
                      ▼
                GET /movies
                      │
                      ▼
               Spring Boot
                      │
                      ▼
                    JSON
                      │
                      ▼
                setMovies()
                      │
                      ▼
              State atualizado
                      │
                      ▼
            React renderiza novamente
                      │
                      ▼
                Lista na tela
```
A ideia fundamental é:

> **O state guarda os dados. O** `**useEffect**` **pode iniciar a busca desses dados. A API fornece os dados.** `**setMovies**` **atualiza o state. Quando o state muda, o React renderiza novamente e a interface é atualizada.**
---
# 17. Relação com Spring Boot
Para quem já conhece Java e Spring Boot, podemos visualizar:
```
                 FRONTEND
                   React
                     │
                     │ HTTP
                     ▼
                 Spring Boot
                     │
                     ▼
                 PostgreSQL
```
No React:
```
useState
   ↓
guarda os dados
useEffect
   ↓
inicia a lógica da requisição
fetch / Axios
   ↓
faz a requisição HTTP
```
No backend:
```
Controller
   ↓
Service
   ↓
Repository
   ↓
Database
```
A resposta retorna:
```
Database
   ↓
Repository
   ↓
Service
   ↓
Controller
   ↓
JSON
   ↓
React
   ↓
setMovies()
   ↓
State
   ↓
Interface
```
Essa comparação ajuda a conectar o conhecimento que você já possui de Spring Boot com o funcionamento do React.
---
# 18. Para memorizar
Se você estiver começando agora, tente guardar estas três ideias:
### `useState`

> **"Onde vou guardar os dados?"**
```jsx
const [movies, setMovies] = useState([]);
```
### `useEffect`

> **"Quando vou executar essa lógica?"**
```jsx
useEffect(() => {
    ...
}, []);
```
### API

> **"De onde vêm os dados?"**
```
GET /movies
```
E o fluxo:
```
useState
   ↓
useEffect
   ↓
API
   ↓
setMovies
   ↓
novo render
```
Esse é um dos fundamentos mais importantes para entender como uma aplicação React consome um backend.