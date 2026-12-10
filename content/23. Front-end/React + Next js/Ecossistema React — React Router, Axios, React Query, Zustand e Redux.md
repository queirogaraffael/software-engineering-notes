Como React é principalmente responsável pela construção da interface, ele não resolve sozinho todos os problemas de uma aplicação.
É por isso que existem diversas bibliotecas no ecossistema React, cada uma focada em uma responsabilidade específica.
## Visão geral
```
React
│
├── React Router → navegação/páginas
├── Axios → comunicação com APIs
├── React Query → gerenciamento de dados vindos da API
└── Zustand/Redux → estado global da aplicação
```
Uma forma simples de entender:
|Biblioteca|Responsabilidade|
|---|---|
|**React Router**|Navegação e rotas|
|**Axios**|Comunicação HTTP com APIs|
|**React Query**|Gerenciamento de dados vindos do servidor|
|**Zustand**|Gerenciamento simples de estado global|
|**Redux Toolkit**|Gerenciamento estruturado de estado global|
---
# 1. React Router
O **React Router** cuida da **navegação entre páginas/URLs** em uma aplicação React.
Imagine uma aplicação de cinema:
```
/cinemas
/filmes
/sessoes
/login
/perfil
```
Sem um roteador, você teria que controlar manualmente qual componente aparece para cada URL.
Com React Router:
```jsx
<Routes>
    <Route path="/filmes" element={<Movies />} />
    <Route path="/sessoes" element={<Sessions />} />
    <Route path="/login" element={<Login />} />
</Routes>
```
Então:
```
http://localhost:3000/filmes
        ↓
    Movies.jsx
```
E:
```
http://localhost:3000/login
        ↓
    Login.jsx
```
## Navegação
O React Router também permite navegar entre páginas.
### Usando `Link`
```jsx
<Link to="/filmes">Filmes</Link>
```
### Usando navegação programática
```jsx
const navigate = useNavigate();
navigate("/filmes");
```
## Resumindo

> **React Router = sistema de rotas da aplicação.**
É semelhante, conceitualmente, ao que você faria no backend:
```
GET /movies
GET /sessions
POST /login
```
A diferença é que no frontend ele trabalha principalmente com **URLs e componentes**.
---
# 2. Axios
O **Axios** é uma biblioteca para fazer **requisições HTTP**.
Se seu React precisa conversar com seu backend Spring Boot:
```
React
  │
  │ HTTP
  ↓
Spring Boot
  │
  ↓
PostgreSQL
```
Você pode usar Axios para fazer requisições:
```
GET
POST
PUT
PATCH
DELETE
```
## GET
```jsx
import axios from "axios";
const response = await axios.get("http://localhost:8080/movies");
console.log(response.data);
```
## POST
```jsx
await axios.post("http://localhost:8080/movies", {
    title: "Interstellar",
    genre: "SCI_FI"
});
```
Isso provavelmente será bastante familiar para quem vem do Spring Boot.
No backend:
```java
@GetMapping("/movies")
public List<Movie> findAll() {
    ...
}
```
No React:
```jsx
axios.get("/movies");
```
Um lado faz a requisição HTTP e o outro a recebe.
## Axios e JWT
O Axios também facilita funcionalidades como **interceptors**.
Isso é particularmente interessante quando você estiver trabalhando com JWT.
Por exemplo, você pode configurar o Axios para adicionar automaticamente:
```
Authorization: Bearer <token>
```
às requisições.
## Resumindo

> **Axios = cliente HTTP para conversar com seu backend/API.**
---
# 3. React Query
Aqui começa uma diferença importante.
O **React Query** não é simplesmente "outra biblioteca para fazer HTTP".
Ele é principalmente utilizado para **gerenciar dados que vêm de APIs**.
Imagine:
```
React
   │
   │ GET /movies
   ↓
Spring Boot
   │
   ↓
Movies
```
A API pode retornar:
```json
[
    {
        "id": 1,
        "title": "Interstellar"
    },
    {
        "id": 2,
        "title": "Dune"
    }
]
```
## Fazendo manualmente com `useEffect`
Você poderia controlar tudo manualmente:
```jsx
const [movies, setMovies] = useState([]);
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);
useEffect(() => {
    axios.get("/movies")
        .then(response => setMovies(response.data))
        .catch(error => setError(error))
        .finally(() => setLoading(false));
}, []);
```
Funciona.
Porém, conforme a aplicação cresce, você começa a precisar de:
- Loading
- Error
- Cache
- Refetch
- Invalidação
- Sincronização
- Paginação
- Retry
- Atualização dos dados
É aí que entra o React Query.
## Exemplo
```jsx
const { data, isLoading, error } = useQuery({
    queryKey: ["movies"],
    queryFn: () => axios.get("/movies").then(response => response.data)
});
```
Agora o React Query controla boa parte desse ciclo.
---
# 4. Cache no React Query
Uma característica muito importante do React Query é o **cache**.
Imagine que você acessou:
```
/movies
```
O React Query realizou:
```
GET /movies
```
Depois você vai para:
```
/profile
```
E posteriormente retorna para:
```
/movies
```
Dependendo da configuração, o React Query pode reutilizar os dados armazenados em cache em vez de simplesmente começar tudo do zero.
---
# 5. Mutations
O React Query também trabalha muito bem com operações de alteração de dados.
De forma simplificada:
```
GET    → query
POST   → mutation
PUT    → mutation
DELETE → mutation
```
Por exemplo:
```jsx
const mutation = useMutation({
    mutationFn: movie => axios.post("/movies", movie)
});
```
Depois:
```jsx
mutation.mutate({
    title: "Dune"
});
```
## Resumindo

> **React Query = gerenciamento do estado dos dados vindos do servidor.**
Um conceito importante:
```
Server State
     ↓
React Query
```
---
# 6. Zustand
O **Zustand** resolve outro problema: **estado global da aplicação**.
Imagine que você tenha:
```
Navbar
   │
   ├── usuário logado
   │
Página
   │
   ├── carrinho
   │
   └── filtros
```
Talvez vários componentes precisem acessar o mesmo estado.
Você poderia passar tudo através de `props`:
```
App
 ↓
Page
 ↓
Component
 ↓
Button
```
Mas isso pode ficar complicado.
O Zustand permite criar uma **store global**.
## Exemplo
```jsx
import { create } from "zustand";
const useAuthStore = create((set) => ({
    user: null,
    login: (user) => set({ user }),
    logout: () => set({ user: null })
}));
```
Em qualquer componente:
```jsx
const user = useAuthStore(state => state.user);
```
E:
```jsx
const login = useAuthStore(state => state.login);
```
Você não precisa ficar passando o estado por vários componentes.
## Exemplos de estado global
```
usuário logado
tema dark/light
carrinho
filtros
preferências
estado de UI
```
## Resumindo

> **Zustand = gerenciamento simples de estado global.**
---
# 7. Redux
O **Redux** resolve essencialmente o mesmo tipo de problema do Zustand:
```
Estado global
```
Porém, o Redux possui uma arquitetura mais estruturada.
O conceito tradicional envolve:
```
Component
    ↓
  Action
    ↓
 Reducer
    ↓
  Store
    ↓
  State
```
Por exemplo:
```
Usuário faz login
       ↓
dispatch(login())
       ↓
Reducer
       ↓
Store
       ↓
user = usuário
```
Atualmente, quando Redux é utilizado, normalmente utiliza-se **Redux Toolkit**, que simplifica bastante essa arquitetura.
---
# 8. Zustand vs Redux Toolkit
De forma simplificada:
|Característica|Zustand|Redux Toolkit|
|---|---|---|
|Curva de aprendizado|Menor|Maior|
|Boilerplate|Baixo|Maior|
|Estrutura|Mais simples|Mais estruturada|
|Estado global|Sim|Sim|
|Grandes aplicações|Sim|Sim|
|Ecossistema|Menor|Muito grande|
Para aprender React, **Zustand costuma ser mais fácil de entender primeiro**.
---
# 9. React Query vs Zustand/Redux
Essa é provavelmente a parte que mais confunde quem está começando.
Imagine seu sistema de cinema.
Você tem:
```
Filmes
Sessões
Usuários
Compras
```
Os filmes vêm do backend:
```
Spring Boot
     ↓
GET /movies
     ↓
React
```
Isso é chamado de **Server State**.
O React Query é muito adequado para esse tipo de dado:
```
              Backend
                 │
                 ↓
            React Query
                 │
                 ↓
             Components
```
Já coisas como:
```
usuário atualmente selecionado
modal aberto
tema
filtros
estado de uma sidebar
carrinho
```
podem ser consideradas **Client State**.
Nesse caso, Zustand ou Redux podem fazer sentido:
```
Zustand
   │
   ├── user
   ├── theme
   ├── cart
   └── filters
```
---
# 10. Server State vs Client State
Essa distinção é fundamental.
## Server State
São dados que pertencem ao backend e que o frontend consulta.
Exemplos:
```
Filmes
Sessões
Usuários
Compras
Produtos
Pedidos
```
Fluxo:
```
Backend
   ↓
API
   ↓
React Query
   ↓
Componentes
```
## Client State
São dados relacionados ao estado atual da interface/aplicação no navegador.
Exemplos:
```
Tema
Modal aberto
Filtros
Sidebar aberta
Carrinho
Usuário selecionado
```
Fluxo:
```
Zustand / Redux
        ↓
   Componentes
```
## A ideia principal
Não pense:

> "React Query e Zustand são concorrentes."
Eles podem coexistir.
Por exemplo:
```
                  React
                    │
           ┌────────┴────────┐
           ↓                 ↓
     React Query          Zustand
           │                 │
           ↓                 ↓
     Server State        Client State
           │                 │
           ↓                 ↓
        Filmes             Tema
        Sessões            Usuário
        Compras            Carrinho
```
---
# 11. Onde o Axios entra?
Uma aplicação React relativamente comum poderia ficar assim:
```
                     React
                       │
          ┌────────────┼────────────┐
          ↓            ↓            ↓
    React Router   React Query   Zustand
          │            │            │
          ↓            ↓            ↓
    Rotas/Páginas  Server State  Client State
                       │
                       ↓
                     Axios
                       │
                       ↓
                Spring Boot API
```
Por exemplo, quando você acessa:
```
/movies
```
acontece algo conceitualmente parecido com:
```
React Router
     ↓
MoviesPage
     ↓
React Query
     ↓
Axios
     ↓
GET /movies
     ↓
Spring Boot
     ↓
PostgreSQL
```
E o resultado volta:
```
PostgreSQL
    ↓
Spring Boot
    ↓
Axios
    ↓
React Query
    ↓
MoviesPage
    ↓
Usuário
```
---
# 12. Como as responsabilidades se relacionam?
Uma forma simples de memorizar essas quatro ferramentas:
```
React Router
"Para onde eu vou?"
Axios
"Como eu converso com a API?"
React Query
"Como eu gerencio os dados que vieram da API?"
Zustand / Redux
"Como diferentes componentes compartilham estado da aplicação?"
```
Ou, de forma ainda mais visual:
```
React
│
├── React Router
│      └── Rotas e navegação
│
├── Axios
│      └── Comunicação HTTP
│
├── React Query
│      └── Server State
│
└── Zustand / Redux
       └── Client State
```
---
# 13. Ordem de estudo recomendada
Para alguém vindo de **Java + Spring Boot**, uma sequência possível é:
```
1. React
   ↓
2. React Router
   ↓
3. Axios
   ↓
4. React Query
   ↓
5. Zustand
   ↓
6. Redux Toolkit
```
## Por que essa ordem?
Primeiro, entenda os fundamentos do React.
Depois:
```
React
 ↓
"Como navego entre páginas?"
 ↓
React Router
```
Em seguida:
```
React
 ↓
"Como converso com meu backend?"
 ↓
Axios
```
Depois:
```
Axios
 ↓
"Como gerencio loading, cache,
refetch, mutations e outros
dados vindos da API?"
 ↓
React Query
```
E então:
```
React
 ↓
"Como compartilho estado entre
vários componentes?"
 ↓
Zustand / Redux
```
---
# 14. Resumo final
|Ferramenta|Pergunta que ela responde|
|---|---|
|**React**|Como construo minha interface?|
|**React Router**|Para onde eu vou?|
|**Axios**|Como converso com minha API?|
|**React Query**|Como gerencio os dados vindos da API?|
|**Zustand**|Como compartilho estado global de forma simples?|
|**Redux Toolkit**|Como gerencio estado global com uma arquitetura mais estruturada?|
A ideia central é:
```
                    REACT
                      │
       ┌──────────────┼──────────────┐
       │              │              │
       ↓              ↓              ↓
React Router        Axios       Zustand/Redux
       │              │              │
       ↓              ↓              ↓
   Navegação      HTTP/API      Client State
                      │
                      ↓
                 React Query
                      │
                      ↓
                 Server State
```
## Para memorizar

> **React Router cuida da navegação.**

> **Axios cuida da comunicação HTTP.**

> **React Query cuida dos dados vindos do servidor.**

> **Zustand/Redux cuidam do estado global da aplicação.**
E essas ferramentas **não necessariamente competem entre si**. Uma mesma aplicação pode utilizar todas elas, cada uma resolvendo um problema diferente.
---
## Próximo passo
Não tente aprender todas simultaneamente.
Uma sequência natural é:
```
JavaScript
   ↓
React
   ↓
React Router
   ↓
Axios
   ↓
React Query
   ↓
Zustand
   ↓
Redux Toolkit
```
Primeiro fique confortável com **React + React Router + Axios**. Depois, quando você já tiver experimentado buscar dados de uma API e armazená-los com `useState`/`useEffect`, o problema que o **React Query** resolve ficará muito mais claro.