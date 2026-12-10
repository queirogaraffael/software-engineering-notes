React é uma biblioteca JavaScript utilizada para construir interfaces de usuário.
Para aprender React de forma consistente, é importante primeiro ter uma boa base de **JavaScript** e depois entender como os principais conceitos do React se conectam.
A visão geral é:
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
```
---
# 1. JavaScript
React é construído sobre JavaScript.
Por isso, antes de aprofundar em React, é importante estar confortável com conceitos como:
```jsx
const name = "Raffael";
const numbers = [1, 2, 3];
const doubled = numbers.map(n => n * 2);
```
## Principais conceitos
- `const` e `let`
- Funções
- Arrow functions
- Objetos
- Arrays
- `map`
- `filter`
- `find`
- `reduce`
- Destructuring
- Spread operator
- Módulos `import/export`
- Promises
- `async/await`
- Manipulação de objetos e arrays
React utiliza muitos desses recursos.
Por exemplo:
```jsx
const user = {
    name: "Raffael",
    age: 27
};
const { name, age } = user;
```
Por isso:

> **React não substitui JavaScript. React utiliza JavaScript para construir interfaces.**
---
# 2. Components
Esse é um dos conceitos mais importantes do React.
Um **componente é uma parte reutilizável da interface**.
Imagine uma aplicação de cinema:
```
App
├── Header
├── Sidebar
├── MovieList
│   ├── MovieCard
│   ├── MovieCard
│   └── MovieCard
└── Footer
```
Cada uma dessas partes pode ser um componente.
Por exemplo:
```jsx
function Welcome() {
    return <h1>Olá, Raffael!</h1>;
}
```
Depois podemos utilizar o componente:
```jsx
function App() {
    return (
        <div>
            <Welcome />
        </div>
    );
}
```
A grande ideia é:

> **Quebrar uma interface grande em pequenas partes reutilizáveis.**
Isso é parecido, conceitualmente, com dividir um backend Java em classes com responsabilidades diferentes.
---
# 3. JSX
**JSX** é uma sintaxe que permite escrever algo parecido com HTML dentro do JavaScript.
Por exemplo:
```jsx
function Welcome() {
    return <h1>Olá!</h1>;
}
```
Isso parece HTML, mas está dentro de JavaScript.
Também podemos colocar JavaScript dentro do JSX:
```jsx
function Welcome() {
    const name = "Raffael";
    return <h1>Olá, {name}!</h1>;
}
```
As `{}` permitem inserir expressões JavaScript.
Outro exemplo:
```jsx
const age = 27;
return (
    <div>
        <h1>Raffael</h1>
        <p>Idade: {age}</p>
    </div>
);
```
Uma forma simples de memorizar:
```
JSX
 ↓
JavaScript + sintaxe semelhante a HTML
```
---
# 4. Props
**Props** são dados que um componente recebe de outro componente.
Por exemplo:
```jsx
function User({ name }) {
    return <h1>Olá, {name}</h1>;
}
```
Podemos utilizar:
```jsx
<User name="Raffael" />
```
O fluxo fica:
```
App
 ↓
User
 ↓
name = "Raffael"
```
É parecido, conceitualmente, com passar parâmetros para um método Java:
```java
showUser("Raffael");
```
No React:
```jsx
<User name="Raffael" />
```
## Exemplo com múltiplas props
```jsx
<MovieCard
    title="Interstellar"
    year={2014}
/>
```
O componente recebe:
```jsx
function MovieCard({ title, year }) {
    return (
        <div>
            <h2>{title}</h2>
            <p>{year}</p>
        </div>
    );
}
```
Portanto:
```
Props
 ↓
Dados enviados para um componente
```
---
# 5. State
Aqui começa uma das partes mais importantes do React.
**State representa dados que podem mudar durante a vida de um componente.**
Por exemplo:
```jsx
const [count, setCount] = useState(0);
```
Temos:
```
count
→ valor atual
setCount
→ função para alterar o valor
0
→ valor inicial
```
Quando fazemos:
```jsx
setCount(count + 1);
```
o React atualiza o componente.
## Exemplo
```jsx
function Counter() {
    const [count, setCount] = useState(0);
    return (
        <button onClick={() => setCount(count + 1)}>
            {count}
        </button>
    );
}
```
O fluxo fundamental é:
```
State muda
   ↓
React percebe
   ↓
Componente é renderizado novamente
   ↓
Interface atualizada
```
Essa relação entre **State → renderização → interface** é fundamental para entender React.
---
# 6. Events
Events são eventos que acontecem na interface.
Por exemplo:
```jsx
<button onClick={handleClick}>
    Clique
</button>
```
Alguns eventos comuns:
```
onClick
onChange
onSubmit
onMouseEnter
onKeyDown
```
Exemplo:
```jsx
function Button() {
    function handleClick() {
        console.log("Clicou!");
    }
    return (
        <button onClick={handleClick}>
            Clique
        </button>
    );
}
```
O conceito é semelhante a reagir a eventos em outras aplicações frontend:
```
Usuário realiza ação
        ↓
Evento dispara
        ↓
Função é executada
        ↓
Estado/interface pode mudar
```
---
# 7. Hooks
Hooks são funções especiais do React que permitem utilizar recursos do React dentro dos componentes.
Alguns Hooks importantes:
```
useState
useEffect
useContext
useRef
useMemo
useCallback
```
No começo, os dois mais importantes são:
```
useState
useEffect
```
Por exemplo:
```jsx
const [name, setName] = useState("");
```
Aqui estamos utilizando um Hook.
## Regra importante
Hooks normalmente devem ser chamados no **nível superior do componente**, e não dentro de:
- `if`
- `for`
- funções condicionais
---
# 8. useEffect
`useEffect` é utilizado para executar **efeitos colaterais relacionados ao componente**.
Um exemplo muito comum é buscar dados de uma API:
```jsx
useEffect(() => {
    fetch("/api/movies")
        .then(response => response.json())
        .then(data => setMovies(data));
}, []);
```
O fluxo pode ser entendido assim:
```
Componente aparece
       ↓
useEffect executa
       ↓
API é chamada
       ↓
Dados chegam
       ↓
setMovies(...)
       ↓
Tela atualiza
```
O `[]` significa, simplificando, que esse efeito será executado quando o componente for montado.
Também podemos observar mudanças em um estado específico:
```jsx
useEffect(() => {
    console.log("Nome mudou");
}, [name]);
```
Nesse caso, o efeito reage às mudanças de `name`.
---
# 9. Context
Context resolve um problema chamado **prop drilling**.
Imagine:
```
App
 ↓
Dashboard
 ↓
Header
 ↓
UserMenu
 ↓
User
```
Você pode acabar precisando passar o usuário por todos esses componentes:
```
App
 ↓ user
Dashboard
 ↓ user
Header
 ↓ user
UserMenu
 ↓ user
User
```
Isso pode ficar inconveniente.
O Context permite disponibilizar determinados dados para vários componentes sem precisar passar props manualmente por cada nível.
## Exemplos de uso
```
Usuário autenticado
Tema
Idioma
Configurações globais
```
Por exemplo:
```jsx
const UserContext = createContext();
```
Depois, os componentes podem acessar o contexto.
## Importante
**Context não é automaticamente uma solução para todo estado global.**
Em aplicações maiores, ferramentas como **Zustand** ou **Redux** podem ser mais adequadas dependendo do caso.
---
# 10. Forms
Forms são os formulários da aplicação.
Exemplos:
```
Login
Cadastro
Busca
Cadastro de filme
Checkout
```
Por exemplo:
```jsx
function Login() {
    const [email, setEmail] = useState("");
    return (
        <input
            value={email}
            onChange={e => setEmail(e.target.value)}
        />
    );
}
```
Aqui temos uma relação importante:
```
input
 ↓
onChange
 ↓
setEmail()
 ↓
state
 ↓
input atualizado
```
Esse conceito é chamado de **controlled component**.
Você utilizará bastante esse padrão em aplicações reais.
---
# 11. React Router
React sozinho não é responsável por criar páginas/rotas completas.
O **React Router** permite criar navegação como:
```
/
├── /login
├── /movies
├── /movies/10
├── /profile
└── /checkout
```
Por exemplo:
```jsx
<Route path="/movies" element={<Movies />} />
<Route path="/login" element={<Login />} />
```
O fluxo é:
```
URL
 ↓
React Router
 ↓
Componente correspondente
```
Isso permite construir uma aplicação SPA com diferentes telas.
---
# 12. HTTP / APIs
Essa parte é especialmente interessante para quem possui conhecimento em **Java/Spring Boot**.
Seu backend pode ser:
```
Spring Boot
    ↓
REST API
    ↓
JSON
```
E o React pode consumir essa API:
```
React
   ↓
HTTP
   ↓
Spring Boot
   ↓
PostgreSQL
```
Por exemplo, o backend pode disponibilizar:
```
GET /movies
```
Retornando:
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
O React recebe esses dados e os coloca na interface.
## Usando `fetch`
```jsx
const response = await fetch("/api/movies");
const movies = await response.json();
```
## Usando Axios
```jsx
const response = await axios.get("/api/movies");
```
Depois podemos colocar os dados no state:
```jsx
const [movies, setMovies] = useState([]);
```
---
# 13. Como State, useEffect e API se conectam
Essa é uma das relações mais importantes para entender no começo do React.
Imagine que queremos buscar filmes da API.
```
                    React
                      │
                      ↓
                   Component
                      │
                      ↓
                  useEffect
                      │
                      ↓
                  HTTP/API
                      │
                      ↓
                Spring Boot
                      │
                      ↓
                  PostgreSQL
                      │
                      ↓
                    JSON
                      │
                      ↓
                  setMovies()
                      │
                      ↓
                    State
                      │
                      ↓
                Renderização
                      │
                      ↓
                  Interface
```
Ou, de forma resumida:
```
State
  ↓
useEffect
  ↓
API
  ↓
setState
  ↓
Renderização
```
Esse fluxo é fundamental para entender como um frontend React conversa com um backend Spring Boot.
---
# 14. Como todos os conceitos se conectam
Um projeto React real começa a juntar todos esses conceitos:
```
                         React
                           │
                 ┌─────────┴─────────┐
                 │                   │
            Components             JSX
                 │
          ┌──────┴──────┐
          │             │
        Props          State
                        │
                   ┌────┴────┐
                   │         │
                Events    useEffect
                              │
                              ↓
                             API
                              │
                         Axios/Fetch
                              │
                              ↓
                       Spring Boot API
```
E o Router entra na navegação:
```
Browser
   │
   ├── /login ──────→ Login
   │
   ├── /movies ─────→ Movies
   │
   ├── /movies/1 ───→ MovieDetails
   │
   └── /profile ────→ Profile
```
---
# 15. Ordem de estudo recomendada
Como você está começando React, uma sequência possível é:
```
1. JavaScript moderno
       ↓
2. Components
       ↓
3. JSX
       ↓
4. Props
       ↓
5. State / useState
       ↓
6. Events
       ↓
7. Listas e Conditional Rendering
       ↓
8. Hooks
       ↓
9. useEffect
       ↓
10. Forms
       ↓
11. HTTP / APIs
       ↓
12. React Router
       ↓
13. Context
       ↓
14. React Query
       ↓
15. Zustand / Redux
```
Essa ordem permite que os conceitos sejam construídos progressivamente.
Por exemplo:
```
Components
    ↓
Props
    ↓
State
    ↓
Events
    ↓
useEffect
    ↓
API
```
Isso forma uma base sólida antes de partir para bibliotecas adicionais.
---
# 16. Comparando React com o que você já conhece de Spring Boot
Como você já conhece Java/Spring Boot, podemos criar um mapa mental.
|Spring Boot|React|
|---|---|
|Controller|Component|
|DTO|Object/State|
|Service|Lógica do frontend|
|REST API|Axios/Fetch|
|Endpoint|HTTP request|
|JSON|State|
|Database|API|
Visualmente:
```
Spring Boot                         React
Controller       ←→              Component
DTO              ←→              Object/State
Service          ←→              Lógica do frontend
REST API         ←→              Axios/Fetch
Endpoint         ←→              HTTP request
JSON             ←→              State
Database         ←→              API
```
Essa comparação **não é uma equivalência arquitetural exata**.
Ela serve apenas como uma forma de criar um mapa mental entre conceitos que você já conhece no backend e os conceitos que está aprendendo no frontend.
---
# 17. Resumo dos principais conceitos
|Conceito|O que faz|
|---|---|
|**JavaScript**|Base sobre a qual React é construído|
|**Components**|Divide a interface em partes reutilizáveis|
|**JSX**|Permite descrever a UI usando uma sintaxe semelhante a HTML|
|**Props**|Passa dados entre componentes|
|**State**|Armazena dados que podem mudar|
|**Events**|Permite reagir às ações do usuário|
|**Hooks**|Permitem utilizar recursos do React nos componentes|
|**useEffect**|Executa efeitos colaterais|
|**Context**|Compartilha dados entre componentes sem prop drilling|
|**Forms**|Gerencia entradas e formulários|
|**React Router**|Gerencia rotas e navegação|
|**HTTP/API**|Permite comunicação com o backend|
---
# 18. O mapa mental para memorizar
```
JavaScript
    ↓
React
    │
    ├── Components
    │      └── partes reutilizáveis da UI
    │
    ├── JSX
    │      └── UI dentro do JavaScript
    │
    ├── Props
    │      └── dados entre componentes
    │
    ├── State
    │      └── dados que mudam
    │
    ├── Events
    │      └── ações do usuário
    │
    ├── Hooks
    │      ├── useState
    │      ├── useEffect
    │      └── useContext
    │
    ├── Forms
    │      └── entrada de dados
    │
    ├── React Router
    │      └── navegação
    │
    └── HTTP/API
           └── comunicação com o backend
```
## A relação mais importante para o começo
Se você quiser guardar apenas uma sequência inicialmente, concentre-se nesta:
```
Component
   ↓
Props
   ↓
State
   ↓
Events
   ↓
useEffect
   ↓
API
   ↓
State atualizado
   ↓
Interface atualizada
```
Esse fluxo conecta grande parte dos fundamentos que você precisa dominar para começar a construir aplicações React reais.