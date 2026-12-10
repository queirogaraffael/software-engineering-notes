## 1. O que significa `<Produtos />`?
Imagine que temos este import:
```
import { Produtos } from "./pages/Produtos/Produtos";
```
E depois encontramos:
```
<Route
    path="/produtos"
    element={<Produtos />}
/>
```
O:
```
<Produtos />
```
é exatamente o componente `Produtos` que foi importado anteriormente.
No React, quando queremos utilizar um componente, não escrevemos:
```
Produtos()
```
Em vez disso, utilizamos a sintaxe de componente:
```
<Produtos />
```
Quando o React Router encontra:
```
element={<Produtos />}
```
ele entende que, quando essa rota for acessada, deve renderizar o componente `Produtos`.
### Visualmente
```
import { Produtos } ...
          │
          ▼
     Produtos
          │
          ▼
<Route element={<Produtos />} />
          │
          ▼
   Componente renderizado
```
Portanto:
```
element={<Produtos />}
```
significa, conceitualmente:

> "Quando essa rota estiver ativa, renderize o componente `Produtos`."
---
# 2. Navegação em aplicações React
Existem três formas importantes de pensar sobre navegação:
```
<a href="">
     ↓
navegação tradicional do navegador

<Link to="">
     ↓
navegação interna do React Router

useNavigate()
     ↓
navegação controlada pelo código JavaScript
```
Apesar de todas poderem mudar a URL, elas são utilizadas em situações diferentes.
---
# 3. `<a>` com `href`
A tag:
```
<a href="/login">
    Ir para Login
</a>
```
é a forma tradicional de navegação do HTML.
## Como funciona?
O navegador recebe a instrução:
```
href="/login"
      ↓
navegador acessa /login
      ↓
carrega a página novamente
```
Em uma aplicação React utilizando SPA, isso pode fazer com que a aplicação seja carregada novamente.
---
## Problema em uma SPA
Imagine que o usuário esteja preenchendo um formulário:
```
Nome: Raffael
Email: raffael@email.com
Senha: ********
```
Se ele navegar utilizando um `<a href>` tradicional, o navegador pode fazer um novo carregamento da aplicação.
Isso pode fazer com que estados mantidos em memória sejam perdidos.
A experiência também deixa de aproveitar a navegação interna típica de uma SPA.
---
# 4. Quando utilizar `<a href>`?
O `<a>` continua sendo perfeitamente válido.
Ele é especialmente útil quando queremos navegar para um recurso externo.
Por exemplo:
```
<a href="https://google.com">
    Google
</a>
```
Nesse caso, estamos saindo da aplicação.
Uma forma simples de memorizar:
```
Outro site
    ↓
<a href="...">
```
---
# 5. `<Link>` do React Router
Para navegação **interna** em uma aplicação React com React Router, normalmente utilizamos:
```
<Link to="/login">
    Ir para Login
</Link>
```
O `Link` funciona como uma alternativa apropriada ao `<a href>` para navegação interna controlada pelo React Router.
---
## Como ele funciona?
Por baixo dos panos, o `Link` ainda utiliza um elemento de link para manter o comportamento esperado pelo navegador.
Porém, o React Router intercepta a navegação e evita o reload completo da página.
Conceitualmente:
```
Usuário clica
     ↓
<Link to="/login">
     ↓
React Router intercepta
     ↓
URL é alterada
     ↓
Componente correspondente é renderizado
     ↓
sem reload completo da aplicação
```
Isso mantém a experiência de uma **Single Page Application (SPA)**.
---
# 6. Quando utilizar `<Link>`?
Use `<Link>` quando o usuário precisa **clicar em um link para navegar dentro da aplicação**.
Exemplos:
### Menu
```
<Link to="/produtos">
    Produtos
</Link>
```
### Sidebar
```
<Link to="/dashboard">
    Dashboard
</Link>
```
### Link para recuperação de senha
```
<Link to="/forgot-password">
    Esqueceu a senha?
</Link>
```
A ideia é:

> **O usuário realiza uma ação de navegação diretamente através de um link.**
---
# 7. `useNavigate()`
O `useNavigate()` possui uma finalidade diferente.
Ele é um **Hook do React Router** que permite realizar navegação através do código JavaScript.
Exemplo:
```
import { useNavigate } from "react-router-dom";
function Login() {
    const navigate = useNavigate();
    // ...
}
```
Depois podemos fazer:
```
navigate("/dashboard");
```
Isso permite que a navegação aconteça como consequência de alguma lógica.
---
# 8. Quando utilizar `useNavigate()`?
Use `useNavigate()` quando a navegação depende de uma **ação, condição ou regra de negócio**.
Por exemplo:
```
Usuário
   ↓
preenche login
   ↓
clica em "Entrar"
   ↓
Frontend envia dados
   ↓
Backend valida
   ↓
Login bem-sucedido?
   │
   ├── NÃO → exibe erro
   │
   └── SIM
         ↓
   navigate("/dashboard")
```
Nesse caso, não faz sentido simplesmente colocar:
```
<Link to="/dashboard">
    Entrar
</Link>
```
porque precisamos primeiro verificar se o login foi bem-sucedido.
---
# 9. Exemplo de Login
Imagine:
```
function Login() {
    const navigate = useNavigate();
    async function handleLogin() {
        const response = await login();
        if (response.success) {
            navigate("/dashboard");
        }
    }
    return (
        <button onClick={handleLogin}>
            Entrar
        </button>
    );
}
```
O fluxo é:
```
Clique em "Entrar"
        ↓
handleLogin()
        ↓
chama a API
        ↓
Backend valida usuário
        ↓
login bem-sucedido
        ↓
navigate("/dashboard")
        ↓
Dashboard
```
A navegação acontece **depois da lógica de login**.
---
# 10. `<Link>` vs `useNavigate()`
Essa é uma das diferenças mais importantes.
### `<Link>`
Representa uma **navegação que o usuário inicia através de um link**.
```
<Link to="/produtos">
    Produtos
</Link>
```
Fluxo:
```
Usuário
   ↓
clica no link
   ↓
<Link>
   ↓
React Router
   ↓
/produtos
```
---
### `useNavigate()`
Representa uma **navegação iniciada pelo código**.
```
navigate("/dashboard");
```
Fluxo:
```
Usuário
   ↓
ação
   ↓
lógica JavaScript
   ↓
condição satisfeita
   ↓
navigate()
   ↓
/dashboard
```
---
# 11. Exemplo de formulário
Imagine um cadastro:
```
Usuário
   ↓
preenche formulário
   ↓
clica em "Cadastrar"
   ↓
API
   ↓
Cadastro realizado?
   │
   ├── NÃO
   │    ↓
   │  mostra erro
   │
   └── SIM
        ↓
   navigate("/login")
```
Nesse cenário, `useNavigate()` é adequado porque a navegação depende do resultado da operação.
---
# 12. Comparação geral
|Recurso|Utilização|
|---|---|
|`<a href>`|Navegação tradicional do navegador|
|`<Link to>`|Navegação interna através de um link|
|`useNavigate()`|Navegação programática através do código|
---
# 13. Uma regra prática
Pense nas três situações:
### Quero que o usuário clique em um link interno
```
<Link to="/produtos">
    Produtos
</Link>
```
```
Usuário → Link → Navegação
```
---
### Quero navegar depois de uma operação
```
navigate("/dashboard");
```
```
Código → Regra/Lógica → Navegação
```
---
### Quero ir para outro site
```
<a href="https://google.com">
    Google
</a>
```
```
Aplicação → Outro site
```
---
# 14. Exemplo completo
Imagine uma aplicação com:
```
/login
/dashboard
/produtos
```
### Menu
```
<Link to="/dashboard">
    Dashboard
</Link>
<Link to="/produtos">
    Produtos
</Link>
```
O usuário escolhe para onde quer ir.
---
### Login
```
const navigate = useNavigate();
async function handleLogin() {
    const response = await login();
    if (response.success) {
        navigate("/dashboard");
    }
}
```
A navegação acontece depois que a autenticação termina.
---
### Site externo
```
<a href="https://google.com">
    Google
</a>
```
A navegação é para fora da aplicação.
---
# Para memorizar
```
<a href="">
     ↓
Navegação tradicional
     ↓
Útil para links externos

<Link to="">
     ↓
Navegação interna
     ↓
Usuário clica

useNavigate()
     ↓
Navegação programática
     ↓
Código decide quando navegar
```
### Frase-chave

> `**<Link>**` **é para o usuário navegar;** `**useNavigate()**` **é para o código navegar.**
E:

> `**<a href>**` **é a navegação tradicional do navegador, especialmente útil quando você está indo para fora da aplicação.**
### Mapa mental
```
                NAVEGAÇÃO
                    │
        ┌───────────┼───────────┐
        │           │           │
        ▼           ▼           ▼
   <a href>      <Link>    useNavigate()
        │           │           │
        ▼           ▼           ▼
   navegador     React       código
   tradicional   Router      JavaScript
        │           │           │
        ▼           ▼           ▼
   geralmente    navegação    navegação
   externa       interna      programática
```