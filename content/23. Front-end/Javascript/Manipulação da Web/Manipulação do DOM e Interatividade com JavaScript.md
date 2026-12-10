![[1. Engenharia de Software/attachments/0b7223ea-80fd-439d-b374-21e439d935aa/Attachments/Screenshot_2025-09-02_104710.png]]
Este guia resume os principais conceitos e ferramentas para selecionar, manipular e interagir com elementos de uma página web usando JavaScript.
---
### **1. Selecionando Elementos no DOM**
Para interagir com o HTML, o JavaScript precisa "encontrar" os elementos. Os métodos mais comuns são:
- `getElementById('id')`: Retorna um elemento único com o ID especificado.
- `getElementsByTagName('tag')`: Retorna uma coleção de elementos pela tag HTML (ex: `form`, `p`).
- `getElementsByClassName('classe')`: Retorna uma coleção de elementos com a classe informada.
- `querySelector('seletorCSS')`: Retorna o **primeiro** elemento que corresponde ao seletor CSS (o mais flexível).
- `querySelectorAll('seletorCSS')`: Retorna **todos** os elementos que correspondem ao seletor CSS.
---
### **2. Manipulando Propriedades de Inputs**
O JavaScript permite ler e alterar as propriedades de campos de input em tempo real, tornando formulários mais dinâmicos. Algumas propriedades importantes são:
- `**value**`: Obtém ou define o valor atual do campo.
- `**type**`: Especifica o tipo de dado esperado (ex: `text`, `password`, `email`).
- `**id**`: Um identificador único para o elemento, crucial para a seleção.
- `**required**`: Propriedade booleana que torna o campo obrigatório (`true` ou `false`).
- `**placeholder**`: Define o texto de sugestão que aparece dentro do campo.
---
### **3. Eventos em JavaScript**
Eventos são ações que ocorrem na página e que o JavaScript pode "escutar" para reagir a elas. Alguns exemplos incluem:
- **Eventos de Mouse**: `click`, `dblclick`, `mouseover`, `mouseout`.
- **Eventos de Teclado**: `keydown`, `keyup`, `keypress`.
- **Eventos de Formulário**: `submit`, `change`, `focus`, `blur`.
- **Eventos de Documento**: `load`, `resize`, `scroll`.
Você pode adicionar um "ouvinte de evento" (event listener) a um elemento, como um botão, para que uma função seja executada quando o evento ocorrer.
---
### **4. Validação de Inputs**
É comum validar entradas de usuário em tempo real. Um exemplo prático é a validação de um nome completo:
- Use o método `split()` para dividir uma string em um array de substrings (ex: por espaços).
- Verifique se o array resultante tem pelo menos duas partes para garantir que um nome e sobrenome foram digitados.
- Use a propriedade `disabled` de um botão para habilitá-lo ou desabilitá-lo dinamicamente com base na validade do input.
Essa técnica, combinada com um **event listener** no campo de input, permite que o botão seja ativado somente quando a condição de entrada for atendida, proporcionando uma experiência de usuário fluida.
---
### **5. Manipulando o DOM (Outras Funções)**
O JavaScript não se limita a elementos do corpo da página. Ele também pode interagir com a janela do navegador e as propriedades do documento:
- `window.location.href`: Obtém a URL completa da página. Útil para redirecionamentos.
- `window.location.pathname`: Retorna o caminho do arquivo na URL.
- `window.history.back()`: Navega para a página anterior no histórico do navegador.
- `document.title`: Define o título da página que aparece na aba do navegador.
---
### **6. Estrutura Hierárquica do DOM**
O Diagrama do Modelo de Objeto de Documento (DOM) representa a estrutura hierárquica de uma página web. No topo está a `**Window**`, que contém o `**Documento HTML**`. O documento, por sua vez, é dividido em `**head**` e `**body**`, que contêm todos os outros elementos da página. A manipulação do DOM ocorre nessa estrutura de árvore, permitindo que o JavaScript acesse e modifique qualquer parte do documento.